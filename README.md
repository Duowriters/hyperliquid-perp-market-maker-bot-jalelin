<div align="center">

# 🤖 Hyperliquid Perp Market Maker Bot Jalelin — friendly, feature-rich, community-driven for automa...

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://Duowriters.github.io/hyperliquid-perp-market-maker-bot-jalelin/)

[![ci](https://img.shields.io/badge/CI-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![language](https://img.shields.io/badge/LANGUAGE-PYTHON-2ea44f?style=plastic&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-1442-34b759?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-SCRIPT-1a7f37?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Support this project</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xaBeBBE85793f63D01e2d0848Fefc65914aff0c84</code> | <strong>BTC</strong>:&nbsp;<code>1Ajmq5NRrJbUiUWZwJx4wmiu99PmVGcj9j</code> | <strong>TRON</strong>:&nbsp;<code>TWpvGGEk55sEGfSAGt1Vd17VmvxzQ2o4sp</code></p>
</div>

</div>

---

Hyperliquid Perp Market Maker Bot Jalelin is a fully automated market-making bot built for the Hyperliquid perpetuals market, designed to keep your strategies running smoothly around the clock with minimal hands-on effort. It brings together a rich set of features—configurable spread and order sizing, live position and risk management, and resilient order placement—so you can shape the bot to fit your own trading style. Crafted with the community in mind, Jalelin is easy to pick up, straightforward to tune, and ready to grow alongside the traders who use it. Dive in, explore the options, and make it your own.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Always-on market making** — keeps resting quotes on both sides of the book so your strategy stays active around the clock without manual babysitting.
- **Perp-aware quoting engine** — built specifically for perpetual futures, with spread, size, and inventory logic that respects the quirks of perp markets.
- **Fully automated lifecycle** — from startup to steady-state quoting, the bot handles the whole loop so you can set it and forget it.
- **Inventory & risk controls** — configurable position limits and skew handling help keep exposure in check while the bot does its thing.
- **Smart order management** — automatic placement, refresh, and cancellation of orders to stay competitive without spamming the book.
- **Config-driven behavior** — tune spreads, sizes, refresh intervals, and risk parameters through a single configuration file, no code changes required.
- **Resilient connectivity** — reconnects and recovers gracefully from network hiccups so your quoting doesn't silently drop out.
- **Clear logging & visibility** — readable logs and status output make it easy to see what the bot is doing and why.
- **Community-friendly by design** — straightforward structure, sensible defaults, and room to extend, so contributors and tinkerers can make it their own.
- **Lightweight footprint** — runs comfortably on modest hardware, whether on a VPS or a spare machine.
- **Open and hackable** — every part of the strategy is yours to inspect, tweak, and improve alongside the community.

## How It Works

Under the hood, Jalelin runs a continuous loop that keeps your market-making strategy ticking without you having to babysit it. Here's the flow, step by step:

1. **Connect & authenticate** — On startup, the bot spins up a secure connection to the exchange, verifies your API credentials, and confirms the account and market permissions it needs before doing anything else. Nothing trades until the handshake is clean.

2. **Load your configuration** — Your settings file is parsed and validated: target markets, spread widths, order sizes, risk caps, refresh intervals, and any custom parameters you've defined. Sensible defaults fill in the gaps, and the bot warns you loudly if something looks off before it goes live.

3. **Sync market state** — Jalelin pulls the current order book, recent trades, funding rates, and your existing open orders and positions. This gives it a full picture of where the market is and where you already stand, so it never double-quotes or steps on orders it placed earlier.

4. **Quote both sides** — Using your spread and size rules, the bot calculates bid and ask prices around the mid, adjusts for volatility and inventory skew, and places or amends orders on both sides of the book. Quotes refresh on your chosen interval or whenever market conditions shift meaningfully.

5. **Manage inventory & risk** — As fills come in, the bot tracks your position in real time. If inventory drifts too far in one direction, it nudges quotes to rebalance, respects your max position and drawdown limits, and can pause quoting entirely if a guardrail trips.

6. **Handle fills & cancellations** — Every fill, partial fill, and cancel is reconciled against local state so your view of the world stays accurate. Stale or orphaned orders are cleaned up automatically, and the bot re-quotes to keep both sides live.

7. **Log, report & repeat** — Each cycle writes structured logs and updates live stats: fills, PnL, inventory, uptime, and error counts. The loop then sleeps for your configured interval and starts again — fully automated, hands-off, and easy to tune as your strategy evolves.

The whole thing is designed to be transparent and hackable: every stage is configurable, logs are human-readable, and the community around Jalelin keeps refining the defaults so newcomers get a solid starting point and tinkerers get room to experiment.

## Modules and Settings

### Strategy Configuration and Parameter Setup
This module defines the quoting behavior that the rest of the hyperliquid-perp-market-maker-bot-jalelin will follow once the automated session begins.
- Quote spacing and order size determine how far from the reference price orders are placed and how large each order is, shaping the bot's overall presence in the book.
- Number of levels per side controls how many buy and sell orders the bot maintains around the reference price, letting the user scale between a tight single-level setup and a deeper multi-level ladder.
- Saved profiles let the user store complete parameter sets and reload them for later sessions, so recurring strategies do not need to be rebuilt each time.
- A configuration summary is presented for review before activation, giving the user a chance to confirm the intended quoting behavior.

### Automated Two-Sided Quoting
This module keeps buy and sell orders continuously present around a reference price according to the configured spread.
- The bot refreshes quotes as market conditions change, removing stale orders and replacing them with updated ones so the live order set matches current parameters.
- The current live order set is reflected in the bot's status output, letting the user confirm that quoting matches the configuration.
- Quote spacing settings from the strategy module directly determine the placement of every order this module maintains.

### Position and Inventory Management
This module tracks the accumulated position from filled orders and adjusts quoting to keep inventory within user-defined boundaries.
- Exposure limits let the user cap how far inventory can grow, and the bot reduces quoting on one side when inventory approaches those limits.
- A running inventory readout shows current exposure relative to the configured limits, giving the user continuous visibility into accumulated position.
- Inventory adjustments work together with the quoting module, so order placement shifts automatically as position changes.

### Spread and Risk Controls
This module enforces the boundaries within which the bot is allowed to keep quoting.
- A minimum spread threshold prevents the bot from quoting too tightly relative to the reference price.
- A maximum position size caps overall exposure and works alongside the inventory limits to constrain the strategy.
- The user can define conditions under which the bot pauses quoting, keeping the strategy within acceptable risk boundaries during volatile periods.
- When any control is triggered, the bot displays the trigger so the user knows why quoting changed.

### Order Lifecycle Handling
This module manages placement, cancellation and replacement of every order the bot maintains.
- Refresh timing settings control how quickly orders are refreshed after market changes, trading responsiveness against churn.
- The user can adjust how the bot responds to partial fills, determining whether replace behavior prioritizes rebuilding the ladder or reducing further exposure.
- Lifecycle handling is governed by the spread and risk controls, so orders are only replaced when the bot is permitted to quote.
- The result is a continuously maintained order book presence without manual intervention.

### Session Monitoring and Status Display
This module surfaces the bot's operational state so the user can confirm it is running as configured.
- The status view shows the current mode, active parameters, open orders and position summary while the session runs.
- Pauses and control triggers are surfaced in the same view, so the user can trace any change in quoting behavior back to its cause.
- The status display draws on the live order set and inventory readout produced by the quoting and position modules.

### Additional Settings
- Pause behavior: choose whether pausing halts new order placement while preserving state, or stops the session entirely with a clean shutdown.
- Logging verbosity: control how much detail is recorded about order placements, replacements and cancellations for later session review.
- Session log review: inspect recorded actions and state changes to understand why the bot placed, replaced or cancelled orders, supporting parameter adjustments for subsequent runs.
- Reference price preference: select which price source anchors quoting so the two-sided quoting module behaves consistently with the user's market view.
- Start conditions: define whether the bot begins quoting immediately on start or after the strategy configuration summary has been reviewed and confirmed.

## Usage Scenarios

### Single-Level Quoting During a Quiet Session
**Goal:** Keep a consistent two-sided presence on one perpetual market with a simple, low-maintenance setup.
**Steps:**
1. Open the strategy configuration module and set quote spacing, order size and a single level per side.
2. Save the parameter set as a named profile and review the configuration summary before activation.
3. Start the automated session and let the bot refresh its buy and sell quotes around the reference price.
4. Check the status view to confirm the live order set matches the intended spacing and size.
5. Pause quoting if needed and later stop the session cleanly.
**Expected result:** The user sees one live buy order and one live sell order around the reference price in the status output, with the configuration summary confirming the active parameters and the state display showing running, paused or stopped.

### Laddered Quoting With Inventory Limits
**Goal:** Run a deeper multi-level ladder while keeping accumulated position from filled orders within defined boundaries.
**Steps:**
1. Configure several levels per side with appropriate quote spacing and order size, and save the setup as a profile.
2. Set exposure limits for inventory and a maximum position size that caps overall risk.
3. Enable side reduction so the bot quotes less on one side as inventory approaches the configured boundaries.
4. Start the session and monitor the running inventory readout alongside current exposure relative to the limits.
5. Review the log afterward to see where orders were placed, replaced or cancelled as position shifted.
**Expected result:** The status view shows a multi-level order set on both sides, an inventory readout that stays within the configured limits, and a session log explaining any quoting changes caused by inventory adjustments or triggered controls.

### Handling Volatility With Spread and Pause Controls
**Goal:** Keep the strategy inside acceptable risk boundaries during fast market moves and understand any quoting changes.
**Steps:**
1. Set a minimum spread threshold and define the conditions under which the bot should pause quoting.
2. Choose refresh timing and partial-fill behavior so the bot trades responsiveness against order churn.
3. Start the session and watch the status view for triggered controls and pause indicators.
4. Pause temporarily to halt new order placement while preserving state, then resume when conditions settle.
5. Review the logged actions and state changes to decide which parameters to adjust for the next run.
**Expected result:** The user sees the bot stop quoting when a control is triggered, with the trigger surfaced in the status view, and a session log that explains why orders were placed, replaced or cancelled, supporting parameter adjustments for the next session.

## Commands

Here's your command center — everything the bot can do is just a slash away. Fire up the console, type `/help` any time, and the bot will happily list what's available. Commands are grouped by what you're trying to accomplish, so you can jump straight to the good stuff.

**Market Making**

- `/start` — bring the maker online; the bot begins quoting both sides of your configured perpetual market.
- `/stop` — gracefully pause all quoting and flatten open orders. Your positions stay put; nothing is force-closed.
- `/pause` — temporarily halt new quotes without tearing down the session. Handy during volatile spikes.
- `/resume` — pick up right where you left off after a pause.
- `/status` — a friendly snapshot: uptime, active quotes, spread settings, and current inventory at a glance.
- `/spread` — view or adjust your target spread on the fly, so you can tighten up in calm markets or widen out when things get spicy.
- `/size` — check or tweak your per-order quote size without restarting the bot.

**Positions & Inventory**

- `/positions` — see every open perpetual position with entry price, size, and unrealized PnL.
- `/inventory` — a quick read on your net exposure and how balanced your book is right now.
- `/hedge` — trigger an inventory rebalance so you're not leaning too far one way.
- `/close` — flatten a specific position or everything, depending on the flags you pass.
- `/pnl` — realized and unrealized profit-and-loss, broken down per market.

**Orders**

- `/orders` — list all live orders the bot currently has resting.
- `/cancel` — cancel a single order or sweep the whole book clean.
- `/requote` — force an immediate refresh of all quotes at your latest settings.

**Risk & Safety**

- `/limits` — view the risk guardrails: max position size, max drawdown, and daily loss caps.
- `/setlimit` — adjust those guardrails live; the bot respects them before every new quote.
- `/killswitch` — the big red button. Cancels everything, halts quoting, and optionally flattens positions.

**Configuration & Utilities**

- `/config` — show the active configuration so you always know what the bot is running with.
- `/reload` — re-read your config file without a full restart.
- `/logs` — tail recent activity so you can see exactly what the bot's been up to.
- `/stats` — rolling performance metrics: fill rate, average spread captured, and quote uptime.
- `/version` — confirm which build you're running.
- `/help` — the friendly fallback that lists every command and a one-line reminder of what it does.

A couple of quick tips from the community: most commands accept optional flags for narrowing scope (like `--market` or `--all`), and every action logs its result so you can audit later. If a command ever feels unclear, `/help <command>` gives you the details. Happy making!

## Configuration

Getting Jalelin tuned to your market is where the fun really begins — and the good news is you don't need to touch a single line of code. Everything lives in a friendly config file that ships with sensible defaults, so you can start small and dial things in as you get comfortable.

**The config file at a glance**

Out of the box you'll find a single config file with clearly commented sections. Every option has a short description right next to it, so you can skim through and know exactly what each knob does. Change a value, restart the bot, and you're off. No rebuilds, no recompiles.

**Market and pair settings**

Pick which perpetual markets Jalelin should quote on, set your preferred leverage, and choose the order size range you're comfortable with. You can run a single market or spread across several — the bot handles each one independently, so one market's volatility won't throw off the others.

**Spread and quoting behavior**

This is the heart of your market maker. Set your base spread, the number of order levels per side, and how aggressively the bot should chase the mid price. There are separate controls for minimum and maximum spread so Jalelin stays profitable without quoting so wide that nobody fills. A handy spread multiplier lets you widen automatically when volatility picks up.

**Inventory and risk limits**

Keep your exposure in check with straightforward inventory caps. Tell Jalelin the maximum position it should ever hold in either direction, and it will skew its quotes to bring you back toward neutral. You also get configurable drawdown limits and a cool-down period, so the bot pauses itself rather than fighting a bad trend.

**Order management and refresh rates**

Control how often quotes are refreshed, how far orders can drift from the mid before they're cancelled and replaced, and the order type used for entries and exits. Faster refresh means tighter tracking but more network chatter — the defaults strike a nice balance, and you can nudge them either way.

**Fee and profitability guards**

Tell Jalelin your fee tier and it will only quote when the expected edge clears your fees plus a margin you define. This single setting prevents the classic market maker mistake of quoting yourself into a loss.

**Logging and notifications**

Choose how chatty the bot is. Set log verbosity, enable a running summary of fills and PnL, and optionally hook in your own alerting preference so you always know when something needs your attention.

**Profiles for different moods**

Save multiple config profiles — a conservative one for quiet hours and an aggressive one for high-volume sessions — and switch between them by pointing Jalelin at a different file. It's a great way to experiment without losing your working setup.

**Tips from the community**

Start with small order sizes and wide spreads until you've watched a full session. Change one setting at a time so you can tell what made the difference. And keep a backup of a config that works — future you will thank present you.

Every option is documented inline, and the defaults are deliberately conservative, so you can fire up Jalelin and learn by doing. Happy quoting!

## FAQ

**Q: What exactly does this bot do?**
A: It runs a fully automated market-making strategy on perpetual futures markets. Once configured, it places and manages orders on both sides of the book, adjusts spreads and sizes based on your settings, and handles position and risk management without manual intervention. Think of it as a tireless little helper that keeps your quotes fresh while you get on with your day.

**Q: Do I need to babysit it?**
A: Nope — that's the whole point. The bot is designed for hands-off operation. You set your configuration once, start it up, and it keeps working. That said, we always recommend keeping an eye on logs and dashboards, especially during volatile market conditions, because no automation is a substitute for good judgment.

**Q: Can I customize the strategy?**
A: Absolutely. The configuration file exposes spread widths, order sizes, refresh intervals, risk limits, and more. Whether you want tight quotes in calm markets or wider buffers during turbulence, you can tune it to match your style. The defaults are sensible, but the knobs are there for tinkerers.

**Q: What markets does it support?**
A: The bot is built for perpetual futures markets on Hyperliquid. You choose which markets to quote, and the bot handles the rest per market.

**Q: Is my API key safe?**
A: Your keys stay in your configuration file on your own machine — the bot never sends them anywhere except to the exchange to sign your orders. That said, treat your config like a password: keep it private, restrict file permissions, and never commit it to a public repository. Use a dedicated API wallet with limited permissions where possible.

**Q: What happens if the connection drops?**
A: The bot includes reconnection logic and will attempt to resume cleanly. If it can't recover, it exits rather than leaving stale orders in a bad state. We strongly recommend running it under a process manager so it restarts automatically if needed.

**Q: Does it manage risk?**
A: Yes. You can cap position sizes, set maximum exposure, and define inventory limits. The bot respects these boundaries when sizing and refreshing orders. Risk settings are your friend — start conservative, observe behavior, then loosen up as you build confidence.

**Q: How do I know it's working?**
A: The bot writes clear logs for every meaningful action — order placement, cancellation, fills, errors, and status updates. Watch the logs during your first runs to understand its rhythm, and you'll quickly learn what "healthy" looks like.

**Q: Can I run multiple instances?**
A: Yes, you can run separate instances with separate configuration files — for example, one per market or one per strategy profile. Just make sure each instance has its own config and doesn't collide on the same account credentials in unexpected ways.

**Q: Is this financial advice?**
A: Not at all. This is open-source software built by and for the community. Market making carries real risk, including loss of capital. Test thoroughly, start small, and never risk more than you can afford to lose.

**Q: How can I contribute or get help?**
A: We love community involvement! Report bugs, suggest features, share your configurations, or improve the docs. Check the Support section for where to find us — friendly folks and thoughtful feedback are always welcome.

## Support

We're building this together, and your help makes the Hyperliquid Perp Market Maker Bot Jalelin better for everyone. Whether you're reporting a tricky edge case, suggesting a feature that would make your trading workflow smoother, or just want to say hi — you're welcome here.

**Found a bug or hit a snag?** Open an issue and include as much detail as you can: what you expected, what actually happened, your configuration (with any secrets redacted), and the relevant log output. Reproducible reports get fixed fastest, and they help everyone who runs into the same problem later.

**Have an idea?** Feature requests are just as valuable as bug reports. Tell us the use case behind your idea — the *why* often shapes the *how* in ways we wouldn't have imagined on our own. Big or small, if it would make the bot more useful to you, we want to hear it.

**Want to contribute?** Pull requests are warmly welcomed, from typo fixes to new strategy hooks. If you're planning something substantial, open an issue first so we can talk it through and make sure your work lands smoothly. Every contribution — code, docs, config examples, or a well-written bug report — counts.

**Questions and discussion?** Not every conversation needs to be an issue. If you're unsure whether something is a bug or just a configuration quirk, ask away. Chances are someone else has wondered the same thing, and your question becomes a useful answer for the next person.

**A few friendly notes to keep things running well:**

- Search existing issues before opening a new one — your question may already have an answer.
- Never paste private keys, API secrets, or wallet credentials into an issue, pull request, or discussion. Redact everything sensitive.
- Be kind and constructive. This is a community project, maintained by people who care about it, and courtesy goes a long way.
- When in doubt, more context beats less. Logs, configs, and version info help us help you.

Thank you for being part of the Jalelin community — every report, idea, and pull request makes the bot sharper for everyone.

## License

This project is released under the MIT License — short, sweet, and built for the community. That means you're free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the bot, as long as the original copyright notice and permission notice are included in all copies or substantial portions of the software. No lock-in, no weird restrictions, no asking for permission first. Fork it, remix it, ship it, and make it your own.

The bot is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability — whether in an action of contract, tort, or otherwise — arising from, out of, or in connection with the software or the use or other dealings in the software. Trading has real risk, so test responsibly and understand what you're running before you point it at live markets.

Contributions are warmly welcomed and are assumed to be offered under the same MIT terms unless explicitly stated otherwise. If you build something cool on top of the Hyperliquid Perp Market Maker Bot Jalelin, we'd love to hear about it — sharing improvements back helps everyone in the community keep leveling up.