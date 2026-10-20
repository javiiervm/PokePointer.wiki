# Controls

PokePointer uses the **joystick**, **top button**, and **joystick press** on the Poké Ball Plus to control the Windows mouse.

| Mouse action | Poké Ball Plus control |
| --- | --- |
| **Move cursor** | Tilt the joystick in the desired direction |
| **Left click** | Quickly tap the top button once |
| **Double-click** | Tap the top button twice quickly |
| **Drag** | Press and hold the top button on its **first press**, then move the joystick |
| **Right click** | Press the joystick inward |
| **Scroll up or down** | Tap the top button, quickly press it **again and hold**, then tilt the joystick up or down |

## Dragging vs. scrolling

These two actions intentionally use different gestures:

- **Drag:** hold the **first** top-button press for around **170 ms**. Keep holding it while moving the joystick.
- **Scroll:** tap and release the top button, press it again **within 320 ms**, and hold that **second** press for about **300 ms**. Move the joystick vertically to scroll; release the button to return to cursor movement.
- **Double-click:** make two quick taps, releasing the second press before scrolling activates.

A **single click is delayed slightly** (about 320 ms), because PokePointer waits to see whether you're performing a double-click or scroll gesture.

## Calibration

When PokePointer connects, keep the joystick centered and both buttons released until **`Mouse calibrated`** appears. Calibration compensates for small differences in the joystick's resting position.

If the pointer seems to drift after a new connection, stop the app and restart it with the joystick untouched during calibration.

## Limitations

Mouse input may not work in elevated applications, User Account Control (UAC) prompts, or secure Windows screens because Windows restricts injected input. PokePointer does not bypass those protections.

For more detail about timing, safety, and tests, see [Windows mouse controls](https://github.com/javiiervm/PokePointer/blob/main/docs/mouse.md).
