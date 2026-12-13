# Installation and effects

If you already have a working Dresser, go to [your first look](README.md) or [install an update](updater.md).

## Assemble the wearable from source

1. Use a single prim for the runtime inventory. Add all 16 `core.*.lsl` scripts from the project root and the [apps](plugins.md) you want to use. Keep the filenames intact and compile as **Mono**.
2. Add the [.conf notecard](config.md) and the desired language notecards. The complete set is `lang.en`, `lang.de`, `lang.es`, `lang.fr` and `lang.pt`. Use these exact names without an extra file extension.
3. Add any [animation and sound assets](sounds-animations.md) referenced by name. Add a copyable placeholder notecard named `delete` if you intend to use **Installer**.
4. For updates, place [receiver.lsl](../updater/receiver.lsl) in this same prim and leave it running. The update package is a separate object.
5. Start the supporting scripts before `core.main.lsl`. Enable RLV or RLVa, wear the Dresser, grant animation permission if you use it, and wait for initialization. Open **Language** and choose a card. Check **Access** before inviting anyone.

## Options → Installer

The installer checks for a viewer response and offers these folders using the placeholder card.

```text
#RLV/~undressify
#RLV/~undressify/av
#RLV/~undressify/of
#RLV/~undressify/addon
#RLV/~undressify/av_addons
```

Accept the offers and inspect their locations. Arrange them manually if necessary. Remove the placeholder copies from the new folders. Keep the original in the prim for later use. The installer message mentions `deleteme`, but the script reads `delete`.

Create avatar folders, avatar-specific outfit roots such as `of_Luna`, and all contents yourself. The [example tree](folder-setup.md) shows where each item belongs.

## Options → Effects

An effect is an optional script named `effect.Name.lsl` in the Dresser prim. Choosing a name stops the other effects, starts the selected script and resets it. **Deactivate** stops effect scripts. The standard package includes no effect scripts. A folder named `effects` in your avatar inventory will not add an entry here.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
