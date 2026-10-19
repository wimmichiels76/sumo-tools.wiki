# SUMO E1 Detector Linker

Legt eigen E1-lussen (`inductionLoop`) op de naderingen van een verkeerslicht en koppelt ze aan een voertuigafhankelijke regeling (`type="actuated"`). Zonder eigen lussen legt SUMO ze zelf, op ± snelheid × `detector-gap` voor de stopstreep (bij 50 km/u ± 28 m). Met deze tool kies je per rijstrook zelf de afstand, bijvoorbeeld om de echte lussen van een V-plan na te bootsen.

**Openen:** https://wimmichiels76.github.io/sumo-tools/sumo_detector_linker.html

## Wat je nodig hebt

- Een SUMO-netwerk (`.net.xml`) met het kruispunt als verkeerslicht.
- Optioneel: de additional met de huidige regeling (bv. `VRI/048A7_OS.add.xml` uit een basismodel), of een eerder gemaakt bestand van deze tool. Bestaande lussen en koppelingen worden dan ingelezen.
- Chrome of Edge. De tool werkt offline; er wordt niets doorgestuurd.

## Werkwijze

### 1 · Bestanden
- Sleep het `.net.xml` in het linkervak, de additional(s) in het rechtervak. De volgorde maakt niet uit.

### 2 · Verkeerslicht en regeling
- Kies het verkeerslicht en de regeling waarmee je start: die uit het net of die uit een additional (standaard de laatst geladen).
- **programID van het resultaat**: SUMO gebruikt het programma dat het laatst geladen wordt. Komt je additional na het net, dan neemt de nieuwe regeling het automatisch over.

### 3 · Detectoren per rijstrook
- Elke gestuurde rijstrook staat in de tabel, met lengte, snelheid en de links (linkIndex en richting).
- **automatisch**: SUMO legt de lus zelf. **eigen lus**: je geeft de afstand tot de stopstreep en de id.
- De tool rekent `pos = lengte van de rijstrook − afstand`. Is de rijstrook te kort, dan schuift de lus door naar de rijstrook ervoor (nooit voorbij een ander verkeerslicht). De kolom **Ligging** toont waar ze uiteindelijk ligt.
- **Alle rijstroken: eigen lus** legt overal een lus op dezelfde afstand. Rijstroken die in elke fase groen hebben (vrije rechtsaf, interne links) slaat die knop over: daar heeft een lus geen zin.
- Klik op een rij om de rijstrook op de kaart te markeren.
- Meerdere rijstroken mogen dezelfde lus gebruiken (zelfde id). Ze moet dan wel op dezelfde plek liggen.

### 4 · Fasen
- Een fase is pas voertuigafhankelijk met een `minDur` en `maxDur`. **Groenfasen voertuigafhankelijk maken** zet `minDur` op de ingestelde waarde en `maxDur` op duur × factor. Gele en rode fasen blijven vast.
- De kolom **lussen** toont welke detectoren in elke fase meetellen.

### 5 · Parameters
- `max-gap`, `passing-time`, `detector-gap`, `jam-threshold`, `show-detectors` en de uitvoer van de lussen. Niet aangevinkt = standaardwaarde van SUMO.

### 6 · Uitvoer
- **Eén bestand** (lussen en regeling samen) of twee aparte bestanden. Download of kopieer.
- In de `.sumocfg` komen **de lussen vóór de regeling**:

```xml
<additional-files value="../VRI/detectoren.add.xml,../VRI/regeling.add.xml"/>
```

- Zet het oude vaste-tijdbestand uit de `additional-files` als je de regeling volledig vervangt.

## Wat de tool schrijft

```xml
<inductionLoop id="E1_47371858#0_0" lane="47371858#0_0" pos="262.98" period="900" file="NUL" friendlyPos="true"/>
<tlLogic id="..." type="actuated" programID="actuated" offset="0">
    <param key="max-gap" value="3.0"/>
    <param key="47371858#0_0" value="E1_47371858#0_0"/>   <!-- rijstrook → lus -->
    <phase duration="49" minDur="5" maxDur="74" state="GGGGrGGGGG..."/>
    ...
</tlLogic>
```

Een `param` met als sleutel een rijstrook-id koppelt die rijstrook aan de lus. Rijstroken zonder koppeling krijgen een automatische lus.

## Controle

Het blok **Controle** waarschuwt voor:
- dubbele of ongeldige id's;
- lussen die niet op de gevraagde afstand passen;
- fasen met een verkeerd aantal tekens, of `minDur` > `maxDur`;
- groenfasen zonder `minDur`/`maxDur`;
- een `minDur` die te kort is voor de wachtrij tussen lus en stopstreep (afstand / 7,5 m × `passing-time`). SUMO geeft dezelfde waarschuwing bij het starten.

## Tips

- Controleer in sumo-gui met `show-detectors` of de lussen goed liggen.
- Lussen ver van de stopstreep (> 40 m) vragen een langere `minDur`, anders kan de wachtrij niet weg voor groen eindigt.
- Bij een samengevoegd kruispunt (joined cluster) liggen sommige gestuurde rijstroken binnen het kruispunt en zijn ze maar enkele meter lang. Een lus op 40 m past daar niet. Kies daar automatisch, of een korte afstand.
- Getest met de basismodellen van Geel in SUMO 1.24: het resultaat laadt zonder fouten en de groentijden variëren met het verkeer.
