# MultiplayerSnakeTechnicalTest

A multiplayer Snake technical test built in Unity using **Mirror** networking, complete with apple collection, snake growth, wall-teleporting mechanics, position-changing walls, and an end-game flow.

## Key Systems & Features

- **Networking (`NetworkingSystem`)**:
  - `SnakeNetworkManager`: Custom Mirror `NetworkManager` handling player prefab spawning, server connections, client disconnect scene resets, and local player lookup.
  - `NetworkPlayersManager` & `NetworkedSingleton`: Tracks networked snake players and shared networked singleton state.
- **Snake & Gameplay Loop (`SnakeSystem`, `GameplayActions`)**:
  - `SnakeController` & `SnakeBodyController`: Controls snake movement and body segment growth.
  - Modular gameplay actions: `MoveSnakeOnInput`, `GrowSnakeOnAppleCollected`, `EndGameWhenSnakeCollidedWithSomething`, and `StartConnectionOnStartScreen`.
  - Wall-teleporting and walls that change position during gameplay.
- **Pickups & Apples (`AppleSystem`, `PickSystem`)**:
  - `ApplesManager` and `ApplePickableController` built on a generic pickable abstraction (`IPickable`, `IPicker`, `PickContext`, `PickContextEvent`).
- **Input & UI (`InputSystem`, `EndGameScreenSystem`)**:
  - `InputManager` for player directional input, plus `EndGameScreenManager` and `EndGameScreenGUI` for match completion.

## Project Structure

```text
MultiplayerSnakeTechnicalTest/
├── Assets/
│   ├── 3rdParty/
│   │   ├── ParrelSync/        # Local multi-editor multiplayer testing
│   │   └── TextMesh Pro/
│   └── Game/
│       ├── Scenes/
│       │   └── Gameplay.unity
│       └── Scripts/
│           ├── AppleSystem/
│           ├── EndGameScreenSystem/
│           ├── GameplayActions/
│           ├── InputSystem/
│           ├── NetworkingSystem/
│           ├── PickSystem/
│           └── SnakeSystem/
├── Packages/
└── ProjectSettings/
```

## Tech Stack & Requirements

- **Unity Editor**: `2022.3.5f1`
- **Language**: C#
- **Networking**: Mirror (`NetworkManager`)
- **Packages & Tools**: ParrelSync (for running multiple Unity Editor instances locally), TextMesh Pro (`3.0.6`), uGUI (`1.0.0`), Visual Scripting (`1.8.0`).

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ricardj/MultiplayerSnakeTechnicalTest.git
   ```
2. Open the project in **Unity Hub** using Unity `2022.3.5f1`.
3. Open `Assets/Game/Scenes/Gameplay.unity` and enter Play Mode to start as host or client from the start screen.
4. *(Optional)* Use **ParrelSync** (`ParrelSync > Clones Manager`) to launch a second Unity Editor instance and test multiplayer locally.
