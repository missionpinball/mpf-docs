---
title: mpf gmc (command-line utility)
---

# mpf gmc (command-line utility)

Management CLI for the [Mission Pinball Framework Godot Media Controller (MPF GMC)](../../gmc/index.md).

Available with MPF `0.82`+ and MPF-GMC installed via `pip`, version `1.1.0`+

You can run it via `mpf gmc` (when `mpf` is installed) or directly as `mpf-gmc`. Running `mpf gmc` (or `mpf-gmc`) with no subcommand defaults to `diagnostics`.

## Top-level options

### -h, --help

Displays the command line help and exits.

### -V, --version

Prints the installed `mpf-gmc` version and exits.

## Subcommands

### diagnostics

Checks active Python environment versions (`mpf-gmc` and `mpf`), MPF machine and GMC project paths, Godot project plugin/autoload configuration, Godot executable discovery, and `addons/mpf-gmc` symlink integrity. This is the default subcommand when no subcommand is specified.

Examples:

``` shell
mpf gmc
```

``` shell
mpf-gmc diagnostics
```

### init \[path\]

Links or copies the `mpf-gmc` addon directory from your active Python package environment into your Godot project (`<project>/addons/mpf-gmc`). If `path` is omitted, it auto-detects an existing GMC project via `gmc.cfg` or initializes inside `<machine_root>/gmc` when run from an MPF machine folder.

Note: Linking creates a symbolic link pointing into your active Python package environment. You may need to re-run `mpf gmc init --force` after upgrading or switching Python environments.

#### -c, --copy

Hard-copies the addon code into your project instead of creating a symlink. Useful on systems where symlinks are restricted, though harder to upgrade over time.

#### -f, --force

Wipes and overwrites any existing addon directory or symlink at the target path to perform a clean repair or upgrade.

Examples:

``` shell
mpf gmc init
```

``` shell
mpf gmc init gmc_subproject --copy
```

``` shell
mpf gmc init --force
```

### run

Launches the Godot engine for the discovered GMC project root (`gmc.cfg` or `project.godot`).

#### -e, --editor

Opens the project in the Godot Editor instead of launching the game window.

Examples:

``` shell
mpf gmc run
```

``` shell
mpf gmc run --editor
```
