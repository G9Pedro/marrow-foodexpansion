# Food Expansion (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Food Expansion in the game](./docs/cover.webp)

![cake](./docs/cake.webp)

![stacks](./docs/stacks.webp)
<!-- /pictures -->

Unofficial Marrow port of [Food Expansion: Reimagined](https://github.com/raulsmartin/Food-Expansion) by raulsmartin, after the original by lellson (MIT), for Minecraft `26.4.1` and Marrow `0.3.18`.

Not made by, endorsed by, or affiliated with the upstream authors or Mojang Studios.

## What this mod does

More than thirty new foods: bacon and eggs, soups and stews, sweets, and raw and cooked meat from horses, wolves, ocelots, parrots, llamas, polar bears, bats and squid. There is a chocolate cake to place and eat, a lollipop that also hits, and two fruits that fill or empty the food bar at once (their recipes are off by default, as upstream). Mushroom stew, rabbit stew, beetroot soup and the mod's soups stack to 64.

Every recipe and every mob drop can be turned off in the settings, and the list of items that stack can be changed.

## Install

In the Marrow launcher, or `marrow add foodexpansion`.

## Status

Its in-game test, [`tests/e2e/foodexpansion.json`](./tests/e2e/foodexpansion.json), passes in the real Minecraft 26.4.1.

Tried in a running 26.4.1 game on Windows: the items, eating, the cake, both fruits, stacked soups and the horse drop.

## Better than the original

- **Eating a Golden Feast from a stack does not copy it.** Upstream's eat handler (`FoodExpansion.java`, `onLivingEntityUseItem`) adds the rest of the stack to the inventory a second time for a listed item that is not a soup. The Golden Feast is one.
- **Players who join a server get its stack list.** Marrow sends the changed stack sizes to them.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
