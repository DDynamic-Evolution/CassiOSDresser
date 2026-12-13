# Owner chat and creator API

Wait for the Dresser to receive its RLV version reply. The main script then enables the listeners in `core.api.lsl`. Use the spelling and lower-case commands below.

## Owner chat on channel 77

| Type in local chat | Result |
|---|---|
| `/77 menu` | Open the main menu |
| `/77 reload` | Redress the current outfit |
| `/77 naked` | Request the final clothing states |
| `/77 addon~Tools~Camera` | Toggle the general add-on at `addon/Tools/Camera` |

The listener checks the sender's owner. Use the main menu for avatar-specific accessories. Additional messages can be forwarded to extension scripts. Menu names such as `/77 outfits` are not built-in shortcuts.

## Object requests on 5100

Send to the worn Dresser's prim key. The Dresser resolves the sender's owner. Guest requests require `api=1` and are subject to [access](access.md), category permissions and session checks. The Dresser can hold one pending command per actor while checking access. Wait for the result before sending another one. Owner menu and query commands remain available with `api=0`.

| Message | Result |
|---|---|
| `menu`, `clothing`, `avatars`, `outfits` | Open the corresponding menu for the actor |
| `addons`, `avaddons` | Open the shared or avatar-specific accessories menu |
| `options`, `plugins` | Open owner controls |
| `callav`, `callof` | Owner queries for the selected avatar or outfit |
| `avatar~Luna` | Load a base avatar with object changes enabled |
| `outfit~Weekend` | Load an outfit with `api=1` and `defoutfit=0` |
| `reload`, `naked` | Redress or request the final layers with `api=1` |
| `ping` | Request a direct status reply. A guest needs an existing session and enabled API. |

Guest requests cannot load names containing `*`. The `update` command is ignored. Use the [dedicated updater](updater.md).

## Responses on 5200

A ping returns `ownerUUID|avatar|outfit|username|position` to the requesting sender. Avatar and outfit notices use `avatar|Luna` and `outfit|Weekend`. The core also emits `redress` and `naked`. Some status messages use local chat on this channel and can be heard by nearby scripts. They are reports of a selection or request, not proof of a completed attachment.

### Example for an owner-operated test object

Put this script in a separate object owned by the wearer. Touch it to query the owner's attachments. Filter incoming replies by owner and message shape. If you have more than one Dresser, use the specific target prim key instead of the owner key.

```lsl
default
{
    state_entry()
    {
        llListen(5200, "", NULL_KEY, "");
    }

    touch_start(integer count)
    {
        if (llDetectedKey(0) == llGetOwner())
            llRegionSayTo(llGetOwner(), 5100, "ping");
    }

    listen(integer channel, string name, key id, string message)
    {
        if (llGetOwnerKey(id) != llGetOwner()) return;
        list fields = llParseStringKeepNulls(message, ["|"], []);
        if (llGetListLength(fields) != 5) return;
        if (llList2Key(fields, 0) != llGetOwner()) return;
        llOwnerSay(llList2String(fields, 1) + " / " + llList2String(fields, 2));
    }
}
```

## Local extensions

For a plugin named `app.Example.lsl`, handle link message `500` with message `Example`. Verify the requesting avatar before taking action. Message `550` carries events such as `avatar_loaded`, `outfit`, `dress` and `undress` in the ID field. The text depends on the event. In particular, the outfit event can carry the inventory reply. Read `myoutfit` from Linkset Data for the selected outfit name. See [the optional example](app.Announce.lsl) and review its public output before use.

Channels `700` and `701` handle dialog requests and results. Selected effects receive `765`. These numbers refer to messages inside the linkset. Keep custom extensions separate from the core's dialog and update traffic.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
