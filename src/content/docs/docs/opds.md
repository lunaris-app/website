---
title: Reading on other devices
description: Share your downloaded chapters with KOReader, Panels and other reader apps on the same network, over OPDS.
---

Lunaris can share the chapters you've downloaded with reader apps on the same network, such
as KOReader, Panels, Chunky or Moon+ Reader, through an OPDS catalog.

## Connect a reader app

1. In Lunaris, open **Settings > Library** and turn on **Share on this network** under
   **Reader apps**. It's off by default.
2. The row shows the address, like `http://192.168.1.20:8642`. Copy it with the button
   next to the switch.
3. In the reader app, add an OPDS catalog with that address. For the login, enter **any
   user name** and the **password** shown under the switch.
   - KOReader: **Search > OPDS catalog**, then the plus button.
   - Panels, Chunky, Moon+ Reader: look for "OPDS", "Add catalog" or "Network library".
4. Open the catalog: titles with downloaded chapters, then each title's downloaded
   chapters. Comics download as CBZ, light novels as one EPUB per chapter.

:::caution[Only on networks you trust]
The connection isn't encrypted, so the password and the chapters cross the network in the
clear: anyone on the same Wi-Fi could read them. Keep it off on public Wi-Fi (cafés, hotels,
schools), and turn it off when you're done. Lunaris never opens the port to the internet;
it's reachable only from the local network, unless you forward the port on your router
yourself (don't).
:::

The device and the computer have to be on the same network, and Lunaris has to be running
(it can keep running in the tray). Nothing is fetched from sources: download chapters in
Lunaris first.

**New password** replaces the password; reader apps have to sign in with the new one.

## If it doesn't connect

- If the address doesn't load, check that the computer's firewall lets Lunaris accept
  incoming connections.
- If Settings says the port is in use, another app took port 8642. Quit it, then turn the
  switch off and on.
