# Parity with upstream

Upstream: https://github.com/raulsmartin/Food-Expansion, commit `da0d9d6e090f7ee82aca94afd8f35434d9dd1b1c` (Forge, 1.20), moved to 26.4.1.

| Upstream | Here |
|---|---|
| 40 items and the chocolate cake, with their hunger, saturation and effects | same |
| Bacon eaten quickly, jelly slowly, soups give the bowl back | same |
| Nether Wart Stew sets on fire for 5 seconds and removes effects that do not help | same |
| Forbidden and Starving Fruit work on right click | same, once per click, not for dead players; the burp is heard where the player stands |
| Lollipop: 3 attack damage, 1.6 attack speed | same |
| Chocolate cake: seven slices of 4 hunger and 2.4 saturation | same, comparator as vanilla cake |
| Meat from eight kinds of animals, cooked when burning, none from babies | same, added to their loot, so the `doMobLoot` rule applies |
| 61 recipes, each with a setting; the two fruits off | same; `disableRecipeCarrotSeedSoup` and `disableRoastedSeed` are named `...SeedsSoup` and `...Seeds`, because Marrow skips a recipe whose setting has the word "seed" |
| Stack list | same; a changed list applies to stacks made afterwards. The mod's soups stack from registration; an item added and then taken off the list keeps 64 until a restart |
| Meat can be fed to wolves | same, by the `minecraft:meat` tag |

## Better than the original

| Change | Proof |
|---|---|
| A stacked Golden Feast is not copied by eating it | it gives no bowl and no code of the mod touches the stack; not covered by a test |
| The stack list reaches joining clients | Marrow's `item_set_default_components`; not covered by a test |
