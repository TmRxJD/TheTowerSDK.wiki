> _Generated from the [thetowersdk repository](https://github.com/TmRxJD/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# TheTowerSDK

Game data, save-file reading and the game's own formulas for **The Tower**, as typed TypeScript —
so you can build calculators, planners, spreadsheets, charts and bots without transcribing a single
number by hand.

```bash
npm install thetowersdk
```

- **Game data** — labs, workshop, modules, cards, perks, relics, guardians, bots, ultimate weapons
  and the vault, with their cost curves and effect values, as typed arrays.
- **Save reading** — turn a player's `playerInfo.dat` into typed values: what they have researched,
  what they own, what is equipped, their run history.
- **Formulas** — enemy scaling, damage, ultimate weapons, drops and workshop stats, as functions you
  call with a tier, a wave or a level.
- **Charts** — every level progression is already a plot-ready series, so the shipped catalogs cover
  [808 chartable series](Charts) without you authoring one.

TypeScript, MIT licensed, one runtime dependency (`zod`).

### 📖 [Documentation, live demos and runnable examples → thetowersdk website](https://tmrxjd.github.io/TheTowerSDK/)

> **Pre-1.0.** The package is published so it can be installed and exercised, not because the API is
> settled. Exports may be renamed or removed between releases without deprecation. Pin an exact
> version if you depend on it.

---

## Pages

- [Quick Start](Quick-Start)
- [Entry Points](Entry-Points)
- [How It Fits Together](How-It-Fits-Together)
- [Getting a Save File](Getting-a-Save-File)
- [Reading a Save](Reading-a-Save)
- [Reading The Community Wiki](Reading-The-Community-Wiki)
- [Game 29.1 Data](Game-29.1-Data)
- [Formulas](Formulas)
- [Builders](Builders)
- [Charts](Charts)
- [Effective Paths](Effective-Paths)
- [Examples](Examples)
- [Templates](Templates)
- [Building a Bot On This](Building-a-Bot-On-This)
- [Google Sheets](Google-Sheets)
- [Desktop and Mobile](Desktop-and-Mobile)
- [Optional Add-ons](Optional-Add-ons)
- [Using It With An AI Agent](Using-It-With-An-AI-Agent)
- [Using Your Own Artwork](Using-Your-Own-Artwork)
- [Names And Acronyms](Names-And-Acronyms)
- [Patch Notes](Patch-Notes)
- [Accuracy](Accuracy)
- [Versioning](Versioning)
- [Where the Docs Live](Where-the-Docs-Live)
- [Contributing](Contributing)
- [Credits](Credits)
- [License](License)

### Guides

- [Effective Paths](Effective-Paths)
- [Naming](Naming)
- [Contributing](Contributing)
- [Agents](Agents)
- [Notice](Notice)
- [Changelog](Changelog)

### Examples

- [01-browse-game-data.ts](Example-01-browse-game-data)
- [02-read-a-save-file.ts](Example-02-read-a-save-file)
- [03-plan-upgrades-from-a-save.ts](Example-03-plan-upgrades-from-a-save)
- [04-generate-a-chart.ts](Example-04-generate-a-chart)
- [05-generate-a-cost-table.ts](Example-05-generate-a-cost-table)
- [06-read-the-community-wiki.ts](Example-06-read-the-community-wiki)
- [07-format-like-the-game.ts](Example-07-format-like-the-game)
- [08-build-a-calculator.ts](Example-08-build-a-calculator)
- [09-build-a-bot.ts](Example-09-build-a-bot)
- [10-read-a-sheet.ts](Example-10-read-a-sheet)
- [11-build-a-knowledge-base.ts](Example-11-build-a-knowledge-base)
- [12-show-module-and-card-art.ts](Example-12-show-module-and-card-art)

### Templates

- [bot-starter.ts](Template-bot-starter)
- [browser-widget.ts](Template-browser-widget)
- [calculator.ts](Template-calculator)
- [optional-peers.d.ts](Template-optional-peers.d)
- [save-cli.ts](Template-save-cli)
- [sheets-client.ts](Template-sheets-client)
