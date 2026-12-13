# Updating Cassiopaia Dresser

The Dresser receives the update. A second object holds the files. Both objects must belong to the same avatar, in the same region and within **12 metres** of each other. The package object can have any name. The update dialogs and status text always use English.

## Install a package

1. Wear the Dresser. Open **Options → Update** and choose the area you want. Wait for **Dresser ready**. Selecting Update again while active cancels the session.
2. Within **90 seconds**, touch the nearby package and select **Start**. The first chat message confirms that the package is searching.
3. In the **Dresser** dialog, check the package name, selection, file count and any included animations. Choose **Install update** within **60 seconds**, or **Cancel** to leave the files unchanged.
4. Watch the cyan text and particle stream. Keep both objects in place and leave their inventories alone until the completion message. To stop a running package, touch it and choose **Abort**. **Close** only dismisses the package dialog.
5. Check the updated menu or app. After **Languages** or **All**, the Dresser requests a reload of the saved language. Choose **Language** manually if no language is saved.

## Choose a scope

| Button | Files transferred |
|---|---|
| **Core** | All 16 core scripts, ending with `core.main.lsl` |
| **Apps** | All six [standard apps](plugins.md) |
| **Languages** | `lang.en`, `lang.de`, `lang.es`, `lang.fr` and `lang.pt` |
| **Animations** | At least one supported animation present in the package |
| **All** | 27 required files plus any supported animations in the package |

Each run sends the entire selected scope, including matching filenames. The receiver checks the exact name and inventory type. Scripts also require an inventory change and the expected running state. These checks do not compare versions or contents.

**Back up custom language cards and animations first.** Each matching card or animation is deleted immediately before copying its replacement. An interrupted transfer can leave that file missing. Completed replacements remain in place. Correct the cause and repeat the same scope. There is no automatic rollback.

The package excludes `.conf`, sounds, custom plugins, effect scripts, the receiver and the updater itself. It does not replace the wearer's RLV folders or saved favorites.

## Read the cyan display

| Display | What to do |
|---|---|
| **Ready** | Choose an update area on the Dresser before starting the package. |
| **Searching for Dresser...** | Wait up to 20 seconds for a valid receiver reply. |
| **No Dresser response** | Check owner, region, distance and the receiver's running state. Verify both scripts use `HELLO3`. Re-arm the Dresser and start again. |
| **Dresser found - checking package** | The receiver has replied. The package checks its files. |
| **Check update package** | Read owner chat for the first failing file. Check exact spelling, type, copy rights and stopped script state. |
| **Waiting for confirmation on Dresser** | Look for the Dresser dialog. **No installation confirmation** means the package received no start approval in time. |
| **Updating 7 / 16** | The number is the current item. Its name appears below. Cyan particles travel to the receiver during transfer. |
| **Transfer timed out** or **Transfer stopped** | Inspect the named file, owner chat, target permissions and distance. Keep the receiver running. |
| **Update complete** | The selected entries passed the receiver checks. |

After completion, cancellation or an error the package returns to **Ready** after about ten seconds. If both chat messages appear but there is no confirmation, the two menus have started. Those messages alone do not establish that the receiver replied.

## Build or maintain the two objects

**Dresser prim.** Keep [receiver.lsl](../updater/receiver.lsl) running in the same prim as `core.options.lsl` and `core.main.lsl`. Use the exact script name `receiver.lsl`. The prim must be editable and unlocked. Leave the receiver installed between updates.

**Package prim.** Place [updater.lsl](../updater/updater.lsl) and all files for the intended scope in the same prim. Run only `updater.lsl`. Compile the payload scripts as Mono and stop them in the package. Items need copy permission. When installing, existing scripts retain their running state and newly added scripts start running. The object can use the [Cyan mesh](../updater/Cassiopaia_Cyan_Upload.md).

Both update scripts use `HELLO3`. Replace them manually as a matching pair when the protocol changes. Only scopes containing scripts open temporary remote script access. It closes on completion, cancellation or timeout. Leave `format.lsl` and `preformat.lsl` out of both objects.

**Core inventory** (exact script names)

```text
core.addons.lsl      core.avaddons.lsl    core.access.lsl     core.api.lsl
core.dialog.lsl      core.extender.lsl    core.extender2.lsl  core.extender3.lsl
core.favorites.lsl   core.installer.lsl   core.inventory.lsl  core.lang.lsl
core.main1.lsl       core.options.lsl     core.safesitter.lsl core.main.lsl
```

**App inventory** (exact script names)

```text
app.BodyScan.lsl    app.Hoverheight.lsl   app.OutfitCheck.lsl
app.Randomizer.lsl  app.RedressTimer.lsl  app.Snatcher.lsl
```

**Supported animation names**

```text
upper lower undressfet undressfeet undresshat undressarm
dressjacket dresspanties dressfeet dresshat dressarm cupper clower redress
```

Both spellings of the foot animation are accepted. [Playback settings](sounds-animations.md) determine what the Dresser actually plays.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
