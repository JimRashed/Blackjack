# Blackjack

A C# console game where players try to beat the dealer by getting closer to 21 without going over. The game includes a leaderboard and lets you save and resume games using local CSV files.

## Setup

Install the .NET 8 SDK. From the `Blackjack` directory, build and launch the game in an interactive terminal.

```sh
dotnet build Rashed-Blackjack.csproj
cd bin/Debug/net8.0
dotnet Rashed-Blackjack.dll
```

Launch from the build output directory so the game can find `SavedGames` and `SavedBoards` using its relative paths.

## How to play

Use the numbered menu to start a new game or load a saved one. On your turn, follow the prompts to hit, stand, double down, or forfeit.
