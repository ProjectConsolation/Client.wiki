# Controller Support

Project: Consolation currently includes basic XInput controller support for the PC version of *007: Quantum of Solace*.

This feature is still experimental and is being actively improved.

## Current State

The current implementation supports:

- basic menu navigation
- native analog movement
- native analog look
- basic gameplay button support

At the moment, controller behavior is mainly adjusted through dvars rather than through a full controller options menu or a complete in-game remapping workflow.

## Current Tuning

The main controller tuning dvars currently available are:

- `gpad_enabled`
- `gpad_present`
- `gpad_in_use`
- `gpad_debug`
- `gpad_stick_deadzone_min`
- `gpad_stick_deadzone_max`
- `gpad_button_deadzone`
- `gpad_menu_scroll_delay_first`
- `gpad_menu_scroll_delay_rest`
- `input_invertPitch`
- `input_viewSensitivity`

See also: [[Patched Dvars]]

## Important Note

Right now, controller support should be thought of as basic support.

It works well enough for playtesting and normal use, but it is not yet a full replacement for a finished console-style controller system.

In particular:

- tuning is currently done through dvars
- not every controller feature is fully exposed through UI yet
- the implementation is still being refined for long-term stability and accuracy

## What Is Coming Later

Fuller controller support is planned.

That includes better polish, better configuration flow, and more complete support beyond the current dvar-driven tuning approach.
