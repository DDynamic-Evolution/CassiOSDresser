# Cassiopaia Dresser | Quick Setup
CassiOS 1.0 · Second Life

Set up one avatar, one outfit and a favorite. This guide assumes your Dresser already contains its scripts. The steps use the English menu labels.

## 1. Wear the Dresser

Save your current look in your viewer. Enable RLV or RLVa and restart the viewer if prompted. Wear the Dresser from a folder outside `#RLV/~undressify` so it stays attached when you change looks.

Touch the Dresser or type `/77 menu` in local chat. Choose **Language** if needed. Keep **Access → Locked** while you set up. Check that **Options → AVspecific** is on for this example.

## 2. Create the folders

In your viewer inventory, create any missing folders shown below. Every line represents a folder. The two branches **av** and **of_Luna** sit side by side.

```text
#RLV
└── ~undressify
    ├── av
    │   └── Luna
    └── of_Luna
        └── City_d
            ├── jacket_1
            ├── top_1
            └── jeans_1
```

- **Luna** holds your base avatar, such as your body, head, skin and hair.
- **City_d** is your outfit. Put the jacket inside **jacket_1**, the shirt inside **top_1** and the jeans inside **jeans_1**. The Dresser can change each item separately.
- **_1** marks what you wear first. **_d** marks the default outfit for this avatar.

You can replace Luna with your own folder name. If you use Rex, name the matching outfit folder **of_Rex**. Avoid spaces in folder names.

## 3. Load your look

1. Open **Avatars** and press the number beside **Luna**. Wait for the base avatar to load.
2. If the outfit list does not open automatically, choose **Outfits**. The first time you open it as owner, the Dresser learns which outfit is marked as default.
3. Choose **City_d** or **Default**. Wait until you can see all three garments.

## 4. Try the jacket and save the look

Open **Clothing**, select **jacket** and choose **Undress**. Your shirt and jeans should stay on. Select **jacket** again and choose **Dress**. Use **Redress** to restore the full outfit.

Choose **Favorites → Save current look**. Enter a label or type a single hyphen `-` to use the avatar and outfit names. To wear it again, open **Favorites**, select its number and choose **Load**.

## If you get stuck

- **No menu** — Check that you are wearing the Dresser and that RLV or RLVa is active.
- **No outfits** — Check that **of_Luna** is beside **av** and that **AVspecific** is on.
- **Missing clothing** — Check the `_1` endings and run **Plugins → OutfitCheck → Check viewer**.

Before granting guest access, review the prefilled UUIDs under **Access → Show lists**.

[Full manual](README.md) · [More folder examples](folder-setup.md) · [Troubleshooting](faq.md)
