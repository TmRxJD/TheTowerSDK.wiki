> _Generated from the [thetowersdk repository](https://github.com/TmRxJD/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Charts


Charts are built on [the formulas above](Formulas) and the catalogs — which is the whole reason
this section follows that one. You need the numbers before you can plot them.

There is no chart API here, and that is deliberate: **a level progression already is a series.** The
level is your x-axis and each measured field on it is a line, so generating a chart is a `map`, not
an integration. A helper would only wrap `Array.map` while forcing an opinion about rendering on you.

### Why This Beats Keeping Images

The usual way a project ends up with charts is somebody makes a picture. Then the game rebalances,
or a tier gets added, and now there is a PNG showing last patch's numbers with nothing anywhere to
flag it. The image cannot tell you it is stale, so it stays wrong until a player notices.

Generating from the data inverts that. **You never make a new image — you add rows to the array and
every chart drawn from it regenerates.** One new lab level, one rebalanced cost, one extra ultimate
weapon, and every view over that data is correct at once: the cost curve, the comparison chart, the
table, the tooltip. Charts stay consistent with each other because they are not separate artifacts
that happen to agree — they are the same numbers rendered more than one way.

```ts
import { LAB_CATALOG } from 'thetowersdk/data'

const lab = LAB_CATALOG.find((l) => l.name === 'Attack Speed')

const costCurve = lab.levels.map((l) => ({ x: l.level, y: l.cost }))
const timeCurve = lab.levels.map((l) => ({ x: l.level, y: l.duration }))
```

Hand those points to whatever already draws your charts — Chart.js, D3, Vega, a spreadsheet, an SVG
path you build yourself. The same operation across a whole catalog gives you a comparison chart:

```ts
import { uwStoneChartData } from 'thetowersdk/data'

// One series per ultimate weapon: stone cost to reach each cooldown level.
const datasets = Object.values(uwStoneChartData).map((weapon) => {
  const cooldown = weapon.stats.find((s) => s.name === 'Cooldown')
  return {
    label: weapon.name,
    data: cooldown.levels
      .filter((l) => typeof l.cost === 'number')
      .map((l) => ({ x: l.level, y: l.cost })),
  }
})
```

### A Table Is a Chart Too

Most of what players actually want is a table, not a curve — "what does the next level cost, and
what do I get for it". Same data, same `map`, different rendering:

```ts
import { uwStoneChartData } from 'thetowersdk/data'
import { formatNumberForDisplay } from 'thetowersdk/formatting'

const gt = Object.values(uwStoneChartData).find((w) => w.name === 'Golden Tower')
const multiplier = gt.stats.find((s) => s.name === 'Multiplier')

let running = 0
for (const level of multiplier.levels) {
  if (typeof level.cost === 'number') running += level.cost
  console.log(level.level, level.value, level.cost, formatNumberForDisplay(running))
}
```

```
Golden Tower — every stat

  Stat             Levels     To max  Final
  ---------------- ------  ---------  ------------
  Multiplier           21     8.434K  x21.0
  Duration             39    14.052K  53s
  Cooldown             21       4.7K  100s
  Golden Combo         15     20.07K  0.45%
```

That table is emitted, not written. When a stat gains levels or a cost is rebalanced, the table and
every chart over the same array update together — which is the point of
[generating rather than keeping images](Charts#why-this-beats-keeping-images). The same loop emits
Markdown, so documentation tables regenerate instead of rotting.
See [`examples/05-generate-a-cost-table.ts`](https://github.com/TmRxJD/TheTowerSDK/blob/main/examples/05-generate-a-cost-table.ts).

**How much is chartable.** The shipped catalogs support **808 distinct series** — one per measurable
field that varies across a level range:

| Source | Series | What varies |
|---|---|---|
| Labs | 470 | Coin cost and research time, per lab |
| Workshop | 141 | Stat value, cash cost, coin cost |
| Cards | 64 | Level values and mastery values |
| Ultimate weapons | 72 | Stat value and stone cost, per stat |
| Guardians | 36 | Chip stat value and cost |
| Bots | 25 | Per-stat progressions, including plus variants |

That is a floor, not a ceiling. It counts only fields that already vary by level, and excludes
catalogs with nothing to plot — relics carry a single flat value, module substats are cluster
metadata, and vault nodes are identifiers. Anything you derive from [the formulas](Formulas) is
additional.

### The Curated Catalog

`thetowersdk/charts` adds a registry of ready-made chart definitions, for when you want
the same views rather than your own:

```ts
import { SHARED_CHART_REGISTRY, findChartByPathId } from 'thetowersdk/charts'
```

It answers *what charts exist and what is in them* — never how they look. Rendering, styling and
localisation stay with your application. `CHART_MECHANIC_LINKS` maps each chart to the entities in
`thetowersdk/knowledge` it documents, so a mechanic can find its chart and vice versa.

See [`examples/04-generate-a-chart.ts`](https://github.com/TmRxJD/TheTowerSDK/blob/main/examples/04-generate-a-chart.ts).

---
