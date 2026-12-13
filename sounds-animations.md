# Sounds, animations and expressions

Open **Options** to toggle **Animations** and **Sound** independently. Set **SoundRadius** in metres. Put animations and any sounds referenced by name in the Dresser prim. Sound settings also accept asset UUIDs.

## Match a garment to a trigger

For `jacket_1`, add `jacket` to the comma-separated `Lupper` list in [.conf](config.md). Use the base item name without the layer suffix. Keep the other entries you still need.

| Trigger list | Dress | Undress | Undress sound | Expression |
|---|---|---|---|---|
| `Lupper` | `a_dressupper` | `a_undressupper` | `Supperundress` | `e_upper` |
| `Llower` | `a_dresslower` | `a_undresslower` | `Slowerundress` | `e_lower` |
| `Lfeet` | `a_dressfeet` | `a_dressfeet` | `Sfeetundress` | `e_feet` |
| `Lhat` | `a_dresshat` | `a_undresshat` | `Sundresshat` | `e_hat` |
| `Larm` | `a_dressarm` | `a_undressarm` | `Sundressarm` | `e_arms` |

The foot action currently plays `a_dressfeet` in both directions. The loader reads `a_undressfeet`, but changing it alone has no effect on that action. Foot playback is suppressed while sitting, walking or running. Guest-triggered upper and lower undressing use `a_cupper` and `a_clower`.

For redressing, the script reads `a_redress` and `Sredress`. To customize the animation, use `a_redress=redress` with the desired inventory name on the right. The sample card's `redress=` line does not override the animation variable.

## Optional expression HUD

Enable `expressions=1` and set `expressionChan=11` to match a compatible HUD. The script sends the configured expression text to the owner's attachments. The sample `exChat` entry does not change this channel. Set `expressions=0` if unused.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
