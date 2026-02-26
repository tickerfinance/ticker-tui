# Ticker TUI

A fast terminal interface for UK stock market data, built with Rust.

![License](https://img.shields.io/badge/license-proprietary-blue)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-brightgreen)

## Features

- **Live market data** — FTSE ticker bar, commodities, and currencies updated every 60 seconds
- **Company search** — Fuzzy search across ~2,000 LSE-listed companies
- **Company detail** — Overview, price chart, RNS announcements, and trades per company
- **RNS feed** — Latest regulatory announcements with one-key open in browser via [ticker.app](https://www.ticker.app)
- **Watchlists** — Sign in to sync your watchlists from ticker.app
- **Keyboard-driven** — Vim-style navigation throughout (j/k, g/G, h/l, /, etc.)

## Installation

### macOS / Linux

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/tickerfinance/ticker-tui/releases/latest/download/ticker-tui-installer.sh | sh
```

### Windows (PowerShell)

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://github.com/tickerfinance/ticker-tui/releases/latest/download/ticker-tui-installer.ps1 | iex"
```

### Manual download

Pre-built binaries for all platforms are available on the [Releases](https://github.com/tickerfinance/ticker-tui/releases) page.

| Platform | Architecture | Download |
|----------|-------------|----------|
| macOS | Apple Silicon (arm64) | [ticker-tui-aarch64-apple-darwin.tar.xz](https://github.com/tickerfinance/ticker-tui/releases/latest) |
| macOS | Intel (x86_64) | [ticker-tui-x86_64-apple-darwin.tar.xz](https://github.com/tickerfinance/ticker-tui/releases/latest) |
| Linux | x86_64 | [ticker-tui-x86_64-unknown-linux-gnu.tar.xz](https://github.com/tickerfinance/ticker-tui/releases/latest) |
| Linux | arm64 | [ticker-tui-aarch64-unknown-linux-gnu.tar.xz](https://github.com/tickerfinance/ticker-tui/releases/latest) |
| Windows | x86_64 | [ticker-tui-x86_64-pc-windows-msvc.zip](https://github.com/tickerfinance/ticker-tui/releases/latest) |

## Usage

```sh
ticker-tui
```

### Keybindings

| Key | Action |
|-----|--------|
| `j` / `k` | Navigate up/down |
| `g` / `G` | Jump to top/bottom |
| `h` / `l` | Switch tabs |
| `Tab` | Cycle panels |
| `/` | Search companies |
| `o` / `Enter` | Open RNS in browser |
| `w` | Watchlist |
| `d` | Dashboard |
| `a` | Sign in |
| `r` | Refresh data |
| `?` | Help |
| `q` | Quit |

### Authentication

Press `a` to sign in via [ticker.app](https://www.ticker.app). This opens your browser for authentication and syncs your watchlists to the terminal.

## Configuration

Config file: `~/.config/ticker-tui/config.toml`

```toml
# API base URL (default: https://www.ticker.app)
api_base_url = "https://www.ticker.app"

# Data refresh interval in seconds (default: 60)
market_refresh_secs = 60

# UI tick rate in milliseconds (default: 250)
tick_rate_ms = 250
```

## Data Sources

Market data is provided by [Ticker Estate](https://www.ticker.app) — covering LSE Main Market and AIM-listed securities, including:

- Real-time prices and price changes
- Commodity and currency rates
- RNS regulatory announcements
- Director dealings, dividends, and buybacks

## Requirements

- A terminal with 256-colour support
- Internet connection for live data
- macOS, Linux, or Windows

## Links

- [Ticker Estate](https://www.ticker.app) — Web platform
- [Releases](https://github.com/tickerfinance/ticker-tui/releases) — All downloads
