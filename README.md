# RomMArcade plugin for RomM

Adds **Play in RomMArcade** to RomM's Play menu and to every platform's play
marker, and a **RomMArcade** entry to the Settings navigation. Pressing Play on
a game opens

```
rommarcade://open?rom=428&platform=ngc&name=Luigi%27s%20Mansion&play=1
```

which the machine running [RomMArcade](https://github.com/jkoehler11/RomMArcade)
turns into "install this game if it isn't there, then start it". Clear the
`play=1` parameter and the same button only opens the game's page. Pressing the
play marker on a platform opens that platform in RomMArcade instead, with

```
rommarcade://open?platform=ngc&name=GameCube
```

so the platform reads as playable there beside whatever else can play it.

This repository is a manifest and a URL handler. RomM reads `plugin.json`, draws
the button and opens the URL; nothing runs on the RomM server, and adding or
removing the plugin needs no restart.

## What it needs

| On the RomM host | On the machine you play on |
| --- | --- |
| RomM 5.x with the plugin shelf, which today means [ROMulus](https://github.com/jkoehler11/ROMulus). A stock RomM release answers 404 on `GET /api/plugins` and has nowhere to install this. | [RomMArcade](https://github.com/jkoehler11/RomMArcade), from its releases page (AppImage, `.pkg`, setup `.exe`) or `packaging/install.sh` |
| | An emulator manager: EmuLibrary (the default) or EmuDeck. It owns the ROM folders, the launchers and the emulators RomMArcade drives. |

The platform play marker needs a ROMulus build with the `platform.play` slot
(0.1.2 or later). On an older build the action is dropped at install with a log
line, and the game and Settings entries keep working.

The plugin is optional. RomMArcade works without it; the plugin only puts its
button where you already press Play.

## Install the plugin

In RomM, open **Settings → Plugins → Add plugin** and paste this address into the
URL field. The server fetches and validates it.

```
https://raw.githubusercontent.com/jkoehler11/rommarcade-plugin/main/plugin.json
```

Or by hand: drop this folder into the plugins directory and mount that directory
into the container.

```yaml
volumes:
  - ./plugins:/romm/plugins
```

## Register the handler

The URL means nothing until the machine running RomMArcade knows the scheme. On
Linux this repository carries the handler for that:

```bash
./desktop/install.sh
xdg-mime query default x-scheme-handler/rommarcade   # must print rommarcade-url.desktop
```

It installs `rommarcade-open` in `~/.local/bin`, adds a hidden desktop entry that
claims `x-scheme-handler/rommarcade`, and makes that entry the default. An
install made with RomMArcade's own `packaging/install.sh` already registers a
handler; run this one after the release bundle, or when the app was unpacked by
hand.

What the handler does, in order, so a press always lands somewhere:

1. Finds the copy that is already serving (the port in `desktop-port`, then the
   configured port, then 8790) and posts the game to `POST /api/deeplink`. The
   service keeps one pending target and hands it out once, so a page reload does
   not navigate again.
2. Starts the desktop app when nothing answers (`rommarcade-desktop`, the bundle
   under `~/.local/share/rommarcade-desktop`, or a `RomMArcade*.AppImage` in
   `~/Applications` or `~/Downloads`; `ROMARCADE_APP` names a copy kept
   anywhere else), waits for its service, then posts the same target.
3. Opens the web UI in the browser as a last resort.

Every step is appended to `~/.local/state/rommarcade-open.log`, which is the file
to read when a press appears to do nothing.

The macOS and Windows builds do not claim the scheme yet, so the button there
opens nothing until the OS has a handler for `rommarcade://`.

## Settings

RomM renders these as a form on **Settings → Plugins**. They reach the link as
`{setting.<key>}`, so they change what the button does rather than only being
displayed.

| Setting | What it changes |
| --- | --- |
| `enabled` | Off hides the RomMArcade Play entries on games and on platforms (`enabled_by`); RomM's own Play stays as it was. |
| `extra_query` | Appended to the hand-over URL for a game. The default, `&play=1`, makes RomMArcade install the game and then start it; clearing it only opens the game. |
| `web_url` | The address the **RomMArcade** entry in Settings navigation opens, for a machine where the `rommarcade://` handler is not registered. |

## Where the button appears

`slot` decides which surface an action lands on:

| Value | Where it lands |
| --- | --- |
| `game.play` | A way to start the game, inside Play. The Play action uses it. |
| `platform.play` | A way to start a platform: the play marker on the platforms index and list, and a button in the platform header's action ribbon. The platform action uses it. |
| `game.details` | A button in the game's action row. |
| `app.nav` | A link in the Settings navigation. The RomMArcade shortcut uses it. |
| `settings.page` | A row on Settings → Plugins. |

When RomMArcade is the only way to start a game, Play opens it straight away.
When RomM can also play the game in the browser, Play asks which target to use,
with RomM's own player listed first.

## The platform play marker

A platform the plugin can start reads as playable: the marker on the platforms
index (grid and list) draws its play glyph with a slice in the plugin's own
colour, and its tooltip names every player the platform has. With RomM's own
player that reads "Playable in browser through EmulatorJS and in RomMArcade";
with streaming too, all three are named.

The action speaks about the platform rather than a game, so `{rom_id}` and
`{rom_name}` come out empty and the link names the platform:
`rommarcade://open?platform={platform_slug}&name={platform_name}`. RomMArcade
opens that platform's page there, which is where a game is picked and started.

The marker answers a press when a plugin can start the platform, and opens this
action; the same action sits in the platform header's action ribbon, beside
Random. Both are hidden when `enabled` is off.

The press reaches RomMArcade through the `rommarcade://` handler, which has to
know about platform links as well as game links. The handler in this repository
learned that in 0.3.4, so **re-run the installer after updating the plugin**:

```bash
./desktop/install.sh
```

A handler older than 0.3.4 logs `the URL names no game` and drops the press,
which looks like a button that does nothing.

## Offer it only where RomMArcade can play

RomMArcade installs and launches through whichever provider is active, so a button
on a platform that machine has not mapped is a dead end. Name the platforms on the Play action and
it appears only on their games:

```json
"platforms": ["ngc", "wii"]
```

Matched against both of a platform's slugs, so `gc` also finds `ngc`. Leave
`platforms` out to offer the button on every game, which is what this manifest
does: the mapping lives on each machine, and RomMArcade itself says which
emulator is missing when a press cannot be served.

## What it does not do

- It does not install emulators. RomMArcade installs and launches through its
  provider — EmuLibrary by default, EmuDeck if that is what the machine uses — and
  names the emulator to add when one is missing.
- It does not run anything on the RomM server, and it does not download on it.
  The game lands on the machine running RomMArcade.
- It does not register the scheme for you outside Linux; see above.

## Files

| Path | What it is |
| --- | --- |
| `plugin.json` | The manifest RomM reads and validates, and the file the install URL points at. |
| `desktop/rommarcade-open` | The `rommarcade://` handler: finds or starts RomMArcade, then hands it the game or platform. Python 3, standard library only. |
| `desktop/rommarcade-url.desktop.example` | The desktop entry that claims the scheme. `install.sh` fills in the binary path. |
| `desktop/install.sh` | Installs the handler and the entry for the current user; `--uninstall` removes them. |

## License

MIT. RomM, ROMulus, RomMArcade and EmuDeck remain their authors' work.
