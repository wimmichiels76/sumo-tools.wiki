# SUMO-tools

Browsertools voor SUMO-microsimulatie. Alles draait in je browser: bestanden worden gelezen en geschreven op je eigen computer, er wordt niets geüpload.

**Startpagina:** https://wimmichiels76.github.io/sumo-tools/

| Tool | Waarvoor |
|---|---|
| [[netconvert Batch Generator]] | Een `.bat` (of importoptiebestand voor netedit) maken die van een `.osm` een `.net.xml` bouwt. |
| [[SUMO Simulation Manager]] | Projectmap opzetten, verkeersvraag en configs genereren, runs scripten en rapporteren. |
| [[SUMO VRI Manager]] | Siemens Cyclon-regelingen inlezen, koppelen aan het net en omzetten naar SUMO-verkeerslichten. |
| [[SUMO TLS Editor]] | Zelf een verkeerslichtenregeling opbouwen: signaalgroepen, conflicten, standen en SUMO-fasen. |
| [[SUMO Network Link Manager]] | Twee netwerken vergelijken en wijzigingen overnemen naar een doelnetwerk. |
| [[SUMO Decal Generator]] | Achtergrond voor sumo-gui: luchtfoto of OSM-kaart als decals. |

**Andere tools**

| Tool | Waarvoor |
|---|---|
| [[Masterplan Designer]] | Masterplan schetsen met programma, 3D, ruimtebalans, verkeersgeneratie, parkeren en kostenraming. |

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
