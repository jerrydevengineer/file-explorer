# Inline File Rename — Implementation Guide

This guide documents how to add inline file renaming to an egui/eframe file explorer. Follow it step-by-step to reproduce the feature in another version of the project.

---

## What This Implements

- **Enter key** on a selected file row → filename becomes an editable text field in-place
- **Right-click → Rename** → same behavior
- **Enter** confirms → `std::fs::rename` runs, list reloads, renamed file stays selected
- **Escape / click elsewhere** → edit cancelled, file unchanged
- Empty name + Enter is ignored
- Failed rename (e.g. name already exists) shows a toast error

---

## Architecture Overview

The project uses a `FileListAction` enum to communicate UI events from the file list widget back to the app. Rename adds two new variants:

- `StartRename(PathBuf)` — triggered by Enter key or context menu; sets up the inline edit state
- `RenameItem(PathBuf, String)` — triggered when the user confirms; carries old path + new name

The inline edit state lives in `FileListState` as `renaming: Option<RenamingItem>`. When set, the file list replaces the name label of that row with a `TextEdit` widget.

---

## Step 1: `src/ui/file_list.rs` — Action Enum

Add two variants to `FileListAction`:

```rust
pub enum FileListAction {
    // ... existing variants ...
    StartRename(PathBuf),
    RenameItem(PathBuf, String), // (old_path, new_name)
    // ...
}
```

---

## Step 2: `src/ui/file_list.rs` — RenamingItem Struct

Add alongside the existing `CreatingItem` struct:

```rust
pub struct RenamingItem {
    pub path: PathBuf,
    pub name: String,       // live text buffer for the TextEdit
    pub needs_focus: bool,  // request focus on the first rendered frame
}
```

---

## Step 3: `src/ui/file_list.rs` — FileListState Field

Add `renaming` to `FileListState` and its `Default` impl:

```rust
pub struct FileListState {
    pub selected: Option<PathBuf>,
    pub sort_col: SortColumn,
    pub sort_order: SortOrder,
    pub creating: Option<CreatingItem>,
    pub renaming: Option<RenamingItem>,  // ← add this
}

impl Default for FileListState {
    fn default() -> Self {
        Self {
            selected: None,
            sort_col: SortColumn::Name,
            sort_order: SortOrder::Ascending,
            creating: None,
            renaming: None,  // ← add this
        }
    }
}
```

---

## Step 4: `src/ui/file_list.rs` — Enter Key Trigger

Inside the `ScrollArea` body, after the `creating` block and before the `".."` row, add:

```rust
// Enter on selected file starts inline rename (only when no edit is already active)
if state.renaming.is_none() && state.creating.is_none() {
    if ui.input(|i| i.key_pressed(egui::Key::Enter)) {
        if let Some(sel) = state.selected.clone() {
            actions.push(FileListAction::StartRename(sel));
        }
    }
}
```

---

## Step 5: `src/ui/file_list.rs` — Row Rendering

In the `for (i, entry) in display_entries.iter().enumerate()` loop, after computing `is_selected`, `is_cut`, and `icon`, add:

```rust
let is_renaming = state.renaming.as_ref().map_or(false, |r| r.path == entry.path);
```

Then replace the `if ui.is_rect_visible(row_rect)` block with this structure:

```rust
// Carries (confirmed, cancelled, new_name) out of the visibility block.
let mut rename_result: Option<(bool, bool, String)> = None;

if ui.is_rect_visible(row_rect) {
    draw_row_bg(ui, row_rect, is_selected || is_dir_drop_target, row_response.hovered());

    if is_renaming {
        // CRITICAL: draw icon with painter FIRST, then put TextEdit on top.
        // If ui.put() is called before draw_row_bg(), the background paints
        // over the TextEdit and hides the filename text.
        ui.painter().text(
            egui::pos2(row_rect.left() + 4.0, row_rect.center().y),
            egui::Align2::LEFT_CENTER,
            format!("  {}  ", icon),
            body_font.clone(),
            ui.visuals().text_color(),
        );
        let text_rect = egui::Rect::from_min_max(
            egui::pos2(row_rect.left() + 32.0, row_rect.top() + 2.0),
            egui::pos2(row_rect.right() - 4.0, row_rect.bottom() - 2.0),
        );
        let resp = {
            let r = state.renaming.as_mut().unwrap();
            let resp = ui.put(text_rect, egui::TextEdit::singleline(&mut r.name));
            if r.needs_focus {
                resp.request_focus();
                r.needs_focus = false;
            }
            resp
        };
        let confirmed = resp.lost_focus() && ui.input(|i| i.key_pressed(egui::Key::Enter));
        let cancelled = resp.lost_focus() && !confirmed;
        let new_name = state.renaming.as_ref().unwrap().name.clone();
        rename_result = Some((confirmed, cancelled, new_name));
    } else {
        // ... normal row rendering (name label, size, kind, modified, tag chips) ...
    }
}

// Apply rename result after visibility block (borrows on state are released).
if let Some((confirmed, cancelled, new_name)) = rename_result {
    if confirmed {
        if !new_name.trim().is_empty() {
            actions.push(FileListAction::RenameItem(entry.path.clone(), new_name));
        }
        state.renaming = None;
    } else if cancelled {
        state.renaming = None;
    }
}
```

---

## Step 6: `src/ui/file_list.rs` — Suppress Row Interactions While Renaming

Wrap the existing click, double-click, drag, and context menu handlers in `if !is_renaming { ... }`:

```rust
if !is_renaming {
    if row_response.drag_started() {
        actions.push(FileListAction::DragStarted(entry.path.clone()));
    }
    if is_dir_drop_target && pointer_released {
        if let Some(from) = dragging_path {
            actions.push(FileListAction::MoveItem(from.clone(), entry.path.clone()));
        }
    }
    if row_response.clicked() {
        state.selected = Some(entry.path.clone());
        ui.memory_mut(|m| m.surrender_focus(row_id));
    }
    if row_response.double_clicked() {
        match entry.kind {
            FileKind::Directory => actions.push(FileListAction::Navigate(entry.path.clone())),
            _ => actions.push(FileListAction::OpenFile(entry.path.clone())),
        }
    }
    row_response.context_menu(|ui| {
        // ... all context menu items ...
    });
}
```

---

## Step 7: `src/ui/file_list.rs` — Add Rename to Context Menu

Inside the context menu (within the `if !is_renaming { row_response.context_menu(...) }` block), add "Rename" between Share and Copy:

```rust
if ui.button("Share…").clicked() {
    actions.push(FileListAction::Share(entry.path.clone()));
    ui.close_menu();
}
ui.separator();
if ui.button("Rename").clicked() {           // ← add this
    actions.push(FileListAction::StartRename(entry.path.clone()));
    ui.close_menu();
}
ui.separator();
if ui.button("Copy  ⌘C").clicked() {
    // ...
```

---

## Step 8: `src/app.rs` — Update handle_creating_actions

Add a `toasts: &mut Toasts` parameter and two new match arms:

```rust
fn handle_creating_actions(
    actions: Vec<FileListAction>,
    tab: &mut TabState,
    toasts: &mut Toasts,      // ← add this parameter
) -> (bool, Option<PathBuf>) {
    let mut reload_needed = false;
    let mut select_after: Option<PathBuf> = None;
    for action in actions {
        match action {
            // ... existing StartCreating and CreateItem arms ...

            FileListAction::StartRename(path) => {
                let name = path.file_name().unwrap_or_default().to_string_lossy().to_string();
                tab.list_state.selected = Some(path.clone());
                tab.list_state.renaming = Some(file_list::RenamingItem {
                    path,
                    name,
                    needs_focus: true,
                });
            }
            FileListAction::RenameItem(old_path, new_name) => {
                let new_path = old_path.parent().unwrap_or(&old_path).join(&new_name);
                match std::fs::rename(&old_path, &new_path) {
                    Ok(_) => {
                        reload_needed = true;
                        select_after = Some(new_path);  // keeps renamed file selected
                    }
                    Err(e) => {
                        toasts.push(format!("Rename failed: {}", e));
                    }
                }
            }
            _ => {}
        }
    }
    (reload_needed, select_after)
}
```

---

## Step 9: `src/app.rs` — Update Partition Lines (3 occurrences)

The app partitions `FileListAction` values into "special" (creating/clipboard) vs "regular" buckets. Add `StartRename` and `RenameItem` to the creating bucket in all three places where partitioning occurs (one for the split-pane left, one for split-pane right, one for single-pane left):

**First partition** — separates special from regular:
```rust
// Before:
.partition(|a| matches!(a,
    FileListAction::StartCreating(_) | FileListAction::CreateItem(_, _) |
    FileListAction::CopyFile(_) | FileListAction::CutFile(_) | FileListAction::PasteHere
));

// After:
.partition(|a| matches!(a,
    FileListAction::StartCreating(_) | FileListAction::CreateItem(_, _) |
    FileListAction::StartRename(_)   | FileListAction::RenameItem(_, _) |   // ← add
    FileListAction::CopyFile(_) | FileListAction::CutFile(_) | FileListAction::PasteHere
));
```

**Second partition** — separates creating from clipboard within special:
```rust
// Before:
.partition(|a| matches!(a,
    FileListAction::StartCreating(_) | FileListAction::CreateItem(_, _)
));

// After:
.partition(|a| matches!(a,
    FileListAction::StartCreating(_) | FileListAction::CreateItem(_, _) |
    FileListAction::StartRename(_)   | FileListAction::RenameItem(_, _)   // ← add
));
```

Both partitions appear three times (left-split, right-split, left-single). Update all six lines.

---

## Step 10: `src/app.rs` — Update Call Sites (3 occurrences)

Add `&mut self.toasts` to each `handle_creating_actions` call:

```rust
// Before:
let (left_create_reload, left_create_sel) =
    Self::handle_creating_actions(left_creating, &mut self.left.tabs[left_ai]);

// After:
let (left_create_reload, left_create_sel) =
    Self::handle_creating_actions(left_creating, &mut self.left.tabs[left_ai], &mut self.toasts);
```

Do the same for the right-pane and single-pane call sites.

---

## Step 11: `src/app.rs` — Update handle_file_actions Match

`StartRename` and `RenameItem` are routed to `handle_creating_actions` via the partition, so they never reach `handle_file_actions`. Add them to the no-op arms to satisfy the exhaustive match:

```rust
FileListAction::StartCreating(_) | FileListAction::CreateItem(_, _) => {}
FileListAction::StartRename(_) | FileListAction::RenameItem(_, _) => {}  // ← add
FileListAction::CopyFile(_) | FileListAction::CutFile(_) | FileListAction::PasteHere => {}
```

---

## Critical Bug to Avoid: Painting Order

The most important non-obvious constraint:

**`ui.put()` for the TextEdit must be called AFTER `draw_row_bg()` and after any `ui.painter()` calls.**

In egui, painter operations are executed in the order they are appended to the paint list. If you call `ui.put(TextEdit)` before `draw_row_bg()`, the row selection background is painted on top of the TextEdit, hiding the filename text entirely. The correct order is:

1. `draw_row_bg()` — selection/hover background fill
2. `ui.painter().text(icon)` — file icon
3. `ui.put(TextEdit)` — text field on top of both

This is why `rename_result` is used to carry the response data out of the visibility block — the TextEdit must be placed inside `if ui.is_rect_visible` so we can control the order relative to `draw_row_bg`.

---

## Behavior Summary

| Trigger | Action |
|---------|--------|
| Select file, press Enter | Filename becomes editable |
| Right-click → Rename | Same |
| Type new name + Enter | File renamed, list reloads, new name stays selected |
| Enter with empty name | Ignored — rename cancelled |
| Escape or click elsewhere | Cancelled, file unchanged |
| Rename fails (collision, permissions) | Toast: "Rename failed: \<error\>" |
| Drag, double-click, other menu items | Suppressed while TextEdit is active |
