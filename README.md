# ScanZ — Store Assets

Marketing / Play Store collateral for the ScanZ PDF Scanner app: store
screenshots at each target resolution plus the finalized screenshot set.
Kept **out of the main code repo** (`ScanZ-PDF`) because these are large
binaries (~55 MB) that would otherwise bloat the code history forever.

All image/video/PSD/PDF files are stored via **Git LFS** (see
`.gitattributes`). You must have `git lfs` installed to get the real files
instead of tiny pointer text — see `GIT_COMMANDS.txt`.

## Layout

| Folder                  | Contents                                  |
|-------------------------|-------------------------------------------|
| `1080x1920/`            | Screenshots at 1080×1920                   |
| `1080x2400/`            | Screenshots at 1080×2400                   |
| `1200x1920/`            | Screenshots at 1200×1920                   |
| `1800x2560/`            | Screenshots at 1800×2560 (tablet)          |
| `FinaliZed_Screenshots/`| Final, store-ready screenshot set          |

See `GIT_COMMANDS.txt` for how this repo was built and how to clone/pull it.
