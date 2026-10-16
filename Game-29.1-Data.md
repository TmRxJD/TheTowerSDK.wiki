> _Generated from the [thetowersdk repository](https://github.com/TmRxJD/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Game 29.1 Data


The catalog includes the four released modules and primary-module labs for game 29.1.

| Module | Slot / save info index | Epic → Legendary → Mythic → Ancestral |
|---|---|---|
| Sentry Protocol | Armor / 50 | 1 → 2 → 3 → 4 mini orbs per shot |
| Tactical Barrage | Core / 52 | 14 → 10 → 6 → 2 seconds between Homing Missiles |
| Infinity Threshold | Generator / 53 | 1,000 → 2,000 → 3,000 → 4,000 extra free-upgrade levels |
| Gilded Sniper | Cannon / 51 | 10% → 20% → 30% → 40% chance on enemy death |

Sentry Protocol stops orb movement and replaces it with mini-orb firing. Its workshop-orb
interval is `1 / (5 * effectiveOrbSpeed)` seconds; Extra Orb card orbs use
`0.5 / (cardSpeed + extraOrbSpeedLabBonus)`. Rarity controls mini-orbs per shot.
Tactical Barrage doubles the lab bonuses to Smart Missile Radius and Amplifier, targets the
highest missile stack, and redirects active Smart Missiles to that target. Gilded Sniper applies
all active coin bonuses on a successful proc even outside their range; catalog values are
probabilities (`0.1`–`0.4`). Infinity Threshold affects free upgrades to Damage, Health and Health Regen.

Four Primary Module Bonus labs occupy save indices 253–256, in Cannon, Armor,
Generator, Core order. Each has 30 levels, unlocks at tier 23, wave 500, and starts at
`1e20` coins and `1,440,000` seconds (400 hours), before modifiers. Each level improves
the primary module's bonus by 1%; the neutral multiplier of 1 and assist bonuses are unaffected.

```ts
import { computeModuleStat, findLabResearchByIndex } from 'thetowersdk/data'
import { applyWorkshopOvercapMultiplier } from 'thetowersdk/mechanics'

findLabResearchByIndex(253)?.displayName // 'Primary Module Bonus - Cannon'
computeModuleStat({ type: 'cannon', rarityLabel: 'Epic +', level: 92, primaryLabLevel: 30 })
// 2.3, from the unresearched multiplier 2.0
applyWorkshopOvercapMultiplier(100, 7000) // approximately 195.52428085
```

For in-run Health and Health Regen above level 6,000, evaluate their base at level 6,000,
then multiply by `Damage(actualLevel) / Damage(6000)`. Damage uses its full curve
and must not receive this multiplier again. Formula inputs beyond a module's cap do
not imply that those levels are reachable.

Card Presets has its five-level ladder. Catalog inclusion does not establish that every
Effective Paths planner models every module effect. Inspect lab-cost coverage explicitly:

```ts
import { labCoinsRemainingDetailed } from 'thetowersdk/mechanics'

const report = labCoinsRemainingDetailed(() => 0, { basis: 'current-catalog' })
report.coins // Includes the four primary-module lab ladders.
report.omittedLabs // Cost exclusions with identity, cost and reason.
report.coverageGaps // Cost inclusion does not imply benefit support.
```

`ep-port-baseline` preserves the dated port population for regression comparison;
it is not an accuracy claim about the current workbook. Golden Tower's optional
`vaultPct` is a fraction (`0.05` means +5%) and scales the whole bonus. The current
sheet scales only the module substat, so base 5, no substat and 5% Vault produce 5
there and approximately 5.25 in the SDK. The disagreement remains explicit.
