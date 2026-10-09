# SUMO Decal Generator

Maakt een achtergrond voor sumo-gui (decals): de tool haalt zelf een luchtfoto op, of tekent een kaart uit je `.osm`, voor precies het gebied van je netwerk. Je kunt ook eigen beelden plaatsen en in stukken knippen.

**Openen:** https://wimmichiels76.github.io/sumo-tools/sumo_decal_tool.html

## Wat je nodig hebt

- Je SUMO-netwerk (`.net.xml`) met geografische projectie (standaard bij een import uit OSM).
- Voor een OSM-kaart: het `.osm`-bestand van het gebied.
- Chrome of Edge om rechtstreeks in de projectmap op te slaan.

## Automatische achtergrond

1. **Load .net.xml.** Het netwerk verschijnt op de kaart.
2. Kies in **Auto Background** de bron:
   - **Aerial · Digitaal Vlaanderen**: recentste winterorthofoto, open data, alleen voor Vlaanderen.
   - **Aerial · Esri World Imagery**: wereldwijd. Bekijk de voorwaarden van Esri voor je de beelden deelt.
   - **OSM map · from .osm file**: laad je `.osm`; de tool tekent landgebruik, groen, water en gebouwen (optioneel ook wegen).
3. Stel **Resolution** (m/px) en **Margin** (m rond het net) in. De tool toont hoe groot het beeld wordt en in hoeveel decals het opgedeeld wordt (max. 2048 px per stuk).
4. **Generate background decals.**
5. **Save to background/ folder** en kies je projectmap (of meteen `background/`). De beelden en `viewsettings.xml` komen daar terecht. Een bestaande `viewsettings.xml` blijft behouden; alleen het decals-blok wordt vervangen.

Koppel `background/viewsettings.xml` in je `.sumocfg` als **gui-settings-file** (zie [[SUMO Simulation Manager]], tab 3).

## Eigen beeld plaatsen

1. **Load Image** en sleep het beeld op zijn plaats. Stel transparantie, rotatie, breedte en hoogte bij.
2. Groot beeld? Verdeel het met de **Tile Slicer** in rijen en kolommen.
3. **Add Decal.** Herhaal voor andere beelden.
4. **Tiles + XML (ZIP)** of **Save to background/ folder**. Een eigen, niet geknipt beeld kopieer je zelf naar `background/`.

## Tips

- De automatische achtergrond ligt exact op het SUMO-assenstelsel (rotatie 0): niets meer te verschuiven.
- 0,25 m/px is scherp voor een kruispunt; voor grote gebieden is 0,5 m/px lichter.
- Laad je een ander netwerk, verwijder dan de achtergronddecals van het vorige net (✕ in de lijst).
