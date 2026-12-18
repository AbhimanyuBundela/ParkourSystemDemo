# Parkour System Demo

An Unreal Engine C++ character-movement prototype demonstrating custom parkour-style ground movement and client movement prediction.

## Project details

- **Engine:** Unreal Engine 5.4
- **Language:** C++
- **Runtime module:** `ParkourSystem`
- **Project:** `ParkourSystem.uproject`

## Movement systems

The custom movement component includes:

- Sprint input with a custom saved-move flag for network prediction.
- Crouch state handling.
- Custom slide movement mode with surface checks, gravity, friction and slide exit conditions.
- Client prediction data customization through a custom `FNetworkPredictionData_Client` implementation.

The project descriptor also enables Animation Locomotion Library, Animation Warping, Motion Warping and the editor-only Modeling Tools Editor Mode plugin.

## Open the project

1. Install Unreal Engine **5.4** and a supported Visual Studio C++ toolchain.
2. Clone or download this repository.
3. Right-click `ParkourSystem.uproject` and generate project files if needed.
4. Open the project in Unreal Editor or open the generated solution in Visual Studio.
5. Build the Editor target, then run the project and test the movement component.

## Important source files

- `Source/ParkourSystem/Private/PS_CharacterMovementComponent.cpp` — custom movement behavior.
- `Source/ParkourSystem/` — runtime module source.
- `Content/` — character, animation and project assets.
- `Config/` — project configuration.

## Multiplayer testing

The movement component contains client prediction-related code, but network correctness must be validated in a multiplayer session. Test sprint, crouch and slide under latency with at least one server and one client. Check prediction corrections and replicated movement before using this as a production movement system.

## Development status

This is a demonstration/prototype, not a drop-in production plugin. Verify input mappings, character Blueprint/component setup and animation integration in the Editor before extending it. The crouch toggle correction is proposed separately in the repository's pull requests and should be compiled and play-tested before merging.
