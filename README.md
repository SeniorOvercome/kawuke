> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Recycle Bin File Preview

[![Windhawk users](https://windhawk-badges.luizbizzio.workers.dev/badges/recycle-bin-file-preview/users.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/recycle-bin-file-preview)
[![Windhawk rating](https://windhawk-badges.luizbizzio.workers.dev/badges/recycle-bin-file-preview/rating.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/recycle-bin-file-preview)
[![Mod version](https://windhawk-badges.luizbizzio.workers.dev/badges/recycle-bin-file-preview/version.svg?icon=windhawk)](https://windhawk.net/mods/recycle-bin-file-preview)

Turn on the native **Windows File Explorer Preview Pane (Alt + P)** for files in the Recycle Bin without restoring them.

![Before and after: native Recycle Bin file preview](assets/recycle-bin-file-preview-comparison.png)

## Features

- Preview deleted files in File Explorer's built-in Preview Pane (**Alt + P**) without restoring them.
- Works with the file types supported by preview handlers already installed on your PC.
- Falls back to normal file associations when the Recycle Bin does not provide the needed association.
- Does not restore, copy, edit, or delete your files.
- Does not modify the Windows Registry or install new preview handlers or codecs.
- Works with no extra configuration. Optional debug logging is off by default.

## Installation

1. Install [Windhawk](https://windhawk.net/) if you do not already have it.
2. Open the [Recycle Bin File Preview page](https://windhawk.net/mods/recycle-bin-file-preview), or search for **Recycle Bin File Preview** in Windhawk.
3. Click **Install**.

## How to use

1. Open the **Recycle Bin** in File Explorer.
2. Press **Alt + P** to show the Preview Pane.
3. Select a deleted file to preview it.

No extra steps or settings are required.

## How it works

The mod uses Windows file associations and the preview handlers already installed on your PC. When the Recycle Bin does not provide the required preview association, the mod checks the deleted file's original extension and uses its normal Windows file association.

Existing preview handler registrations remain unchanged. The mod does not write to the Windows Registry or change file contents.

## Compatibility and limitations

- Designed for 64-bit Windows (x64) File Explorer.
- A file can be previewed only if Windows has a compatible preview handler for that file type. Some formats may show **No preview available**.
- This mod does not install codecs or new preview handlers.
- Deleted folders cannot be opened or browsed with this mod.
- Windows updates may affect how File Explorer and its preview handlers work.

## Troubleshooting

If a supported file does not show a preview, first check whether the same file type can be previewed in a normal Explorer folder.

To collect more details, enable **Debug logging** in the mod settings, reproduce the issue, and check the Windhawk log for messages starting with `RBP:`. Turn logging off again after testing.

If you find a bug, [open an issue](https://github.com/luizbizzio/recycle-bin-file-preview/issues) and include your Windows version, the file type, and any relevant logs.

## Author and license

Created by **[Luiz Bizzio](https://github.com/luizbizzio)**. [Sponsor this project](https://github.com/sponsors/luizbizzio).

Licensed under **MIT**; see [LICENSE](LICENSE).

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
