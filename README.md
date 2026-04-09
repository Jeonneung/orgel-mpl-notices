# Orgel — MPL-2.0 Third-Party Notices

This repository contains modifications to MPL-2.0 licensed libraries used in the [Orgel](https://orgel.buildingbite.com) app, as required by the Mozilla Public License, Version 2.0.

## appflowy_editor

**Upstream**: https://github.com/AppFlowy-IO/appflowy-editor
**License**: Dual-licensed under AGPL-3.0 or MPL-2.0. Orgel uses this library under the MPL-2.0 license.
**Version**: 6.2.0

### Modifications

Orgel patches two files in appflowy_editor at build time to fix bugs:

1. **`lib/src/editor/editor_component/service/keyboard_service_widget.dart`** — Prevents Korean/CJK input from being broken due to `setEditingState` being called during active IME composition ([GitHub Issue #1028](https://github.com/AppFlowy-IO/appflowy-editor/issues/1028)).

2. **`lib/src/editor/block_component/todo_list_block_component/todo_list_block_component.dart`** — Todo list behavior adjustment.

The patched files are included in the `appflowy_editor/` directory of this repository.

## License

The modifications in this repository are licensed under MPL-2.0, matching the upstream license.
