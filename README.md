# Theory

A lightweight, modular Bash CLI tool for fetching, extracting, compiling, and running C source code from local files, archives, or remote URLs.

## Features
- **Modular Flag Chaining:** Combine flags UNIX-style (`-tv`, `-eo`, `-or`, `-zr`).
- **Fetch Anywhere (`-G`):** Grab raw `.c` files, archives, or shallow-clone Git repos (automatically strips `.git` clutter).
- **Archive Extraction (`-e`):** Supports `.zip`, `.tar.gz`, `.tgz`, and `.tar.xz`.
- **Instant GCC Compilation (`-o`):** Compiles single `.c` files or entire project directories with `-Wall -Wextra`.
- **All-in-One Pipeline (`-z`):** Shortcut for `-Geo` (Fetch → Extract → Compile).
- **Direct Execution (`-r`):** Run compiled binaries standalone or immediately after building.

## Installation

```bash
git clone https://github.com/chopin0l/Theory-Compiler.git
cd Theory-Compiler
bash theory --install
