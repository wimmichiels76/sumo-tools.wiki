# SUMO TripInfo Analyzer

Analyseert de `tripinfo`-output van SUMO en vergelijkt meerdere scenario's naast elkaar: reistijd, tijdverlies, afstand en snelheid, per voertuigtype en per herkomst-bestemming, met een samenvatting om als PDF te bewaren.

**Openen:** https://wimmichiels76.github.io/sumo-tools/sumo_tripinfo_analyzer.html

## Wat je nodig hebt

- Een of meer `tripinfo`-bestanden uit je simulaties (`tripinfo_*.xml`), bv. per variant of per seed. Zet in je `.sumocfg` de optie `tripinfo-output` aan (zie [[SUMO Simulation Manager]], tab 4).
- Een internetverbinding bij het openen (voor de grafiekbibliotheken). De bestanden zelf worden niet geüpload.

## Werkwijze

1. **Scenario's laden:** sleep een of meer `tripinfo`-bestanden in de pagina, of klik **Select Files**. Met **📂 Add Scenario** voeg je later nog scenario's toe. Het eerste scenario is de **baseline**: de verschillen worden telkens daartegenover getoond.
2. **📊 Overview:** samenvatting per scenario met de verschillen tegenover de baseline, en verdelingen van reistijd, tijdverlies, routelengte en gemiddelde snelheid.
3. **🚦 Vehicle Types:** reistijd en tijdverlies per voertuigtype, per scenario.
4. **🗺 OD Analysis:** overzicht van alle herkomst-bestemmingsparen. Kies een herkomst, een bestemming en eventueel een voertuigtype en klik **Analyze ▶** om op één relatie in te zoomen.
5. **📋 Executive Summary:** de kerncijfers op één pagina, met tijdverlies per voertuigtype en tijdverlies volgens vertrektijd. **⬇ Export PDF** bewaart ze als PDF.

## Tips

- Laad de scenario's in een vaste volgorde, met de referentiesituatie eerst: dan lezen de verschillen als "variant tegenover bestaande toestand".
- Vergelijk varianten met dezelfde seed, of neem het gemiddelde over meerdere seeds: één run kan toevallig gunstig of ongunstig uitvallen.
- Tijdverlies (`timeLoss`) is de vertraging tegenover vrij rijden; dat is meestal de beste maat voor het effect van een ingreep.
