# SUMO-tools

Browsertools voor SUMO-microsimulatie. Alles draait in je browser: bestanden worden gelezen en geschreven op je eigen computer, er wordt niets geüpload.

**Startpagina:** https://wimmichiels76.github.io/sumo-tools/

| Tool | Waarvoor |
|---|---|
| [[netconvert Batch Generator]] | Een `.bat` (of importoptiebestand voor netedit) maken die van een `.osm` een `.net.xml` bouwt. |
| [[SUMO Simulation Manager]] | Projectmap opzetten, verkeersvraag en buslijnen genereren, configs, runs scripten en rapporteren. |
| [[SUMO VRI Manager]] | Siemens Cyclon-regelingen inlezen, koppelen aan het net en omzetten naar SUMO-verkeerslichten. |
| [[SUMO TLS Editor]] | Zelf een verkeerslichtenregeling opbouwen: signaalgroepen, conflicten, standen en SUMO-fasen. |
| [[SUMO E1 Detector Linker]] | Eigen E1-lussen leggen en koppelen aan een actuated verkeerslicht (voertuigafhankelijke regeling). |
| [[SUMO TripInfo Analyzer]] | Tripinfo-output van meerdere scenario's analyseren en vergelijken: reistijd, tijdverlies, voertuigtypes, OD-relaties. |
| [[SUMO Network Link Manager]] | Twee netwerken vergelijken en wijzigingen overnemen naar een doelnetwerk. |
| [[SUMO Decal Generator]] | Achtergrond voor sumo-gui: luchtfoto of OSM-kaart als decals. |

## Algemeen

- **Browser:** gebruik **Chrome of Edge**. Alleen die laten een tool rechtstreeks in een projectmap lezen en schrijven. In andere browsers werk je met uploaden en downloaden.
- **SUMO** moet lokaal geïnstalleerd zijn, met `SUMO_HOME` ingesteld. De tools maken bestanden en scripts aan; SUMO zelf draait op je eigen computer.
- **Updates:** de tools staan online, dus je hebt altijd de laatste versie. Zie je een oude versie, herlaad dan met **Ctrl+F5**.

## Projectmap

De tools gaan uit van dezelfde mappenindeling (die maakt de [[SUMO Simulation Manager]] voor je aan):

```
network/     .net.xml, netconvert-scripts
traffic/     routebestanden (.rou.xml)
config/      .sumocfg (verwijst met ../ naar de andere mappen)
background/  decals en viewsettings.xml
VRI/         verkeerslichtregelingen
output/      resultaten per run
batch/       run-scripts
report/      rapporten en figuren
```
