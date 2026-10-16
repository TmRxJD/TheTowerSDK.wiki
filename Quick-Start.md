> _Generated from the [thetowersdk repository](https://github.com/TmRxJD/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Quick Start


### Use The Game Data

```ts
import { LAB_CATALOG } from 'thetowersdk/data'

const costToMax = (lab) => lab.levels.reduce((sum, level) => sum + level.cost, 0)

const priciest = LAB_CATALOG
  .map((lab) => ({ name: lab.name, total: costToMax(lab) }))
  .sort((a, b) => b.total - a.total)[0]
```

Every `cost` is a plain number of coins. There is no scaling factor to apply and no currency field
to read first — a lab that costs 1.1 quadrillion is `1.1e15`, so you can add two labs together
without checking where either came from.

### Read a Save File

```ts
import { readFile } from 'node:fs/promises'
import { decodePlayerInfoSaveBytes } from 'thetowersdk/node'
import { readLabsFromSaveRoot } from 'thetowersdk/save'

const { parsedRoot } = decodePlayerInfoSaveBytes(await readFile('playerInfo.dat'))

const labs = readLabsFromSaveRoot(parsedRoot)
if (!labs) throw new Error('This save has no lab research data.')
console.log(`${labs.researchedCount} researched, ${labs.maxedCount} maxed`)
```

Decode once, then extract whatever you need. The decoder detects legacy gzip saves and the
encrypted `TDS1` v1 container used by game 29.1.0; both produce the same save-root API.

---
