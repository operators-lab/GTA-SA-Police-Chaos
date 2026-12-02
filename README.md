# GTA San Andreas – Police Chaos

A CLEO script for Grand Theft Auto: San Andreas that changes wanted-level behavior and adds randomized police and military encounters.

## Features

### Wanted levels
- Toggle the system with **Left Ctrl + 6**.
- The system starts disabled when the game is loaded.
- Wanted levels are randomized, including occasional 0-star periods.
- To disable it, restart or reload the game.

### Ambient patrols and responses
- Randomized black police vehicles, including ordinary cars, vans, pickups, wagons, 4x4s and muscle cars.
- Fast interceptor vehicles.
- Calm patrols at 0 stars, sometimes in two-vehicle convoys.
- HPV1000 motorcycles, FBI Ranchers and rare Army Patriots.
- Foot patrols, alone or in pairs.
- At 1 star, vehicles and units may respond to CJ's position.
- At 2 stars, drive-by events may spawn a four-door vehicle with a driver and two armed passengers.
- At 3 stars, interceptors, SWAT Enforcers, FBI units and motorcycles may appear.
- Rhino tanks may appear at 3–5 stars.
- Helicopters may appear at 0–2 stars.
- Tanks and helicopters are not spawned at 6 stars.

### Spawn and stability limits
- Each event is limited to at most 2 vehicles and 3 peds.
- Events are suppressed during missions, while CJ is dead, and at 4 or more stars, except the tank behavior at 4–5 stars.
- Model loading has a timeout, and models are released after use.

## Installation

1. Install a compatible CLEO 4.4.4(tested) setup for GTA San Andreas.
2. Download `Police_Chaos.cs` from the [latest GitHub Release](../../releases/latest).
3. Place the downloaded `.cs` file in the game's CLEO scripts folder.
4. Launch the game. The system is disabled by default.
5. Press **Left Ctrl + 6** to enable.
6. To disable it, restart or reload the game.

## Releases

Download the compiled script from the [Releases page](../../releases). The repository intentionally does not include the editable source file.

## Compatibility and testing

This project targets the CLEO scripting environment for GTA San Andreas and is authored for Sanny Builder 4.

The v1.0 script has not been independently compiled or tested in every game/CLEO configuration. Behavior may vary by game version, CLEO version, and other installed scripts. Back up your game files before installing.

Known limitations:
- Tank behavior is a drive-to-position behavior, not a confirmed combat AI routine.
- Helicopter behavior may hover or drift rather than follow a reliable patrol route.
- The drive-by uses passenger creation, weapon assignment and drive-by task commands; compatibility should be verified in the target setup.

## Source and contributions

The editable source is not published in this repository. The public project contains documentation and compiled release downloads only.

Please use GitHub Issues to report reproducible bugs. Include your GTA San Andreas version, CLEO version, other relevant scripts, and steps to reproduce the issue.

## License

No license is currently granted. All rights are reserved by the author. You may download and use the compiled release for personal gameplay, but redistribution, modification, or reuse is not authorized unless the author gives permission.
