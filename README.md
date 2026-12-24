# Shin Pokémon Rot/Blau – Deutsche Lokalisierung (BPS-Patches)

Deutsche Übersetzung von **Shin Pokémon** (Master-Zweig, Version 1.25.0) als
BPS-Patches. Dieses Repository enthält **nur Patches und diese README** – keine
ROMs, keinen Quellcode und keine Build-Werkzeuge.

- Release-Tag / Projektversion: **`v1.25.0M-de`**
- In-Game-Version bleibt unverändert: **`v1.25.0M`** (`HACK_VERSION = 16`)
- Stand: 24.12.2026

## Inhalte

| Datei                                         | Ziel-ROM     |
| --------------------------------------------- | ------------ |
| `shin_pokemon_red_de_v1.25.0M-de.261224.bps`  | Pokémon Rot  |
| `shin_pokemon_blue_de_v1.25.0M-de.261224.bps` | Pokémon Blau |

SHA256 der Patches:

```text
3d12d27818ba5f478f011bb1eebe0728817cf68886a0a0b2f112177cb47be965  shin_pokemon_red_de_v1.25.0M-de.261224.bps
d2ea7e081b4c667715801a5c549197781d11243b6cbbc884ea7c35538d024605  shin_pokemon_blue_de_v1.25.0M-de.261224.bps
```

Die Patches setzen die **englische Shin-Pokémon-ROM v1.25.0 (Master)** voraus,
also das Ergebnis von jojobear13s offiziellem Upstream-Patch auf einer
rechtmäßigen USA-Red-/Blue-ROM. Die übrigen Varianten (u. a. Grün, Japanese Red/Blue, Lite und `_origback`) sind bisher nicht Bestandteil der Übersetzung.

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

## Anwendung

1. USA-ROM mit dem offiziellen jojobear13-BPS-Patch zu Shin Pokémon EN v1.25.0 patchen.
2. Die resultierende Shin-EN-ROM mit dem passenden deutschen BPS-Patch patchen.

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
