# SUMO Simulation Manager

Begeleidt een SUMO-studie van projectmap tot rapport: verkeersvraag (OD-matrices → `.rou.xml`), buslijnen, configuraties (`.sumocfg`), run-scripts met seeds en schaalfactoren, en een rapport uit de resultaten.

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
- **Voertuigtypes:** verdeel elke matrixcel over voertuigtypes (aandelen samen 100 %). De maximumsnelheid vul je in **km/u** in; de tool zet ze om naar m/s in de `.rou.xml`. Met **kleur** geef je een type een eigen kleur in sumo-gui (`color` op de `<vType>`); met × ga je terug naar de standaardkleur van SUMO.
- **Voertuigtypes per matrix:** standaard gebruiken alle matrices dezelfde types. Vink **eigen voertuigtypes voor matrix …** aan om een matrix haar eigen types te geven; de tool kopieert de standaardtypes met de matrixnaam erachter (bv. `car_ontwikkeling`). Handig voor extra verkeer van een nieuwe ontwikkeling: een eigen `.rou.xml` met een eigen type en kleur, die je in de config naast het bestaande verkeer laadt. In tripinfo en het rapport blijft dat verkeer herkenbaar aan zijn type.
- **Let op:** SUMO weigert twee routebestanden in één config die hetzelfde type-id gebruiken. De tool waarschuwt (⚠️ dubbel type-id) als een eigen type ook in een andere matrix voorkomt.
- **Genereren:** kies matrix, periode en vertrekpatroon, en sla op in `traffic/`. SUMO routeert zelf, duarouter is niet nodig.
- Een bestaande `.rou.xml` kun je terug inladen om aan te passen.

### 3 · Openbaar vervoer
Buslijnen opbouwen als `<flow>`'s die van halte naar halte rijden.
- **Netwerk & haltes:** laad de `.net.xml` en een `.add.xml` met de haltes (`<busStop>`), uit `network/` of `config/` of via **Bestand kiezen**. Haltes uit OpenStreetMap maak je met `netconvert … --ptstop-output haltes.add.xml`; zelf tekenen kan in netedit.
- **Lijnen uit OSM:** heb je met `--ptline-output` ook een `ptlines.xml` gemaakt, dan zet **Lijnen uit OSM importeren** de bus- en tramlijnen meteen klaar (haltes in volgorde, frequentie uit OSM).
- **OV-voertuigtypes:** standaard een bus (12 m) en een gelede bus (18 m); lengte, snelheid en capaciteit zijn aan te passen.
- **Lijn opbouwen:** **+ Lijn**, vul lijnnummer, richting, kleur en voertuigtype in, het eerste vertrek en het einde van de dienst (in seconden simulatietijd) en de frequentie (om de … minuten). Voeg haltes toe in volgorde: kies ze uit de lijst of **klik ze aan op de kaart**. Per halte stel je de halteertijd in.
- **Controle:** de tool kijkt na of elke halte op een rijstrook ligt die het voertuigtype toelaat, en of er een route is tussen opeenvolgende haltes. De route verschijnt op de kaart in de kleur van de lijn; een probleem staat in het oranje.
- **⇄ Retourrit maken:** maakt de lijn in de andere richting, met de haltes in omgekeerde volgorde en telkens de halte met dezelfde naam aan de overkant. Haltes zonder tegenhanger meldt de tool; die vul je zelf aan.
- **Begin- en eind-edge** (optioneel): laat de bus al vóór de eerste halte het net op rijden, of na de laatste halte nog verder rijden.
- **Genereren:** één `<flow>` per lijn met `line`, `period` en een `<stop busStop duration>` per halte. **Naar traffic/** slaat het op (standaard `ov.rou.xml`).
- Neem in tab 4 **dit routebestand** mee naast de autoroutes, en **de haltes** als additional (`network/*.add.xml` staat in de lijst).

### 4 · Config & output
- Kies net, routes, additionals en eventueel een **gui-settings-file** (`background/viewsettings.xml`, voor sumo-gui; dit is geen additional).
- Stel tijd en verwerking in en vink de gewenste output aan. Wil je **filelengtes** evalueren, vink dan **queue** aan: SUMO schrijft dan elke 10 s de wachtrij per rijstrook weg (`queue-output`).
- **Config opbouwen** en **Naar config/**. Paden worden relatief geschreven (`../network/` …).

### 5 · Runs
- De browser kan SUMO niet starten: deze tab maakt een **run-script** (`.bat` en `.sh`) dat je zelf uitvoert. Zet het in de map `batch/` (dat doet **Naar batch/** vanzelf) of in de projectmap zelf: het script zoekt zelf de map met `config/` en werkt van daaruit.
- Geef seeds en schaalfactoren op (bv. `0.8-1.2:0.05`). Het script draait alle combinaties en schrijft de output per run in een eigen map.
- Optioneel: viewsettings en een script voor stills/GIF's uit sumo-gui.

### 6 · Rapport
- **Outputmap scannen** leest tripinfo- en summary-bestanden in en neemt het gemiddelde over seeds en schalen.
- **Filelengtes** (als de queue-output aan stond): per scenario de langste files, met de maximale filelengte (gemiddeld over de seeds en de hoogste in één seed), de gemiddelde filelengte, het deel van de tijd met file en over hoeveel wegvakken de file loopt, plus een kaart. Met meerdere scenario's toont de vergelijking de maximale filelengte per wegvak en het verschil tegenover de referentie (bv. bestaand tegenover een nieuwe ontwikkeling).
  - Laad het **netwerk** in het rapport: dan rijgt de tool een file die over een kruispunt terugslaat (wegvak ≥ 90 % vol) aan het vorige wegvak, en toont ze de files op de kaart.
  - ⚠️ bij een file betekent dat ze haar wegvakken volledig vult: ze reikt tot de rand van het net of tot waar de voertuigen het net op rijden. In werkelijkheid is ze dan langer; neem zo nodig meer van het net mee.
- Exporteer als **HTML-rapport** (af te drukken als PDF) of **Word (.doc)**.

## Tips

- Werk vanaf het begin in de vaste mappenstructuur; ze is meteen de opleverstructuur.
- Tijdverlies wordt gerapporteerd als gemiddelde per voertuig, niet als totaal.
