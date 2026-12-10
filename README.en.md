| [🇩🇪<br>**Deutsch**](README.md) | 🇬🇧<br>**English** | [🇳🇱<br>**Nederlands**](README.nl.md) |
|:-:|:-:|:-:|

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Follow-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Follow-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Read-3b6642)](https://meinesmartewelt.de)
[![Support](https://img.shields.io/badge/Support-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

![Reolink Manager](docs/images/reolink_manager.webp)

# Reolink Manager

📖 Blog post: coming soon on [meinesmartewelt.de](https://meinesmartewelt.de) (German)

Reolink Manager is an add-on for Home Assistant. It sits on top of the **official Reolink integration** and shows cameras, the Home Hub and chimes in one card with categories: Cameras, Battery, Detections, Updates, Storage, Controls and Hub.

The manager only reads the devices, entities and states the Reolink integration already provides. It does **not talk to the cameras itself**, so battery cameras (e.g. Argus) are not woken up additionally.

> **Important, version 0.0.5:** Thorsten confirmed overview, sensors and events with 0.0.1 on his installation. All other features (live view, gallery, push, controls, PTZ, refresh/wake and everything from 0.0.4 and 0.0.5) are **experimental, but from now on always active and visible**. They carry the “Experimental” mark in the card. None of it has been confirmed on real cameras or smartphones yet. Details in [EXPERIMENTELL.md](EXPERIMENTELL.md).

## Features

| Category (tab) | Content | Feature |
|---|---|---|
| Cameras | Status (online, offline, privacy mode), sleep status, battery, Wi-Fi signal | always |
| Battery | Level, state, temperature, warning levels low and critical | always |
| Detections | Motion, person, vehicle, pet, animal, face, package, visitor, baby crying, bicycle, with "last changed" | always |
| Updates | Device firmware updates with installed and new version | always |
| Storage | SD card or hub storage usage, as far as the Reolink integration provides it (disabled sensors can be enabled with `controls`) | always |
| Controls | Expandable menu per device: privacy mode, recording, push, hub scene; in the popup also siren, light (writes) | `controls` |
| Gallery | Recordings per camera as an expandable menu, low resolution from the media browser, count set in the options, playback in an overlay, HD download; also an expandable menu in the popup | `gallery` |
| Hub | Home Hub with number of connected devices and scene | always |
| Gear | Version, Reolink integration status, selection, options, maintenance, event log, experimental | always |

Always on (confirmed): the categories above, overview sensors (`sensors`) and events on the Home Assistant bus (`events`).

Experimental: live view in the popup (`live`), gallery (`gallery`), push notifications with image on detection (`push`), PTZ control (`ptz`), refresh/wake (`refresh`) and controls (`controls`).

The camera popup now has a visible scrollbar. With `live` it shows a still image at the top right away; a button starts the live stream, and pressing the PTZ controls switches to the stream automatically. The PTZ arrows move the camera only while you hold them; you choose the speed above the pad.

The device selection in the options decides which cameras, hubs and chimes appear at all. Each category has its own switch in the card.

## New in 0.0.5

- **Faster updates:** on motion or a new battery level the manager only rebuilds the affected device and sends only this change to the card. Until now every state change recalculated everything and sent the complete state to every open card, up to twice a second. In a test with 16 cameras the data per update dropped from about 18 KB to about 1 KB
- With continuous motion, changes go to the cards at most once per second. If nothing visible changes (e.g. only an attribute), nothing is sent
- Changes to devices and entities of **other** integrations no longer trigger a rescan of the Reolink devices (until now after every registry change in Home Assistant)
- The card draws new data at most once per screen frame and not at all while the browser tab is in the background. The open popup only reloads its details when that device changed
- **Experimental features are always active and visible.** The master and single switches in the options and `show_experimental` in the card are gone. Stored values do no harm
- Every experimental spot shows the **“Experimental”** mark. Hover over it (tap on a phone) to get ✓ (works) and ✕ (report a problem). After feedback the mark disappears at that spot until the next version
- New sections in the card settings: **Feedback and wishes**, the **list of all experimental features** and **Meine smarte Welt**
- Options: the number of gallery videos is now part of the first step

### Earlier in 0.0.4

- New icon: your uploaded icons are now the integration icons (`brand/`), plus an SVG version (`docs/images/icon.svg`)
- Icon before the card title: switch it on or off with `show_icon`, choose any icon with `icon` (empty = coloured Reolink logo). The card also registers an icon set: `reolink_manager:logo` (monochrome) can be used as an icon anywhere in Home Assistant
- The **Storage** category was empty because Reolink **disables** the storage sensors (SD card, hard disk) by default and the manager skipped disabled entities. Now the hub or camera appears with a hint and, with the `controls` feature on, an *Enable* button
- The **Controls** category showed the same list as *Cameras*. It is now an expandable menu per device with quick switches (privacy mode, recording, push) and the hub scene
- **Popup rebuilt** (smartphone): live view on top, for PTZ cameras the control pad with speed, zoom and positions directly below. New order: gallery, information, detections, controls, refresh, entities, **firmware at the very end**
- **Gallery in the popup** (expandable menu) and still as its own category. Every recording has a button for a **direct high-resolution download** (main stream). Cameras that only deliver a stream open the high-resolution recording in the player instead
- **Push tap**: right after the alert the live view opens. If you tap later (after more than 90 seconds) you land in the gallery and the matching recording is played
- Integration options: the selected **Reolink entries** (with IP address) can now be deselected afterwards. Deselected devices disappear from the card


### Earlier in 0.0.3

- PTZ: the camera moves only while you hold an arrow. Releasing it stops the camera, a short tap moves it only a little. There is a speed (slow, medium, fast) and a safety stop after 8 seconds
- Push settings (smartphones, detections, lock time) are now in the card under *Settings* instead of the integration options. The selection takes effect immediately
- A dashboard "Reolink Manager" with the card is created automatically when the `push` feature is on. Tapping the push message opens it and shows the live view
- The card's Lovelace resource is now really registered automatically (in 0.0.2 it had to be added by hand)

### Earlier in 0.0.2

- Popup: visible scrollbar, the accordions are no longer squashed
- Live view in the popup (`live`): still image right away, stream via button, a PTZ click switches to the stream
- New category Gallery (`gallery`): expandable menu per camera with the latest recordings (low resolution), count set in the options
- Push notifications (`push`): on selected detections a message with the current image goes to one or more smartphones; a tap opens the dashboard with the live view
- Overview, sensors and events are confirmed and always on

0.0.1: First release.

## Requirements

- Home Assistant 2025.6 or newer
- The official [Reolink integration](https://www.home-assistant.io/integrations/reolink) is set up. Your devices (e.g. Reolink Atlas PT Ultra, Argus 4 Pro, Argus 3 Ultra via the Home Hub) are already visible there.

## Installation

**HACS:** HACS → three-dot menu → Custom repositories → `https://github.com/meine-smarte-welt/reolink_manager` as category *Integration* → download Reolink Manager → restart Home Assistant.

**Manual:** Copy the folder `custom_components/reolink_manager` to `config/custom_components/` and restart Home Assistant.

Then: Settings → Devices & services → Add integration → **Reolink Manager**.

## Setup

1. Select the Reolink entries the manager should watch.
2. Under *Configure* choose the devices (empty = all), detection types, battery thresholds (default low 30 %, critical 15 %), offline delay (default 120 s) and whether events are sent.
3. You no longer need to switch on experimental features, since 0.0.5 they are always active and marked in the card.
4. **Gallery:** number of videos per camera (default 5), right in the first step of *Configure*. The card loads only when you expand a camera and uses the low resolution.
5. **Push:** choose smartphones (`notify.mobile_app_…`, several possible), detection types (default person) and lock time (default 60 s) in the card under *Settings* → *Push notifications*, where you also find a test message. The integration creates the dashboard "Reolink Manager" with the card itself (only if Lovelace runs in storage mode). A tap on the message opens it and the card shows the camera's live view.

The card is registered as a Lovelace resource automatically (in YAML mode add `/reolink_manager_files/reolink-manager-card.js?v=0.0.5` as a module resource by hand).

## The card

```yaml
type: custom:reolink-manager-card
title: Reolink Manager
default_tab: cameras
```

Everything can be set in the graphical editor. Important keys:

| Key | Meaning | Default |
|---|---|---|
| `show_cameras`, `show_battery`, `show_detections`, `show_updates`, `show_storage`, `show_gallery`, `show_controls`, `show_hub` | Show category | `true` |
| `live_auto` | Load the still image right when the popup opens (off = button only, spares battery cameras) | `true` |
| `show_icon` | Show the icon before the title | `true` |
| `icon` | Icon before the title (empty = Reolink logo, e.g. `mdi:cctv` or `reolink_manager:logo`) | empty |
| `default_tab` | Start tab | `cameras` |
| `max_rows` | Maximum rows | `50` |
| `zoom` | Scaling in percent | `100` |
| `read_only` | Hide all controls | `false` |
| `entry_id` | Only with several Reolink Manager entries | empty |

The card shows the confirmed categories (Cameras, Battery, Detections, Updates, Storage, Hub), the experimental tabs Gallery and Controls (marked) and the gear tab.

## Colors

In the editor under *Colors* or via `color_*` keys. Empty = theme default. Allowed: hex, `rgb()`, `hsl()` and `var(--…)`.

| Key | Meaning |
|---|---|
| `color_tab_active` | Active tab |
| `color_success` / `color_warning` / `color_error` / `color_info` | Green, orange, red, blue |
| `color_row_icon` | Row icons (overrides all categories) |
| `color_live_banner` | Live banner |
| `color_icon_<category>` | Icon color per category |

## Services

| Service | Effect |
|---|---|
| `reolink_manager.rescan` | Re-reads devices and entities of the Reolink integration (wakes no camera) |
| `reolink_manager.check_update` | Checks GitHub for a new version right away |
| `reolink_manager.refresh_device` | Triggers an entity update for a device (experimental `refresh`, wakes battery cameras) |

## Events

Always on as long as the option "Send events" is switched on. After start there is a 60 s quiet phase so that no flood of events occurs.

| Event | When |
|---|---|
| `reolink_manager_device_offline` | Device has been offline longer than the offline delay |
| `reolink_manager_device_online` | Device is back online after an offline notice |
| `reolink_manager_battery_low` | Battery below the "low" threshold |
| `reolink_manager_battery_critical` | Battery below the "critical" threshold |
| `reolink_manager_update_available` | Firmware update available |

The data contains `entry_id`, `device_id`, `name`, `model`, `kind`, for battery `battery`, for updates `installed_version` and `latest_version`. Examples: [`examples/`](examples/).

## Sensors

Always on: Devices, Offline, Battery low, Battery critical, Updates available.

## Version display and update notice

The version is shown in the card's gear tab (App version), at the top of the card editor and in the options dialog. The manager asks GitHub for the latest version at start and every 12 hours. If a newer one exists, an orange notice appears. If GitHub is not reachable, everything keeps running ("check not possible"). Until the first release exists on GitHub, the check reports "no release".

## Experimental features

Since 0.0.5 all experimental features are **always active**. There is no switch to hide them any more. Wherever you use such a feature, the card shows the “Experimental” mark. Hover over it (tap on a phone) and choose ✓ if it works for you or ✕ if it does not. Nothing is sent before you click “Send” or “Submit”. The full list is in the card under *Settings → Experimental* and in [EXPERIMENTELL.md](EXPERIMENTELL.md). Anything that changes, deletes or sends stays admin-only, and siren and waking need two clicks.

## Security

- Writing actions of the card (switching, PTZ, refresh, rescan, update check) are for administrators only. The details query is admin-only as well.
- The backend validates every action: only entities the manager manages itself, and only allowed actions.
- Texts in the card are escaped, color values go through an allowlist.
- Risky actions (siren, waking) need two clicks.
- The manager only connects to GitHub (version check). No credentials, no camera access. The diagnostics are anonymized.

## Privacy

- The feedback buttons (✓, ✕, *Give feedback*, *Request a feature*) only send after your click to [feedback.meinesmartewelt.de](https://feedback.meinesmartewelt.de/). Sent are project, version, feature and the Home Assistant version, no names, entity IDs, addresses or logs.
- The popup only loads the page on feedback.meinesmartewelt.de after a click. You can attach images there. Individual help is available via the ticket system: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).
- The card stores which features you already rated in your Home Assistant user data (only in your installation).

## Meine smarte Welt

[YouTube](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1) · [Facebook](https://www.facebook.com/meinesmartewelt) · [Instagram](https://www.instagram.com/meinesmartewelt) · [TikTok](https://www.tiktok.com/@meinesmartewelt) · [GitHub](https://github.com/meine-smarte-welt) · [Blog](https://meinesmartewelt.de) · [Ticket system](https://meinesmartewelt.de/meine-tickets) · [Support](https://meinesmartewelt.de/linktree)

Following supports my work. All features stay usable without subscribing, following or donating.

## Known limitations

- **New features not tested on real hardware.** Thorsten confirmed overview, sensors and events with 0.0.1. Everything new was only tested against real Home Assistant classes with simulated Reolink entities and in the browser with test data; push not on real smartphones.
- PTZ speed: it only takes effect if the Reolink integration offers the service `reolink.ptz_move` with speed. Otherwise the camera uses its own speed; holding and releasing still work.
- The dashboard is only created automatically if Lovelace runs in storage mode. In YAML mode please create a dashboard with the card yourself.
- The Reolink integration provides **no preview images** for recordings. The gallery therefore shows the current camera image per camera (for battery cameras only on button press) and a list of recordings.
- **HD download:** The high-resolution recording is looked up in the main stream of the Reolink media source and matched by start time. A direct download only works where the Reolink integration delivers the recording as MP4 (Home Hub, NVR). Otherwise it opens in the player.
- **Push tap weeks later:** The matching recording is found by start time and only appears if it is among the newest recordings in the gallery (count in the options).
- **Storage:** After "Enable" Home Assistant reloads the Reolink integration. Whether your devices offer a storage sensor at all depends on model and SD card.
- The icon set is called `reolink_manager:logo` (Home Assistant does not allow names with a dot like `reolink_manager.mdi`; the official MDI library cannot be extended).
- Whether a recording plays in the browser depends on the codec (H.265 does not work in every browser). Then use "Open in Home Assistant".
- Push: whether image and tap behave the same on iOS and Android is open. The companion app must be allowed to show notifications.
- The mapping of Reolink entities (`translation_key`, unique ID suffix) is derived from the documentation. Entities that are not recognized show "unassigned" in the popup. Please report these as an issue (without credentials, IPs or serial numbers).
- The polarity of the sleep status (on = sleeping) is assumed.
- The repository `meine-smarte-welt/reolink_manager` used for the version check is assumed.
- The manager only shows what the Reolink integration provides. If something is missing there, it is missing here.
- Translations (German, English, Dutch) have not been checked by native speakers.
- No Notification Center connection.

## Troubleshooting

- **Card not found:** Clear the browser cache (Ctrl+F5), check that the resource `/reolink_manager_files/reolink-manager-card.js` is registered.
- **Camera popup shows no live view:** is the camera entity enabled in the Reolink integration (*Fluent*/sub stream is enough)? Battery cameras take longer for the first image.
- **Streams stutter or drop (in other cards too):** this is not caused by the manager, it only shows the camera entity of the Reolink integration. What helps: use the sub stream (*Fluent*) instead of *Clear*, switch the protocol in the Reolink integration options (RTSP, RTMP or FLV), set the camera main stream to H.264 instead of H.265, check the Wi-Fi signal and lower the bitrate on the Home Hub with many cameras. A Google Coral only speeds up object detection in Frigate, not stream playback.
- **No push message:** choose the `push` feature, at least one smartphone and one detection type. Send the test message in the gear tab, then check the lock time.
- **No devices:** Is the Reolink entry loaded? Its status is shown in the gear tab. Then *Rescan devices*.
- **Diagnostics:** Settings → Devices & services → Reolink Manager → Download diagnostics (anonymized).

## Version history

| Version | Change |
|---|---|
| **0.0.5** | Faster updates (changed devices only, throttled, no rescan on foreign registry changes), experimental features always active with feedback buttons, new settings sections feedback, experimental list and Meine smarte Welt. |
| 0.0.4 | New icon and icon set, Storage category fixed, Controls as its own view, popup with PTZ under the live view and firmware last, gallery in the popup with HD download, a late push tap opens the recording, Reolink entries can be deselected afterwards. |
| 0.0.3 | PTZ only while the button is held, with speed; push settings in the card; dashboard and Lovelace resource created automatically. |
| 0.0.2 | Popup with scrollbar, live view, gallery, push notifications. Overview, sensors, events confirmed and always on. |
| 0.0.1 | First release. Everything experimental. |

## File integrity

Python, JavaScript and YAML files carry a SHA-256 hash of the content from line 2 on in their first line. Check: `tail -n +2 file.py | sha256sum`. For JSON files this table applies (SHA-256 over the whole file):

| Datei | SHA-256 |
|---|---|
| `hacs.json` | `4e05738d8be8aa023f7d922544ed51f3aefbd0bb5fe89f9b7573e637c505d5ad` |
| `custom_components/reolink_manager/icons.json` | `b67ca9f86968bb7b07e93637b107963721a319cbc429b4c3bc4c9a9bc039f49a` |
| `custom_components/reolink_manager/manifest.json` | `b1c7fc6127492ec6e848ea4b6250047c29ae8ca8993b1f6df89933780729a017` |
| `custom_components/reolink_manager/strings.json` | `728b21982112b6c9e6bd3b12974f299d61d02034156197fc102b2c0b2915d80a` |
| `custom_components/reolink_manager/translations/de.json` | `728b21982112b6c9e6bd3b12974f299d61d02034156197fc102b2c0b2915d80a` |
| `custom_components/reolink_manager/translations/en.json` | `24e6c646a756921deeb2743bce7bdef7f8045e5d7eba8c6a2273e706cb0bc1aa` |
| `custom_components/reolink_manager/translations/nl.json` | `4f1d205c597a9c8728286e32858db7de862e8a767081293923fae16d4e9ef836` |

## License

MIT, see [LICENSE](LICENSE).
