# Shin Pokémon Rot/Blau/Grün – Deutsche Lokalisierung

Deutsche Übersetzung von **Shin Pokémon** (Master-Zweig, Version 1.25.0) als
BPS-Patches für Rot, Blau, Grün, die Origback-Varianten sowie Red-JP und
Blue-JP. Dieses Repository enthält **nur Patches und diese README** – keine
ROMs, keinen Quellcode und keine Build-Werkzeuge.

- In-Game-Version bleibt unverändert: **`v1.25.0M`**
- Stand: 28.12.2026

## Inhalte

| Datei | Ziel-ROM |
| --- | --- |
| `shin_pokemon_blue_de_v1.25.0M-de.261224.bps` | Pokémon Blau |
| `shin_pokemon_blue_origback_de_v1.25.0M-de.261224.bps` | Pokémon Blau (Origback) |
| `shin_pokemon_bluejp_de_v1.25.0M-de.261224.bps` | Pokémon Blau-JP |
| `shin_pokemon_bluejp_origback_de_v1.25.0M-de.261224.bps` | Pokémon Blau-JP (Origback) |
| `shin_pokemon_green_de_v1.25.0M-de.261224.bps` | Pokémon Grün |
| `shin_pokemon_red_de_v1.25.0M-de.261224.bps` | Pokémon Rot |
| `shin_pokemon_red_origback_de_v1.25.0M-de.261224.bps` | Pokémon Rot (Origback) |
| `shin_pokemon_redjp_de_v1.25.0M-de.261224.bps` | Pokémon Rot-JP |

SHA256 der Patches:

```text
809d9dd13f91eafa3b7659180e99a639cb1e253a78164823426668b985fa6608  shin_pokemon_blue_de_v1.25.0M-de.261224.bps
e5fc4540e0e4dd1183d635a6e516228d4b7c28a344db7af1590416be76ee50af  shin_pokemon_blue_origback_de_v1.25.0M-de.261224.bps
f40a0506b2282da95de951961ccc2602b545ca8bb4980898ad0e045d89897fb6  shin_pokemon_bluejp_de_v1.25.0M-de.261224.bps
aa740315eccfce5c033508ac447aa4f4010f1a9dbd78823484fa1c6c621f7e9a  shin_pokemon_bluejp_origback_de_v1.25.0M-de.261224.bps
3703e68279674b38c8d4223affb5592492c758e69467d492bc6fe2722f96c5d9  shin_pokemon_green_de_v1.25.0M-de.261224.bps
6815d9ffebd3220ea72e9493460dc3b05543a942160de6f53814c476155667cf  shin_pokemon_red_de_v1.25.0M-de.261224.bps
8c0951eb42e0a28a596552214b51358e7de3854661befdacdeaf59ce64be3bc2  shin_pokemon_red_origback_de_v1.25.0M-de.261224.bps
ab206dd0d1f2a0bcf08c5e5914a4ab65ed50988eb0d32f6a9666ea32c62156ec  shin_pokemon_redjp_de_v1.25.0M-de.261224.bps
```

Die Patches setzen jeweils die passende **englische Shin-Pokémon-ROM v1.25.0
(Master)** voraus (Ergebnis des offiziellen jojobear13-Patches auf einer
rechtmäßigen USA-ROM). Abgedeckt sind Rot, Blau, Grün, die Origback-Varianten
sowie Red-JP und Blue-JP (inkl. Blue-JP-Origback). Der Lite-Branch ist bisher nicht
Bestandteil.

## Voraussetzungen

Du benötigst:

1. Eine **eigene, rechtmäßige Kopie** von Pokémon Red bzw. Blue (USA):
   - **Red:** SHA1 `EA9BCAE617FDF159B045185467AE58B2E4A48B9A`, CRC32 `9F7FDD53`
   - **Blue:** SHA1 `D7037C83E1AE5B39BDE3C30787637BA1D4C48CE2`, CRC32 `D6DA8A1A`
2. Den passenden **offiziellen BPS-Patch von jojobear13** aus dem
   [Upstream-Release 1.25.0](https://github.com/jojobear13/shinpokered/releases/tag/1.25.0)
   für die gewählte Variante (Rot, Blau, Grün, Red_origback, Blue_origback,
   Red-JP, Blue-JP oder Blue-JP_origback).

## Anwendung

1. Die passende USA-ROM (Red oder Blue) mit dem offiziellen jojobear13-BPS-Patch
   der gewünschten Variante zu Shin Pokémon EN v1.25.0 patchen.
2. Die resultierende Shin-EN-ROM mit dem passenden deutschen BPS-Patch aus
   diesem Repository patchen.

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
