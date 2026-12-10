| [🇩🇪<br>**Deutsch**](README.md) | [🇬🇧<br>**English**](README.en.md) | 🇳🇱<br>**Nederlands** |
|:-:|:-:|:-:|

[![Abonneren op YouTube](https://img.shields.io/badge/YouTube-Abonneren-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Volgen-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Volgen-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Volgen-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lezen-3b6642)](https://meinesmartewelt.de)
[![Steunen](https://img.shields.io/badge/Steunen-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

![Reolink Manager](docs/images/reolink_manager.webp)

# Reolink Manager

📖 Blogbericht: volgt op [meinesmartewelt.de](https://meinesmartewelt.de) (Duits)

Reolink Manager is een aanvulling voor Home Assistant. Het legt zich over de **officiële Reolink-integratie** en toont camera's, de Home Hub en gongs in één kaart met categorieën: Camera's, Batterij, Detecties, Updates, Opslag, Bediening en Hub.

De manager leest alleen de apparaten, entiteiten en statussen die de Reolink-integratie al levert. Hij praat **zelf niet met de camera's**. Daardoor worden accu-camera's (bijv. Argus) niet extra gewekt.

> **Belangrijk, versie 0.0.5:** Thorsten heeft overzicht, sensoren en gebeurtenissen met 0.0.1 op zijn installatie bevestigd. Alle andere functies (live-beeld, galerij, push, bediening, PTZ, verversen/wekken en alles uit 0.0.4 en 0.0.5) zijn **experimenteel, maar vanaf nu altijd actief en zichtbaar**. Ze hebben in de kaart het teken „Experimenteel”. Niets daarvan is al op echte camera's of smartphones bevestigd. Details in [EXPERIMENTELL.md](EXPERIMENTELL.md).

## Functies

| Categorie (tab) | Inhoud | Functie |
|---|---|---|
| Camera's | Status (online, offline, privémodus), slaapstatus, batterij, wifi-signaal | altijd |
| Batterij | Niveau, toestand, temperatuur, waarschuwingsniveaus laag en kritiek | altijd |
| Detecties | Beweging, persoon, voertuig, huisdier, dier, gezicht, pakket, bezoeker, babygehuil, fiets, met „laatst gewijzigd” | altijd |
| Updates | Firmware-updates van de apparaten met geïnstalleerde en nieuwe versie | altijd |
| Opslag | Gebruik van de SD-kaart of hub-opslag, voor zover de Reolink-integratie dit levert (uitgeschakelde sensoren zijn met `controls` in te schakelen) | altijd |
| Bediening | Uitklapmenu per apparaat: privémodus, opname, push, scène van de hub; in de popup ook sirene, licht (schrijft) | `controls` |
| Galerij | Opnames per camera als uitklapmenu, lage resolutie uit de mediabrowser, aantal instelbaar in de opties, afspelen in een overlay, HD-download; ook als uitklapmenu in de popup | `gallery` |
| Hub | Home Hub met aantal verbonden apparaten en scène | altijd |
| Tandwiel | Versie, status van de Reolink-integratie, selectie, opties, onderhoud, gebeurtenissenlogboek, experimenteel | altijd |

Altijd actief (bevestigd): de categorieën hierboven, overzichtssensoren (`sensors`) en gebeurtenissen op de Home Assistant-bus (`events`).

Experimenteel: live-beeld in de popup (`live`), galerij (`gallery`), pushmeldingen met beeld bij detectie (`push`), PTZ-bediening (`ptz`), verversen/wekken (`refresh`) en bediening (`controls`).

De camera-popup heeft nu een zichtbare schuifbalk. Met `live` toont hij bovenaan meteen een stilstaand beeld; een knop start de livestream en het indrukken van de PTZ-bediening schakelt automatisch naar de stream. De PTZ-pijlen bewegen de camera alleen zolang je ze ingedrukt houdt; de snelheid kies je boven het kruis.

De apparaatselectie in de opties bepaalt welke camera's, hubs en gongs helemaal verschijnen. Elke categorie heeft in de kaart een eigen schakelaar.

## Nieuw in 0.0.5

- **Snellere updates:** bij beweging of een nieuw accuniveau bouwt de manager alleen nog het betreffende apparaat opnieuw op en stuurt alleen deze wijziging naar de kaart. Tot nu toe werd bij elke statuswijziging alles opnieuw berekend en de volledige stand naar elke open kaart gestuurd, tot twee keer per seconde. In een test met 16 camera's daalde de hoeveelheid data per melding van ongeveer 18 KB naar ongeveer 1 KB
- Bij aanhoudende beweging gaan wijzigingen hoogstens één keer per seconde naar de kaarten. Verandert er niets zichtbaars (bijv. alleen een attribuut), dan wordt niets verstuurd
- Wijzigingen aan apparaten en entiteiten van **andere** integraties leiden niet meer tot opnieuw inlezen van de Reolink-apparaten (tot nu toe na elke registerwijziging in Home Assistant)
- De kaart tekent nieuwe data hoogstens één keer per schermbeeld en helemaal niet zolang het browsertabblad op de achtergrond staat. De open pop-up laadt zijn details alleen opnieuw als dat apparaat veranderd is
- **Experimentele functies zijn altijd actief en zichtbaar.** De hoofd- en losse schakelaars in de opties en `show_experimental` in de kaart vervallen. Opgeslagen waarden storen niet
- Op elke experimentele plek staat het teken **„Experimenteel”**. Beweeg er met de muis over (tik op een telefoon) voor ✓ (werkt) en ✕ (probleem melden). Na feedback verdwijnt het teken op die plek tot de volgende versie
- Nieuwe onderdelen in de instellingen van de kaart: **Feedback en wensen**, de **lijst van alle experimentele functies** en **Meine smarte Welt**
- Opties: het aantal galerijvideo's staat nu in de eerste stap

### Eerder in 0.0.4

- Nieuw pictogram: je geüploade pictogrammen zijn nu de integratiepictogrammen (`brand/`), plus een SVG-versie (`docs/images/icon.svg`)
- Pictogram vóór de titel van de kaart: aan en uit met `show_icon`, vrij te kiezen met `icon` (leeg = gekleurd Reolink-logo). De kaart registreert ook een pictogramset: `reolink_manager:logo` (eenkleurig) is overal in Home Assistant als pictogram bruikbaar
- De categorie **Opslag** was leeg omdat Reolink de opslagsensoren (SD-kaart, harde schijf) standaard **uitschakelt** en de manager uitgeschakelde entiteiten oversloeg. Nu verschijnt de hub of camera met een hint en, met de functie `controls` aan, een knop *Inschakelen*
- De categorie **Bediening** toonde dezelfde lijst als *Camera's*. Nu is het een uitklapmenu per apparaat met snelschakelaars (privémodus, opname, push) en de scène van de hub
- **Popup omgebouwd** (smartphone): live-beeld bovenaan, bij PTZ-camera's direct eronder het stuurkruis met snelheid, zoom en posities. Nieuwe volgorde: galerij, informatie, detecties, bediening, verversen, entiteiten, **firmware helemaal onderaan**
- **Galerij in de popup** (uitklapmenu) en nog steeds als eigen categorie. Elke opname heeft een knop voor **direct downloaden in hoge resolutie** (hoofdstream). Camera's die maar één stream leveren, openen de opname in hoge resolutie in de speler
- **Tik op de push**: kort na de melding opent het live-beeld. Wie later tikt (na meer dan 90 seconden), komt direct in de galerij en de bijbehorende opname wordt afgespeeld
- Opties van de integratie: de gekozen **Reolink-items** (met IP-adres) zijn nu achteraf weer uit te schakelen. Uitgeschakelde apparaten verdwijnen uit de kaart


### Eerder in 0.0.3

- PTZ: de camera beweegt alleen zolang je een pijl ingedrukt houdt. Loslaten stopt de camera, kort tikken beweegt hem maar een klein stukje. Er is een snelheid (langzaam, gemiddeld, snel) en een veiligheidsstop na 8 seconden
- Push-instellingen (smartphones, detecties, blokkeertijd) staan nu in de kaart onder *Instellingen* in plaats van in de opties van de integratie. De keuze werkt direct
- Een dashboard „Reolink Manager” met de kaart wordt automatisch aangemaakt als de functie `push` aan staat. Tikken op het pushbericht opent het en toont het live-beeld
- De Lovelace-resource van de kaart wordt nu echt automatisch geregistreerd (in 0.0.2 moest die handmatig worden toegevoegd)

### Eerder in 0.0.2

- Popup: zichtbare schuifbalk, de uitklapmenu's worden niet meer platgedrukt
- Live-beeld in de popup (`live`): meteen een stilstaand beeld, stream via knop, een PTZ-klik schakelt naar de stream
- Nieuwe categorie Galerij (`gallery`): uitklapmenu per camera met de nieuwste opnames (lage resolutie), aantal instelbaar in de opties
- Pushmeldingen (`push`): bij gekozen detecties gaat een bericht met het actuele beeld naar een of meer smartphones; een tik opent het dashboard met het live-beeld
- Overzicht, sensoren en gebeurtenissen zijn bevestigd en altijd actief

0.0.1: Eerste release.

## Vereisten

- Home Assistant 2025.6 of nieuwer
- De officiële [Reolink-integratie](https://www.home-assistant.io/integrations/reolink) is ingesteld. Je apparaten (bijv. Reolink Atlas PT Ultra, Argus 4 Pro, Argus 3 Ultra via de Home Hub) zijn daar al zichtbaar.

## Installatie

**HACS:** HACS → menu met drie puntjes → Aangepaste repositories → `https://github.com/meine-smarte-welt/reolink_manager` als categorie *Integratie* → Reolink Manager downloaden → Home Assistant herstarten.

**Handmatig:** Kopieer de map `custom_components/reolink_manager` naar `config/custom_components/` en herstart Home Assistant.

Daarna: Instellingen → Apparaten en diensten → Integratie toevoegen → **Reolink Manager**.

## Instellen

1. Kies de Reolink-items die de manager moet bekijken.
2. Kies onder *Configureren* de apparaten (leeg = alle), detectiesoorten, batterijdrempels (standaard laag 30 %, kritiek 15 %), offline-vertraging (standaard 120 s) en of gebeurtenissen worden verzonden.
3. Experimentele functies hoef je niet meer in te schakelen, sinds 0.0.5 zijn ze altijd actief en in de kaart gemarkeerd.
4. **Galerij:** aantal video's per camera (standaard 5), direct in de eerste stap van *Configureren*. De kaart laadt pas bij het uitklappen en gebruikt de lage resolutie.
5. **Push:** kies smartphones (`notify.mobile_app_…`, meerdere mogelijk), detectiesoorten (standaard persoon) en blokkeertijd (standaard 60 s) in de kaart onder *Instellingen* → *Pushmeldingen*, daar staat ook een testbericht. De integratie maakt het dashboard „Reolink Manager” met de kaart zelf aan (alleen als Lovelace in opslagmodus draait). Een tik op het bericht opent het en de kaart toont het live-beeld van de camera.

De kaart wordt automatisch als Lovelace-resource geregistreerd (in YAML-modus moet `/reolink_manager_files/reolink-manager-card.js?v=0.0.5` handmatig als module-resource worden toegevoegd).

## De kaart

```yaml
type: custom:reolink-manager-card
title: Reolink Manager
default_tab: cameras
```

Alles is in te stellen in de grafische editor. Belangrijke sleutels:

| Sleutel | Betekenis | Standaard |
|---|---|---|
| `show_cameras`, `show_battery`, `show_detections`, `show_updates`, `show_storage`, `show_gallery`, `show_controls`, `show_hub` | Categorie tonen | `true` |
| `live_auto` | Stilstaand beeld meteen laden bij openen van de popup (uit = alleen via knop, spaart accu-camera's) | `true` |
| `show_icon` | Pictogram vóór de titel tonen | `true` |
| `icon` | Pictogram vóór de titel (leeg = Reolink-logo, bijv. `mdi:cctv` of `reolink_manager:logo`) | leeg |
| `default_tab` | Starttab | `cameras` |
| `max_rows` | Maximaal aantal rijen | `50` |
| `zoom` | Schaling in procenten | `100` |
| `read_only` | Alle bedieningselementen verbergen | `false` |
| `entry_id` | Alleen bij meerdere Reolink Manager-items | leeg |

De kaart toont de bevestigde categorieën (Camera's, Batterij, Detecties, Updates, Opslag, Hub), de experimentele tabbladen Galerij en Bediening (gemarkeerd) en het tandwiel.

## Kleuren

In de editor onder *Kleuren* of via `color_*`-sleutels. Leeg = themastandaard. Toegestaan: hex, `rgb()`, `hsl()` en `var(--…)`.

| Sleutel | Betekenis |
|---|---|
| `color_tab_active` | Actieve tab |
| `color_success` / `color_warning` / `color_error` / `color_info` | Groen, oranje, rood, blauw |
| `color_row_icon` | Rijpictogrammen (overschrijft alle categorieën) |
| `color_live_banner` | Live-banner |
| `color_icon_<categorie>` | Pictogramkleur per categorie |

## Services

| Service | Werking |
|---|---|
| `reolink_manager.rescan` | Leest apparaten en entiteiten van de Reolink-integratie opnieuw in (wekt geen camera) |
| `reolink_manager.check_update` | Controleert direct op een nieuwe versie op GitHub |
| `reolink_manager.refresh_device` | Start een update van de entiteiten van een apparaat (experimenteel `refresh`, wekt accu-camera's) |

## Gebeurtenissen

Altijd actief zolang de optie „Gebeurtenissen verzenden” aan staat. Na de start geldt een rustfase van 60 s, zodat er geen vloed aan gebeurtenissen ontstaat.

| Gebeurtenis | Wanneer |
|---|---|
| `reolink_manager_device_offline` | Apparaat was langer dan de offline-vertraging offline |
| `reolink_manager_device_online` | Apparaat is na een offline-melding weer online |
| `reolink_manager_battery_low` | Batterij onder de drempel „laag” |
| `reolink_manager_battery_critical` | Batterij onder de drempel „kritiek” |
| `reolink_manager_update_available` | Firmware-update beschikbaar |

De gegevens bevatten `entry_id`, `device_id`, `name`, `model`, `kind`, bij batterij `battery`, bij updates `installed_version` en `latest_version`. Voorbeelden: [`examples/`](examples/).

## Sensoren

Altijd actief: Apparaten, Offline, Batterij laag, Batterij kritiek, Updates beschikbaar.

## Versieweergave en updatemelding

De versie staat in het tandwiel van de kaart (App-versie), bovenin de kaarteditor en in het opties-dialoog. De manager vraagt bij het starten en daarna elke 12 uur bij GitHub naar de nieuwste versie. Is er een nieuwere, dan verschijnt een oranje melding. Is GitHub niet bereikbaar, dan werkt alles gewoon door („controle niet mogelijk”). Zolang er nog geen release op GitHub staat, meldt de controle „geen release”.

## Experimentele functies

Sinds 0.0.5 zijn alle experimentele functies **altijd actief**. Er is geen schakelaar meer om ze te verbergen. Overal waar je zo'n functie bedient, toont de kaart het teken „Experimenteel”. Beweeg er met de muis over (tik op een telefoon) en kies ✓ als het bij jou werkt of ✕ als het niet werkt. Er wordt pas iets verstuurd na jouw klik op „Versturen”. De volledige lijst staat in de kaart onder *Instellingen → Experimenteel* en in [EXPERIMENTELL.md](EXPERIMENTELL.md). Wat iets wijzigt, verwijdert of verstuurt, blijft voorbehouden aan beheerders; sirene en wekken vragen twee klikken.

## Veiligheid

- Schrijvende acties van de kaart (schakelen, PTZ, verversen, opnieuw inlezen, update controleren) alleen voor beheerders. De details-opvraag is ook alleen voor beheerders.
- De backend controleert elke actie: alleen entiteiten die de manager zelf beheert en alleen toegestane acties.
- Teksten in de kaart worden geëscaped, kleurwaarden lopen via een allowlist.
- Riskante acties (sirene, wekken) vragen twee klikken.
- De manager verbindt alleen met GitHub (versiecontrole). Geen inloggegevens, geen toegang tot camera's. De diagnose is geanonimiseerd.

## Privacy

- De feedbackknoppen (✓, ✕, *Feedback geven*, *Wens voorstellen*) versturen alleen na jouw klik naar [feedback.meinesmartewelt.de](https://feedback.meinesmartewelt.de/). Verstuurd worden project, versie, functie en de Home Assistant-versie, geen namen, entiteit-ID's, adressen of logs.
- De pop-up laadt de pagina op feedback.meinesmartewelt.de pas na een klik. Daar kun je afbeeldingen toevoegen. Persoonlijke hulp via het ticketsysteem: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).
- Welke functies je al beoordeeld hebt, bewaart de kaart in je Home Assistant-gebruikersgegevens (alleen in jouw installatie).

## Meine smarte Welt

[YouTube](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1) · [Facebook](https://www.facebook.com/meinesmartewelt) · [Instagram](https://www.instagram.com/meinesmartewelt) · [TikTok](https://www.tiktok.com/@meinesmartewelt) · [GitHub](https://github.com/meine-smarte-welt) · [Blog](https://meinesmartewelt.de) · [Ticketsysteem](https://meinesmartewelt.de/meine-tickets) · [Steunen](https://meinesmartewelt.de/linktree)

Volgen steunt mijn werk. Alle functies blijven bruikbaar zonder abonnement, volgen of donatie.

## Bekende beperkingen

- **Nieuwe functies niet op echte hardware getest.** Overzicht, sensoren en gebeurtenissen heeft Thorsten met 0.0.1 bevestigd. Alles nieuws is alleen getest tegen echte Home Assistant-klassen met gesimuleerde Reolink-entiteiten en in de browser met testgegevens; push niet op echte smartphones.
- PTZ-snelheid: werkt alleen als de Reolink-integratie de service `reolink.ptz_move` met snelheid aanbiedt. Anders gebruikt de camera zijn eigen snelheid; ingedrukt houden en loslaten werken nog steeds.
- Het dashboard wordt alleen automatisch aangemaakt als Lovelace in opslagmodus draait. In YAML-modus maak je zelf een dashboard met de kaart.
- De Reolink-integratie levert **geen voorbeeldbeelden** voor opnames. De galerij toont daarom per camera het actuele camerabeeld (bij accu-camera's alleen op knopdruk) en een lijst met opnames.
- **HD-download:** De opname in hoge resolutie wordt in de hoofdstream van de Reolink-mediabron gezocht en op starttijd gekoppeld. Direct downloaden werkt alleen waar de Reolink-integratie de opname als MP4 levert (Home Hub, NVR). Anders opent ze in de speler.
- **Tik op de push na weken:** De bijbehorende opname wordt op starttijd gezocht en verschijnt alleen als ze bij de nieuwste opnames van de galerij hoort (aantal in de opties).
- **Opslag:** Na "Inschakelen" laadt Home Assistant de Reolink-integratie opnieuw. Of je apparaten helemaal een opslagsensor aanbieden, hangt af van model en SD-kaart.
- De pictogramset heet `reolink_manager:logo` (Home Assistant staat geen namen met een punt toe zoals `reolink_manager.mdi`; de officiële MDI-bibliotheek is niet uit te breiden).
- Of een opname in de browser afspeelt, hangt af van de codec (H.265 werkt niet in elke browser). Gebruik dan „Openen in Home Assistant”.
- Push: of beeld en tik op iOS en Android hetzelfde werken, is nog open. De companion-app moet meldingen mogen tonen.
- De toewijzing van Reolink-entiteiten (`translation_key`, einde van de unieke ID) is afgeleid uit de documentatie. Entiteiten die niet worden herkend, tonen „niet toegewezen” in de popup. Meld dit graag als issue (zonder inloggegevens, IP's of serienummers).
- De polariteit van de slaapstatus (aan = slaapt) is aangenomen.
- De repository `meine-smarte-welt/reolink_manager` voor de versiecontrole is aangenomen.
- De manager toont alleen wat de Reolink-integratie levert. Ontbreekt daar iets, dan ontbreekt het ook hier.
- Vertalingen (Duits, Engels, Nederlands) zijn niet door moedertaalsprekers gecontroleerd.
- Geen koppeling met het Notification Center.

## Problemen oplossen

- **Kaart niet gevonden:** Wis de browsercache (Ctrl+F5) en controleer of de resource `/reolink_manager_files/reolink-manager-card.js` is geregistreerd.
- **Camera-popup toont geen live-beeld:** is de camera-entiteit in de Reolink-integratie ingeschakeld (*Vloeiend*/substream volstaat)? Bij accucamera's duurt het eerste beeld langer.
- **Streams haperen of vallen weg (ook in andere kaarten):** dat ligt niet aan de manager, hij toont alleen de camera-entiteit van de Reolink-integratie. Wat helpt: de substream (*Vloeiend*) gebruiken in plaats van *Helder*, in de opties van de Reolink-integratie het protocol wisselen (RTSP, RTMP of FLV), de hoofdstream van de camera op H.264 in plaats van H.265 zetten, het wifi-signaal controleren en bij veel camera's de bitrate in de Home Hub verlagen. Een Google Coral versnelt alleen objectherkenning in Frigate, niet het afspelen van streams.
- **Geen pushbericht:** kies de functie `push`, minstens één smartphone en één detectiesoort. Stuur het testbericht in het tandwiel en controleer daarna de blokkeertijd.
- **Geen apparaten:** Is het Reolink-item geladen? De status staat in het tandwiel. Kies dan *Apparaten opnieuw inlezen*.
- **Diagnose:** Instellingen → Apparaten en diensten → Reolink Manager → Diagnose downloaden (geanonimiseerd).

## Versiegeschiedenis

| Versie | Wijziging |
|---|---|
| **0.0.5** | Snellere updates (alleen gewijzigde apparaten, gedoseerd, geen herinlezen bij registerwijzigingen van andere integraties), experimentele functies altijd actief met feedbackknoppen, nieuwe instellingsonderdelen feedback, experimentele lijst en Meine smarte Welt. |
| 0.0.4 | Nieuw pictogram en pictogramset, categorie Opslag gerepareerd, Bediening als eigen weergave, popup met PTZ onder het live-beeld en firmware onderaan, galerij in de popup met HD-download, late tik op de push opent de opname, Reolink-items achteraf uit te schakelen. |
| 0.0.3 | PTZ alleen bij ingedrukte knop met snelheid, push-instellingen in de kaart, dashboard en Lovelace-resource automatisch. |
| 0.0.2 | Popup met schuifbalk, live-beeld, galerij, pushmeldingen. Overzicht, sensoren, gebeurtenissen bevestigd en altijd actief. |
| 0.0.1 | Eerste release. Alles experimenteel. |

## Bestandsintegriteit

Python-, JavaScript- en YAML-bestanden hebben op de eerste regel een SHA-256-hash van de inhoud vanaf regel 2. Controleren: `tail -n +2 bestand.py | sha256sum`. Voor JSON-bestanden geldt deze tabel (SHA-256 over het hele bestand):

| Datei | SHA-256 |
|---|---|
| `hacs.json` | `4e05738d8be8aa023f7d922544ed51f3aefbd0bb5fe89f9b7573e637c505d5ad` |
| `custom_components/reolink_manager/icons.json` | `b67ca9f86968bb7b07e93637b107963721a319cbc429b4c3bc4c9a9bc039f49a` |
| `custom_components/reolink_manager/manifest.json` | `b1c7fc6127492ec6e848ea4b6250047c29ae8ca8993b1f6df89933780729a017` |
| `custom_components/reolink_manager/strings.json` | `728b21982112b6c9e6bd3b12974f299d61d02034156197fc102b2c0b2915d80a` |
| `custom_components/reolink_manager/translations/de.json` | `728b21982112b6c9e6bd3b12974f299d61d02034156197fc102b2c0b2915d80a` |
| `custom_components/reolink_manager/translations/en.json` | `24e6c646a756921deeb2743bce7bdef7f8045e5d7eba8c6a2273e706cb0bc1aa` |
| `custom_components/reolink_manager/translations/nl.json` | `4f1d205c597a9c8728286e32858db7de862e8a767081293923fae16d4e9ef836` |

## Licentie

MIT, zie [LICENSE](LICENSE).
