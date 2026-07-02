# External Drag-and-Drop — What Was Done and Why

## Problem

The app's file drag was entirely internal to egui. Dragging a file row out of the window frame had no effect — you couldn't drop files onto Finder, browsers, the desktop, wallpaper apps, or any other macOS target.

## Solution

When the user drags a file and the cursor leaves the egui window, we start a native macOS drag session using `NSView.beginDraggingSessionWithItems:event:source:`. The OS then owns the drag and delivers file URLs to whatever the user drops onto.

**Key design choice:** The native drag is triggered only when the cursor leaves the window. This means:
- Dragging within the window → existing egui behavior (drop onto subfolder moves the file, cross-pane moves work)
- Dragging out of the window → native macOS drag takes over

---

## Files Changed

### `Cargo.toml`
Added 5 features to `objc2-app-kit`:
- `NSDragging` — `NSDraggingSource` protocol, `NSDragOperation` type
- `NSDraggingItem` — the per-file dragging item class
- `NSDraggingSession` — the drag session class
- `NSEvent` — needed by `NSApplication.currentEvent()` and `NSView.beginDraggingSession`
- `NSImage` — needed by `NSWorkspace.iconForFile()` for the drag visual

### `src/platform/drag.rs` (new file)

**`record_drag_event()`** — must be called at `DragStarted` time, while `NSApp.currentEvent()` is guaranteed to be a mouse-drag event. Saves it in a thread_local `PENDING_EVENT`.

**`begin_external_drag(paths)`** — consumes the saved `PENDING_EVENT` (returns early if none), then:
1. Gets the key window and its content view from `NSApp`
2. Converts the saved event's `locationInWindow` into view coordinates for the drag image frame
3. For each path: creates `NSURL` as the pasteboard payload, wraps it in `NSDraggingItem`, sets the file's Finder icon (from `NSWorkspace.iconForFile`) as the 32×32 drag visual
4. Calls `NSView.beginDraggingSessionWithItems:event:source:`

**`FEDragSource`** — an NSObject subclass declared with `declare_class!`. Registers the `draggingSession:sourceOperationMaskForDraggingContext:` selector returning `NSDragOperation::Every`. Uses `InteriorMutable` (not `MainThreadOnly`) so `ClassType::alloc()` works without a `MainThreadMarker`. The Rust `NSDraggingSource` trait system is bypassed — the selector is registered as a plain ObjC method, and the pointer is cast to `*const ProtocolObject<dyn NSDraggingSource>` (safe because `ProtocolObject<P>` is `repr(C)` with the same memory layout as any ObjC object pointer).

### `src/platform/mod.rs`
Added `pub mod drag;`.

### `src/app.rs`
- Added `drag` to platform imports.
- In `handle_file_actions`, when `DragStarted` fires: calls `drag::record_drag_event()` to capture the current mouse `NSEvent`.
- Added a detection block just before the "clear drag state" block: compares the cursor position against `ctx.screen_rect()`. When `!window_rect.contains(cursor_pos)`, calls `drag::begin_external_drag` and clears internal drag state.

---

## Two Bugs Fixed During Development

### Bug 1 — Trigger never fired
The original trigger checked `ctx.input(|i| i.pointer.hover_pos().is_some())`. On macOS, winit captures mouse events during an active drag and delivers cursor positions even when the mouse is outside the window — so `hover_pos()` always returns `Some(...)` and the condition was never false.

**Fix:** Compare the cursor position against `ctx.screen_rect()`. When the cursor crosses the window border, `!window_rect.contains(p)` becomes true.

### Bug 2 — Wrong NSEvent at trigger time
The original code called `NSApp.currentEvent()` at the moment the trigger fired (cursor left window). By then, `currentEvent` might not be a mouse-drag event, and `beginDraggingSession` requires one.

**Fix:** Capture `NSApp.currentEvent()` at `DragStarted` time (guaranteed to be a mouse event), store it as `Retained<NSEvent>` in a thread_local, and consume it in `begin_external_drag`.
