# The .conf notecard

Keep one notecard named exactly `.conf` in the Dresser prim. Save a copy before editing. The [supplied card](../.conf) contains real UUID entries in several lists. Review those values before installation. **Locked** is the default guest mode.

Use one `key=value` per line. Spelling and capitalization matter. Blank lines and lines beginning with `#` are ignored. Use `1` for on, `0` for off and a decimal point for fractions. Replace existing lines instead of appending duplicate settings.

## Start with owner-only access

```ini
accessmode=locked
accesswhitelist=
accessblacklist=
api=0
```

This example clears both guest lists and disables API-controlled changes. Preserve any entries you want to keep. Save the notecard, wait for **Config loaded** and check **Access → Show lists**. A normal configuration reload can replace menu choices and lists. The remote updater leaves the card in place and preserves saved configuration values when the configuration script starts in update mode.

The configuration reader checks the asset key of `.conf`. If the card cannot be read, use a full-permission copy that you own. Language cards and update payloads use separate name and type checks.

## Settings in the supplied card

| Keys and supplied values | Purpose |
|---|---|
| `avspec=1` | Use avatar-specific outfit folders. |
| `defoutfit=1`, `defpublic=0` | Load a known default with the avatar and hide it in guest outfit lists. |
| `timeout=30` | Delay in seconds in the guest avatar-load path after requesting the recorded default. This is separate from updater and session timers. |
| `legacymenu=0`, `nakedbtn=1` | Show clothing actions and the owner's Naked button. |
| `accessmode=locked` | Choose `locked`, `list`, `friends` or `group`. Group mode captures the active Dresser group. |
| `accesswhitelist`, `accessblacklist` | Comma-separated avatar UUIDs. See [Access](access.md). |
| `a_outfits=1`, `a_avatars=0`, `addons=0`, `av_addons=0` | Category permissions for eligible guests. |
| `distance=10`, `sittersonly=0` | Guest distance in metres and optional requirement to sit on the same object. |
| `agecheck=1`, `age=1` | Minimum Second Life account age in days. |
| `api=1` | Enables object-controlled changes subject to [API rules](api.md). |
| `sounds=1`, `soundradius=5`, `animations=1` | Sound, radius in metres and animation playback. |
| `Lupper`, `Llower`, `Lfeet`, `Lhat`, `Larm` | Comma-separated clothing names used for [feedback](sounds-animations.md). |
| `hhExclude` | Exclusions for [Hoverheight](hoverheight.md). |
| `blacklistobjects`, `blacklistcreators`, `blacklistusers`, `whitelist` | Separate [SafeSitter](safesitter.md) rules. |

## Which settings actually take effect?

The reader can store extra keys in Linkset Data even when no installed script uses them. In particular, use the Hoverheight plugin controls and folder suffixes for height. The supplied `hoverheight` and `defaulthoverheight` entries do not set those controls. The six packaged apps do not use `emergencylist`. For the redress animation and expression channel use `a_redress` and `expressionChan` as described in [Sounds and animations](sounds-animations.md).

Avoid adding arbitrary keys to the card. They share storage with the Dresser's runtime data.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
