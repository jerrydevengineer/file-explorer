# Drag + Rename Implementation Notes

## What Was Implemented

### 1. External Drag-and-Drop (drag_implementation_guide.md)

Replaced the previous simple `FEDragSource` approach with the guide's `class_addMethod` injection approach.

**`src/platform/drag.rs`** — complete rewrite:
- `ensure_hooked()` injects 3 methods at runtime into the egui view's class using `class_addMethod`:
  - `mouseDragged:` — intercepts the drag event, starts the OS session if `PENDING_DRAG` is set, otherwise forwards to winit
  - `draggingSession:sourceOperationMaskForDraggingContext:` — returns 16 (NSDragOperationMove), not `usize::MAX`. Move causes Finder to show the conflict dialog before renaming, making Stop detectable (op=0 vs op=16)
  - `draggingSession:endedAtPoint:operation:` — records the drag op and paths in thread-locals, sets `DRAG_ACTIVE = false`
- Also adds `NSDraggingSource` protocol conformance to the view class
- `begin(paths)` stores paths in `PENDING_DRAG` and calls `ensure_hooked()`; the actual drag starts in `our_mouse_dragged` using raw `objc_msgSend` to avoid the objc2-app-kit panic on nil return
- `take_drag_ended_op()` / `is_drag_active()` are polled from `app.rs` each frame

**`src/app.rs`** changes:
- Added `external_drag_active: bool` and `pending_trash: Option<(Instant, Vec<PathBuf>)>` fields (both `#[cfg(target_os = "macos")]`)
- Replaced old external drag trigger block with the guide's `screen_rect` comparison approach
- Added drag-end reload block (`#[cfg(target_os = "macos")]`): detects when drag ends, schedules 300 ms delayed reload (Finder needs time to finish its atomic rename)
- Added drop-in from Finder block: `ctx.input(|i| i.raw.dropped_files)` copies dropped files into the focused directory

### 2. Inline File Rename (rename_implementation_guide.md)

**`src/ui/file_list.rs`**:
- Added `StartRename(PathBuf)` and `RenameItem(PathBuf, String)` to `FileListAction`
- Added `RenamingItem { path, name, needs_focus }` struct
- Added `renaming: Option<RenamingItem>` to `FileListState`
- Enter key on a selected file (when no edit active) emits `StartRename`
- Row loop: when `is_renaming`, replaces the name label with `TextEdit` (icon painted first via painter, then TextEdit via `ui.put` — order matters for z-order)
- `rename_result` carries confirmed/cancelled/name out of the visibility block to avoid borrow conflicts
- All row interactions (drag, click, double-click, context menu) suppressed via `if !is_renaming`
- "Rename" added to context menu between Share and Copy

**`src/app.rs`**:
- `handle_creating_actions` gained a `toasts: &mut Toasts` parameter
- Added `StartRename` and `RenameItem` arms to `handle_creating_actions`
- Updated all 3 partition pairs (split-left, split-right, single-pane) to route rename actions into the creating bucket
- Updated all 3 `handle_creating_actions` call sites with `&mut self.toasts`
- Added `StartRename(_) | RenameItem(_, _) => {}` no-op arms in `handle_file_actions`

## Key Design Choices

| Choice | Reason |
|--------|--------|
| `class_addMethod` on winit's view | `beginDraggingSession` must be called from within `mouseDragged:`; can't do this from a separate class |
| NSDragOperationMove (16) | Finder shows conflict dialog before renaming; Stop → op=0 → skip reload; Copy (1) makes Stop undetectable |
| 300 ms reload delay | Finder's atomic rename takes a brief moment; delay ensures directory listing is stable |
| `rename_result` out of visibility block | `state.renaming.as_mut()` borrows `state`; pushing to `actions` (which also borrows `state` indirectly) would be a double-borrow |
