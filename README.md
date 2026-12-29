# The Long Drive in Rust

This Windows port runs on a custom Rust engine built for high frame rates. `TheLongDriveRust.exe` runs the game and reads the original scenes, models, textures and sounds from `Data/`. You can play without installing Godot or Rust.

**To play**, extract the Windows ZIP from Releases and open `TheLongDriveRust.exe`. Keep the entire `Data/` folder beside it, including `.godot/`. Press **Shift + P** in game to toggle the performance monitor.

## What happens when you drop an oil can?

1. **Load the can.** The engine reads `oil_can.tscn`, a scene file that describes the can, its cap and its materials. Paths starting with `res://` point to files inside `Data/`.
2. **Simulate the fall.** The scene also defines a simple box for collisions. Rapier, the physics library built into the game, uses that box to work out how the can hits the floor. Testing one box takes less work than checking every triangle in the visible model.
3. **Draw the motion.** The renderer blends the last two simulated positions and rotations to draw the can between physics updates. It uses the same technique for the camera and car.

## Why 120 Hz physics doesn't cap your FPS

By default, the engine runs 120 physics steps per second, about one every 8.3 milliseconds. The number of frames the GPU draws in that time can vary.

| Steady frame rate | What happens on average |
| --- | --- |
| 60 FPS | Two physics steps per frame |
| 120 FPS | One physics step per frame |
| 240 FPS | Two frames per physics step |

At 240 FPS you see more intermediate positions than at 60 FPS. The can still takes the same amount of game time to hit the floor.

## How the engine handles a long drive

- **Cars.** The vehicle simulation tracks engine torque, gear selection, suspension travel and tyre grip. When a wheel comes off, Rapier handles it as a loose object.
- **Terrain.** Background workers build 256-metre tiles with more detail near the camera. Each tile stays visible until its replacement is ready.
- **Graphics.** The engine uses wgpu with DirectX 12 or Vulkan. It skips objects outside the camera's view and groups copies of the same model so the GPU can draw them together.
- **Menus and HUD.** Rust draws the interface using the original layouts, theme and artwork. You can lower the 3D render scale while keeping text and icons at screen resolution.

## How co-op works

The host runs the world and owns the save. Each PC draws its own view from local game files. Players exchange updates about movement, vehicles and items.

**Host friends** creates an unlisted session. Guests need an invite code and the host's approval. By default, an iroh relay forwards the game traffic. The session ends when the host leaves.
