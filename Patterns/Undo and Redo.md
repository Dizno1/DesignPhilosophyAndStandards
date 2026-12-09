# Undo and Redo

Ctrl+Z is Undo. Ctrl+Shift+Z is Redo. Ctrl+Y is not required and must not be the only redo path. Provide accessible Undo and Redo controls with meaningful availability states.

Native text editing history remains scoped to the focused editable field. Outside text editing, application history covers committed working edits, including insertion, deletion, timing, merging, splitting and metadata changes. Do not intercept native field undo. A new committed change clears redo history. Support multiple operations and restore the affected selection and focus. Announce the action once, such as Undo: Merge entries 4 and 5. State history retention limits; do not imply history survives closing or reopening unless implemented and tested.

Test both keyboard commands and controls, repeated undo/redo, new edits after undo, cancellation and focus restoration with real assistive technology. Ctrl+Shift+Z was verified with JAWS in the descriptive transcript editor; that does not establish a pass in other applications.
