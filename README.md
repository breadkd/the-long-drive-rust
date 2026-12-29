# The Long Drive in Rust

A high-performance Windows port of *The Long Drive* running on a custom Rust engine. The engine handles rendering, physics, audio and multiplayer. It loads the original game's assets directly from `Data/` and runs without Godot.

## 1440p benchmark

On this 24-second drive, the Rust port averaged **456.8 FPS**, about **6.2×** the original Godot build's **73.6 FPS**.

https://github.com/user-attachments/assets/bdfddfb8-fc48-432e-aad0-4ea47f6099c2

[Download the 1440p MP4 (33 MB)](https://github.com/breadkd/the-long-drive-rust/releases/download/v0.1.1/The-Long-Drive-Godot-vs-Rust-1440p.mp4)

| Build | Average FPS | 1% low FPS | CPU usage | GPU usage |
| --- | ---: | ---: | ---: | ---: |
| Original (Godot) | 73.6 | 42.2 | 12.2% | 73.8% |
| Rust port | **456.8** | **262.0** | 3.1% | 85.4% |

Both games ran separately on a Ryzen 5 3600 and Radeon RX 6600 with the same car and world seed. Each used its own High preset at 2560 × 1440 with VSync and frame limits off. The video plays at 30 FPS. The counters show each game's measured performance.

## Play on Windows

Extract `TheLongDriveRust-Windows.zip` from **Releases** and run `TheLongDriveRust.exe`. Keep the complete `Data/` folder beside the EXE.

**Updating to v0.1.3?** Close the game and replace `TheLongDriveRust.exe` with the standalone EXE from Releases. Keep your existing `Data/` and `saves/` folders. **Everyone in a co-op session needs the new EXE.**

Press **F1** for controls or **Shift + P** for the performance monitor. Saves and settings live in `saves/rust/`.

## Inside the engine

| System | How it works |
| --- | --- |
| Rendering | The engine uses wgpu with DirectX 12 or Vulkan. It skips objects outside the camera view and draws repeated models in batches. |
| Simulation | Physics runs at 120 Hz by default. The renderer smooths player animation, camera movement and vehicle motion between physics updates. |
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

The host checks part removals and fittings so two players can’t take the same wheel. Park and leave the driver’s seat before a friend works on the car. Passengers can use the headlights, cabin switches and radio. Radio settings sync across the session, though playback can be at a different point on each PC.
