# Getting Started

You can run **PokePointer v1.0.0** directly from its portable Windows download. No installer, custom driver, or Qt development environment is required.

## Requirements

- **Windows 11 (64-bit)**.
- A Nintendo **Poké Ball Plus** with enough battery charge.
- A Bluetooth Low Energy (BLE) adapter, built in or connected to your PC.

Linux, Android, and macOS are **not supported** in this release. Linux and Android support are planned for future development.

## Download and launch

1. Open [GitHub Releases](https://github.com/javiiervm/PokePointer/releases) and download **`PokePointer-v1.0.0-windows-x64.zip`**.
2. Extract the **entire ZIP** into a folder of your choice. Keep the launcher and the `bin` directory together.
3. Turn on Bluetooth, wake your Poké Ball Plus, and close any other application that may be connected to it.
4. Double-click **`Start-PokePointer.bat`** in the extracted folder. **Do not launch `bin/pokepointer.exe` directly** for normal mouse use.
5. Leave the joystick **centered** and **both buttons released** until the console displays **`Mouse calibrated`**.
6. Use your Poké Ball Plus as a mouse!

The console window remains open while PokePointer runs. Connecting and discovering the controller may take a few seconds.

## Stop PokePointer

Close the console window using its **X** button, or press **Ctrl+C** in that window. PokePointer requests a clean shutdown and releases mouse buttons when it can.

## Next steps

- Learn the button combinations in [Controls](https://github.com/javiiervm/PokePointer/wiki/Controls).
- If the controller is not found, visit [Troubleshooting](https://github.com/javiiervm/PokePointer/wiki/Troubleshooting).

**Note:** On some PCs, you may need the official [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe). You do not need to install Visual Studio, CMake, or Qt to use the portable release.
