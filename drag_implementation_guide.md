# Native macOS External Drag-and-Drop — Implementation Guide

This guide documents exactly how to implement native macOS external drag-and-drop in an egui/eframe 0.31 app using objc2 0.5 / objc2-app-kit 0.2.2. Follow it step-by-step to reproduce the feature in another version of the project.

---

## What This Implements

1. **Drag out**: Drag a file row out of the app window → native macOS drag session starts → user can drop onto Finder, browsers, desktop, etc.
2. **Auto-remove**: If Finder moves the file (Replace or Keep Both), the explorer reloads after 300 ms and the file disappears. Stop leaves the file in place.
3. **Drop in**: Files dragged from Finder into the window are copied into the focused pane's current directory, and the list reloads.

---

## Step 1: `Cargo.toml`

Add the required objc2-app-kit features:

```toml
[target.'cfg(target_os = "macos")'.dependencies]
objc2 = "0.5"
objc2-app-kit = { version = "0.2", features = [
    "NSWorkspace",
    "NSPasteboard",
    "NSSharingService",
    "NSApplication",
    "NSRunningApplication",
    "NSResponder",
    "NSView",
    "NSWindow",
    "NSDragging",       # ← required
    "NSDraggingItem",   # ← required
    "NSDraggingSession",# ← required
    "NSEvent",          # ← required
    "NSImage",          # ← required
] }
objc2-foundation = "0.2"
```

Do NOT add the `trash` or `fs_extra` crates — they are not needed.

---

## Step 2: `src/platform/mod.rs`

Add:
```rust
pub mod drag;
```

---

## Step 3: `src/platform/drag.rs` (new file)

Create this file in full:

```rust
use std::path::Path;

#[cfg(not(target_os = "macos"))]
pub fn begin_external_drag(_paths: &[&Path]) {}

#[cfg(not(target_os = "macos"))]
pub fn take_drag_ended_op() -> Option<(usize, Vec<std::path::PathBuf>)> { None }

#[cfg(target_os = "macos")]
pub fn begin_external_drag(paths: &[&Path]) {
    macos_drag::begin(paths);
}

#[cfg(target_os = "macos")]
pub fn take_drag_ended_op() -> Option<(usize, Vec<std::path::PathBuf>)> {
    macos_drag::take_ended_op()
}

#[cfg(target_os = "macos")]
pub fn is_drag_active() -> bool {
    macos_drag::is_active()
}

#[cfg(target_os = "macos")]
mod macos_drag {
    use std::cell::RefCell;
    use std::ffi::{c_char, c_void};
    use std::path::{Path, PathBuf};

    use objc2::rc::Retained;
    use objc2::runtime::{AnyObject, ProtocolObject, Sel};
    use objc2::{sel, ClassType};
    use objc2_app_kit::{
        NSApplication, NSDraggingItem, NSEvent, NSPasteboardWriting, NSView, NSWorkspace,
    };
    use objc2_foundation::{
        CGPoint, CGRect, CGSize, MainThreadMarker, NSArray, NSObject, NSString, NSURL,
    };

    extern "C" {
        fn class_getSuperclass(cls: *const c_void) -> *const c_void;
        fn class_getInstanceMethod(cls: *const c_void, name: Sel) -> *mut c_void;
        fn class_addMethod(
            cls: *mut c_void,
            name: Sel,
            imp: *const c_void,
            types: *const c_char,
        ) -> bool;
        fn method_getImplementation(m: *const c_void) -> *const c_void;
        fn objc_getProtocol(name: *const c_char) -> *const c_void;
        fn class_addProtocol(cls: *mut c_void, protocol: *const c_void) -> bool;
        fn class_conformsToProtocol(cls: *const c_void, protocol: *const c_void) -> bool;

        #[link_name = "objc_msgSend"]
        fn begin_drag_session_raw(
            receiver: *const c_void,
            sel: Sel,
            items: *const c_void,
            event: *const c_void,
            source: *const c_void,
        ) -> *const c_void;
    }

    type OrigFn = unsafe extern "C" fn(*mut AnyObject, Sel, *mut AnyObject);

    thread_local! {
        static PENDING_DRAG: RefCell<Option<Vec<PathBuf>>> = RefCell::new(None);
        static ORIG_MOUSE_DRAGGED: RefCell<Option<OrigFn>> = RefCell::new(None);
        static DRAG_ACTIVE: RefCell<bool> = RefCell::new(false);
        static ACTIVE_DRAG_PATHS: RefCell<Vec<PathBuf>> = RefCell::new(Vec::new());
        static DRAG_ENDED_OP: RefCell<Option<usize>> = RefCell::new(None);
        static DRAG_ENDED_PATHS: RefCell<Option<Vec<PathBuf>>> = RefCell::new(None);
    }

    pub fn take_ended_op() -> Option<(usize, Vec<PathBuf>)> {
        let op = DRAG_ENDED_OP.with(|c| c.borrow_mut().take())?;
        let paths = DRAG_ENDED_PATHS.with(|c| c.borrow_mut().take()).unwrap_or_default();
        Some((op, paths))
    }

    pub fn is_active() -> bool {
        DRAG_ACTIVE.with(|c| *c.borrow())
    }

    unsafe extern "C" fn our_drag_source_mask(
        _this: *mut AnyObject,
        _cmd: Sel,
        _session: *mut AnyObject,
        _context: isize,
    ) -> usize {
        // CRITICAL: Return 16 (NSDragOperationMove), NOT 1 (Copy) or usize::MAX.
        // With Move, Finder checks for conflicts BEFORE renaming — shows dialog first,
        // renames only if the user confirms. Stop → op=0 → we skip reload → file stays.
        // With Copy, Finder copies immediately on mouse release, then shows dialog;
        // op=1 fires before the user can click Stop → impossible to detect cancellation.
        16
    }

    // On arm64: self→x0, _cmd→x1, session→x2, point.x→d0, point.y→d1, op→x3.
    // NSPoint (two CGFloat doubles) arrives in float registers, not general-purpose registers.
    // The encoding "v@:@{CGPoint=dd}L" tells the runtime about this layout.
    unsafe extern "C" fn our_drag_session_ended(
        _this: *mut AnyObject,
        _cmd: Sel,
        _session: *mut AnyObject,
        _point_x: f64,
        _point_y: f64,
        _op: usize,
    ) {
        DRAG_ACTIVE.with(|c| *c.borrow_mut() = false);
        let paths = ACTIVE_DRAG_PATHS.with(|c| c.borrow().clone());
        ACTIVE_DRAG_PATHS.with(|c| c.borrow_mut().clear());
        DRAG_ENDED_PATHS.with(|c| *c.borrow_mut() = Some(paths));
        DRAG_ENDED_OP.with(|c| *c.borrow_mut() = Some(_op));
        eprintln!("[drag] session ended, op={_op}");
    }

    pub fn begin(paths: &[&Path]) {
        if DRAG_ACTIVE.with(|c| *c.borrow()) {
            return;
        }
        let path_bufs: Vec<PathBuf> = paths.iter().map(|p| p.to_path_buf()).collect();
        PENDING_DRAG.with(|cell| *cell.borrow_mut() = Some(path_bufs));
        ensure_hooked();
    }

    fn ensure_hooked() {
        let already = ORIG_MOUSE_DRAGGED.with(|c| c.borrow().is_some());
        if already {
            return;
        }

        unsafe {
            let mtm = MainThreadMarker::new_unchecked();
            let app = NSApplication::sharedApplication(mtm);
            let Some(window) = app.keyWindow() else { return };
            let Some(view) = window.contentView() else { return };

            // Inject into the superclass of the view (AccessKitSubclassOfWinitView's parent).
            // class_addMethod on the superclass so the winit subclass sees our override.
            let view_class = (*view).class() as *const _ as *const c_void;
            let super_class = class_getSuperclass(view_class);
            if super_class.is_null() { return; }

            let method = class_getInstanceMethod(super_class, sel!(mouseDragged:));
            if method.is_null() { return; }
            let orig_imp = method_getImplementation(method);
            if orig_imp.is_null() { return; }
            let orig_fn: OrigFn = std::mem::transmute(orig_imp);
            ORIG_MOUSE_DRAGGED.with(|c| *c.borrow_mut() = Some(orig_fn));

            // 1. mouseDragged: — must call beginDraggingSession from within this handler
            class_addMethod(
                view_class as *mut c_void,
                sel!(mouseDragged:),
                our_mouse_dragged as *const c_void,
                b"v@:@\0".as_ptr() as *const c_char,
            );

            // 2. Source operation mask — return 16 (Move)
            class_addMethod(
                view_class as *mut c_void,
                sel!(draggingSession:sourceOperationMaskForDraggingContext:),
                our_drag_source_mask as *const c_void,
                b"L@:@l\0".as_ptr() as *const c_char,
            );

            // 3. Session ended callback — arm64 NSPoint in float regs → {CGPoint=dd}
            class_addMethod(
                view_class as *mut c_void,
                sel!(draggingSession:endedAtPoint:operation:),
                our_drag_session_ended as *const c_void,
                b"v@:@{CGPoint=dd}L\0".as_ptr() as *const c_char,
            );

            // 4. NSDraggingSource protocol conformance
            let proto = objc_getProtocol(b"NSDraggingSource\0".as_ptr() as *const c_char);
            if !proto.is_null() {
                class_addProtocol(view_class as *mut c_void, proto);
                class_conformsToProtocol(view_class, proto);
            }
        }
    }

    unsafe extern "C" fn our_mouse_dragged(this: *mut AnyObject, cmd: Sel, event: *mut AnyObject) {
        // Check PENDING_DRAG FIRST — before forwarding to winit.
        // If we forward first, winit triggers an egui update which can set PENDING_DRAG again
        // before DRAG_ACTIVE is set, causing a second session to start.
        let pending = PENDING_DRAG.with(|c| c.borrow_mut().take());
        if let Some(paths) = pending {
            if !this.is_null() && !event.is_null() {
                let view = &*(this as *const NSView);
                let ns_event = &*(event as *const NSEvent);
                start_drag(view, this as *const c_void, ns_event, &paths);
            }
            // Do NOT forward to winit — the OS drag loop owns it from here.
            return;
        }

        ORIG_MOUSE_DRAGGED.with(|c| {
            if let Some(orig) = *c.borrow() {
                orig(this, cmd, event);
            }
        });
    }

    unsafe fn start_drag(
        view: &NSView,
        source: *const c_void,
        event: &NSEvent,
        paths: &[PathBuf],
    ) {
        // Use the live event's locationInWindow() for cursor position.
        // AppKit renders drag images in a screen-level overlay — using current cursor
        // coordinates puts the icon right under the cursor even outside the view bounds.
        let win_pt = event.locationInWindow();
        let view_pt = view.convertPoint_fromView(win_pt, None);
        let frame = CGRect::new(
            CGPoint::new(view_pt.x - 16.0, view_pt.y - 16.0),
            CGSize::new(32.0, 32.0),
        );

        let workspace = NSWorkspace::sharedWorkspace();
        let mut drag_items: Vec<Retained<NSDraggingItem>> = Vec::new();

        for path in paths {
            let path_str = path.to_string_lossy().to_string();
            let ns_path = NSString::from_str(&path_str);
            let url = NSURL::fileURLWithPath(&ns_path);
            let url_pw = ProtocolObject::<dyn NSPasteboardWriting>::from_ref(&*url);
            let item = NSDraggingItem::initWithPasteboardWriter(NSDraggingItem::alloc(), url_pw);
            let icon = workspace.iconForFile(&ns_path);
            let icon_ns: Retained<NSObject> = Retained::into_super(icon);
            let icon_any: Retained<AnyObject> = Retained::into_super(icon_ns);
            item.setDraggingFrame_contents(frame, Some(&*icon_any));
            drag_items.push(item);
        }

        let item_refs: Vec<&NSDraggingItem> = drag_items.iter().map(|i| i.as_ref()).collect();
        let items_array = NSArray::from_slice(&item_refs);

        // Use raw objc_msgSend instead of the objc2-app-kit binding.
        // The binding panics on nil return; raw call lets us handle nil safely.
        let session = begin_drag_session_raw(
            view as *const NSView as *const c_void,
            sel!(beginDraggingSessionWithItems:event:source:),
            &*items_array as *const NSArray<NSDraggingItem> as *const c_void,
            event as *const NSEvent as *const c_void,
            source,
        );

        if session.is_null() {
            eprintln!("[drag] ERROR: beginDraggingSession returned nil");
        } else {
            eprintln!("[drag] OK: session={session:?}");
            DRAG_ACTIVE.with(|c| *c.borrow_mut() = true);
            ACTIVE_DRAG_PATHS.with(|c| *c.borrow_mut() = paths.to_vec());
        }
    }
}
```

---

## Step 4: `src/app.rs` — Add Fields to App Struct

```rust
#[cfg(target_os = "macos")]
external_drag_active: bool,
#[cfg(target_os = "macos")]
pending_reload: Option<(std::time::Instant, Vec<std::path::PathBuf>)>,
```

In `new()`, initialize them:
```rust
#[cfg(target_os = "macos")]
external_drag_active: false,
#[cfg(target_os = "macos")]
pending_reload: None,
```

---

## Step 5: `src/app.rs` — Trigger Block in `update()`

Place this **before** the block that clears `dragging_path` on pointer release:

```rust
// ── External drag: trigger when cursor leaves the window ──────────────
if let Some(dragging_path) = self.left.active().dragging_path.clone()
    .or_else(|| self.right.as_ref().and_then(|r| r.active().dragging_path.clone()))
{
    let window_rect = ctx.screen_rect();
    let cursor_left = ctx.input(|i| {
        i.pointer.hover_pos()
            .map_or(false, |p| !window_rect.contains(p))
    });
    if cursor_left {
        platform::drag::begin_external_drag(&[dragging_path.as_path()]);
        self.left.active_mut().dragging_path = None;
        if let Some(r) = &mut self.right { r.active_mut().dragging_path = None; }
    }
}
```

**Why `ctx.screen_rect()` not `hover_pos().is_some()`**: egui keeps `hover_pos` alive briefly after cursor leaves (it's smoothed). Comparing against `screen_rect` is the reliable test for "cursor is outside the window".

---

## Step 6: `src/app.rs` — Drag-End Reload Block in `update()`

Place this anywhere in `update()` (e.g., near the top or alongside other platform blocks):

```rust
#[cfg(target_os = "macos")]
{
    let now_active = platform::drag::is_drag_active();
    let just_ended = self.external_drag_active && !now_active;
    self.external_drag_active = now_active;

    if just_ended {
        ctx.request_repaint();
    }

    if let Some((op, _paths)) = platform::drag::take_drag_ended_op() {
        eprintln!("[app] external drag ended op={op}");
        if op != 0 {
            // op=0 → Stop (Finder did nothing) → skip reload, file stays in list.
            // op=16 → Replace or Keep Both → Finder did atomic rename → source gone.
            // Wait 300 ms for Finder's rename() to complete, then reload.
            self.pending_reload = Some((
                std::time::Instant::now() + std::time::Duration::from_millis(300),
                _paths,
            ));
            ctx.request_repaint_after(std::time::Duration::from_millis(300));
        }
    }

    if let Some((deadline, _)) = &self.pending_reload {
        if std::time::Instant::now() >= *deadline {
            self.pending_reload = None;
            // No deletion needed: Finder's atomic rename() already removed the source.
            // Just reload and let the filesystem state drive the UI.
            let h = self.config.show_hidden;
            self.left.active_mut().reload(h);
            if let Some(r) = &mut self.right { r.active_mut().reload(h); }
        }
    }
}
```

---

## Step 7: `src/app.rs` — Drop from Finder Block in `update()`

Place this anywhere in `update()`:

```rust
let dropped = ctx.input(|i| i.raw.dropped_files.clone());
if !dropped.is_empty() {
    let dest_dir = self.focused_pane().active().current_path.clone();
    let h = self.config.show_hidden;
    let mut reload_needed = false;
    for file in &dropped {
        if let Some(src) = &file.path {
            if let Some(name) = src.file_name() {
                let dest = dest_dir.join(name);
                if src.is_dir() {
                    if copy_path_recursive(src, &dest).is_ok() {
                        reload_needed = true;
                    }
                } else if std::fs::copy(src, &dest).is_ok() {
                    reload_needed = true;
                }
            }
        }
    }
    if reload_needed {
        self.focused_pane_mut().active_mut().reload(h);
    }
}
```

This works without extra setup: winit 0.30's `WindowDelegate` implements `NSDraggingDestination`, which egui-winit maps to `ctx.input(|i| i.raw.dropped_files)`.

---

## Critical Design Decisions

### Why `NSDragOperationMove` (16), not Copy (1) or `usize::MAX`

| Mask | Finder behavior | Consequence |
|------|----------------|-------------|
| **Copy (1)** | Copies file immediately on mouse release, then shows conflict dialog | `op=1` fires before user sees dialog; Stop can't be detected |
| **Move (16)** | Shows conflict dialog first, renames only if user confirms | Stop → `op=0` → we skip reload; Replace/Keep Both → `op=16` → source file is gone |

**Always use 16.** Using `usize::MAX` (all operations) lets Finder pick Copy, which causes the same problem as Copy mask.

### Why No `remove_file` or `trash::delete`

With Move mask, Finder performs an atomic `rename()` for both Replace and Keep Both. The source file is gone from disk before our `draggingSession:endedAtPoint:operation:` callback even fires. We never need to delete it ourselves. Calling `remove_file` or `trash::delete` causes:
- Stop: deletes the file silently (data loss)
- Keep Both: double-deletion attempt, errors

Just reload and let the filesystem state drive the UI.

### Why 300 ms Delay Before Reload

Finder's rename is usually complete by the time our callback fires, but on slow volumes there can be a tiny window. The 300 ms guard ensures the directory listing is stable before we read it. `ctx.request_repaint_after` wakes egui after the OS drag loop suppresses normal frames.

### Why `class_addMethod` Instead of `declare_class!`

`beginDraggingSession:event:source:` must be called from within the view's own `mouseDragged:` handler — the only point in the responder chain where `NSApp.currentEvent()` is the live drag event. Since egui uses winit's `AccessKitSubclassOfWinitView` and we can't modify that class at compile time, we inject methods at runtime using `class_addMethod`. This is the AppKit-blessed pattern for extending existing view subclasses.

### Why Raw `objc_msgSend` for `beginDraggingSession`

objc2-app-kit 0.2.2's binding for `beginDraggingSessionWithItems:event:source:` panics if the return value is nil (which happens if the drag setup is invalid). Using the raw `objc_msgSend` extern lets us check for nil and log an error instead of crashing.

### Why `PENDING_DRAG` Is Checked Before Forwarding to winit

If `our_mouse_dragged` forwards the event to winit first, winit triggers an egui `update()` call, which re-evaluates the "cursor left window" block. At that point `DRAG_ACTIVE` is still false (not set until `beginDraggingSession` returns), so `PENDING_DRAG` gets set again, and a second drag session starts. The fix: drain `PENDING_DRAG` first, start the drag, and return without forwarding.

---

## Behavior After Implementation

| Action | Result |
|--------|--------|
| Drag file out of window | Native macOS drag session starts with file icon |
| Drop onto Finder folder (no conflict) | File moves, disappears from explorer after 300 ms |
| Drop onto Finder folder (Replace) | Old file trashed by Finder, source moved, disappears from explorer |
| Drop onto Finder folder (Keep Both) | Source renamed at destination, disappears from explorer |
| Stop in conflict dialog | Finder does nothing, `op=0`, explorer reloads with file still present |
| Drag from Finder into explorer | File copied into current directory, list reloads |
| Internal drag within explorer | Unaffected — cursor leaves window only when it actually does |
