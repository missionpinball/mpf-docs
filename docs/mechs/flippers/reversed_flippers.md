---
title: Reversed Flippers
---

## How to enable "reversed flippers" (novelty mode)

*Note that this method is tested with FAST hardware. Other hardware could behave differently, and it should NOT be assumed that this is necessarily a safe method to use for any other boardsets/hardware.

Reversing the flipper buttons can be a fun way to switch things up briefly in a game, and fortunately is very straight forward.  Within your `flippers:` config section, you
will need to define a second set of left and right flippers for all flippers that are to be reversed.  Then "enable" and "disable" events can be defined to disable the 
'main' set of flippers, while enabling the reverse configuration. Take care to ensure that both flipper configurations will not be enabled at the same time.

``` yaml
flippers:

### Normal flipper behavior

    s_left_flipper_standard:
        main_coil: c_flipper_left_main
        hold_coil: c_flipper_left_hold
        activation_switch: s_left_flipper_main
        disable_events: disable_main_flippers
        enable_events: enable_main_flippers
        
    s_right_flipper_standard:
        main_coil: c_flipper_right_main
        hold_coil: c_flipper_right_hold
        activation_switch: s_right_flipper_main
        disable_events: disable_main_flippers
        enable_events: enable_main_flippers

### REVERSED CONFIG

    s_left_flipper_reversed:
        main_coil: c_flipper_left_main
        hold_coil: c_flipper_left_hold
        activation_switch: s_right_flipper_main
        disable_events: disable_reversed_flippers
        enable_events: enable_reversed_flippers

    s_right_flipper_reversed:
        main_coil: c_flipper_right_main
        hold_coil: c_flipper_right_hold
        activation_switch: s_left_flipper_main
        disable_events: disable_reversed_flippers
        enable_events: enable_reversed_flippers
```

To reverse the flippers, post a trigger event. In this example, a 10ms delay is used
to ensure the main flipper definitions are disabled before the reversed ones enable.
This may not be necessary, but is an extra precaution to ensure correct operation.

 ``` yaml
event_player:
  reverse_flippers:  # Post this event to swap to reverse
    - disable_main_flippers
    - enable_reversed_flippers|10ms

  stop_reverse_flippers:  # Post this event to swap back to regular operation
    - disable_reversed_flippers
    - enable_main_flippers|10ms
```
