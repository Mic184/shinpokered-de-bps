# Shin Pokémon Rot/Blau – Deutsche Lokalisierung (BPS-Patches)

Deutsche Übersetzung von **Shin Pokémon** (Master-Zweig, Version 1.25.0) als
BPS-Patches. Dieses Repository enthält **nur Patches und diese README** – keine
ROMs, keinen Quellcode und keine Build-Werkzeuge.

- Release-Tag / Projektversion: **`v1.25.0M-de`**
- In-Game-Version bleibt unverändert: **`v1.25.0M`** (`HACK_VERSION = 16`)
- Stand: 24.12.2026

## Inhalte

| Datei | Ziel-ROM | Patch-SHA256 |
|---|---|---|
| `shin_pokemon_red_de_v1.25.0M-de.261224.bps` | Pokémon Rot (DE-Shin) | `3d12d27818ba5f478f011bb1eebe0728817cf68886a0a0b2f112177cb47be965` |
| `shin_pokemon_blue_de_v1.25.0M-de.261224.bps` | Pokémon Blau (DE-Shin) | `d2ea7e081b4c667715801a5c549197781d11243b6cbbc884ea7c35538d024605` |

Die Patches setzen die **englische Shin-Pokémon-ROM v1.25.0 (Master)** voraus,
also das Ergebnis von jojobear13s offiziellem Upstream-Patch auf einer
rechtmäßigen USA-Red-/Blue-ROM.

## Voraussetzungen

Du benötigst:

1. Eine **eigene, rechtmäßige Kopie** von Pokémon Red (USA) bzw. Blue (USA):
   - **Red:** SHA1 `EA9BCAE617FDF159B045185467AE58B2E4A48B9A`, CRC32 `9F7FDD53`
   - **Blue:** SHA1 `D7037C83E1AE5B39BDE3C30787637BA1D4C48CE2`, CRC32 `D6DA8A1A`
2. Den passenden **offiziellen BPS-Patch von jojobear13** (Release `1.25.0`):
   - [jojobear13/shinpokered](https://github.com/jojobear13/shinpokered)
   - [Upstream-Release 1.25.0](https://github.com/jojobear13/shinpokered/releases/tag/1.25.0)
   - Red: `shin_pokemon_red_v1.25.0.260318.bps`
   - Blue: `shin_pokemon_blue_v1.25.0.260318.bps`
3. Einen BPS-fähigen Patcher, z. B. [Flips](https://github.com/Alcaro/Flips)

## Anwendung (zwei Schritte)

Die BPS-Patches prüfen die CRC32 der Ausgangs-ROM. Eine falsche oder beschädigte
ROM wird abgelehnt.

### Schritt 1: USA-ROM → Shin Pokémon EN v1.25.0

Wende den offiziellen jojobear13-BPS-Patch auf deine USA-ROM an:

```sh
flips --apply shin_pokemon_red_v1.25.0.260318.bps pokemon_red_usa.gbc shin_en_red.gbc
flips --apply shin_pokemon_blue_v1.25.0.260318.bps pokemon_blue_usa.gbc shin_en_blue.gbc
```

Erwartete CRC32 der Zwischen-ROMs:

- Shin EN Red: `699F59EF`
- Shin EN Blue: `EBA69FDD`

### Schritt 2: Shin EN → Deutsche Shin-ROM

Wende unseren deutschen Patch auf die Shin-EN-ROM an:

```sh
flips --apply shin_pokemon_red_de_v1.25.0M-de.261224.bps shin_en_red.gbc shin_de_red.gbc
flips --apply shin_pokemon_blue_de_v1.25.0M-de.261224.bps shin_en_blue.gbc shin_de_blue.gbc
```

Erwartete SHA256 der fertigen deutschen ROMs:

- Red: `2c910b3943cc7d6145d3722ae37fc40aa887668f8f010df51d05b1e03f0b0db6`
- Blue: `e2b1e878c5f54f8628e244e5b5dee34839737029da57b0acaa89b50c8c7e4336`

Die fertigen `.gbc`-Dateien können in einem Game-Boy-/GBC-Emulator (z. B.
Gearboy oder einem BPS-/Emulator-fähigen Setup) geladen werden.

## Umfang & Hinweise

- Übersetzt ist der **Master-Zweig** von Shin Pokémon (Rot/Blau). Es gibt
  **keine** Patches für Lite, Green, Japanese Red/Blue oder `_origback`.
- Getestet wurde die Kompatibilität mit:
  - Shin-DE ↔ Shin-EN: Link-Kampf und Trading
  - Orig-DE ↔ Orig-EN: Trading-Baseline
  - Shin-EN ↔ Orig-EN: Trading
  - Link-Kampf zwischen Shin und Original-ROMs ist durch den
    Shin-Master-Handshake absichtlich blockiert (kein Fehler der Übersetzung).
- Shins interne `EmulatorChecks` bleiben unverändert aktiv. In Gearboy kann
  daher die bekannte Mode-3-Meldung erscheinen; das Spiel läuft weiter.
- Die Prüfung erfolgte automatisiert in Gearboy; physische Hardware, SGB und
  physischer Drucker wurden nicht getestet.
- Die Patches enthalten ausschließlich die Änderungen gegenüber der offiziellen
  Shin-EN-ROM v1.25.0. Sie enthalten weder ROMs noch Quellcode.

## Credits & Danksagung

- **Shin Pokémon:** jojobear13 und das Shin-Pokémon-Team –
  [jojobear13/shinpokered](https://github.com/jojobear13/shinpokered)
- **pret/pokered-Disassembly & Team:** Grundlage für Disassembly, Code-Kommentare
  und Build des Fan-Projekts – [pret/pokered](https://github.com/pret/pokered)
- Weitere Mitwirkende und vollständige Danksagung: siehe Upstream-`README.md`
  unter „Credits / Special Thanks“.
- Die deutsche Lokalisierung ist ein eigenständiges Fan-Projekt, das auf Shin
  Pokémon aufsetzt.

## Rechtliches / Marken

Die ursprünglichen Pokémon-Spiele (Pokémon Rot/Blau) sowie alle damit
verbundenen Rechte, Marken und Inhalte gehören **GAME FREAK inc., Creatures
Inc. und Nintendo**. Pokémon, Pokémon-Charakternamen und Game Boy sind Marken
von Nintendo.

Shin Pokémon und diese deutsche Lokalisierung sind unabhängige,
nicht-kommerzielle Fan-Projekte und stehen in keiner Verbindung zu Nintendo,
Creatures Inc. oder GAME FREAK inc.; alle Rechte der ursprünglichen
Rechteinhaber bleiben unberührt.

Dieses Repository verteilt **keine ROMs und keinen Quellcode**, sondern nur
BPS-Patches. Die Nutzer müssen eigene, rechtmäßige ROM-Kopien besitzen und
wenden die Patches selbst an.
