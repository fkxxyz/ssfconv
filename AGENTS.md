# ssfconv — AGENTS.md

Single-file Python 3 CLI tool that converts Sogou `.ssf` skin files into fcitx/fcitx5 themes.

## Entrypoint

- `ssfconv` is both the source and the executable (shebang `#!/usr/bin/env python3`); all logic lives in this one file.
- `main(args)` is dispatched from the `argparse` block at the bottom.
- CLI arguments:
  - `src` (optional): input `.ssf` file or extracted skin directory. Omitted → batch-convert every `sougou/*.ssf`.
  - `dest` (optional): output path. Omitted → `output/<skin_name>_<type>.zip`.
  - `-t/--type`: `fcitx` | `fcitx5` (default) | `dir`.
  - `-z/--zip` (default on) / `--no-zip`.
  - `-i/--install`: install the fcitx5 theme into `~/.local/share/fcitx5/themes/`.

```sh
python3 ssfconv <input.ssf>                    # output/<name>_fcitx5.zip
python3 ssfconv -t fcitx --no-zip <src> <dest_dir>
python3 ssfconv -t fcitx5 -i <input.ssf>
python3 ssfconv                                # batch: sougou/*.ssf
```

## Dependencies

Third-party: `pycryptodome` (`Crypto.Cipher.AES`), `Pillow` (`PIL`, `ImageStat`). Everything else is stdlib. No package manager, lockfile, or packaging metadata.

```sh
pip install pycryptodome pillow
```

## Architecture

- `extractSsf(ssf_file_path, dest_dir)` reads the container:
  - First 4 bytes are `b'Skin'` → AES-256-CBC decrypt with hardcoded key/IV (`ssfconv:30-35`), drop the 8-byte header and 4 more bytes, `zlib.decompress`, then parse a custom index of offsets, UTF-16 filenames, and raw file contents.
  - Otherwise → plain ZIP extraction, with Zip Slip validation of every entry path.
- `ssf2fcitx(skin_dir)` writes `fcitx_skin.conf`; `ssf2fcitx5(skin_dir)` writes `theme.conf`. Both read `skin.ini` as UTF-16 with `CaseSensitiveConfigParser` (overridden `optionxform`), and write configs as UTF-8.
- Both backends derive colors from `skin.ini`, compute a background color by averaging a nine-patch layout region (`getImageAvg`), and generate PNG assets (arrows, menu/radio/highlight, etc.). The `fcitx` backend additionally symlinks `/usr/share/fcitx/skin/default/active.png` and `inactive.png`, so fcitx must be installed at that path.
- Converter return codes: `0` success, `1` missing `skin.ini`/source, `2` unparsable `skin.ini`, `3` missing `pinyin_marge` or `zhongwen_marge`. `main()` propagates the code.
- A file input is extracted into `tempfile.mkdtemp()` and cleaned up with `shutil.rmtree()` after conversion.

## Gotchas

- `skin.ini` must be read as **UTF-16**; generated config files are UTF-8.
- `--zip` is declared with `action='store_true', default=True`, so it is always on; use `--no-zip` for a directory output.
- `encrypted` cannot be selected: `--type` only accepts `fcitx`, `fcitx5`, `dir`. The `encrypted` branch in `main()` reports "not implemented" and returns 1; code after `exit(main(args))` at the bottom of the file is unreachable.
- `-t dir` only extracts the skin archive (still packed as ZIP unless `--no-zip`).
- Image helpers raise `ValueError` for empty paths or out-of-range dimensions; pixel averaging uses Pillow `ImageStat` with the alpha channel as a mask.
- No tests, linter config, or CI — verify changes by running the CLI manually on a real `.ssf` file.
