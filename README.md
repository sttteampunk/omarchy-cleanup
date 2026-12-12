# omarchy-cleanup

A small Bash utility for targeted cache cleanup on Omarchy (Arch Linux).
It cleans selected application caches, prunes package caches, and reports reclaimed disk space.

> **Personal utility, not an official Omarchy tool.** I wrote this primarily for my own setup and workflow. It is not a universal Linux cleaner. If you use it on your own machine, inspect the script and preview the targets first. Use at your own risk; deleted files cannot be restored by this script.

## What it cleans

- Spotify browser cache, Telegram cache and media cache, Zen browser HTTP caches, thumbnails, and the Omarchy image-selector cache.
- Standard Pacman package cache, retaining up to three versions per package.
- Optional deep cleanup: Discord HTTP/code caches, native `uv cache prune`, and more aggressive package-cache pruning.
- Optional trash and screenshot deletion (not enabled by default).

Running applications are skipped by default during cleanup. `--live` permits limited HTTP cache cleanup for supported apps, but Telegram must always be closed. Do not run during system updates or package builds.

## Requirements

Omarchy or a compatible Arch Linux installation, Bash, GNU coreutils, findutils, awk, procps-ng, util-linux (`flock`), sudo and `pacman-contrib` (`paccache`). GIO (`gio`, provided by `glib2`) is needed for trash cleanup; `uv` is optional. Git is needed for the clone method and curl for direct execution.

## Installation

```bash
git clone https://github.com/sttteampunk/omarchy-cleanup.git
cd omarchy-cleanup
git checkout v1.0.0
install -Dm755 omarchy-cleanup ~/.local/bin/omarchy-cleanup
```

Ensure `~/.local/bin` is on your `PATH`. No services or scheduled jobs are installed.

## Usage

```bash
omarchy-cleanup                                # Preview only
omarchy-cleanup --apply                        # Standard cleanup
omarchy-cleanup --deep                         # Preview deep cleanup
omarchy-cleanup --apply --deep                  # Apply deep cleanup
omarchy-cleanup --screenshots --list            # Inspect screenshot targets
omarchy-cleanup --apply --deep --live --trash --screenshots
```

| Option | Description |
| --- | --- |
| `--apply` | Perform selected cleanup; otherwise preview only. |
| `--deep` | Include Discord and uv; retain one cached package version and none for uninstalled packages. |
| `--live` | Allow limited live HTTP cache cleanup; apps may need restarting. |
| `--trash` | Include permanent trash deletion, potentially on mounted volumes too. |
| `--screenshots` | Include permanent deletion of top-level PNG/JPG/JPEG/WebP files in the screenshot directory. |
| `--list` | List screenshot filenames without enabling deletion. |
| `--version` | Print version. |
| `--help` | Show usage. |

Never run the script itself with `sudo`; it requests elevation only for package-cache operations. Deep cleanup can reduce downgrade options and uv pruning may remove centralized project environments. The screenshot directory defaults to `~/Pictures/Screenshots`; override it with `OMARCHY_SCREENSHOTS_DIR`. XDG base paths must be canonical and inside your home directory.

## Run directly from GitHub

Preview without installing or saving a script file locally (downloads the complete script into memory before execution):

```bash
bash -c 'script=$(curl -fsSL https://raw.githubusercontent.com/sttteampunk/omarchy-cleanup/v1.0.0/omarchy-cleanup) && bash -c "$script" omarchy-cleanup "$@"' --
```

Append flags after the final `--` if needed. Remote execution runs downloaded code: inspect the tagged source first and only execute code you trust. A Git tag is not an integrity guarantee; a commit hash gives a more precise reference.

## Update or remove

To update, fetch the repository tags, check out the desired newer release, review the changes and repeat the `install` command.

Remove the installed executable:

```bash
rm -f -- ~/.local/bin/omarchy-cleanup
```

Delete the cloned repository separately if you no longer need it. Uninstalling does not restore deleted files.

## License

MIT. See [LICENSE](LICENSE).
