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

## Usage

```bash
# Interactive mode
sigmaos-pacdiff

# Show diffs for all files
sigmaos-pacdiff --diff

# Backup and overwrite
sigmaos-pacdiff --backup --overwrite

# Non-interactive overwrite
sigmaos-pacdiff --no-confirm --overwrite

# Verbose output
sigmaos-pacdiff --verbose
```

## Options

| Option | Description |
|--------|-------------|
| `-b, --backup` | Backup original files before replacing |
| `-o, --overwrite` | Overwrite original files with new versions |
| `-n, --no-confirm` | Don't ask for confirmation |
| `-d, --diff` | Show diff for each file |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show this help |

## Interactive Commands

When running interactively, you can choose:
- `[o]` - Overwrite original with new version
- `[b]` - Backup original and replace with new version
- `[k]` - Keep original, delete pac file
- `[d]` - Show diff
- `[s]` - Skip this file
- `[q]` - Quit

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities
- [SigmaOS-update-system](https://github.com/AaryanSinghChauhan09/SigmaOS-update-system) - System update manager
