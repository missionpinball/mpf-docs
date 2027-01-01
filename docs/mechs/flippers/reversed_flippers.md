---
title: Reversed Flippers
---

## How to enable "reversed flippers" (novelty mode)

*Note that this method is tested with FAST hardware. Other hardware could behave differently, and it should NOT be assumed that this is necessarily a safe method to use for any other boardsets/hardware.

Reversing the flipper buttons can be a fun way to switch things up briefly in a game, and fortunately is very straight forward.  Within your Config: Flipper section, you
will need to define a second set of left and right flippers for all flippers that are to be reversed.  Then "enable" and "disable" events can be defined to disable the 
'main' set of flippers, while enabling the reverse configuration. Take care to ensure that both flipper configurations will not be enabled at the same time.  An example follows below.
This example leaves the upper flipper normal (tho it's off during reversed mode)

############################    Flipper Definitions    ################################

flippers:
    s_left_flipper_main:
        main_coil: c_flipper_left_main
        hold_coil: c_flipper_left_hold
        activation_switch: s_left_flipper_main
        disable_events: disable_main_flippers
        enable_events: enable_main_flippers
        #enable_events: machine_reset_phase_3 #remove for regular player/ball play
        
    s_right_flipper_main:
        main_coil: c_flipper_right_main
        hold_coil: c_flipper_right_hold
        activation_switch: s_right_flipper_main
        disable_events: disable_main_flippers
        enable_events: enable_main_flippers

    s_right_flipper_upper:
        main_coil: c_flipper_right_upper_main
        hold_coil: c_flipper_right_upper_hold
        activation_switch: s_right_flipper_upper
        disable_events: disable_main_upper_flipper
        enable_events: enable_main_upper_flipper
        include_in_ball_search: true 
        ball_search_order: 1

#REVERSED CONFIG

    s_left_flipper_main_reversed:
        main_coil: c_flipper_left_main
        hold_coil: c_flipper_left_hold
        activation_switch: s_right_flipper_main
        disable_events: disable_reversed_flippers
        enable_events: enable_reversed_flippers

    s_right_flipper_main_reversed:
        main_coil: c_flipper_right_main
        hold_coil: c_flipper_right_hold
        activation_switch: s_left_flipper_main
        disable_events: disable_reversed_flippers
        enable_events: enable_reversed_flippers

To reverse the flippers, post a trigger event. In this example, a 50ms delay is used
to ensure the main flipper definitions are disabled before the reversed ones enable.
This may not be necessary, but is an extra precaution.

 ``` 
  reverse_flippers:
    - disable_main_flippers
    - disable_main_upper_flipper
    - enable_reversed_flippers|.05s
```

Then to revert back:

```
  stop_reverse_flippers:
    - disable_reversed_flippers
    - enable_main_upper_flipper
    - enable_main_flippers|.05s
```

