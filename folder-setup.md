# Folder setup

Start in the viewer's shared `#RLV` inventory folder. The Dresser sends commands relative to that folder. Keep the Dresser and anything you must always wear outside its managed tree.

```text
#RLV
└── ~undressify
    ├── av
    │   └── Luna
    ├── of_Luna
    │   ├── City_d
    │   │   ├── top_1
    │   │   ├── top_2
    │   │   ├── top_3
    │   │   ├── jeans_1
    │   │   ├── boots_1
    │   │   └── base_0_0.100_0.005
    │   └── Weekend
    │       └── dress_1
    ├── of
    │   └── SharedLook
    │       └── jacket_1
    ├── addon
    │   └── Tools
    │       └── Camera
    └── av_addons
        └── Luna
            └── Hair
                ├── Short_d
                └── Long
```

Every line above is a folder. Put the items for your base appearance directly in `av/Luna`. Put each garment or linked set inside its own layer folder. A single linked attachment acts as one item. For independent choices, use separate wearables.

## Which outfit folder is active?

| Options → AVspecific | Value in `.conf` | Where the Dresser looks |
|---|---|---|
| On, the supplied default | `avspec=1` | `of_Luna` when the avatar folder is `Luna` |
| Off | `avspec=0` | `of` for every avatar |

Match the avatar folder name exactly. For another avatar named `Rex`, create `av/Rex` and `of_Rex`. Switching the option changes the search path. Move or copy your outfit folders yourself. The current loader still targets `of_<avatar>` when detaching the previous outfit, so check for leftover items after switching shared outfits.

## Names that work reliably

- Use short names without spaces. Avoid commas, slashes, vertical bars and tildes in names the Dresser parses. Use a hyphen to join words.
- Reserve underscores in clothing folders for the layer and optional height fields. Use `blue-jacket_1`. Keep the same item name across its layers.
- A `*` anywhere in an avatar or outfit name hides it from guest lists. This is a menu filter. It does not hide individual clothing entries in a loaded outfit.
- The owner can mark one outfit per avatar as the default with the suffix `_d`. Open **Outfits** as owner after creating or renaming it. The scan records the matching folder for later avatar loads. Avoid multiple defaults.
- `defoutfit=1` requests the recorded default on avatar load. `defpublic=0` hides the default in guest outfit lists. A guest allowed to load an avatar may still trigger automatic dressing.

For the minimal setup, only `av/Luna` and `of_Luna/City_d/top_1` need contents. Add the other folders as you need them. See [layers](looks.md), [height values](hoverheight.md) and [accessories](addons.md).

---

[Manual home](README.md) · [Troubleshooting](faq.md)
