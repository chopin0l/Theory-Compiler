# Changelog

All notable changes to **Theory** are documented in this file.

## [1.2]
- **Linux Kernel Compilation (`-o` / `-z`):** Automatically detects Linux kernel source trees (`Kconfig`, `arch/`, `kernel/`), generates a default `.config` via `make defconfig` if missing, and compiles across all CPU cores (`make -j$(nproc)`).
- **Build-System Auto-Detection:** Added native support for `Makefile` and `CMakeLists.txt` projects alongside single-file and multi-file C builds.
- **Smart Execution Guard (`-r`):** Automatically skips direct binary execution when compiling a bootable Linux kernel image.

## [1.1]
- **Installer Auto-Cleanup (`--install`):** Automatically deletes the cloned `Theory-Compiler` directory after copying `theory` into `~/bin/theory`.
- **Local Binary Priority (`-r`):** Updated `-r` to check `./<binary>` in the current directory first so names like `test` don't collide with built-in system binaries.
- **All-in-One Compiler Preset:** Added `-O2 -Wall -Wextra -lm` to the interactive `--edit` compiler options menu.
- **Security Hardening:** Restored SHA-256 password verification on `--edit` so settings remain locked behind your admin password.

## [1.0] - Initial Public Release
- **Public Self-Installer (`--install`):** Made `--install` accessible without admin credentials so users can install Theory to `~/bin` and configure `$PATH` with one command.
- **Smart All-in-One Pipeline (`-z`):** Automatically detects whether fetched content is an archive (extracts before compiling) or a single `.c` file / Git repository (compiles directly).
- **URL Rewrite Fix:** Fixed GitHub `blob` URL conversion so raw C files download cleanly instead of HTML pages.

## [0.9]
- **Standalone Execution (`-r`):** Updated `-r` to run pre-compiled binaries directly (`theory -r ./binary`) in addition to chaining after `-o` or `-z`.
- **Streamlined Admin Menu:** Consolidated standalone `--ver` and `--reset` flags into the interactive `--edit` settings menu.
- **Manual Updates:** Documented `--install` in `-m` and the CLI usage summary.

## [0.7]
- **Interactive Settings Editor (`--edit`):** Added a guided, no-code terminal menu with automatic `.bak` backups for changing version, compiler flags, progress bar speed, and file manager behavior.
- **Color Theme Switcher:** Added 4 selectable color palettes (`sunset`, `ocean`, `matrix`, and `synthwave`) for the ASCII banner and manual headings.
- **Execute Flag (`-r`):** Added support for immediately running compiled executables after building.

## [0.3]
- **All-in-One Shortcut (`-z`):** Added `-z` as a shorthand for `-Geo` (Fetch → Extract → Compile).
- **SHA-256 Admin Gate:** Replaced plaintext password checks with SHA-256 hash verification.

## [0.2]
- **Modular Flag Chaining (`getopts`):** Separated fetching (`-G`), extracting (`-e`), and compiling (`-o`) into independent, chainable UNIX-style flags (`-tv`, `-eo`, `-Go`).
- **Directory Compilation:** Updated `-o` to compile either a single `.c` file or all `.c` files inside a target directory.

## [0.1]
- **Core CLI & Banner:** Initial Bash implementation featuring the white-to-orange `THEORY` ASCII banner (`-t`), version flag (`-v`), built-in manual (`-m`), progress bar animation, archive extraction (`-e`), remote source fetching (`-G`), and GCC compilation (`-o`).
