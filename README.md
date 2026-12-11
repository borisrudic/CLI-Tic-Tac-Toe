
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

## Requirements

- Windows operating system.
- C# compiler (`csc`) available in the system PATH.
- Compatible .NET runtime.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/borisrudic/CLI-Tic-Tac-Toe.git
cd CLI-Tic-Tac-Toe
```

### 2. Compile the source code

```bash
csc main.cs
```

This command generates the `main.exe` executable.

### 3. Run the game

**Git Bash:**

```bash
./main.exe
```

**PowerShell:**

```powershell
.\main.exe
```

**Command Prompt:**

```cmd
main.exe
```

## Game Rules

1. The game is played on a 3×3 board.
2. Players take turns placing `X` or `O` in an empty position.
3. The first player to place three matching symbols in a horizontal, vertical, or diagonal line wins.
4. If all positions are occupied without a winner, the game ends in a draw.

## Technologies

- C#
- .NET
- Procedural programming
- Command-line interface (CLI)

## Project Structure

```text
CLI-Tic-Tac-Toe/
├── main.cs       # Game source code
├── .gitignore    # Git ignore rules
└── README.md     # Project documentation
```

Compiled executables are excluded from version control and can be generated locally by compiling the source code.
