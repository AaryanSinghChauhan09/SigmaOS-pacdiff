# SigmaOS-pacdiff

Compare pacnew/pacsave files with original configs. Inspired by Arch Linux `pacdiff` from `pacman-contrib`.

## Overview

`sigmaos-pacdiff` finds and merges `pacnew`/`pacsave` files created during package upgrades. It provides an interactive interface to compare, merge, or replace configuration files.

## Features

- **File discovery**: Find all pacnew/pacsave files automatically
- **Interactive merge**: Choose how to handle each file
- **Diff display**: Show differences between original and new versions
- **Backup option**: Backup original files before replacing
- **Batch processing**: Process multiple files efficiently
- **Verbose output**: Detailed information about operations

## Installation

```bash
./tools-sigmaos.sh install
```

## Commands

`sigmaos-pacdiff` — pacnew/pacsave merger.

- `merge/mergeall/locate/view`

## What's next

- Declared next milestone: Integration with sigmaos-update
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
