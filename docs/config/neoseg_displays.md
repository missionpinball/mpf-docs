---
title: "neoseg_displays: Config Reference"
---

# neoseg_displays: Config Reference

--8<-- "config_section.md"

| Valid in | |
|-----|:----:|
|[machine](instructions/machine_config.md) config files |**YES** :white_check_mark:|
|[mode](instructions/mode_config.md) config files|**NO** :no_entry_sign:|

The `neoseg_displays:` section of your config is where you set the hardware specific settings for this type of segment display. It is
only needed if you use a [Cobra serial segment display](../hardware/opp/cobrapin/cobrapin_serial_segment_displays.md). For any other
segment display hardware this setting is not needed.

## Required settings

The following sections are required in the `neoseg_displays:` section of
your config:

### light_template:

Single value, type: [lights:](lights.md).
Defaults to empty. Used to specify the light you have, though neoseg displays come in different
colors each segment is considered a single color segment, use color white in any case.

``` yaml
light_template:
      type: w
      subtype: led
      color_correction_profile: NeoSeg_orange
```

See as well these examples in the [Cobra serial segment display](../hardware/opp/cobrapin/cobrapin_serial_segment_displays.md) section.

## Optional settings

The following sections are optional in the `neoseg_displays:` section of
your config. (If you don't include them, the default will be used).

### name_start:

Single value, type: `integer`. Default: `0`

The starting number used when naming the generated segment lights in the display. By default, lights are named `(neoseg_display_name)_light_0`, `(neoseg_display_name)_light_1`, etc., counting up from `name_start:`.

### name_template:

Single value, type: `string`. Defaults to empty.

By default, MPF names generated lights using the schema `(neoseg_display_name)_light_(light_number)`. You can use `name_template:` to customize the light names using Python string formatting.

Use `{}` (or `{:03d}` for zero-padding) as a placeholder for the light's name index, or use `{name}` and `{number}` to reference both the display name and the index.

### number_start:

Single value, type: `integer`. Default: `0`

--8<-- "todo.md"

### number_template:

Single value, type: `string`. Defaults to empty.

--8<-- "todo.md"

### previous:

Single value, type: `string` name of a [lights:](lights.md) device. Defaults to empty.

--8<-- "todo.md"

### size:

Single value, type: one of the following options: `2digit`, `8digit`, `2digit-rg-swapped`, `8digit-rg-swapped`.
Default: `8digit`

Make sure to set the right size depending on what hardware you have.

As of MPF `0.58` and `0.81`, lighting hardware that uses RGB-ordered channels (instead of WS2812 native GRB ordering) should use the `*-rg-swapped` variants for correct display. The FAST EXP platform is known to need these alternatives.

### start_channel:

Single value, type: `string`. Defaults to empty.

The start channel for the first display would be either `0-0-0` or `1-0-0`, depending what neo seg connection you use on your Cobra pin. The start channel of the next hardware is
easily computed, for each digit you need 15 channels (14 segments plus the integrated dot). If your first segment has 8 digits you need 120 channels from 0 to 119, thus the next
display would have as start channel either `0-0-120` or `1-0-120`.

### start_x:

Single value, type: `number` (will be converted to floating point).
Defaults to empty.

--8<-- "todo.md"

### start_y:

Single value, type: `number` (will be converted to floating point).
Defaults to empty.

--8<-- "todo.md"

### console_log:

Single value, type: one of the following options: `none`, `basic`, `full`.
Default: `basic`

Log level for the console log for this device.

### debug:

Single value, type: `boolean` (`true`/`false`). Default: `false`

Set this to true to see additional debug output. This might impact the
performance of MPF.

### file_log:

Single value, type: one of the following options: `none`, `basic`, `full`.
Default: `basic`

Log level for the file log for this device.

### label:

Single value, type: `string`. Default: `%`

Name of this device in service mode.

### tag_start:

Single value, type: `integer`. Default: `0`

The starting number used when generating per-light tags via `tag_template:`.

### tag_template:

Single value, type: `string`. Defaults to empty.

An optional template used to assign an index-based tag to each generated segment light in the display using Python string formatting.

Use `{}` (or `{:02d}` for zero-padding) as a placeholder for the light's tag index (starting at `tag_start:`), or use `{name}` and `{number}` to reference both the display name and the tag index.

### tags:

List of one (or more) values, each is a type: `string`. Defaults to empty.

Any tags listed here are applied to all generated segment lights in the display (in addition to the display's own name, which is always added as a tag).
