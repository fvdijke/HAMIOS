<p align="center">
  <img src="HAMIOS_LOGO.png" alt="HAMIOS Logo" width="200"/>
</p>

# HAMIOS 6

**Real-time HF-voortplanting en DX-monitor voor radioamateurs — Windows, macOS, Linux en Raspberry Pi**

> v6.2.0 · december 2026 · Frank van Dijke · *Ontwikkeld met Claude AI (Anthropic)*

[![Website](https://img.shields.io/badge/website-hamios.space-orange)](https://hamios.space)
[![Release](https://img.shields.io/github/v/release/fvdijke/HAMIOS?label=latest)](https://github.com/fvdijke/HAMIOS/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Raspberry%20Pi-blue)](https://github.com/fvdijke/HAMIOS/releases/latest)
[![Python](https://img.shields.io/badge/python-3.14-blue)](https://www.python.org)
[![Language](https://img.shields.io/badge/language-EN%20%7C%20NL-green)](https://github.com/fvdijke/HAMIOS)

<p align="center"><img src="https://hamios.space/images/v6beta/hamios6-propagation.webp" alt="HAMIOS 6 — propagatiekaart en padvoorspelling" width="900"/></p>

HAMIOS 6 is de actuele HAMIOS. Propagatie, DX-spots, satellieten, bliksem en je radio komen samen op een wereldkaart die het hele venster vult, met glazen panelen erboven — zes schermen, één klik van elkaar:

| Scherm | Wat je krijgt |
|---|---|
| 🗺 **Kaart** | Briefing met oordeel en aanbevelingen (klik = afstemmen), propagatiekaart per band vanaf je QTH, grijze lijn, DX-spots, WSPR, Mijn signaal, Watchlist, de padvoorspelling, live meteor scatter en NASA-vuurbollen |
| 📶 **Banden** | 24-uurs bandradar in je eigen tijd, bandactiviteit, openingen vandaag, spots per continent |
| 🛰 **Sats** | Passages met zichtbaarheid met het blote oog, vloeiend bewegende satellieten met footprints en banen, Doppler, raketlanceringen |
| ☀ **Ruimte** | Zonnedata, stormverwachting, ionosondes, zonnevlekken, live NASA SDO-beelden, kans op flares en meteor scatter (actieve zwerm, MS-index, live MSK144) |
| 📟 **Console** | Je radio via CAT (VFO, S-meter, PWR/SWR/ALC), werkbare stations op kans gesorteerd, beam-weergave en rotor |
| 📻 **Luisteren** | EiBi-omroepschema's, nummerstations en digitale-modefrequenties, één klik om af te stemmen |

Engels en Nederlands. Broncode: **[fvdijke/HAMIOS6](https://github.com/fvdijke/HAMIOS6)**.

## 🚀 HAMIOS 6 downloaden

Alle bestanden staan bij de **[nieuwste release](https://github.com/fvdijke/HAMIOS/releases/latest)** — één bestand, geen installatie.

| Platform | Bestand |
|---|---|
| Windows 10/11 (64-bit) | `HAMIOS6.exe` |
| macOS Apple Silicon (M1 en nieuwer) | `HAMIOS6-macOS-arm64.dmg` |
| macOS Intel | `HAMIOS6-macOS-intel.dmg` |
| Linux x86_64 | `HAMIOS6-linux-x86_64.AppImage` |
| Raspberry Pi 4/5, Linux arm64 | `HAMIOS6-linux-arm64.AppImage` (Raspberry Pi OS 13 of Ubuntu 24.04+) |

- **Windows:** zet `HAMIOS6.exe` in een eigen, lege map en start hem. SmartScreen kan waarschuwen omdat de EXE niet ondertekend is: *Meer info → Toch uitvoeren*.
- **macOS:** open de DMG en sleep HAMIOS 6 naar Apps. De app is niet door Apple ondertekend: open de eerste keer *Systeeminstellingen → Privacy en beveiliging* en klik op *Toch openen*.
- **Linux / Raspberry Pi:** `chmod +x HAMIOS6-linux-*.AppImage` en start hem.

HAMIOS 6 heeft een eigen map en eigen instellingen. Bij de eerste start kan hij je HAMIOS 5-instellingen overnemen; HAMIOS 5 zelf wordt nooit gewijzigd, dus beide kunnen naast elkaar geïnstalleerd blijven.

---

# HAMIOS 5.9.1 — vorige versie (Windows)

HAMIOS 5 houdt de klassieke panelen-interface. Hij wordt niet verder ontwikkeld, maar blijft beschikbaar: **[HAMIOS5.exe (v5.9.1)](https://github.com/fvdijke/HAMIOS/releases/tag/v5.9.1)**. De broncode van HAMIOS 5 staat in deze repository; de documentatie hieronder gaat over HAMIOS 5.

## Overzicht

HF Voortplanting & Atmosfeer Monitor geeft radioamateurs real-time inzicht in HF-voortplantingscondities, zonne-activiteit, DX-cluster-activiteit, korte-golfschema's, satelliettracking, bliksemdetectie en directe radiobediening — alles in een modern, volledig aanpasbare donkere GUI gebouwd met PySide6/Qt6.

**Volledig tweetalig** — schakel op elk moment tussen Engels en Nederlands via Instellingen → Over.

---

## ✨ Functies

| Categorie | Beschrijving |
|---|---|
| 💡 **Propagatie-advies** | Oordeel met onderbouwing en tot vijf aanbevelingen (band → mode + frequentie → richting → tijdvenster), bevestigd door echte WSPR-, DX-cluster- en PSKReporter-spots; gebeurtenissen (NOAA R/S/G, schokgolf, Bz, sporadic-E, meteorenzwermen), komende uren, uitleg in tooltips; klik → grootcirkelpad op de kaart en CAT-afstemming |
| 📡 **Gemeten propagatie** | Eén centraal model, gekalibreerd op de dichtstbijzijnde ionosonde (KC2G/GIRO) en NOAA D-RAP-absorptie, met dode zone; dag/nacht volgens de echte zon op je QTH |
| 📶 **Banden nu** | Kans per band (160m–6m) op dit moment, dag/nacht-oordeel en trend, MUF/LUF, klik om af te stemmen via CAT |
| 🗓 **Komende 24 uur** | Rollende bandheatmap vanaf nu met de MUF/LUF-curve op dezelfde tijdas |
| 📡 **Ionosondes** | Gemeten ionosfeer rond je QTH: foF2 → hoogste NVIS-band, MUF(3000) → hoogste DX-band, gemeten t.o.v. model, 12 dichtstbijzijnde stations |
| 🛰 **Satellietovergangen** | Overkomsten van je gevolgde satellieten voor de komende 24 uur (opkomst, duur, max. elevatie, richting) met een melding 5 minuten vooraf |
| ☀ **Zon / Ionosfeer** | SFI, SSN, K/A-index, röntgenklasse, realtime zonnewind (snelheid, dichtheid, Bz) |
| 🌩 **Stormprognose** | NOAA 3-daagse kans op geomagnetische storm (G1–G4+) en de 27-daagse vooruitblik |
| 📈 **Grafieken** | Kp 48 u, Bz 24 u, GOES-röntgen 24 u, zonne- en bandhistorie (24u/7d/30d/1j) |
| 🛰 **WSPR Live** | Echte WSPR-spots rond je QTH via wspr.live (→ jouw regio elders gehoord, ← verre stations gehoord in jouw regio) |
| 📡 **Live DX Spots** | DX-cluster, band-/continentfilter, heatmap, klik om af te stemmen |
| 📡 **PSKReporter** | FT8/FT4-ontvangstrapporten als paden op de kaart |
| 🌍 **Wereldkaart** | 4096×2048 kaart met overlays (zie hieronder) |
| 🪟 **Getegelde indeling** | Panelen sluiten altijd op elkaar aan; vier indelingen (Kaart centraal, Operating, Analyse, Standaard), verslepen om te herschikken, indeling vastzetten |
| ⚡ **Bliksem** | Live Blitzortung.org-feed, QRN-advies, nabijheidswaarschuwing |
| 🔔 **Meldingen** | Zon-, propagatie-, weer- en satellietmeldingen |
| 📻 **EIBI / FT8 / SpyStations** | Kortegolfschema, naslag digitale modes, nummerstations — alle met CAT-afstemming |
| 📟 **CAT-interface** | Yaesu, Kenwood/Elecraft, Icom CI-V — live frequentie in de header |
| 📐 **HAM Antenna Designer** | Meegeleverde antennecalculator, volgt de taal van HAMIOS |
| 💾 **Profielen** | Volledige werkruimten opslaan (instellingen + indeling + venstergeometrie) |
| 🌐 **Tweetalig** | Engels / Nederlands, omschakelen via Instellingen → Over |

---

## 🗺️ Kaart Overlays

Aan/uit via de **🗺 Overlays**-knop in de header:

- Dag/nacht-grens en grayline (NOAA-zonnecalculator, incl. refractie — binnen ~1°)
- **Aurora** — gemeten kans volgens NOAA OVATION, vloeiend groen → geel → rood
- **Propagatiekaart** — kans dat de gekozen band het pad van je QTH naar elk punt op aarde draagt (zelfde model als het advies, incl. dode zone)
- **HF-absorptie** — NOAA D-RAP: waar HF na een zonnevlam of protonen-event wordt geabsorbeerd
- Zon- en maanpositie met live fasepictogram en QTH-horizonindicator (▲/▼)
- Maidenhead-locatorraster — met de muis zie je de subsquares en de 6-tekens locator
- **DXCC-landcodes** — muis op een land toont alle prefixen
- Graticule (10° / 20° / 30° stap)
- Live DX-spots en **PSKReporter**-paden gekleurd per band
- Satellietposities, baanpaden, footprints
- Blikseminslagen met ripple-ringen en waarschuwingscirkels
- Grootcirkelpad vanaf je QTH (klik op de kaart of op een aanbeveling)

---

## 🚀 Installatie

### Kant-en-klaar EXE (Windows, geen Python nodig)

1. Download **[HAMIOS5.exe](https://github.com/fvdijke/HAMIOS/releases/tag/v5.9.1)** van de v5.9.1-release
2. Plaats in een lege map
3. Voer uit — de wereldkaart wordt **automatisch gedownload** bij eerste start (~1–4 MB)

### Vanaf bron

```bash
git clone https://github.com/fvdijke/HAMIOS.git
cd HAMIOS
pip install PySide6
pip install pyserial websocket-client   # optioneel
python HAMIOS5.py
```

### Afhankelijkheden

| Pakket | Vereist | Doel |
|---|---|---|
| PySide6 | ✅ Ja | GUI-framework (Qt6) |
| pyserial | Optioneel | CAT-radio-interface |
| websocket-client | Optioneel | Live bliksemdetectie |

---

## ⚙️ Configuratie

Alle instellingen worden opgeslagen in `hamios_config.json` (auto-gemaakt bij eerste start) en direct toegepast zonder herstart:

- **Station** — roepnaam, QTH (lat/lon of Maidenhead), modus, vermogen, antenne
- **Kaart** — graticule-stap, Maidenhead-/overlay-lettergrootte, zon-/maanpictogramgroottes
- **Bliksem** — vervagingsduur, waarschuwingsstralen, animatieschaal, piepinstellingen
- **Meldingen** — K-index-drempel, X-flarealert, satelliet-zone ping
- **CAT** — seriële poort, radiotype-voorinstellingen (FT-950, FT-817, TS-590, K3…)
- **Layout** — benoemde profielen opslaan/laden, snapraster

---

## 📟 CAT-radiobediening

Configureer via **⚙ Instellingen → CAT**. Ondersteunt:

- **Yaesu FT-950 / 2000 / DX-serie** — 8-cijferige FA-opdracht, standaard 38400 baud
- **Yaesu FT-817 / 857 / 897** — FA-opdracht
- **Kenwood / Elecraft** — 11-cijferige FA-opdracht
- **Icom CI-V** — binair BCD-protocol

Live frequentie weergegeven in de headerbalk. Klik op elke frequentie in het DX-, EIBI-, FT8- of SpyStations-paneel om direct af te stemmen.

---

## 🛰️ Satelliettracking

- TLE-gegevens van SatNOGS DB en AMSAT (Amateur, ISS, Weer, CubeSat), met bescherming tegen downloadblokkades en een waarschuwing bij verouderde data
- Baanmodel: Kepler + J2-storing — binnen ~10 km van SGP4 over een dag
- Realtime positie, instelbare baanpaden terug/vooruit, footprint
- **Paneel Satellietovergangen** — komende 24 uur: opkomst, aftelling, duur, max. elevatie, richting
- **Overkomstmelding** — 5 minuten vóór een overkomst (aan/uit en minimale elevatie in Instellingen → Meldingen)
- **Zone-ping** — toon wanneer een satelliet boven je horizon komt / eronder zakt

---

## ⚡ Bliksem / QRN

- Live WebSocket-feed van Blitzortung.org
- Geanimeerde ripple-ringen: centraal flits + 2 uitvouwende ringen (wit → geel → oranje)
- QRN-niveau op basis van inslagen binnen 2000 km van QTH
- Aanpasbare animatieschaal in **Instellingen → Bliksem**
- Headeralert + akoestische tik wanneer onweersbuien binnen drempel afstand liggen

---

## 📁 Bestandsstructuur

```
HAMIOS/
├── HAMIOS5.py              ← Ingangspunt
├── HAMIOS5.spec            ← PyInstaller build spec
├── hamios.ico
│
└── hamios5/                ← Python-pakket
    ├── mainwindow.py       ← Hoofdvenster + paneellay-out
    ├── mapview.py          ← Hardware-versnelde kaart (4096×2048)
    ├── layers.py           ← Bliksem-/satelliet-/DX-overlaylagen
    ├── panels5.py          ← Alle zwevende paneelwidgets
    ├── charts.py           ← NOAA data manager + grafiekwidgets
    ├── config.py           ← AppConfig dataclass (JSON-persistentie)
    ├── cat_interface.py    ← CAT-serieel-protocolimplementatie
    ├── cat_monitor.py      ← CAT-terminalvenster
    ├── settings_dialog.py  ← Instellingendialoog
    ├── sat_dialog.py       ← Satelliettrackingdialoog
    ├── spy_dialog.py       ← SpyStations-dialoog
    ├── eibi_dialog.py      ← EIBI korte-golfbrowser
    ├── ft8_dialog.py       ← FT8/digital frequentiereferentie
    ├── help_dialog.py      ← Doorzoekbare hulp
    └── theme.py            ← Donker themaconstanten
```

Automatisch gemaakte runtime-bestanden (niet in repository):

| Bestand | Beschrijving |
|---|---|
| `hamios_config.json` | Alle instellingen, paneelposities, CAT-config |
| `worldmap_eq.jpg` | Standaard resolutiekaart (automatisch gedownload) |
| `worldmap_eq_hires.jpg` | 4K-wereldkaart (automatisch gedownload) |
| `hamios_tle.json` | Satelliet TLE-gegevens (vernieuwd van CelesTrak) |
| `hamios_profiles.json` | Opgeslagen profielen (complete workspaces) |
| `HAMIOS_history.csv` | 90-daagse bandbetrouwbaarheidsgeschiedenis |

---

## 🙏 Gegevensbronnen

| Bron | Gegevens |
|---|---|
| [NOAA SWPC](https://www.swpc.noaa.gov/) | Zonne-gegevens, K-index, Bz, X-straal, stormprognose |
| [DXWatch.com](https://dxwatch.com/) | Live DX-cluster |
| [Blitzortung.org](https://www.blitzortung.org/) | Wereldwijde bliksemdetectie (WebSocket) |
| [eibispace.de](https://www.eibispace.de/) | EIBI korte-golfschema's (Eike Bierwirth) |
| [CelesTrak](https://celestrak.org/) | Satelliet TLE-gegevens (Dr. T.S. Kelso) |
| [Wikimedia Commons](https://commons.wikimedia.org/) | NASA Blue Marble wereldkaart |

Alle verbindingen gebruiken standaard HTTPS/WebSocket. Geen persoonlijke gegevens worden verzonden.

---

## 📋 Changelog

### v5.9.1 — November 2026
- **Veel lichter en sneller**: processor in rust van ~33 % naar ~3 % van één kern (tabellen worden in één keer gevuld en alleen gewijzigde cellen bijgewerkt); opstarten van ~10 s naar ~4 s (tijdzone van de QTH één keer op de achtergrond geladen en onthouden); een instelling toepassen van ~4,6 s naar ~0,1 s; EIBI-venster opent binnen een seconde; vloeiender pannen op de kaart
- **Help volledig bijgewerkt**: hoe je panelen indeelt (splitsen, tabbladen, tabs verhuizen, wisselen, sluiten en terughalen), alle functies van v5.9, opstartscherm en updates, CAT-types en rotor, HAM Antenna Designer
- EIBI: de kopregel van het planningsbestand staat niet meer als zender in de lijst
- **Geen HTTP 429 meer van Wikimedia en PSK Reporter**: HAMIOS meldt zich nu met een contactadres (dat eist Wikimedia), en de opstartcontrole gebruikt een lichte aanvraag in plaats van een echte PSKReporter-zoekopdracht (die meetelde voor de limiet van één per 5 minuten) of een volledige kaartdownload

### v5.9 — November 2026
- **Mijn signaal**: waar je eigen roepnaam het afgelopen uur gehoord is (PSKReporter en WSPR) — ontvangers, verste afstand en beste SNR per band
- **Padvoorspelling**: kans per band voor de komende 24 uur op het pad naar elke plek (klik op de kaart, aanbeveling, locator of roepnaam), met de beste vensters
- **Watchlist**: gezochte roepnamen, prefixen of landen; melding, Windows-melding en geluid als ze gespot worden op een band die op dat pad open is
- **Azimutale kaart** rond je QTH (richting = antennerichting), met DX-spots; klik om een rotor te draaien (Yaesu GS-232 of Hamlib rotctld)
- **Model vs werkelijkheid**: per band hoe vaak het propagatiemodel klopt met echte WSPR/PSKReporter-paden (30 dagen bewaard)
- **Doppler**: Doppler-gecorrigeerde down- en uplink van gevolgde satellieten (SatNOGS-zenders), afstemmen of volgen via CAT
- **CAT via Hamlib rigctld en flrig**: vrijwel elke radio
- **Volledige DXCC-database (cty.dat)**, maandelijks bijgewerkt
- **Propagatiemodel**: D-laag-absorptie bij beide einden van lange paden telt mee — geen open lage banden meer naar de andere kant van de wereld op het middaguur
- Update-label ook in de kopbalk en bij Instellingen → Over; ongebruikte Sporadic-E-module verwijderd

### v5.8.4 — November 2026
- **Versiecontrole**: het opstartscherm controleert op GitHub of er een nieuwere versie is en toont **UPDATE BESCHIKBAAR** (klik opent de downloadpagina); stil als je offline bent
- **Volledige codecontrole** — 18 verbeteringen, uiterlijk ongewijzigd:
  - Kp- en röntgengrafiek toonden de oudste meting als huidige waarde (Kp van ~45 u geleden); nu de nieuwste
  - Een locator van 6 tekens in Instellingen gaf coördinaten tot ~70 km naast het midden van het vak
  - Het ophalen van DX-clusterspots startte alleen via een lettergrootte-instelling; elke instellingenwijziging gaf een extra ophaalronde
  - Het bandverloop staat nu in `config/` (het oude bestand wordt automatisch samengevoegd) en de Bz-kolom wordt gevuld
  - Maanpositie nauwkeuriger (fout van ~1,7° naar ~0,1°)
  - Stormprognose volgt de NOAA-indeling (G3–G5 is één kans; geen nep-0 % voor G4+)
  - Propagatie-overzicht: DX-routes uit het model voor je eigen QTH (niet meer vaste Europa-regels); Sporadic-E-seizoen voor het zuidelijk halfrond
  - Advies in AM gebruikt telefoniefrequenties (was FT8); FM alleen op 10m/6m
  - CAT: binair protocol voor FT-817/857/897 (werkte niet), modus-commando Kenwood/Elecraft, Icom-echo en modus instellen, nieuw type voor FT-991/710/DX10/DX101 (frequentie met 9 cijfers)
  - EXE: de lokale klok volgt weer de tijdzone van de QTH (timezonefinder ontbrak)
  - Robuuster: NOAA-ophaalronde, bliksemverbinding, WSPR bij QTH-wijziging en afsluiten; eigen-continentfilter klopt ook voor West-Afrika, Midden-Oosten en Europees Rusland

### v5.8.3 — September 2026
- **Propagatie-overzicht** is terug: het advies-paneel met kaartjes van vóór v5.7, als extra paneel naast Propagatie Advies — elf vaste kaartjes (beste banden, geomagnetisch, zonactiviteit, zonnewind, flares, dagdeel, mode/vermogen, aurora-absorptie, sporadic-E, DX-routes, algeheel), met bandpercentages uit het gekalibreerde model
- Een kaartje waarvan de inhoud verandert krijgt 5 minuten een knipperende stip
- Een tabgroep met maar één zichtbaar paneel toont dat nu als gewoon paneel met eigen titelbalk

### v5.8.2 — September 2026
- **Veel lager CPU-gebruik**: in rust van ~16 % naar ~4 % van één kern — bliksemstippen worden gecachet en alleen de gebieden rond de uitdijende inslagringen worden hertekend in plaats van de hele kaart
- **HF-absorptie (D-RAP)**: een statusregel op de kaart toont het tijdstip van de NOAA-gegevens en de hoogste absorptie, zodat een lege laag bij een rustige zon niet meer kapot lijkt

### v5.8.1 — September 2026
- **Thema's** (Instellingen → Layout): **Nacht** (standaard), **Dag** (licht) en **Goed leesbaar** (hoog contrast, grotere letters)
- **Thema-designer**: stel een eigen thema samen — achtergronden, tekst, accent- en statuskleuren, lettergrootte — met live voorbeeld en contrastcontrole
- Een nieuw thema wordt na een herstart toegepast; de knop **Nu herstarten** bewaart alles en start HAMIOS opnieuw

### v5.8 — September 2026
- **HAM Antenna Designer v3.0.1** (📐-knop), volledig herzien:
  - **Juiste draadlengtes**: isolatie wordt relatief aan blanke draad toegepast; eerdere versies knipten draadantennes 2–5 % te kort
  - **Bandplan** van IARU-regio 1 of 2, 60 m toegevoegd
  - **SWR** uit de complexe impedantie, gemeten achter de balun/unun
  - **Aanpasnetwerken** voor reële en complexe belastingen, elk gecontroleerd, met E12-waarden
  - **Kabelverlies** voor alle 44 kabels, inclusief het extra verlies door SWR op de kabel
  - **SWR-sweep** van de antenne zoals gebouwd, en **stralingspatronen** berekend uit de geometrie boven echte bodem
- **Nieuwe antennetekeningen**: straler, counterpoise, voedingslijn, balun/unun en aardpunt duidelijk aangegeven, zonder tekst over de tekening; dag/nacht-thema, 2D/3D, printbare SVG-export
- **Nieuw Smith-kaartlogo** voor de antenne-designer

### v5.7 — September 2026
- **Eén propagatiemodel, gekalibreerd op de echte ionosfeer**: dichtstbijzijnde ionosonde (KC2G/GIRO) en NOAA D-RAP-absorptie; dode zone op korte paden; dag/nacht volgens de echte zon op je QTH
- **Slim propagatie-advies**: aanbevelingen bevestigd door echte WSPR-, DX-cluster- en PSKReporter-spots, gebeurtenissen, komende uren, uitleg in tooltips, pad op de kaart
- **Getegelde paneelindeling**: vier indelingen (Kaart centraal, Operating, Analyse, Standaard) en indeling vastzetten
- **Nieuwe panelen**: Ionosondes (gemeten ionosfeer) en Satellietovergangen met een melding vooraf
- **Nieuwe kaartlagen**: propagatiekaart vanaf je QTH per band en NOAA D-RAP HF-absorptie; vloeiende OVATION-aurora
- **Nauwkeurigheid**: grayline en dag/nacht-grens lagen tot ~6° (≈25 min) te ver naar het oosten — nu binnen ~1°; satellietposities zaten honderden km ernaast — nu ~10 km
- **Data**: echte WSPR-spots via wspr.live, realtime zonnewind (Bz), 27-daagse vooruitblik; NOAA-data alleen downloaden als die veranderd kan zijn
- **Bediening**: vinkjes met een amberkleurige V, uitklappijltjes, resterende Nederlandse teksten vertaald, HAM Antenna Designer volgt de taal van HAMIOS
- **Snelheid en afwerking**: processorgebruik tijdens gebruik ~120 % → ~25 %, propagatiemodel 2,5× sneller; volledig tweetalig (EIBI, FT8, SpyStations, CAT, Help); maanfase zoals gezien vanaf je QTH; menu's sluiten bij een klik elders; nieuwe installaties starten zonder overlays

### v5.6 — September 2026
- Satelliet-TLE-data van SatNOGS en AMSAT met bescherming tegen downloadblokkades en een waarschuwing bij verouderde data
- Kaart tekent circa twee keer zo snel; mouse-over voor DXCC-prefixen en Maidenhead-squares; FT8-frequenties in MHz

### v5.5 — Juli 2026
- **Nieuwe antennetool — HAM Antenna Designer**: de ingebouwde antennecalculator is vervangen door de zelfstandige HAM Antenna Designer (📡 Antenna-knop) — 20+ gedocumenteerde antenneontwerpen (verticals, dipolen, EFHW, loops, Yagi, Moxon, quad, J-pole, SWL-ontvangstantennes), onderbouwde formules, bouwadvies, schematische tekeningen, SWR-tabel, Smith-diagram, stralingspatronen en voedingslijnverlies-vergelijking
- **TLE-caching gerepareerd**: satelliet-TLE-data wordt niet meer bij elke start opnieuw gedownload — een bestaande cache wordt nu correct herkend en alleen bij ontbreken eenmalig gedownload
- **TLE-leeftijd zichtbaar**: splash-scherm en Satellietvenster tonen nu hoe oud de gecachte TLE-data is (bijv. "34 KB · 3 d"); handmatig verversen via ↻-knop ongewijzigd
- **Snellere start**: hoofdvenster wordt niet meer twee keer opgebouwd bij ingeschakeld splash-scherm — halveert de opstarttijd en verwijdert dubbele achtergrondverbindingen (Blitzortung WebSocket, timers)
- **EiBi-taalcodes gecorrigeerd**: `SWA` (Swahili) en `SWE` (Zweeds) vertalen nu correct (voorheen dode `SW`-entries)
- **Vertaalfix**: ontbrekende Nederlandse tekst voor satelliet-cachestatus ("{n} satellieten uit cache")
- **Codekwaliteit**: grote opschoonronde — ongebruikte imports, dode code en dubbele definities verwijderd in alle modules; unittest-suite gerepareerd (39 tests groen)

### v5.4 — Juni 2026
- **Profielbeheer**: Volledige werkruimten opslaan/laden (config + paneellay-out + venstergeometrie) als benoemde profielen of standaard backup
- **MUF/LUF Prognose Panel**: 24-uur Maximaal/Minimaal Bruikbare Frequentievisualisatie met rasterlijnen, bandzonekleuren en real-time indicator
- **WSPR Live Feed**: Real-time WSPR QSO-tabel met sorteerbare kolommen (roepnaam, grid, frequentie, SNR, afstand, pad, UTC-tijd)
- **Paneel-zichtbaarheid knop**: Snelle 🪟 header-knop om paneelzichtbaarheid in/uit te schakelen zonder instellingen te openen
- **Online bron monitoring**: 9-categorie connectiviteitscontrole op splash-scherm (NOAA, CelesTrak, WSPRnet, DXWatch, PSK Reporter, Blitzortung, EIBI, Wikimedia, HamQSL)
- **Verbeterde headers**: Betere contrast en organisatie op alle panelen
- **Grafieken verbeteringen**: MUF/LUF-prognose met bandzone-achtergrondkleuring, rasterlijnen en schoon minimaal ontwerp

### v5.2 — Juni 2026
- **EIBI**: lijst nu standaard gesorteerd op kHz (numeriek); stationsnaam verplaatst naar tweede kolom
- **Satelliettracking**: aanpasbare baanpadelijnbreedte (Instellingen → Kaart)
- **Instellingen / Kaart-tabblad**: alle besturingselementen worden nu live toegepast (geen herstart nodig); labels volledig vertaald EN/NL

### v5.1 — Mei 2026
- Header-klok tijdzone automatisch afgeleid van QTH-coördinaten (via `timezonefinder`)
- Graceful fallback naar OS-systeemtijdzone als `timezonefinder` niet is geïnstalleerd
- Splash-schermcontroles: maptoegang (maken/schrijven/lezen/verwijderen) + internetconnectiviteit

### v5.0 — Mei 2026
- Volledige herschrijving naar PySide6 / Qt6
- Hardware-versnelde wereldkaart — geen PIL/Pillow-afhankelijkheid
- Kant-en-klaar EXE — geen Python-installatie vereist

---

## 🤝 Bijdragen

Issues en pull requests zijn welkom. Zie [CONTRIBUTING.md](CONTRIBUTING.md).

---

*© 2026 Frank van Dijke · Open-source radioamateur-software*
*Ontwikkeld met [Claude AI](https://claude.ai) (Anthropic) · PySide6 · Python 3.10+*
