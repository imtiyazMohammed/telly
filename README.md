# telly

A clean, ad-free home for my TCL 65C6K (Google TV, bought in Ireland), and the tools to keep it that way.

- **`telly`**: a script that turns off TCL's promos and background extras over Wi-Fi. Nothing is uninstalled, and `./telly restore` undoes it.
- **`packages/c6k.txt`**: what gets turned off, and why. Edit this file to change your mind.
- **`launcher/`**: a small home screen with your apps, a PlayStation button, HDMI inputs and Live TV. It asks for no permissions, so it cannot go online.

Start with the script. The launcher is optional.

## 1. Prepare

On the TV:

1. Settings > System > About, then press OK on **Android TV OS build** seven times.
2. Settings > System > Developer options > **USB debugging** on.
3. Note the IP address in Settings > Network & Internet.

On a Mac: `brew install --cask android-platform-tools`

## 2. Clean up

```
./telly connect 192.168.1.50     your TV's IP
./telly plan                     shows what would happen; changes nothing
./telly apply                    one group at a time, asking you to try the remote after each
```

Restart the TV, connect again, then run `./telly check`.

Left on until you say otherwise: Netflix, Prime Video, YouTube, casting, AirPlay, the Assistant and the game bar. Live TV (Saorview), HDMI and the source button are protected, and the script refuses to touch them. Apps you installed yourself, such as RTÉ Player, are never in the list.

Optional ad-blocking DNS: `./telly dns dns.adguard-dns.com`, and `./telly dns off` to undo it. It does not block YouTube ads.

## 3. The home screen (optional)

One even row of apps on pure black, under a slow scene: Saturn, Earth, Silk light or a Watch showing the time. The scene moves only when the remote does.

```
./telly launcher install         try it as an ordinary app; your normal Home stays
./telly launcher takeover        make it Home
./telly launcher undo            put Google's Home back, keep telly installed
./telly launcher remove          put Google's Home back and uninstall telly
```

Use it as an app for a while before the takeover. Press Home at any time to return to the normal screen.

- **PlayStation** switches to the console's HDMI port. If the console does not announce itself, telly asks for the port once. Hold OK on the tile to change it.
- **Hold OK** on any app to add it to favourites, move it or hide it.
- **Options** has the scene, the colour and your hidden apps.

What to expect after the takeover:

- **Wi-Fi first.** If the script says your Wi-Fi belongs to the setup wizard, forget the network on the TV and join it again. Otherwise Android would delete it.
- **Casting may stop.** It did on one C6K. `undo` brings it back.
- **Remote app buttons may stop.** Netflix and YouTube buttons kept working on one C6K and died on another.

## 4. When you are finished

Switch off USB debugging on the TV, restart it, then run `./telly closed`. While it is on, port 5555 is an unencrypted way into the TV. If you did the takeover, wait a few days before switching it off.

## Looking after it

**After every TV update**, turn on USB debugging and run:

```
./telly connect <tv ip>
./telly check          anything that came back on, anything new, whether Home changed
./telly check --fix    turns the returned ones off again
```

Write what you find in `NOTES.md`, and change `packages/c6k.txt` to match.

**Firmware updates** come through `com.tcl.ttvs`, which also carries Samba TV's viewing tracking. It is left on so the TV keeps getting updates. Decline the viewing-data prompts in the TV's settings instead, or turn on the `[tcl-service]` group and accept no updates.

**Changing the launcher:** edit `launcher/`, raise `versionCode` in `AndroidManifest.xml`, then run `launcher/build.sh` and `./telly launcher install`. Back up `launcher/telly.keystore`: updates only install when signed with the same key. It is not in git.

**Before you commit:** `python3 -m unittest discover tests` runs the script against a pretend TV.

## If something goes wrong

| Problem | Fix |
|---|---|
| "No route to host" on a Mac | System Settings > Privacy & Security > Local Network, switch on your terminal |
| Something stopped working | `./telly restore`, or `./telly restore <package>` for one app |
| Home is blank, or you want the normal one | `./telly launcher undo` |
| Connection refused | USB debugging is off, or the IP changed |
| Cannot connect at all | A factory reset brings every app and the original home screen back |

## Credit

The package research comes from [CleanYourTV](https://github.com/Gathin23/cleanyourtv) (MIT). See `NOTICE`.
