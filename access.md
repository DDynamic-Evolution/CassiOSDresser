# Guest access

Open **Access** as the owner. Choose one mode. It applies to visitors who touch the Dresser and to guest object requests that pass the [API checks](api.md).

| Mode | Who can use the Dresser |
|---|---|
| **Locked** | Only the owner. This is the supplied default. |
| **Allow list** | Avatars whose UUIDs are on the Dresser allow list |
| **Friends** | Friends of the owner |
| **Group** | Guests with the saved group active while that group is also active for the Dresser |

Activate the desired group before choosing **Group**. If the saved group becomes inactive, access pauses. Reactivate it or choose **Group** again to save a different group.

## Give one person access

1. Leave the mode **Locked** while preparing the lists. Use **Show lists** to review any existing UUIDs.
2. Choose **AddWhitelist** and paste the avatar's UUID alone. Use **RemWhitelist** to remove an entry. **AddBlacklist** and **RemBlacklist** manage blocked UUIDs. Remove a UUID from the opposite list before adding it. A block takes priority.
3. Select **Allow list** and choose the categories the visitor may use. Ask them to touch the Dresser.

Guests can use **Clothing** with a loaded outfit. **OutfitsAccess**, **AvatarsAccess**, **AddonsAccess** and **AvAddonsAccess** independently control the other four categories. Disabling **OutfitsAccess** alone still allows clothing changes. Use **Locked** to prevent all guest use.

## Other checks

**Options → Distance** limits guest access in metres. The [settings card](config.md) also controls account age in days, same-object seating and object commands. With **PGSafe** enabled, PG regions block guest access, Mature regions require owner approval and Adult regions retain the normal checks. If the region rating cannot be determined, try again after the region loads.

## End a session

A grant lasts five minutes. **Refresh** updates the displayed guest and remaining time. **End guest access** ends the displayed session and clears pending requests. An eligible guest may request access again. Choose **Locked** to keep access closed. The separate [SafeSitter](safesitter.md) lists do not grant Dresser access.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
