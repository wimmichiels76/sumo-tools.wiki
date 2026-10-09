# SUMO Simulation Manager

Begeleidt een SUMO-studie van projectmap tot rapport: verkeersvraag (OD-matrices → `.rou.xml`), configuraties (`.sumocfg`), run-scripts met seeds en schaalfactoren, en een rapport uit de resultaten.

**Openen:** https://wimmichiels76.github.io/sumo-tools/SUMO_Simulation_Manager.html

## Wat je nodig hebt

- Chrome of Edge (de tool leest en schrijft rechtstreeks in je projectmap).
- Een SUMO-netwerk (`.net.xml`), bv. gemaakt met de [[netconvert Batch Generator]].

## Werkwijze per tabblad

### 1 · Mappen
- **Map openen** en kies de hoofdmap van je studie, of **Mapstructuur aanmaken** voor een nieuwe studie.
- Vul de projectgegevens in. **Opslaan** bewaart alles in `project.json`; met **project.json laden** ga je later verder.

### 2 · OD & routes
- **Zones:** maak per tak een zone en koppel een bron-edge (waar verkeer instroomt) en een bestemmings-edge. **Edges uit .net.xml lezen** helpt bij het kiezen.
- **OD-matrices:** vul in of importeer als CSV. Meerdere matrices kan (bv. ochtend- en avondspits).
- **Voertuigtypes:** verdeel elke matrixcel over voertuigtypes (aandelen samen 100 %).
- **Genereren:** kies matrix, periode en vertrekpatroon, en sla op in `traffic/`. SUMO routeert zelf, duarouter is niet nodig.
- Een bestaande `.rou.xml` kun je terug inladen om aan te passen.

### 3 · Config & output
- Kies net, routes, additionals en eventueel een **gui-settings-file** (`background/viewsettings.xml`, voor sumo-gui; dit is geen additional).
- Stel tijd en verwerking in en vink de gewenste output aan.
- **Config opbouwen** en **Naar config/**. Paden worden relatief geschreven (`../network/` …).

### 4 · Runs
- De browser kan SUMO niet starten: deze tab maakt een **run-script** (`.bat` en `.sh`) dat je zelf uitvoert.
- Geef seeds en schaalfactoren op (bv. `0.8-1.2:0.05`). Het script draait alle combinaties en schrijft de output per run in een eigen map.
- Optioneel: viewsettings en een script voor stills/GIF's uit sumo-gui.

### 5 · Rapport
- **Outputmap scannen** leest tripinfo- en summary-bestanden in en neemt het gemiddelde over seeds en schalen.
- Exporteer als **HTML-rapport** (af te drukken als PDF) of **Word (.doc)**.

## Tips

- Werk vanaf het begin in de vaste mappenstructuur; ze is meteen de opleverstructuur.
- Tijdverlies wordt gerapporteerd als gemiddelde per voertuig, niet als totaal.
