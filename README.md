# The Long Drive in Rust

A high-performance Windows port of *The Long Drive* running on a custom Rust engine. The engine handles rendering, physics, audio and multiplayer. It loads the original game's assets directly from `Data/` and runs without Godot.

## Play on Windows

Extract `TheLongDriveRust-Windows.zip` from **Releases** and run `TheLongDriveRust.exe`. Keep the complete `Data/` folder beside the EXE.

**Updating from v0.1.0?** Close the game and replace just `TheLongDriveRust.exe` with the standalone EXE from v0.1.1. Keep your existing `Data/` and `saves/` folders. Everyone in a co-op session needs the same build.

Press **F1** for controls or **Shift + P** for the performance monitor. Saves and settings live in `saves/rust/`.

## Inside the engine

| System | How it works |
| --- | --- |
| Rendering | The engine uses wgpu with DirectX 12 or Vulkan. It skips objects outside the camera view and draws repeated models in batches. |
| Simulation | Physics runs at 120 Hz by default. Rendering runs independently and smooths camera and vehicle motion between physics updates. |
| Vehicles | The vehicle model simulates engine torque, gear changes, suspension travel and tyre grip. Rapier handles loose items and detached parts. |
| World streaming | Background workers build terrain in 256-metre tiles. The engine adds detail as you approach and releases distant tiles as you drive away. |
| Interface | The engine draws menus and the HUD from the original layouts, theme and artwork at the display's resolution. |

## Tuning performance

- **In the cockpit**, enable **One mirror per frame** so the engine takes turns updating each mirror.
- **In busy areas**, lower **Shadow distance** to limit shadows to nearby scenery.
- **At high resolutions**, lower **Resolution Scale** to reduce GPU work while keeping menus and text sharp.

## Private co-op

Use the same build on both PCs. Choose **Multiplayer → Host → Host friends** and send the invite privately. Your friend selects **Join → Paste invite → Join**. Compare the six digits before accepting.

The host runs the world and keeps the save. Sessions are unlisted and use an iroh relay by default. When the host exits, the session ends.
