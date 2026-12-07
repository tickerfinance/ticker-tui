# Ticker TUI

ticker.app in your terminal: UK regulatory announcements, company pages, director dealings,
buybacks, dividends, short positions, investment trusts, signals, macro data and your
watchlists.

![License](https://img.shields.io/badge/license-proprietary-blue)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-brightgreen)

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
ticker-tui            # Home
ticker-tui NXT        # a company
ticker-tui news       # any section: squawk, dealings, buybacks, trusts, macro, signals…
ticker-tui https://www.ticker.app/lse/NXT/financials   # a ticker.app link
```

## What's in it

**Today**
- **Home:** your watchlist, the market strip, UK economy figures, the latest
  announcements and squawk.
- **News:** latest, everything, or just your watchlist. Each announcement opens in a
  reader with Ticker's summary.
- **Squawk:** profit warnings, regulators and outages as they land.
- **Signals:** filter by market.

**Companies:** overview, chart (1W to 5Y), news, financials, dividends, director dealings,
buybacks, major holders, short positions and trades.

**UK market:** director dealings, buybacks, dividends, short positions, fundraisings,
takeovers (offer periods and PUSU deadlines), delistings, and investment trusts (the day's
news, discounts, buybacks, dealings and dividends).

**World:** macro by economy, with charts for each series, plus commodities and currencies.

**You**
- **Watchlists:** the same lists as the website and app. `w` adds or removes a company
  anywhere.
- **Ask Ticker:** questions answered from Ticker's data, with your history. Needs a
  free account.

Signing in is free. It adds watchlists, Ask Ticker, older announcements and the full
squawk, signals and financials.

## Keys

| Key | |
|---|---|
| `/` or `Ctrl-K` | search companies, sections and commands |
| `Space` then a letter | go to a section (`n` news, `d` dealings, `u` trusts…) |
| `Enter` | open the highlighted row |
| `Esc` or `q` | back (`q` on Home quits) |
| `j` `k` `↑` `↓` | move; `g` `G` top and bottom; `PgUp` `PgDn` |
| `Tab`, `1`–`9` | switch tabs or panels |
| `f` | filter the list |
| `s` / `S` | sort / reverse |
| `[` `]` | previous and next page |
| `o` | open on ticker.app |
| `c` | the company behind a row |
| `w` | watch or unwatch the company |
| `a` | ask Ticker about it |
| `r` | refresh |
| `L` | sign in (sign out from Account: `Space` `p`, then `X`) |
| `T` | light or dark |
| `\` | show or hide the section list |
| `?` | every key for the screen you're on |

## Options

```
--theme <auto|dark|light>
--no-mouse      leave the mouse to the terminal (for selecting text)
--sign-out      forget the saved session
```

Settings live in `config.toml` in your config folder. The Account screen (`p`) shows where.

Data from ticker.app. Prices may be delayed. Nothing here is investment advice.

## Requirements

- A terminal with 256-colour support
- Internet connection for live data
- macOS, Linux, or Windows

## Links

- [Ticker](https://www.ticker.app)
- [Releases](https://github.com/tickerfinance/ticker-tui/releases)
