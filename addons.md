# Addons and AvAddons

Use the main menu to open a category, then select an item. Green means worn and red means available. Keep category and item names short and free of spaces.

| Menu | Example under `#RLV/~undressify/` | How it behaves |
|---|---|---|
| **Addons** | `addon/Tools/Camera` | Shared between avatars. Choose the item to toggle it independently. |
| **AvAddons** | `av_addons/Luna/Hair/Short_d` | Available for Luna. Choosing an unworn item removes the current items in its category before attaching the new one. |

For a choice between hairstyles, place `Short_d` and `Long` in the same category. To wear hair and glasses together, use separate categories. An avatar change clears avatar-specific accessories. The Dresser scans the new avatar's categories and attaches item folders ending in `_d`. Use one default per category to avoid attaching multiple alternatives.

General add-ons are selected manually. A star in a category name hides that category from guest menus. Use the separate category permissions under [Access](access.md) to control guest use.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
