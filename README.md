# Rocket Jump

A first-person movement game built with Unreal Engine 5.7 and C++. Fire a rocket at the ground or a wall and ride the explosion across platforms guarded by turrets and sweeping lasers.

<!-- Add a gameplay GIF or screenshot here -->

## Features

- **Rocket jumping:** projectile rockets with radius, strength and distance falloff. Your own rockets hurt you too.
- **Turrets:** track the player within range and fire slow, dodgeable projectiles.
- **Lasers:** sweeping beams on platforms and across the gaps between them.
- **Double jump pickup:** grants a second jump for 15 seconds, then respawns.
- **Health:** damage, respawn, and regeneration after a few seconds without being hit.

## Controls

| Key | Action |
|---|---|
| Left click / Q | Fire a rocket |

Movement uses the Unreal first-person template controls.

## Getting started

**Requirements:** Unreal Engine 5.7 and Visual Studio 2022 with the *Game development with C++* workload.

1. Clone the repository.
2. Double-click `rocket_jump.uproject` and accept the prompt to rebuild the modules.
3. Open `Content/level1` and press **Play**.

If Unreal is installed in the default Epic Games folder on Windows, `OpenRocketJumpProject.bat` also opens the project.

## Code overview

The game code is in `Source/RocketJump`.

| Class | Role |
|---|---|
| `RocketJumpComponent` | Input, aiming and launching |
| `RocketJumpProjectile` | Rocket flight, explosion and self-damage |
| `RocketJumpHealthComponent` | Health, regeneration and respawn |
| `RocketJumpTurret`, `TurretProjectile` | Turret behaviour and shots |
| `RocketJumpLaserBeam` | Sweeping laser hazard |
| `RocketJumpPickup` | Double jump pickup |
| `RocketJumpLevelSetup` | Places turrets and lasers on a level's platforms |
