| 🇩🇪<br>**Deutsch** | [🇬🇧<br>**English**](README.en.md) | [🇳🇱<br>**Nederlands**](README.nl.md) |
|:-:|:-:|:-:|

[![YouTube abonnieren](https://img.shields.io/badge/YouTube-Abonnieren-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Folgen-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Folgen-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Folgen-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lesen-3b6642)](https://meinesmartewelt.de)
[![Unterstützen](https://img.shields.io/badge/Unterst%C3%BCtzen-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

![Reolink Manager](docs/images/reolink_manager.webp)

# Reolink Manager

📖 Blogbeitrag: folgt auf [meinesmartewelt.de](https://meinesmartewelt.de)

Reolink Manager ist eine Ergänzung für Home Assistant. Sie legt sich über die **offizielle Reolink-Integration** und zeigt Kameras, Home Hub und Gongs in einer Karte mit Kategorien: Kameras, Batterie, Erkennungen, Updates, Speicher, Steuerung und Hub.

Der Manager liest nur die Geräte, Entitäten und Zustände, die die Reolink-Integration schon liefert. Er spricht **nicht selbst mit den Kameras**. Dadurch werden Akku-Kameras (z. B. Argus) nicht zusätzlich geweckt.

> **Wichtig, Version 0.0.5:** Übersicht, Sensoren und Ereignisse hat Thorsten mit 0.0.1 auf seiner Installation bestätigt. Alle anderen Funktionen (Live-Bild, Galerie, Push, Steuerung, PTZ, Aktualisieren/Wecken und alles aus 0.0.4 und 0.0.5) sind **experimentell, aber ab jetzt immer aktiv und sichtbar**. Sie tragen in der Karte das Zeichen „Experimentell“. Nichts davon wurde bisher an echten Kameras oder Smartphones bestätigt. Details in [EXPERIMENTELL.md](EXPERIMENTELL.md).

## Funktionsumfang

| Kategorie (Tab) | Inhalt | Funktion |
|---|---|---|
| Kameras | Status (online, offline, Privatmodus), Schlafstatus, Batterie, WLAN-Signal | immer |
| Batterie | Ladestand, Zustand, Temperatur, Warnstufen niedrig und kritisch | immer |
| Erkennungen | Bewegung, Person, Fahrzeug, Haustier, Tier, Gesicht, Paket, Besucher, Babyschreien, Fahrrad, mit „zuletzt geändert“ | immer |
| Updates | Firmware-Updates der Geräte mit installierter und neuer Version | immer |
| Speicher | Belegung der SD-Karte bzw. des Hub-Speichers, soweit die Reolink-Integration sie liefert (deaktivierte Sensoren lassen sich mit `controls` aktivieren) | immer |
| Steuerung | Aufklapp-Menü je Gerät: Privatmodus, Aufnahme, Push, Szene des Hubs; im Popup zusätzlich Sirene, Licht (schreibt) | `controls` |
| Galerie | Aufnahmen je Kamera als Aufklapp-Menü, niedrige Auflösung aus dem Medienbrowser, Anzahl in den Optionen, Abspielen im Overlay, HD-Download; auch als Aufklapp-Menü im Popup | `gallery` |
| Hub | Home Hub mit Anzahl der verbundenen Geräte und Szene | immer |
| Zahnrad | Version, Status der Reolink-Integration, Auswahl, Optionen, Wartung, Ereignisprotokoll, Push, Rückmeldung und Wunsch, Liste der experimentellen Funktionen, Meine smarte Welt | immer |

Immer aktiv (geprüft): die Kategorien oben, Übersichts-Sensoren (`sensors`) und Ereignisse auf dem Home-Assistant-Bus (`events`).

Experimentell, aber immer aktiv: Live-Bild im Popup (`live`), Galerie (`gallery`), Push-Nachrichten mit Bild bei Erkennung (`push`), PTZ-Steuerung (`ptz`), Aktualisieren/Wecken (`refresh`) und Steuerung (`controls`).

Das Kamera-Popup hat jetzt einen sichtbaren Scrollbalken. Mit `live` zeigt es oben sofort ein Standbild; ein Knopf startet den Live-Stream, und das Drücken der PTZ-Steuerung schaltet automatisch auf den Stream. Die PTZ-Pfeile bewegen die Kamera nur, solange du sie gedrückt hältst; die Geschwindigkeit wählst du über dem Steuerkreuz.

Die Geräteauswahl in den Optionen bestimmt, welche Kameras, Hubs und Gongs überhaupt erscheinen. Pro Kategorie gibt es in der Karte einen eigenen Schalter.

## Neu in 0.0.5

- **Schnellere Aktualisierung:** Bei einer Bewegung oder einem neuen Akkustand baut der Manager nur noch das betroffene Gerät neu auf und schickt der Karte nur diese Änderung. Bisher wurde bei jeder Zustandsänderung alles neu berechnet und der komplette Stand an jede offene Karte geschickt, bis zu zweimal pro Sekunde. In einem Test mit 16 Kameras sank die Datenmenge je Meldung von etwa 18 KB auf etwa 1 KB
- Bei Dauerbewegung gehen höchstens einmal pro Sekunde Änderungen an die Karten. Ändert sich an der Anzeige nichts (z. B. nur ein Attribut), wird gar nichts gesendet
- Änderungen an Geräten und Entitäten **anderer** Integrationen lösen kein neues Einlesen der Reolink-Geräte mehr aus (bisher nach jeder Registeränderung in Home Assistant)
- Die Karte zeichnet neue Daten höchstens einmal pro Bildschirmbild und gar nicht, solange der Browser-Tab im Hintergrund ist. Das offene Popup lädt seine Details nur nach, wenn sich dieses Gerät geändert hat
- **Experimentelle Funktionen sind immer aktiv und sichtbar.** Hauptschalter und Einzelschalter in den Optionen sowie `show_experimental` in der Karte entfallen. Gespeicherte Werte stören nicht
- An jeder experimentellen Stelle steht das Zeichen **„Experimentell“**. Beim Darüberfahren (am Handy: Antippen) werden daraus ✓ (funktioniert) und ✕ (Fehler melden). Nach einer Rückmeldung verschwindet das Zeichen an dieser Stelle bis zur nächsten Version
- Neue Bereiche in den Einstellungen der Karte: **Rückmeldung und Wunsch**, die **Liste aller experimentellen Funktionen** und **Meine smarte Welt**
- Optionen: Die Anzahl der Galerie-Videos steht jetzt direkt im ersten Schritt

### Zuvor in 0.0.4

- Neues Icon: deine hochgeladenen Icons sind jetzt die Integrations-Icons (`brand/`), dazu eine SVG-Fassung (`docs/images/icon.svg`)
- Icon vor dem Titel der Karte: über `show_icon` ein- und ausschaltbar, über `icon` frei wählbar (leer = farbiges Reolink-Logo). Zusätzlich registriert die Karte ein Icon-Set: `reolink_manager:logo` (einfarbig) lässt sich überall in Home Assistant als Icon verwenden
- Kategorie **Speicher** war leer, weil Reolink die Speichersensoren (SD-Karte, Festplatte) standardmäßig **deaktiviert** und der Manager deaktivierte Entitäten übersprungen hat. Jetzt erscheint der Hub bzw. die Kamera mit Hinweis und, bei eingeschalteter Funktion `controls`, einem Knopf *Aktivieren*
- Kategorie **Steuerung** zeigte dieselbe Liste wie *Kameras*. Jetzt ist sie ein Aufklapp-Menü je Gerät mit Schnellschaltern (Privatmodus, Aufnahme, Push) und der Szene des Hubs
- **Popup umgebaut** (Smartphone): Live-Bild oben, bei PTZ-Kameras direkt darunter das Steuerkreuz mit Geschwindigkeit, Zoom und Positionen. Neue Reihenfolge: Galerie, Informationen, Erkennungen, Steuerung, Aktualisieren, Entitäten, **Firmware ganz am Ende**
- **Galerie im Popup** (Aufklapp-Menü) und weiterhin als eigene Kategorie. Jede Aufnahme hat einen Knopf für den **direkten Download in hoher Auflösung** (Hauptstream). Kameras, die nur einen Stream liefern, öffnen die hochauflösende Aufnahme stattdessen im Player
- **Push-Tipp**: Kurz nach der Meldung öffnet sich das Live-Bild. Wer später tippt (nach mehr als 90 Sekunden), landet direkt in der Galerie und die passende Aufnahme wird abgespielt
- Optionen der Integration: Die ausgewählten **Reolink-Einträge** (mit IP-Adresse) lassen sich jetzt nachträglich wieder abwählen. Abgewählte Geräte verschwinden aus der Karte


### Zuvor in 0.0.3

- PTZ: Die Kamera bewegt sich nur, solange du einen Pfeil gedrückt hältst. Loslassen hält sie an, ein kurzes Tippen bewegt sie nur ein kleines Stück. Dazu gibt es eine Geschwindigkeit (langsam, mittel, schnell) und einen Sicherheits-Stopp nach 8 Sekunden
- Push-Einstellungen (Smartphones, Erkennungen, Sperrzeit) stehen jetzt in der Karte unter *Einstellungen* und nicht mehr in den Optionen der Integration. Die Auswahl wird sofort wirksam
- Dashboard „Reolink Manager“ mit der Karte wird bei eingeschalteter Funktion `push` automatisch angelegt. Der Tipp auf die Push-Nachricht öffnet es und dort das Live-Bild
- Die Lovelace-Ressource der Karte wird jetzt wirklich automatisch eingetragen (in 0.0.2 musste sie von Hand ergänzt werden)

### Zuvor in 0.0.2

- Popup: sichtbarer Scrollbalken, die Aufklapp-Menüs werden nicht mehr gequetscht
- Live-Bild im Popup (`live`): Standbild sofort, Stream per Knopf, PTZ-Klick schaltet auf den Stream
- Neue Kategorie Galerie (`gallery`): Aufklapp-Menü je Kamera mit den neuesten Aufnahmen (niedrige Auflösung), Anzahl in den Optionen
- Push-Nachrichten (`push`): bei gewählten Erkennungen Nachricht mit aktuellem Bild an ein oder mehrere Smartphones; ein Tipp öffnet das Dashboard mit dem Live-Bild
- Übersicht, Sensoren und Ereignisse sind geprüft und immer aktiv

0.0.1: Erste Veröffentlichung.

## Voraussetzungen

- Home Assistant ab 2025.6
- Die offizielle [Reolink-Integration](https://www.home-assistant.io/integrations/reolink) ist eingerichtet. Die Geräte (z. B. Reolink Atlas PT Ultra, Argus 4 Pro, Argus 3 Ultra über den Home Hub) sind dort bereits sichtbar.

## Installation

**HACS:** HACS → Drei-Punkte-Menü → Benutzerdefinierte Repositories → `https://github.com/meine-smarte-welt/reolink_manager` als Kategorie *Integration* → Reolink Manager herunterladen → Home Assistant neu starten.

**Manuell:** Ordner `custom_components/reolink_manager` nach `config/custom_components/` kopieren und Home Assistant neu starten.

Danach: Einstellungen → Geräte & Dienste → Integration hinzufügen → **Reolink Manager**.

## Einrichtung

1. Reolink-Einträge auswählen, die der Manager beobachten soll.
2. Unter *Konfigurieren* die Geräte wählen (leer = alle), Erkennungsarten, Batterie-Schwellen (Standard niedrig 30 %, kritisch 15 %), Offline-Verzögerung (Standard 120 s) und ob Ereignisse gesendet werden.
3. Experimentelle Funktionen musst du nicht mehr einschalten, sie sind seit 0.0.5 immer aktiv und in der Karte gekennzeichnet.
4. **Galerie:** Anzahl der Videos je Kamera (Standard 5), direkt im ersten Schritt von *Konfigurieren*. Die Karte lädt erst beim Aufklappen und nimmt die niedrige Auflösung.
5. **Push:** Smartphones (`notify.mobile_app_…`, mehrere möglich), Erkennungsarten (Standard Person) und Sperrzeit (Standard 60 s) wählst du in der Karte unter *Einstellungen* → *Push-Nachrichten*, dort gibt es auch eine Test-Nachricht. Das Dashboard „Reolink Manager“ mit der Karte legt die Integration selbst an (nur wenn Lovelace im Speichermodus läuft). Ein Tipp auf die Nachricht öffnet es, und die Karte zeigt das Live-Bild der Kamera.

Die Karte wird automatisch als Lovelace-Ressource eingetragen (im YAML-Modus muss `/reolink_manager_files/reolink-manager-card.js?v=0.0.5` als Modul-Ressource von Hand ergänzt werden).

## Die Karte

```yaml
type: custom:reolink-manager-card
title: Reolink Manager
default_tab: cameras
```

Alle Optionen lassen sich im grafischen Editor einstellen. Wichtige Schlüssel:

| Schlüssel | Bedeutung | Standard |
|---|---|---|
| `show_cameras`, `show_battery`, `show_detections`, `show_updates`, `show_storage`, `show_gallery`, `show_controls`, `show_hub` | Kategorie anzeigen | `true` |
| `live_auto` | Standbild beim Öffnen des Popups sofort laden (aus = nur per Knopf, schont Akku-Kameras) | `true` |
| `show_icon` | Icon vor dem Titel anzeigen | `true` |
| `icon` | Icon vor dem Titel (leer = Reolink-Logo, z. B. `mdi:cctv` oder `reolink_manager:logo`) | leer |
| `default_tab` | Starttab | `cameras` |
| `max_rows` | Maximale Zeilen | `50` |
| `zoom` | Skalierung in Prozent | `100` |
| `read_only` | Alle Bedienelemente ausblenden | `false` |
| `entry_id` | Nur bei mehreren Reolink-Manager-Einträgen | leer |

Die Karte zeigt die geprüften Kategorien (Kameras, Batterie, Erkennungen, Updates, Speicher, Hub), die experimentellen Tabs Galerie und Steuerung (gekennzeichnet) und das Zahnrad.

## Farben

Im Editor unter *Farben* oder per `color_*`-Schlüssel. Leer = Theme-Standard. Erlaubt sind Hex, `rgb()`, `hsl()` und `var(--…)`.

| Schlüssel | Bedeutung |
|---|---|
| `color_tab_active` | Aktiver Tab |
| `color_success` / `color_warning` / `color_error` / `color_info` | Grün, Orange, Rot, Blau |
| `color_row_icon` | Zeilensymbole (überschreibt alle Kategorien) |
| `color_live_banner` | Live-Banner |
| `color_icon_<kategorie>` | Symbolfarbe je Kategorie |

## Services

| Service | Wirkung |
|---|---|
| `reolink_manager.rescan` | Liest Geräte und Entitäten der Reolink-Integration neu ein (weckt keine Kamera) |
| `reolink_manager.check_update` | Prüft sofort auf eine neue Version auf GitHub |
| `reolink_manager.refresh_device` | Löst ein Update der Entitäten eines Geräts aus (experimentell `refresh`, weckt Akku-Kameras) |

## Ereignisse

Immer aktiv, solange die Option „Ereignisse senden“ eingeschaltet ist. Beim Start gibt es eine Ruhephase von 60 s, damit keine Ereignisflut entsteht.

| Ereignis | Wann |
|---|---|
| `reolink_manager_device_offline` | Gerät war länger als die Offline-Verzögerung offline |
| `reolink_manager_device_online` | Gerät ist nach einer Offline-Meldung wieder online |
| `reolink_manager_battery_low` | Batterie unter der Schwelle „niedrig“ |
| `reolink_manager_battery_critical` | Batterie unter der Schwelle „kritisch“ |
| `reolink_manager_update_available` | Firmware-Update verfügbar |

Die Daten enthalten `entry_id`, `device_id`, `name`, `model`, `kind`, bei Batterie `battery`, bei Updates `installed_version` und `latest_version`. Beispiele: [`examples/`](examples/).

## Sensoren

Immer aktiv: Geräte, Offline, Batterie niedrig, Batterie kritisch, Updates verfügbar.

## Versionsanzeige und Update-Hinweis

Die Version steht im Zahnrad der Karte (App-Version), oben im Karten-Editor und im Optionen-Dialog. Der Manager fragt beim Start und danach alle 12 Stunden bei GitHub nach der neuesten Version. Gibt es eine neuere, erscheint ein orangefarbener Hinweis. Ist GitHub nicht erreichbar, läuft alles normal weiter („Prüfung nicht möglich“). Bis zum ersten Release auf GitHub meldet die Prüfung „keine Veröffentlichung“.

## Experimentelle Funktionen

Seit 0.0.5 sind alle experimentellen Funktionen **immer aktiv**. Es gibt keinen Schalter mehr, der sie ausblendet. An jeder Stelle, an der du so eine Funktion bedienst, steht das Zeichen „Experimentell“. Fahr mit der Maus darüber (am Handy antippen) und wähle ✓, wenn sie bei dir funktioniert, oder ✕, wenn nicht. Gesendet wird erst nach deinem Klick auf „Senden“ bzw. „Absenden“. Die vollständige Liste steht in der Karte unter *Einstellungen → Experimentell* und in [EXPERIMENTELL.md](EXPERIMENTELL.md). Was ändert, löscht oder sendet, bleibt Administratoren vorbehalten und braucht bei Sirene und Wecken zwei Klicks.

## Sicherheit

- Schreibende Aktionen der Karte (Schalten, PTZ, Aktualisieren, Neu einlesen, Update prüfen) nur für Administratoren. Die Details-Abfrage ist ebenfalls Administratoren vorbehalten. Lesen der Übersicht ist für alle angemeldeten Nutzer möglich.
- Das Backend prüft jede Aktion: nur Entitäten, die der Manager selbst verwaltet, und nur erlaubte Aktionen.
- Texte in der Karte werden maskiert, Farbwerte laufen über eine Allowlist.
- Riskante Aktionen (Sirene, Wecken) brauchen zwei Klicks.
- Der Manager verbindet sich nur mit GitHub (Versionsprüfung). Keine Zugangsdaten, keine Kamera-Zugriffe. Die Diagnose ist anonymisiert.

## Datenschutz

- Die Rückmeldeknöpfe (✓, ✕, *Rückmeldung geben*, *Wunsch vorschlagen*) senden nur nach deinem Klick an [feedback.meinesmartewelt.de](https://feedback.meinesmartewelt.de/). Übertragen werden Projekt, Version, Funktion und die Home-Assistant-Version, keine Namen, Entitäts-IDs, Adressen oder Protokolle.
- Das Popup lädt erst nach einem Klick die Seite auf feedback.meinesmartewelt.de. Dort kannst du Bilder anhängen. Individuelle Hilfe gibt es über das Ticketsystem: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).
- Welche Funktionen du schon bewertet hast, speichert die Karte in deinen Home-Assistant-Benutzerdaten (nur in deiner Installation).

## Meine smarte Welt

[YouTube](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1) · [Facebook](https://www.facebook.com/meinesmartewelt) · [Instagram](https://www.instagram.com/meinesmartewelt) · [TikTok](https://www.tiktok.com/@meinesmartewelt) · [GitHub](https://github.com/meine-smarte-welt) · [Blog](https://meinesmartewelt.de) · [Ticketsystem](https://meinesmartewelt.de/meine-tickets) · [Unterstützen](https://meinesmartewelt.de/linktree)

Folgen unterstützt meine Arbeit. Alle Funktionen bleiben ohne Abo, Folgen oder Spende nutzbar.

## Bekannte Einschränkungen

- **Neues nicht an echter Hardware getestet.** Übersicht, Sensoren und Ereignisse hat Thorsten mit 0.0.1 bestätigt. Alles Neue wurde nur gegen echte Home-Assistant-Klassen mit simulierten Reolink-Entitäten und im Browser mit Testdaten geprüft, Push nicht auf echten Smartphones.
- PTZ-Geschwindigkeit: Sie wirkt nur, wenn die Reolink-Integration den Dienst `reolink.ptz_move` mit Geschwindigkeit anbietet. Sonst fährt die Kamera mit ihrer eigenen Geschwindigkeit; Halten und Loslassen funktionieren trotzdem.
- Das Dashboard wird nur automatisch angelegt, wenn Lovelace im Speichermodus läuft. Im YAML-Modus bitte selbst ein Dashboard mit der Karte anlegen.
- Die Reolink-Integration liefert für Aufnahmen **keine Vorschaubilder**. Die Galerie zeigt deshalb pro Kamera das aktuelle Kamerabild (bei Akku-Kameras nur auf Knopfdruck) und eine Liste der Aufnahmen.
- **HD-Download:** Die hochauflösende Aufnahme wird über den Hauptstream der Reolink-Medienquelle gesucht und über die Startzeit zugeordnet. Direkter Download gelingt nur, wo die Reolink-Integration die Aufnahme als MP4 liefert (Home Hub, NVR). Sonst öffnet sie sich im Player.
- **Push-Tipp nach Wochen:** Die zugehörige Aufnahme wird anhand der Startzeit gesucht und erscheint nur, wenn sie unter den neuesten Aufnahmen der Galerie liegt (Anzahl in den Optionen).
- **Speicher:** Nach „Aktivieren“ lädt Home Assistant die Reolink-Integration neu. Ob deine Geräte einen Speichersensor überhaupt anbieten, hängt von Modell und SD-Karte ab.
- Das Icon-Set heißt `reolink_manager:logo` (Home Assistant erlaubt keine Namen mit Punkt wie `reolink_manager.mdi`; die offizielle MDI-Bibliothek lässt sich nicht erweitern).
- Ob eine Aufnahme im Browser abspielt, hängt vom Codec ab (H.265 geht nicht in jedem Browser). Dann hilft „In Home Assistant öffnen“.
- Push: Ob das Bild und der Tipp auf iOS und Android gleich funktionieren, ist offen. Auf dem Smartphone muss die Companion-App Benachrichtigungen erlauben.
- Die Zuordnung der Reolink-Entitäten (`translation_key`, Bezeichnung der Unique-ID) ist aus der Dokumentation abgeleitet. Bei Entitäten, die nicht erkannt werden, steht im Popup „nicht zugeordnet“. Bitte melde diese Fälle als Issue (ohne Zugangsdaten, IPs oder Seriennummern).
- Die Polarität des Schlafstatus (an = schläft) ist angenommen.
- Das Repository `meine-smarte-welt/reolink_manager` für die Versionsprüfung ist angenommen.
- Der Manager zeigt nur, was die Reolink-Integration liefert. Fehlt dort etwas, fehlt es auch hier.
- Übersetzungen (Deutsch, Englisch, Niederländisch) sind nicht von Muttersprachlern geprüft.
- Keine Anbindung an das Notification Center.

## Fehlerbehebung

- **Karte nicht gefunden:** Browser-Cache leeren (Strg+F5), prüfen, ob die Ressource `/reolink_manager_files/reolink-manager-card.js` eingetragen ist.
- **Kamera-Popup zeigt kein Live-Bild:** Ist die Kamera-Entität in der Reolink-Integration aktiviert (*Fließend*/Sub-Stream reicht)? Bei Akku-Kameras dauert das erste Bild länger.
- **Streams ruckeln oder brechen ab (auch in anderen Karten):** Das liegt nicht am Manager, er zeigt nur die Kamera-Entität der Reolink-Integration. Hilfreich sind: den Sub-Stream (*Fließend*) statt *Klar* verwenden, in den Optionen der Reolink-Integration das Protokoll wechseln (RTSP, RTMP oder FLV), den Hauptstream der Kamera auf H.264 statt H.265 stellen, WLAN-Signal prüfen und bei vielen Kameras im Home Hub die Bitrate senken. Ein Google Coral beschleunigt nur die Objekterkennung in Frigate, nicht das Anzeigen von Streams.
- **Keine Push-Nachricht:** Funktion `push`, mindestens ein Smartphone und eine Erkennungsart wählen. Im Zahnrad die Test-Nachricht senden, dann Sperrzeit prüfen.
- **Keine Geräte:** Ist der Reolink-Eintrag geladen? Im Zahnrad steht sein Status. Dann *Geräte neu einlesen*.
- **Diagnose:** Einstellungen → Geräte & Dienste → Reolink Manager → Diagnose herunterladen (anonymisiert).

## Versionshistorie

| Version | Änderung |
|---|---|
| **0.0.5** | Schnellere Aktualisierung (nur geänderte Geräte, gedrosselt, kein Neueinlesen bei fremden Registeränderungen), experimentelle Funktionen immer aktiv mit Rückmeldeknöpfen, neue Einstellungsbereiche Rückmeldung, Experimentell-Liste und Meine smarte Welt. |
| 0.0.4 | Neues Icon und Icon-Set, Speicher-Kategorie repariert, Steuerung als eigene Ansicht, Popup mit PTZ unter dem Live-Bild und Firmware am Ende, Galerie im Popup mit HD-Download, Push-Tipp öffnet bei späterem Aufruf die Aufnahme, Reolink-Einträge nachträglich abwählbar. |
| 0.0.3 | PTZ nur bei gedrückter Taste mit Geschwindigkeit, Push-Einstellungen in der Karte, Dashboard und Lovelace-Ressource automatisch. |
| 0.0.2 | Popup mit Scrollbalken, Live-Bild, Galerie, Push-Nachrichten. Übersicht, Sensoren, Ereignisse geprüft und immer aktiv. |
| 0.0.1 | Erste Veröffentlichung. Alles experimentell. |

## Datei-Integrität

Python-, JavaScript- und YAML-Dateien tragen in der ersten Zeile einen SHA-256-Hash des Inhalts ab Zeile 2. Prüfen: `tail -n +2 datei.py | sha256sum`. Für JSON-Dateien gilt diese Tabelle (SHA-256 über die ganze Datei):

| Datei | SHA-256 |
|---|---|
| `hacs.json` | `4e05738d8be8aa023f7d922544ed51f3aefbd0bb5fe89f9b7573e637c505d5ad` |
| `custom_components/reolink_manager/icons.json` | `b67ca9f86968bb7b07e93637b107963721a319cbc429b4c3bc4c9a9bc039f49a` |
| `custom_components/reolink_manager/manifest.json` | `b1c7fc6127492ec6e848ea4b6250047c29ae8ca8993b1f6df89933780729a017` |
| `custom_components/reolink_manager/strings.json` | `728b21982112b6c9e6bd3b12974f299d61d02034156197fc102b2c0b2915d80a` |
| `custom_components/reolink_manager/translations/de.json` | `728b21982112b6c9e6bd3b12974f299d61d02034156197fc102b2c0b2915d80a` |
| `custom_components/reolink_manager/translations/en.json` | `24e6c646a756921deeb2743bce7bdef7f8045e5d7eba8c6a2273e706cb0bc1aa` |
| `custom_components/reolink_manager/translations/nl.json` | `4f1d205c597a9c8728286e32858db7de862e8a767081293923fae16d4e9ef836` |

## Lizenz

MIT, siehe [LICENSE](LICENSE).
