<p align="center">
  <img src="assets/logo.png" alt="KeySync CLI" width="120" />
</p>

<h1 align="center">KeySync CLI</h1>

<p align="center">
  <strong>A terminal-based competitive typing race client.</strong><br/>
  Race against other players in real time — right from your terminal.
</p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#features">Features</a> •
  <a href="#usage">Usage</a> •
  <a href="#commands">Commands</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a>
</p>

<p align="center">
  <img alt="Go Version" src="https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-brightgreen?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" />
</p>

---

<p align="center">
  <img src="assets/demo.gif" alt="KeySync CLI Demo" width="700" />
</p>

## Overview

KeySync CLI is a standalone terminal client for [Kysynq](https://github.com/your-org/Kysynq) — the real-time competitive typing platform. It brings the full multiplayer typing race experience to your terminal with a rich TUI powered by [Bubbletea](https://github.com/charmbracelet/bubbletea).

Practice solo, climb the ranked ladder, or challenge friends — all without leaving the command line.

## Features

### 🎮 Game Modes

- **Practice** — Solo typing sessions with configurable durations (30s / 60s / 90s / 120s). No account required.
- **Ranked 1v1** — ELO-rated head-to-head matches with skill-based matchmaking.
- **Multiplayer** — Race in rooms of up to 4 players.

### ⌨️ Typing Experience

- Real-time character-by-character feedback with color-coded accuracy
- Live WPM and accuracy stats displayed during the race
- Smooth auto-scrolling text viewport
- Full backspace and correction support
- Animated 3-2-1 countdown before each race

### 📊 Competitive

- ELO rating system with post-match rating changes
- Live opponent progress bars during races
- Global leaderboard with rank, ELO, games played, and win rate
- Player profiles with match history and performance stats

### 🔧 Technical

- Single self-contained binary — no runtime dependencies
- Cross-platform: Windows, macOS, Linux (amd64 & arm64)
- WebSocket-based real-time communication
- Secure browser-based OAuth login flow
- Configurable server endpoint for self-hosted instances

## Installation

### Homebrew (macOS / Linux)

```sh
brew install keysync-cli
```

### Scoop (Windows)

```sh
scoop install keysync-cli
```

### npm / npx

```sh
# Install globally
npm install -g keysync-cli

# Or run directly
npx keysync-cli play
```

### Go

```sh
go install github.com/your-org/keysync-cli@latest
```

### Binary Download

Download the latest binary for your platform from [GitHub Releases](https://github.com/your-org/keysync-cli/releases).

## Usage

### Quick Start

```sh
# Jump straight into a practice race (no login needed)
keysync play

# Log in to access multiplayer and ranked modes
keysync login

# Start a ranked 1v1 match
keysync play
# → Select "Ranked 1v1" from the menu
```

### Practice Mode

```
$ keysync play

  ┌─────────────────────────────────────┐
  │         SELECT GAME MODE            │
  │                                     │
  │    ▸ Practice                       │
  │      Ranked 1v1                     │
  │      Multiplayer                    │
  │                                     │
  │         SELECT DURATION             │
  │                                     │
  │      30s   ▸ 60s   90s   120s      │
  │                                     │
  │      [Enter] Start   [Esc] Quit    │
  └─────────────────────────────────────┘
```

### During a Race

```
  WPM: 87  │  Accuracy: 96.2%  │  Time: 0:42

  the quick brown fox jumps over the lazy dog and
  ───────────────────────────────────────
  the quikc█

  ■■■■■■■■■■■■■■■■░░░░░░░░  You — 58%
  ■■■■■■■■■■■░░░░░░░░░░░░░  rival_42 — 45%
```

### Results

```
  ┌─────────────────────────────────────┐
  │            🏆 1ST PLACE             │
  │                                     │
  │   WPM          92                   │
  │   Accuracy     97.1%               │
  │   ELO          +18  →  1,247       │
  │                                     │
  │   ──────────────────────────        │
  │   1. you         92 WPM   97.1%    │
  │   2. rival_42    78 WPM   94.3%    │
  │                                     │
  │   [Enter] Find Another Match        │
  │   [Esc]   Back to Menu              │
  └─────────────────────────────────────┘
```

## Commands

| Command | Description |
|---------|-------------|
| `keysync play` | Launch the TUI — select mode, duration, and start racing |
| `keysync login` | Authenticate via browser (opens OAuth flow) |
| `keysync logout` | Clear stored credentials |
| `keysync leaderboard` | View the global ranked leaderboard |
| `keysync profile [username]` | View player profile and match history |
| `keysync version` | Print version information |

### Global Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `https://kysynq.com` | Game server URL |
| `--config` | `~/.keysync/config.json` | Config file path |

## Configuration

KeySync CLI stores configuration in `~/.keysync/config.json`:

```json
{
  "server_url": "https://kysynq.com",
  "token": "eyJhbG...",
  "username": "speedtyper"
}
```

| Key | Description |
|-----|-------------|
| `server_url` | Game server endpoint |
| `token` | Authentication token (set via `keysync login`) |
| `username` | Cached display name |

## Architecture

```
┌──────────────────┐   WebSocket (JSON)   ┌────────────────────┐
│   KeySync CLI    │ ◄──────────────────► │   Game Server       │
│   Go / Bubbletea │                      │   Node.js + WS      │
└────────┬─────────┘                      └────────────────────┘
         │  HTTP REST
         └──────────────────────────────► ┌────────────────────┐
                                          │   Next.js API       │
                                          │   Auth / Leaderboard│
                                          └────────────────────┘
```

**Built with:**

- [Go](https://go.dev/) — Compiled, cross-platform, fast
- [Bubbletea](https://github.com/charmbracelet/bubbletea) — Terminal UI framework (Elm architecture)
- [Lipgloss](https://github.com/charmbracelet/lipgloss) — TUI styling
- [Cobra](https://github.com/spf13/cobra) — CLI command structure
- [nhooyr/websocket](https://github.com/nhooyr/websocket) — WebSocket client

## Development

### Prerequisites

- Go 1.22+
- Access to a running Kysynq server instance

### Build from Source

```sh
git clone https://github.com/your-org/keysync-cli.git
cd keysync-cli

# Install dependencies
go mod download

# Build
go build -o keysync .

# Run
./keysync play
```

### Run Tests

```sh
go test ./...
```

### Build All Platforms

```sh
goreleaser build --snapshot --clean
```

## Contributing

Contributions are welcome! Please read the [Contributing Guide](CONTRIBUTING.md) before submitting a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Commit your changes (`git commit -m 'feat: add my feature'`)
4. Push to the branch (`git push origin feat/my-feature`)
5. Open a Pull Request

## License

[MIT](LICENSE) © KeySync Contributors
