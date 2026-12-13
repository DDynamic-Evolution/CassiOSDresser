# Troubleshooting

## The Dresser shows commands beginning with @ or never opens

Check that the Dresser is worn and RLV or RLVa is enabled. Reattach after the viewer setting takes effect. Verify that `core.main.lsl`, `core.dialog.lsl` and `core.api.lsl` are running together. The chat listeners start after the viewer replies. Try `/77 menu`.

## Avatars or outfits are missing

Check [the exact paths](folder-setup.md). With **AVspecific** enabled, `av/Luna` uses `of_Luna`. Select the avatar first, open **Outfits** as owner and check a populated outfit. If a visitor sees fewer entries, inspect the category permissions, stars and default visibility.

## Clothing is missing or a button seems stale

Choose an outfit containing at least one `name_1` folder. Reopen **Clothing** after a change. The Dresser discards outdated selections when the underlying look changes. Run **Plugins → OutfitCheck → Check viewer**. If clothing is linked into one wearable, separate control requires separately wearable items.

## The Dresser comes off with the outfit

Move it outside `#RLV/~undressify`. Check that the Dresser is absent from the managed avatar, accessory and outfit folders. Reattach it from a separate location.

## A saved look will not load

Restore the **AVspecific** mode used when saving. Check both folder names. If a folder moved, load the updated look manually and save it again. [Previous look](looks.md) also uses its original folder mode.

## Guests cannot open the menu

Check **Access → Refresh**, the block list, active group, distance and seating. Check account age and **PGSafe** before changing permissions. A visitor who can open Clothing but cannot choose outfits may need **OutfitsAccess**. See [Access](access.md).

## The script reports Stack-Heap Collision

Note the exact script name and last action. Check that the core scripts are compiled as Mono, particularly `core.main.lsl`, `core.main1.lsl`, `core.inventory.lsl` and `core.api.lsl`. Restart the affected script and retry with a small outfit. If the error repeats, record the folder count and [memory readings](tips.md). A reset of the configuration reader can reapply card values.

## The update stops after Start

Read the [status table](updater.md). **Dresser ready** and **Looking for an armed Cassiopaia Dresser nearby** precede the receiver reply. If **No Dresser response** follows, check the two update scripts, range and owner. If **Check update package** follows, inspect the package contents. Renaming the object will not fix either condition.

## Language or sound settings are missing

Verify the exact notecard names. Select the language again and wait for loading to finish. For sound and animation settings, check that the [configuration](config.md) loaded, then verify the matching base name and the referenced assets.

---

[Manual home](README.md) · [Practical tips](tips.md)
