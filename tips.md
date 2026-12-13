# Practical tips

## Build a reusable outfit

Start with one item, for example `jacket_1`. Open the outfit, try **Undress** and **Dress**, then add `jacket_2` and `jacket_3` as needed. Place items that should remain worn in a separate `_0` folder. Keep frequently reused accessories in [Addons](addons.md).

## Read the owner menu

| Reading | Meaning |
|---|---|
| **Main free** | Free memory reported by the main script when the dialog was built |
| **Main1 free (last)** | Last reported value from the avatar and outfit loader |
| **Inventory free (last)** | Last reported value from the script that prepares menu pages |
| **Linkset Data free** | Remaining shared storage for settings, cached pages, favorites and other data |
| **Main used/limit** | Main script usage and its own configured limit |

Values are shown in KB. The two last-reported entries may be absent until those scripts report. A reading taken between actions can miss a short-lived memory peak.

## Keep lists manageable

The Dresser saves avatar, outfit and clothing lists in Linkset Data in pages of up to eight entries. Paging reduces how many names the menu has to keep at once. The initial viewer reply can still be long. If the last entries are missing, shorten folder names or split a large wardrobe among avatar-specific folders. Extra category folders directly under an outfit root will be interpreted as outfits.

Open **Outfits** again after editing the inventory so the menu and Randomizer can use refreshed pages. When the menu warns about slow region performance, wait for the pending request before choosing another look.

## Before maintenance

Keep a copy of the Dresser and your own `.conf`, animation assets and edited translations. Record the current **AVspecific** mode and guest settings. After maintenance, try one familiar look and inspect **Access** before letting a guest use the device.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
