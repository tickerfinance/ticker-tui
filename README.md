# Ticker TUI

UK markets in your terminal: every regulatory announcement as it lands, plus prices,
director dealings, buybacks, short positions, takeovers and financials for every Main
Market and AIM company. It's free, and you don't need an account to use it.

[![Latest release](https://img.shields.io/github/v/release/tickerfinance/ticker-tui?label=release&color=fce300&labelColor=18181b)](https://github.com/tickerfinance/ticker-tui/releases/latest)
![Platforms](https://img.shields.io/badge/macOS%20%7C%20Linux%20%7C%20Windows-18181b)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/home-light.png">
  <img alt="ticker-tui Home: market prices, the latest regulatory announcements, UK economy figures and squawk" src="assets/home-dark.png">
</picture>

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/tickerfinance/ticker-tui/releases/latest/download/ticker-tui-installer.sh | sh
```

Then run `ticker-tui`. [Windows and other ways to install](#install).

## What you get

- **Every announcement, as it lands.** RNS and the other primary information providers in
  one feed. Open one for Ticker's summary and the full text, so you can read a trading
  update without leaving the terminal.
- **A page for every company.** Price chart from one week to five years, key figures,
  financials, dividends, director dealings, buybacks, major holders, short positions and
  trades.
- **The market's lists in one place.** Director dealings, buybacks, dividends, short
  positions, fundraisings, takeovers with their PUSU deadlines, delistings and
  investment trusts.
- **Squawk.** Profit warnings, results ahead of expectations, rate decisions, regulators
  and outages as they land.
- **Macro.** 16 economies, from the UK and US to Japan and China: rates, inflation, GDP
  and jobs, with a chart for each series, and commodities and currencies alongside.
- **Your watchlist, everywhere.** The same lists as ticker.app and the Ticker app. Press
  `w` on any company to add it.
- **Ask Ticker.** Ask about a company and get an answer from Ticker's data.
- **Made for the keyboard.** `/` searches every company, `Space` jumps to any section and
  `?` shows the keys for the screen you're on. It runs over SSH, in tmux and in an
  80×24 window, with dark and light themes.

Watchlists and Ask Ticker need a free ticker.app account. Press `L` to sign in from your
browser.

<table>
  <tr>
    <td width="50%"><img alt="A company page: key figures, a three-month price chart and the latest announcements" src="assets/company.png"><br><b>Company pages.</b> Key figures, chart and news together.</td>
    <td width="50%"><img alt="An announcement in the reader, with Ticker's summary above the full text" src="assets/reader.png"><br><b>The reader.</b> Ticker's summary, then the full announcement.</td>
  </tr>
  <tr>
    <td width="50%"><img alt="Six years of income statement figures for Rolls-Royce" src="assets/financials.png"><br><b>Financials.</b> Income statement, balance sheet and cash flow.</td>
    <td width="50%"><img alt="Companies in an offer period, with days in play, offerors and PUSU deadlines" src="assets/takeovers.png"><br><b>Takeovers.</b> Every company in an offer period, with its deadlines.</td>
  </tr>
</table>

## Install

### macOS and Linux

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/tickerfinance/ticker-tui/releases/latest/download/ticker-tui-installer.sh | sh
```

### Windows (PowerShell)

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://github.com/tickerfinance/ticker-tui/releases/latest/download/ticker-tui-installer.ps1 | iex"
```

### Download

Binaries for every platform are on the [releases page](https://github.com/tickerfinance/ticker-tui/releases/latest).

| Platform | Architecture | File |
|----------|-------------|------|
| macOS | Apple Silicon (arm64) | `ticker-tui-aarch64-apple-darwin.tar.xz` |
| macOS | Intel (x86_64) | `ticker-tui-x86_64-apple-darwin.tar.xz` |
| Linux | x86_64 | `ticker-tui-x86_64-unknown-linux-gnu.tar.xz` |
| Linux | arm64 | `ticker-tui-aarch64-unknown-linux-gnu.tar.xz` |
| Windows | x86_64 | `ticker-tui-x86_64-pc-windows-msvc.zip` |

To update, run the install command again.

## Usage

```sh
ticker-tui            # Home
ticker-tui NXT        # a company
ticker-tui news       # any section: squawk, dealings, buybacks, trusts, macro, signals…
ticker-tui https://www.ticker.app/lse/NXT/financials   # a ticker.app link
```

### Keys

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

### Options

```
--theme <auto|dark|light>
--no-mouse      leave the mouse to the terminal (for selecting text)
--sign-out      forget the saved session
```

Settings live in `config.toml` in your config folder. The Account screen (`Space` `p`)
shows where.

## Requirements

- A terminal with 256 colours (most are). 24-bit colour looks best.
- macOS, Linux or Windows, and an internet connection.

## Links

- [ticker.app](https://www.ticker.app)
- [Releases](https://github.com/tickerfinance/ticker-tui/releases)

Data from ticker.app. Prices may be delayed. Nothing here is investment advice.
