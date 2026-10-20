# Troubleshooting

This page covers the most common problems with **PokePointer v1.0.0** on Windows 11.

## PokePointer cannot find my Poké Ball Plus

1. Check that your PC's **Bluetooth is enabled** and supports BLE.
2. Make sure the controller has enough charge and **wake it**.
3. Close any game, tool, or other application that may already be connected to the controller.
4. Keep the controller near the PC, then try launching PokePointer again. Discovery can take several seconds.

PokePointer discovers and connects through BLE; it does not itself pair, unpair, or reset the Windows Bluetooth device database.

## The console connects, but the cursor does not move

Wait for **`Mouse calibrated`** in the console. Keep the joystick centered and both buttons released while calibration completes.

A connection or `streaming` message alone does not guarantee that valid controller input has started arriving. If calibration never completes, wake the controller and try restarting PokePointer.

## I get a missing Qt DLL error

If Windows reports that **`Qt6Core.dll`** or **`Qt6Bluetooth.dll`** is missing:

- Extract the **entire ZIP archive** again.
- Keep the `bin` folder and all its files together.
- Run **`Start-PokePointer.bat`** from the extracted package, rather than moving or opening the executable on its own.

You **do not** need to install the Qt SDK.

## I get a missing Microsoft Visual C++ runtime error

Install the official [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe), then retry.

## Clicking feels slightly delayed

This is expected: the program briefly waits (about **320 ms**) to tell a single click from a double-click or scroll gesture.

## The pointer drifts or behaves unexpectedly

Restart PokePointer and keep the joystick **fully centered** during calibration. Small joystick movements are filtered using a deadzone.

## The mouse stops responding after inactivity or disconnection

Long idle periods and unexpected BLE disconnect/reconnect scenarios are **not fully validated** in v1.0.0. Wake the controller, check Bluetooth, and restart PokePointer if it does not recover. The software includes a safety watchdog that stops mouse output and releases held buttons if valid input reports stop.

## Mouse control doesn't work in an administrator prompt

Windows may restrict simulated mouse input in elevated applications, UAC prompts, or secure desktop windows. This is a Windows security limitation, not a permission PokePointer can bypass.

## Still need help?

[Open an issue](https://github.com/javiiervm/PokePointer/issues) and include:

- Your Windows version and Bluetooth adapter, if known.
- What you expected and what happened instead.
- Relevant **non-sensitive** console messages and steps to reproduce the problem.

**Privacy reminder:** Review logs before sharing them; diagnostic output can contain Bluetooth device identifiers.

For advanced troubleshooting, see the [development and validation guide](https://github.com/javiiervm/PokePointer/blob/main/docs/development.md).
