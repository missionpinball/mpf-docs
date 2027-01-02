---
title: mpf monitor (command-line utility)
---

# mpf monitor (command-line utility)

Starts the [MPF Monitor](../../tools/monitor/index.md), a standalone graphical app for inspecting devices, events, and playfield state over BCP.

You can run it via `mpf monitor` (when `mpf` is installed) or directly as `mpf-monitor`. You can also launch it alongside the game engine using `mpf game -m` / `mpf game --monitor` (*available in 0.82 and 0.59*).

## Command line options

### -h, --help

Displays the command line help and exits.

### -l (lowercase "L")

Specifies the name and path of the log file.

The default stores the log file in the `/logs` folder in your machine folder, with a file name of `<year>-<month>-<day>-<hour>-<min>-<sec>-monitor-<hostname>.log`.

### -c (lowercase)

Specifies the name of a config file to load (without the `.yaml` extension) inside `<game>/monitor/`. Note that this is a config for MPF Monitor itself, not an MPF `config.yaml`. Default is `monitor` (`monitor/monitor.yaml`).

Examples:

``` shell
mpf monitor -c custom
```

### -i (lowercase)

Specifies one or more playfield image files inside `<game>/monitor/`. Default is `playfield.jpg`. Supported formats: PNG, JPG, BMP, GIF.

Use `-i=image1.jpg image2.png` (or space-separated values) to load multiple images.

Examples:

``` shell
mpf monitor -i=upper_playfield.png lower_playfield.png
```

### -is

Loads all PNG, JPG, BMP, and GIF files found in `<game>/monitor/`.

### -v (lowercase)

Enables verbose (`DEBUG`) logging to the log file.

### -V (uppercase)

Enables verbose (`DEBUG`) logging to the console output. Note: Do not use on Windows platforms.

### --version

Prints the installed MPF Monitor version and exits.

### -ip

Specifies an alternative MPF BCP server IP address. Default is `localhost`.

Examples:

``` shell
mpf monitor -ip 192.168.1.50
```

### -port

Specifies an alternative MPF BCP server port. Default is `5051`.

Examples:

``` shell
mpf monitor -port 5052
```
