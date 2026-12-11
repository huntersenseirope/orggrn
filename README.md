> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# FT Finance Workbench: Quotes, K-line Charts, Paper Trading

[![npm](https://img.shields.io/npm/v/@dsh-ft/finance-all-in-one)](https://www.npmjs.com/package/@dsh-ft/finance-all-in-one)
[![license](https://img.shields.io/npm/l/@dsh-ft/finance-all-in-one)](LICENSE)

One install turns DeepSeek Harness into a finance workbench: 170+ free data APIs, K-line charts, plotting skills, and paper trading for A-shares and commodity futures.

One conversation, and natural language draws four kinds of charts: trend, heatmap, waterfall, and industry chain.

![Four kinds of charts drawn in one conversation: trend, heatmap, waterfall, industry chain](https://raw.githubusercontent.com/FTShare-Lab/dsh-plugin-fft-bundle/dev/assets/screenshots/plot-1x4.jpg)

Finance-mode session: ask it to plot the results of a data fetch, and the chart shows up right in the answer; on the right sits the always-on K-line assistant, with quotes, sectors, and the dragon-tiger ranking inside.

![Finance-mode session: fetching data, plotting, and the K-line assistant](https://raw.githubusercontent.com/FTShare-Lab/dsh-plugin-fft-bundle/dev/assets/screenshots/chat.jpg)

Paper trading: a local ledger for A-shares and commodity futures — placing orders, cancelling, positions, and review all live in one place, and you can cancel any time before the trade fills.

![Paper trading: orders awaiting the open and cancelled records on the orders page](https://raw.githubusercontent.com/FTShare-Lab/dsh-plugin-fft-bundle/dev/assets/screenshots/orders.jpg)

> DSH ≥ 0.2.1-rc.2 · once installed, new sessions are in finance mode · K-line is installed as a dependency · the ledger is stored locally

Questions, feature requests, or just want to talk markets? Scan the QR code to join the group (the code is refreshed periodically when it expires):

<img src="https://raw.githubusercontent.com/FTShare-Lab/dsh-plugin-fft-bundle/dev/assets/community-wechat-20261221.png" width="200" alt="Scan to join the group and send feedback">

## What gets installed

| Component | What it does |
| --- | --- |
| Finance mode (`ft-finance`) preset | How new sessions work by default: finance persona, quote and data tools, plotting skills |
| `@dsh-ft/dsh-fft-settings` | The "Finance Terminal" section in Settings plus the FtShare Key credential |
| `@dsh-ft/dsh-fft-ftshare` | FtShare data-plane tools: quotes, sectors, fund flows, financials, and more |
| `superkline` | K-line charts and the sidebar, installed as a dependency |
| `@dsh-ft/dsh-fft-plot` | Plotting skill: renders data-fetch results as inline SVG |
| `@dsh-ft/dsh-fft-paper-trading` | Paper trading: local ledger, order placement, positions, and review |

## Installation

### Option 1: npm (recommended)

Under "Settings → Plugin Management → Add Plugin", enter the package name:

```sh
dsh plugin add @dsh-ft/finance-all-in-one
```

Restart the app once after installing. No pnpm config changes and no ssh: every dependency resolves from npm.

- **Do not** install this alongside entry packages that bring their own FtShare data service (such as `@dsh-ft/dsh-fft-paper-trading`): the data-service row would be duplicated, and the related items can no longer be toggled individually in the plugin manager.
- The full K-line view requires Python 3.10+ on your machine; on first launch it goes online to prepare the runtime. If that preparation fails, data fetching, plotting, ordering, and review are unaffected.

### Option 2: self-contained tarball (for environments without npm)

1. Get `dsh-ft-finance-all-in-one-X.Y.Z.tgz`: download it from the [Releases](https://github.com/FTShare-Lab/dsh-plugin-fft-bundle/releases) page and save it somewhere handy;
2. Install and launch the official DeepSeek Harness desktop app: <https://deepseek-harness.github.io/deepseek-harness>
3. "Settings" → "Plugin Management" → "Add Plugin", then paste the file's **absolute path**:

   ```
   /Users/<you>/Downloads/dsh-ft-finance-all-in-one-X.Y.Z.tgz
   ```

4. Refresh the page once after installing; if you're replacing an already-installed plugin with the same name, quit the app completely and reopen it.

All sub-plugins are inlined in the file, so this route needs no ssh and no changes to the profile's pnpm config. To upgrade, download the new version file (the filename carries the version number) and paste the new path; re-pasting the same path won't upgrade anything.

## Three steps to get started

1. **Configure the data source**: enter your FtShare Key under DSH "Settings → Finance Terminal". FtShare data requires an FtShare Key; apply for free at the [FtShare website](https://ftai.chat/?utm_source=dsh-fft&utm_medium=AI&utm_campaign=dsh).
2. **Start a new session**: it's in finance mode by default — no need to pick a preset.
3. **Just ask**:

   - "How has Kweichow Moutai been trending lately?"
   - "Which sectors are today's limit-up stocks concentrated in?"
   - "Plot the turnover for the last 20 trading days"

## Capabilities

- **Paper trading**: A-shares and commodity futures (day session), local ledger, with batch position building, order placement and cancellation, review, and risk controls.
- **K-line**: multi-market quotes, technical indicators, and support/resistance levels, opened in the sidebar.
- **Plotting**: renders data-fetch results as inline SVG, shown alongside the answer.
- **Data**: quotes, sectors, fund flows, financial statements, and more, served through the FtShare data plane.

## Data and privacy

- The paper-trading ledger is kept on your machine under `paper-trading/` in the DSH data directory (default `~/.dsh`) and is never uploaded to any server.
- Apart from quote and data queries sent to FtShare, this plugin sends no data externally and contains no telemetry.
- For research and simulation only; not investment advice.

## Development

```sh
pnpm install
pnpm build && pnpm test
```

Verify your changes with a local link or a packed file:

```sh
dsh plugin --profile <name> add link:<absolute path to this repo>
# or
pnpm pack:tarball && dsh plugin --profile <name> add <absolute path to the output .tgz>
```

Rebuild and restart `dsh web` after changes (Host code isn't hot-reloaded); before pushing you must run `pnpm build` and commit `lib/`.

## Feedback

Hit a bug or want a feature? Use GitHub Issues:

- [Report a bug](https://github.com/FTShare-Lab/dsh-plugin-fft-bundle/issues/new)
- [Feature request](https://github.com/FTShare-Lab/dsh-plugin-fft-bundle/issues/new)

Before posting logs, delete the FtShare Key, account data, and ledger paths.

This project is open source under the [MIT](LICENSE) license. See [CHANGELOG.md](https://github.com/FTShare-Lab/dsh-plugin-fft-bundle/blob/dev/CHANGELOG.md) for the change log.

This project authorizes [DSH Plugin](https://dsh-plugin.org/) to list this repository and display its plugin information on the site.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
