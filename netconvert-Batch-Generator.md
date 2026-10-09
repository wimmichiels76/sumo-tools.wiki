# netconvert Batch Generator

Maakt een `.bat` die van een OpenStreetMap-bestand (`.osm`) een SUMO-netwerk (`.net.xml`) bouwt, met de instellingen uit module 1 van de cursus. Dezelfde instellingen kun je ook downloaden als importoptiebestand voor netedit.

**Openen:** https://wimmichiels76.github.io/sumo-tools/netconvert_bat_generator.html

## Wat je nodig hebt

- Een `.osm`-bestand van je gebied, bij voorkeur op het kader geknipt (zie cursus M1).
- Optioneel een patch voor knopen, bv. `oversteken.nod.xml`.
- SUMO met `SUMO_HOME` ingesteld.

## Werkwijze

1. **Vertrekpunt:** kies **Auto-only** (eenvoudigst, standaard) of **Auto + fiets**.
2. **Bestanden:** vul de naam van je `.osm` in. De uitvoernaam vult zich automatisch aan. Vul eventueel de patch in.
3. **Opties:** pas aan wat nodig is. Bij elke optie staat een korte uitleg; valkuilen staan in het oranje. Wijk je af van de cursusvariant, dan meldt de tool dat.
4. **Na het bouwen** (optioneel): aantal VRI's tonen, achtergrond maken met polyconvert, resultaat openen in netedit.
5. **Download** de `.bat` en zet ze in dezelfde map als je `.osm`. Dubbelklik.

Het script controleert `SUMO_HOME` en de invoerbestanden, bouwt het net en stopt met een duidelijke melding als iets misloopt.

## Importopties voor netedit

Wil je liever in netedit importeren:

1. Kies rechtsboven het tabblad **Importopties (netedit)** en download het bestand.
2. Importeer de `.osm` in netedit. Klik in het venster met de importopties op **Load options** en kies het bestand.
3. Een patch (`node-files`) vul je in met het **volledige pad**.
4. Na het importeren: **Processing → Clean Junctions (F6)**, daarna **Processing → Compute Junctions with volatile options (Shift+F5)**. Zonder die twee stappen blijven er losse knopen staan.

## Tips

- **Toets het aantal VRI's aan de werkelijkheid.** Te veel? Dan zijn voetgangersoversteken met lichten als eigen VRI binnengekomen. Gebruik een patch die die knopen op `type="priority"` zet (cursus M1).
- `tls.discard-simple` lijkt handig, maar gooit ook echte kruispunten weg.
- `ramps.guess` alleen gebruiken als er een snelweg in het gebied ligt.
