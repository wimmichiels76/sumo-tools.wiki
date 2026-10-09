# SUMO VRI Manager

Leest een Siemens Cyclon-regeling in, koppelt de signaalgroepen aan de verbindingen in je SUMO-net, tekent het V-plan en zet de regeling om naar een SUMO-verkeerslicht (`tlLogic`).

**Openen:** https://wimmichiels76.github.io/sumo-tools/SUMO_VRI_Manager.html

## Wat je nodig hebt

- Het Cyclon-hoofdbestand van het kruispunt (`K3xx…XML`, of een `.zip` waarin het zit). De `_S`- en `_SO`-bestanden zijn niet nodig.
- Het SUMO-netwerk (`.net.xml`) met het kruispunt als verkeerslicht.
- Voor de omzetting: eventueel een basis-`tlLogic` (`.add.xml`) met een gevalideerde fasevolgorde.

## Werkwijze per tabblad

### 1 · Cyclon inspecteren
Laad het Cyclon-bestand. Je ziet de signaalgroepen (met min-groen en geel), detectoren, programma's, de conflictmatrix en het stappenschema.

### 2 · SG-koppeling
Bouwt `input_sumo.csv`: welke signaalgroep stuurt welke SUMO-verbinding (`linkIndex`).
1. Laad de `.net.xml`. De tool toont alle verbindingen van het verkeerslicht in een tabel en een tekening van het kruispunt.
2. Vul per link de signaalgroep in. De namen uit het Cyclon-bestand verschijnen als suggestie. Beweeg over een rij om de beweging in de tekening op te lichten.
3. **Download `input_sumo.csv`**, of klik **Gebruik in V-plan & Convert** om meteen verder te werken.

Cyclon-namen volgen per tak een vaste regel: `A1` = links, `A2` = rechtdoor, `A3` = rechts. Keren (`t`) hoort meestal bij links.

### 3 · V-plan
Laad een SUMO-`tlLogic` (`tls_var…add.xml`) en de koppeling. De tool tekent het V-plan: signaalgroepen × cyclustijd, met variabele (actuated) fasen gearceerd.

### 4 · Cyclon → SUMO
Twee modi:
- **Herparametriseer basis-tlLogic** (aanbevolen): behoudt de fasevolgorde van een bestaande SUMO-regeling en vult groentijden en min-groen in uit Cyclon.
- **Controller-light:** bouwt zelf een plausibele cyclus uit de conflictmatrix, min-groen en programmagroentijden. Optioneel met actuated groenfasen.

Stel de parameters in (max-gap, fallbacks, `tlLogic`-id), voeg eventueel signaalgroepen samen (meerdere Cyclon-SG's op één SUMO-SG) en koppel de programma's (bv. ochtend- en avondspits). **Converteren** en **Download alle**.

## Tips

- Controleer de koppeling altijd in de tekening van tab 2: elke beweging moet een kleur hebben.
- Het V-plan in tab 3 is de snelste controle van een omgezette regeling.
