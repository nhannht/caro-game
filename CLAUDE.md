# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

15x15 Caro/Gomoku game in C++14 on raylib 5.5. Single-player vs AI, local PvP, LAN + online multiplayer, a Story Mode campaign, binary save/load, and 3D animated rendering. `raylib` and `Catch2` are fetched by CMake at configure time.

## Build, run, test

```bash
# Configure (raylib + Catch2 are downloaded on first configure)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

# Game
cmake --build build --target CaroGame
./build/CaroGame

# Tests
cmake --build build --target CaroTests
./build/CaroTests

# UI component gallery (dev-only; renders every UIComponents widget in every state)
cmake --build build --target CaroGallery
./build/CaroGallery
```

Run a single test by name or tag (Catch2 CLI):

```bash
./build/CaroTests "[ai]"                    # all tests tagged [ai]
./build/CaroTests "AI takes immediate win"  # one test case by name
ctest --test-dir build -R blocks            # via CTest, regex on discovered test names
```

Build a debug binary with the dev-only endpoint override enabled: configure with `-DCMAKE_BUILD_TYPE=Debug` (sets `CARO_ENABLE_ENDPOINT_OVERRIDE=1`).

Assets are copied into the binary's directory as a POST_BUILD step, and `RuntimePaths::initialize()` (called first in `main`) chdirs to the app dir when it finds an adjacent `assets/`. So run the binary from anywhere, but if you copy the executable out, bring `assets/` with it.

ccache and the mold linker are auto-detected in CMakeLists for faster rebuilds; neither is required.

## Architecture

### Three targets, one shared UI lib

- `CaroGame` links everything in `src/`.
- `GameLogic` (test-only static lib) links ONLY `Board.cpp`, `Player.cpp`, `AIPlayer.cpp` and does NOT link raylib. `CaroTests` links against it. Consequence: keep `Board`, `Player`, and `AIPlayer` free of any raylib include or call, or the test target stops linking. All rendering/audio/input lives in other files.
- `CaroUI` static lib (`UIComponents.cpp`, `Theme.cpp`, `Fonts.cpp`) holds stateless UI primitives shared by both `CaroGame` and the `CaroGallery` dev tool.

### Game is one big state machine

`Game` (`Game.cpp`, ~2500 lines) owns everything and drives a `GameState` enum (Launch, Menu, Settings, PickDifficulty, Multiplayer, Playing, GameOver, SaveScreen, LoadScreen, StoryPickSet, StoryIntro, StoryBeat). `Game::run()` is the frame loop: it picks music by state, then `switch(state)` dispatches to a `updateX()` and a `drawX()` per state. Each screen (`MenuScreen`, `SettingsScreen`, etc.) is a mostly-stateless view Game composes. To add a screen: add a `GameState`, an `updateX`/`drawX` pair, and cases in the two switches in `run()`.

### AI (read AI_ALGORITHM.md first)

`AIPlayer` implements the `Player::getMove` interface. `AI_ALGORITHM.md` is the authoritative, up-to-date spec (difficulty tiers, pattern table, minimax + Zobrist transposition table, debug panel, known weaknesses, full change history). Read it before touching `AIPlayer.cpp`. Difficulty maps to `searchDepth`: 1 = Easy (greedy one-ply, no tree search), 2 = Normal (minimax d=2 + TT), 3 = Hard (minimax d=3 + TT). After any AI behavior change, update the change-history table in `AI_ALGORITHM.md` and run `CaroTests`.

### AI runs on a background thread

The AI search runs in `std::thread aiThread` guarded by `std::atomic<bool> aiThinking` with the result in `aiResult`. The main loop polls `aiThinking` and applies `aiResult` when done. Every path that mutates the board or changes state (undo, new game, load, leaving a match, shutdown) must `aiThread.join()` and reset `aiThinking`/`aiResult` first. This join-before-mutate pattern repeats throughout `Game.cpp`; follow it.

### Networking

`NetworkSession` runs its socket work on a worker thread and exposes a polled event queue (`pollEvents()` returns `NetEvent`s consumed each frame in `handleNetworkEvents`). Two modes:
- LAN: host-authoritative, direct connect by IP+port (`localAppliesMoves()` true only for `LanHost`).
- Online: room-based via the Go room server in `server/` (`caro-room-server`, single `main.go`; run with `go run . --addr :34567`, deploy files under `server/deploy/`). `ServerConfig` resolves the endpoint from build-time defines (`CARO_DEFAULT_PRODUCTION_HOST/PORT`) with runtime env overrides (`CARO_SERVER_ENV`, `CARO_SERVER_HOST`, `CARO_SERVER_PORT`, `CARO_ENABLE_ENDPOINT_OVERRIDE`).

Network matches deliberately disable save/load and undo.

### Save format

`FileManager` reads/writes a versioned binary format: magic `0x4341524F` ("CARO"), `SAVE_VERSION` (currently 4), CRC32 checksum, 4 slots (slot 0 = autosave, 1-3 manual). `SaveHeader`/`SaveData` in `FileManager.h` define the layout; Story Mode fields were added in v4. Changing the persisted layout means bumping `SAVE_VERSION` and handling the older version in `loadSlot`.

### Story Mode

`StoryMode` (state machine over `SetId` sets and `SubBeat` narration beats) + `StoryContent` (text/asset tables) + `StorySigil` (the orb-fill HUD widget). Progression (`storyMaxUnlocked`) and linh vat power charges persist in `settings.cfg`.

### Persistence paths

`RuntimePaths::persistencePath()` resolves `settings.cfg` and the `saves/` dir relative to the launch directory (both gitignored). Use it rather than hardcoding paths.

## Conventions

- Board is 15x15 (`Board::SIZE`), `CellState` is `Empty`/`PlayerX`/`PlayerO`, win is 5-in-a-row. Board keeps an incrementally-updated Zobrist hash for the AI's TT.
- `Board`, `Player`, `AIPlayer` stay raylib-free (see test target above).
- Some source, comments, and Story content are in Vietnamese (linh vat, Co Su Tien, etc.); preserve existing wording byte-exact.
