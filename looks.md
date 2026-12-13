# Clothing and saved looks

## Choose a look

**Avatars** loads a base appearance. **Outfits** reads the active outfit folder again each time you open it. **Clothing** and **Redress** appear when an outfit is selected. Wait for the viewer to finish dressing before starting another change.

Avatars, outfits and clothing show up to eight entries per page. Use **<<<** and **>>>** to browse. Choose the number next to the entry, even when two shortened names look alike. The Dresser uses the full stored name. **Default** can appear separately on page one.

## Change a single item

| Folder | When worn |
|---|---|
| `top_1` | Starting item, also restored by **Dress** |
| `top_2` | Optional replacement after the first **Undress** |
| `top_3` | Optional final replacement after the second **Undress** |
| `base_0` | Worn with the outfit, omitted from the clothing buttons |

For three steps, supply all three numbered folders. With only `top_1`, **Undress** removes it. With `top_1` and `top_2`, the second is the final state. A layer replaces the preceding one. Put everything required for that state inside its folder.

In the standard menu, choose the item and an available action. **Back** returns to the clothing list. **Legacy Menu** cycles through the states on each click. The menu remembers the page while you work on one outfit and returns to page one after a look change.

**Naked** selects layer 3 where available, otherwise layer 2, otherwise removes the item. Layer 0 stays on. **Redress** reloads the current outfit. Use [OutfitCheck](plugins.md) if the expected transitions are missing.

## Favorites

1. Load both an avatar and an outfit. Open **Favorites → Save current look**.
2. Enter a label within 60 seconds. A hyphen uses the avatar and outfit names. Saving the same pair in the same folder mode updates its label.
3. Browse six entries per page. Select a number to inspect the saved names, then choose **Load**, **Remove** or **Back**. **Remove** deletes only the saved reference.

Favorites belong to the owner and live in the Dresser's Linkset Data. They reference folders and the original **AVspecific** setting. They do not store copies of items or the individual layer states. After a folder rename, save the look again.

## Previous look

Once a previous combination exists, choose **Previous look** in the owner menu. After a successful switch, the same button can take you back again. Restore the original **AVspecific** setting if prompted.

History records a look after the viewer has returned the folder list and the Dresser has sent wear commands. It cannot confirm every attachment. If a load fails before that point, the button can recover the last recorded look.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
