# SafeSitter

Open **SafeSitter** in the owner menu. This app checks nearby avatars who share the same seat object. When a rule triggers, it asks the viewer to stand **your avatar** up. It cannot remove other people from furniture.

1. Review the lists in [.conf](config.md) and turn **On**.
2. Use **Scan** to select an avatar for a manual check. **List** prints the configured attachment names and creator entries.
3. Choose whether to use **Whitelist Only**. In this mode a co-sitter outside `whitelist` triggers the stand-up action. In normal mode the script checks `blacklistusers` and looks for attachments matching `blacklistobjects` or `blacklistcreators`.
4. Enable **Resit** to request a return to the remembered seat when the triggering avatar moves beyond **SetDistance**. Choose **Off** to stop monitoring.

Use comma-separated exact object names for `blacklistobjects` and avatar or creator UUIDs for the other three lists. These lists are independent of [Dresser guest access](access.md).

**SetDistance** controls the resit threshold. The automatic sensor covers five metres. **SetTime** sets the interval used when monitoring restarts. The initial On action starts with a five-second interval. Sensor range, viewer response and visible attachments limit what can be detected.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
