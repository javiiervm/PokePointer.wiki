# Development

PokePointer is an open-source **C++20 / Qt 6** project. Version 1.0.0 uses **Qt Bluetooth** for BLE input and Windows **`SendInput`** for native mouse events.

The application separates Bluetooth transport, input decoding, gesture detection, pointer movement, and operating-system output. Its core logic can be tested independently of a connected controller.

## Build on Windows

You'll need:

- **Visual Studio 2022** (or Build Tools) with the MSVC x64 C++ toolchain and Windows SDK.
- **CMake 3.24+**.
- **Qt 6.5+** with a compatible MSVC x64 kit and **Qt Bluetooth**. The release workflow uses Qt 6.12.0.

See the [development and validation guide](https://github.com/javiiervm/PokePointer/blob/main/docs/development.md) for the exact Git Bash commands, test instructions, release packaging, and CLI diagnostic options.

> **Important:** Running `pokepointer.exe` from a development build starts **diagnostics only** by default. Pass `--mouse` to enable native mouse control. The portable release's `Start-PokePointer.bat` handles this for end users.

## Technical documentation

- [Development and validation](https://github.com/javiiervm/PokePointer/blob/main/docs/development.md) — build, tests, CLI, packaging, and hardware checklist.
- [Architecture](https://github.com/javiiervm/PokePointer/blob/main/docs/architecture.md) — components, BLE lifecycle, gesture logic, and safety.
- [Protocol evidence](https://github.com/javiiervm/PokePointer/blob/main/docs/protocol.md) — documented GATT data, input decoding, and known limitations.
- [Mouse control details](https://github.com/javiiervm/PokePointer/blob/main/docs/mouse.md) — gestures and timing.

## Project status and contributions

**v1.0.0 supports Windows 11 x64.** Linux and Android support are planned, but no implementation or release is available for either platform yet.

If you find a bug or want to suggest an improvement, use [GitHub Issues](https://github.com/javiiervm/PokePointer/issues). You can explore the [source repository](https://github.com/javiiervm/PokePointer) and read the [MIT License](https://github.com/javiiervm/PokePointer/blob/main/LICENSE).
