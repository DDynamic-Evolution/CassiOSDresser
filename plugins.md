# Plugins

Open **Plugins** from the owner menu. Each installed `app.Name.lsl` supplies its own controls. The **Apps** update includes the following six scripts.

| Plugin | How to use it |
|---|---|
| **BodyScan** | Choose an avatar from the region list. The report lists visible attachments and creator information available to the script. |
| **Hoverheight** | Enable automatic height changes and tune two offsets. See the [height example](hoverheight.md). |
| **OutfitCheck** | Select **Check viewer** to query the current outfit or **Check cached** to inspect the matching saved folder list. Both are read-only. |
| **Randomizer** | Choose **Randomize** for one outfit, **Set Time** for an interval in seconds or **Stop** to end automatic changes. It uses matching saved pages when available and can query the viewer. |
| **RedressTimer** | Set the check interval in seconds and distance in metres, then choose **On**. After undressing, the app checks for nearby avatars and requests redress when nobody is detected in range. |
| **Snatcher** | **Bumper on** lets avatar collisions trigger a random clothing change. Use **Bumper off** to stop. Enable it only when you want that behavior. |

## Diagnose an outfit

Load the look and run **OutfitCheck → Check viewer**. Read the owner chat for duplicate layers, unsupported names, missing steps or malformed height values. The report displays up to 20 warnings and counts any further warnings. If you have renamed a folder, reload the outfit before comparing with **Check cached**.

## Manage extra scripts

**Options → RemPlugin** deletes the selected script. The Apps update can reinstall packaged apps, including ones you removed. A script that was present but stopped retains that state during replacement.

[app.Announce.lsl](app.Announce.lsl) is an optional example outside the package. When enabled it announces outfit changes in local chat. Its template accepts `{avatar}` and `{outfit}`. Review the text and audience before enabling it. For your own extension, see [creator notes](api.md).

---

[Manual home](README.md) · [Troubleshooting](faq.md)
