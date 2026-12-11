
# CLI Tic-Tac-Toe

A lightweight command-line Tic-Tac-Toe game written in C# using procedural programming.

## Overview

The game is played on a classic 3×3 board directly in the terminal. Players can compete against another player locally or challenge the computer in single-player mode.

## Features

- Single-player mode — play against the computer.
- Two-player mode — play against another player locally.
- Interactive command-line interface.
- Classic Tic-Tac-Toe rules.
- Procedural programming approach.
- No external dependencies.

## Screenshot

![Gameplay screenshot](assets/gameplay.png)

## Download

Download the latest standalone Windows x64 executable from the [Releases](https://github.com/borisrudic/CLI-Tic-Tac-Toe/releases/latest) page.

No compilation or additional .NET installation is required to run the standalone executable.

## Requirements

To build and run the game from source:

- .NET 10 SDK.
- A compatible terminal.
- Git (optional, for cloning the repository).

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/borisrudic/CLI-Tic-Tac-Toe.git
cd CLI-Tic-Tac-Toe
```

### 2. Run the game

```bash
dotnet run --file main.cs
```

The game runs directly in the terminal without requiring a separate project file.

## Build

To generate a standalone Windows x64 executable, run:

```bash
dotnet publish main.cs -c Release -r win-x64 --self-contained true -p:PublishAot=false -p:PublishSingleFile=true -o publish
```

The generated executable is located in the `publish/` directory.

### Run the executable

**Git Bash:**

```bash
./publish/main.exe
```

**PowerShell:**

```powershell
.\publish\main.exe
```

**Command Prompt:**

```cmd
publish\main.exe
```

## Game Rules

1. The game is played on a 3×3 board.
2. Players take turns placing `X` or `O` in an empty position.
3. The first player to place three matching symbols in a horizontal, vertical, or diagonal line wins.
4. If all positions are occupied without a winner, the game ends in a draw.

## Technologies

- C#
- .NET 10
- Procedural programming
- Command-line interface (CLI)

## Project Structure

```text
CLI-Tic-Tac-Toe/
├── assets/
│   └── gameplay.png  # Gameplay screenshot
├── main.cs           # Game source code
├── .gitignore        # Git ignore rules
├── LICENSE           # MIT License
└── README.md         # Project documentation
```

Compiled executables and build artifacts are excluded from version control. Precompiled executables are distributed through GitHub Releases.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.
