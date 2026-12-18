---
title: "light_stripes: Config Reference"
---

# light_stripes: Config Reference

--8<-- "config_section.md"

| Valid in | |
|-----|:----:|
|[machine](instructions/machine_config.md) config files |**YES** :white_check_mark:|
|[mode](instructions/mode_config.md) config files|**NO** :no_entry_sign:|

A `light_stripes` will create `count` leds for you starting the number
at `number_start`. If you need a prefix or suffix for the number you
can use `number_template`. All settings in `led_template` will be
applied to all LEDs. The only difference between
[led_stripes](light_stripes.md) and
[light_rings](light_rings.md) is how
the x/y coordinates are computed.

In order to access single light in your stripe you can use the following syntax schema `(light_stripe_name)_light_(light_number)`. Where `(light_stripe_name)` is the name you have choosen for your light stripe and `(light_number)` is the number of the light in the stripe, keep in mind the numbering starts with 0 and not 1.

## Required settings

The following sections are required in the `light_stripes:` section of
your config:

### count:

Single value, type: `integer`. Defaults to empty.

The integer value for how many LEDs are in the stripe.

### light_template:

Single value, type: [lights:](lights.md).
Defaults to empty.

This is a list of sub-settings (indented) that are regular settings from
the [lights](lights.md) section of your machine
config. Any settings that are valid there are valid here, and they're
applied to all the LEDs in the stripe.

## Optional settings

The following sections are optional in the `light_stripes:` section of
your config. (If you don't include them, the default will be used).

### direction:

Single value, type: `number` (will be converted to floating point).
Defaults to empty.

The angle (in degrees, 0-360) the this LED stripe is positioned on the
playfield. This is used for the calculation of x/y positions of
individual LEDs only.

### distance:

Single value, type: `number` (will be converted to floating point).
Defaults to empty.

The distance between individual LEDs (in relative size to the x/y
coordinates of the `start_x:` and `start_y:` positions. This is used for
the calculation of x/y positions of individual LEDs only.

### name_start:

Single value, type: `integer`. Default: `0`

The starting number used when naming the generated lights in the stripe. By default, lights are named `(light_stripe_name)_light_0`, `(light_stripe_name)_light_1`, etc., counting up from `name_start:`.

### name_template:

Single value, type: `string`. Defaults to empty.

By default, MPF names generated lights using the schema `(light_stripe_name)_light_(light_number)`. You can use `name_template:` to customize the light names using Python string formatting.

Use `{}` (or `{:03d}` for zero-padding) as a placeholder for the light's name index, or use `{name}` and `{number}` to reference both the stripe name and the index.

For example, a stripe with `name_start: 1` and `name_template: backbox_light_{:03d}` will create lights named `backbox_light_001`, `backbox_light_002`, and so on.

### number_start:

Single value, type: `integer`. Default: `0`

The integer value for the number for the first LED in the stripe. (MPF
assumes that all the LEDs in the stripe are numbered sequentially.)

### number_template:

Single value, type: `string`. Defaults to empty.

MPF automatically configures the LEDs in a stripe. The first one uses
the `number_start:` value, and then it counts up from there up through
the `count:` value.

However, many hardware numbers for LEDs are not just vanilla numbers,
rather they also include a board number or channel or something like
that. The `number_template:` is where you specify what that number value
looks like. Just use braces `{}` for the part you want replaced by a
number.

The example config with a number template of `7-{}` with a number start
of 200 and a count of 5 will create 5 LEDs with the numbers 7-200,
7-201, 7-202, 7-203, and 7-204.

### previous:

Single value, type: `string` name of a [lights:](lights.md) device. Defaults to empty.

This can be used instead of a number in order to automatically determine
the number of the first light in the stripe.

### start_channel:

Single value, type: `string`. Defaults to empty.

This setting can be used to set a custom start channel if necessary.

### start_x:

Single value, type: `number` (will be converted to floating point).
Defaults to empty.

The "x" position of the first LED. (This is not used in MPF yet.)

### start_y:

Single value, type: `number` (will be converted to floating point).
Defaults to empty.

The "y" position of the first LED.

### console_log:

Single value, type: one of the following options: none, basic, full.
Default: `basic`

Log level for the console log for this device.

### debug:

Single value, type: `boolean` (`true`/`false`). Default: `false`

Set this to true to see additional debug output. This might impact the
performance of MPF.

### file_log:

Single value, type: one of the following options: none, basic, full.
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

An optional template used to assign an index-based tag to each generated light in the stripe using Python string formatting.

Use `{}` (or `{:02d}` for zero-padding) as a placeholder for the light's tag index (starting at `tag_start:`), or use `{name}` and `{number}` to reference both the stripe name and the tag index.

This is useful when arranging multiple stripes into a 2D matrix—for example, giving each row stripe `tag_start: 1` and `tag_template: col_{:02d}` lets you address lights either by row (using the stripe name) or by column (using `col_01`, `col_02`, etc.).

### tags:

List of one (or more) values, each is a type: `string`. Defaults to
empty.

Any tags listed here are applied to all generated lights in the stripe (in addition to the stripe's own name, which is always added as a tag).
