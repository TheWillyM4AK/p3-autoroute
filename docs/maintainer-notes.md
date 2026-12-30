# Maintaining the route editor

These notes collect observations from June and November 2026, checked against
the editor sources on 30 December 2026. The Python editor is the port of the
Godot project. The separate `p3-autotrade` experiment explored sizing trades
from live supply and demand. Its proposed integration was never a prerequisite
for editing routes. The editor already has a [route codec](../p3autoroute/rou.py)
and a [compression module](../p3autoroute/compressor.py).

## Testing the right build

- Set `P3AUTOROUTE_DATA` to a disposable directory **before** constructing
  `Api` in a test. Opening a route folder persists `last_folder`.
  [The API tests](../tests/test_server.py) demonstrate isolation. Keep test
  presets, difficulty and settings out of the desktop profile.
- A static copy of the HTML can draw the shell but cannot answer API calls.
  Run `python -m p3autoroute --web --no-browser` from the intended checkout.
  The default port is 8765. If another checkout owns it, use a different
  `--port`. Compare the served `/app.js` with the edited file and check that
  the page's POST to `/api/meta` succeeds. Restart the test instance after
  Python changes and verify that the browser loaded the new script.
- Check the affected controls, DOM and requests. An earlier preview froze
  during captures. A fresh preview and checking the selected tab and visible
  rows gave repeatable results. A successful desktop call can still fail in
  web mode if its method is missing from `PUBLIC_METHODS` in
  [api.py](../p3autoroute/api.py).

## Price discrepancies

1. Compare the same town, good, date, side of the trade, difficulty and
   quantity. [Base prices](../p3autoroute/pricing.py) are gold per internal
   unit. Multiply by [the good's size](../p3autoroute/goods.py) for gold per
   load. Iron Goods uses 200, bundles use 2,000 and weapons use 10.
2. The price curve has four breakpoints. A purchase reduces stock and a sale
   increases it. Price each part crossing a breakpoint on its own interval.
   The midpoint works within a linear interval. See the reference cases in
   [test_pricing.py](../tests/test_pricing.py). If buying agrees but selling
   to an almost empty town does not, check the saved difficulty. The first
   selling interval starts at 2.2, 2.0 or 1.8 times base.
3. Use stock divided by weekly consumption for supply in weeks. Daily demand
   includes households and businesses. The nominal first two thresholds are
   7 and 21 days times (daily demand + 1), with exceptions for crises,
   minimum stocks and additive bonuses. Timber, Iron Goods, Pitch, Hemp and
   Bricks are especially sensitive. In the June comparison of Rostock and
   Luebeck, Iron Goods added 2,000 and 4,000 internal units. The same bonus
   buys more weeks in a smaller town. Grain and seasonal Wine can also move
   the crossing point. Prefer observed thresholds to estimating the higher
   breakpoints from production.
4. For a live reference at N weeks, [prices.py](../p3autoroute/prices.py)
   evaluates each town at its own rounded target stock and takes the median
   of eligible values. Skip unavailable purchases. Extrapolating from towns
   with hundreds of weeks of bricks produced a spurious three-week quote.
   Base is already defined by the curve. A second “live base” adds no useful
   decision. In a new table, show how each column changes a trade decision.
   Stop periodic refreshes when the view closes.

The June community review used *Trade Prices*, *Trade Routes* and
*Production Costs* on the Patrician III wiki, Steam guides 275838607 and
576894059, and the P3Modding book's `towns/ware-prices` examples. Community
targets are heuristics. Compare absolute profit per hold space and likely
volume. A high margin on a bundle can lose to a small margin on ten barrels.
For recurring surplus, review the purchase limit before raising sale volume.
Two weeks of supply was a useful satisfaction benchmark in the comparison.
The economic model and the selected town determine the actual quote.

## Production and costs

[The production map](../p3autoroute/production.py) includes primary and
roughly 75% secondary production, plus import hubs for goods such as spices.
Luebeck grain is a useful secondary-producer check. A full warehouse can
suppress output. Take the maximum across distinct game days before removing
a producer. Repeated samples while paused count as one observation.

The seasonal cost marks in `PRODUCTION_COST` estimate gold per load at full
employment. For an estimate with different input prices, divide weekly
wages, land tax and total input purchases by weekly output. The historical
community labour column already included the 280 gold weekly land charge
per building. Avoid counting it twice. At lower employment the fixed cost
per load rises. Transport, storage and construction are separate expenses.

The June worksheet used the following approximate weekly batches at full
output. They explain the estimates and are independent of the market price
curve. Winter affects grain, hemp, honey and wine. Missing costs stay unknown.

| Output in loads | Inputs in loads |
| --- | --- |
| 21 cloth | 2.1 wool |
| 21 iron goods | 2.1 pig iron and 2.1 timber |
| 14 pottery | 1.4 timber |
| 7 bricks | 3.5 timber |
| 35 salt | 3.5 timber |
| 7 pitch | 0.7 timber |
| 49 beer | 1.23 grain and 0.49 timber |
| 1.75 meat and 7 leather | 5 salt and 0.1 timber |
| 7 skins | 0.35 iron goods and 0.035 hemp |
| 7 fish | 14 salt and 0.7 hemp |

## Routes and saves

- The November reading of P3Modding book proposal #3 and p3-lib proposal #15
  suggests two passes per stop. Selling and depositing free space first.
  Buying and withdrawing then compete for space and cash in rule order.
  Treat quantities as caps. Test with limited cash or hold space to distinguish
  this model from a single interleaved pass. The proposals were provisional.
- The reader masks the action byte with `0x0B`. A reported first-stop flag
  `0x04` is lost on write. Its relationship to notifications remains a
  hypothesis. An editor-written route cannot settle this. Compare a genuine
  game-written sample before promising preservation. The editor's town table
  covers the standard 24 towns. Founded settlements require separate checks.
- Campaign saves pair `.pat` and `.pst` in `Save/Kam`, with single games
  under `Save/Ein`. The observed files start with a little-endian 32-bit
  uncompressed length followed by a related LZ77 stream. Large references
  exposed the route decoder's short mask table and 13-bit mask discrepancy.
  Keep any save decoder separate and preserve the route compatibility tests.
  Decompressed saves use field serialization. Live structure offsets do not
  describe the on-disk layout.

## Regression cases for the read-only views

- **Captains.** The November [implementation](../p3autoroute/captains.py)
  supersedes the earlier single-record guess. Walk the town chain, skip
  pirates and check employment, including the player's recently dismissed
  captain. The head alone produced false positives. Compare a known empty
  tavern as well as an occupied one on the same game day. Raw skills 150 and
  250 display as 3 and 5, confirming a divisor of 50. The
  [fixture tests](../tests/test_captains.py) run without the game.
- **Ships.** [ships.py](../p3autoroute/ships.py) obtains the player at
  runtime. For hold units divide capacity by 200. A 30,000-unit ship showed
  150 in game. An earlier fixed reserve wrongly removed 50 barrels. Avoid
  applying a second equipment deduction. The unarmed check alone did not
  measure the effect of mounting a weapon.
- **Cargo and time.** Average purchase prices are per internal unit and can
  outlive the cargo. Show only positive quantities. The game supplies total
  payload cost separately, so rounded line totals may differ. A positive
  arrival delta divided by 256 gives days remaining, even while leaving port.
  The calendar month is zero-based and the day is one-based. At high game
  speed, differences between samples show net movement and may miss trades.

## Windows release checklist

The v0.x tags belong to the Godot editor. The Python line starts at v1.0.0.
Check the current fork and its tags before choosing a version. The upstream
project and the Python fork have different release histories.

1. Verify the intended commit and run the [test suite](../README.md#tests).
2. Build with `pyinstaller p3autoroute.spec`. The [spec](../p3autoroute.spec)
   produces a directory. Keep the executable and its supporting files together.
3. Test the packaged GUI with an isolated data directory. Verify that the
   window and assets load, then close only the test instance. The absence
   of an immediate crash is a weaker check.
4. Zip the entire `dist/p3-autoroute` directory as
   `p3-autoroute-v<VERSION>-win64.zip` and check its contents. For an approved
   release, verify the fork, tag, draft and prerelease flags, and uploaded
   asset. Keep the release notes with the version they describe.
