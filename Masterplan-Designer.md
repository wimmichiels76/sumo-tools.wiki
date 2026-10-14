# Masterplan Designer

Schets een masterplan op de kaart en zie meteen wat het betekent: bouwprogramma en 3D-massamodel, ruimtebalans, verkeersgeneratie en parkeerbehoefte volgens het Richtlijnenboek Mobiliteitseffectenstudies (RLB 2025), en een kostenraming. Geen SUMO-tool, maar de resultaten gaan wel mee naar ANYWAYS.

**Openen:** https://wimmichiels76.github.io/sumo-tools/masterplan_designer.html

## Wat je nodig hebt

- Alleen een browser. Je werk wordt automatisch in die browser bewaard; met 💾 maak je een projectbestand om te bewaren of door te geven.

## Bovenbalk

- **Projectnaam**, **gebiedstype (RLB)** en **maatgevende dag** (weekdag, vrijdag, zaterdag, woensdag). Het gebiedstype bepaalt welke kencijfers gelden.
- Rechts: export en project (zie *Bewaren en exporteren* onderaan).

## Werkwijze per tabblad

### 1 · Gebouwen
- Zoek je locatie met het vergrootglas op de kaart. Kies de ondergrond rechtsboven (standaard *Topografisch wereld*; in Vlaanderen zijn GRB en de luchtfoto het nauwkeurigst).
- **Tekenen:** kies wat je tekent (*Gebouw*, *Privé*, *Publiek*, *Weg-zone* of *Parkeren*) en de vorm (**⬠ Veelhoek** of **▭ Rechthoek**). **✕ Klaar** stopt met tekenen.
- **Weg:** teken de aslijn (dubbelklik = einde) en kies een weglayout (dwarsprofiel). Met **⚙ Weglayouts beheren** stel je profielen samen uit rijstroken, fietspaden, voetpaden en parkeerstroken; een wijziging werkt door in alle wegen met die layout.
- **Raster:** toon een raster, kies maat en draaiing, en klik vast op het raster voor rechte blokken. **Gevelmaten tonen** zet de lengtes langs de gevels.
- Geef elk gebouw rechts een naam.

### 2 · Programma & 3D
- Per gebouw een stapel **bouwlagen met een functie** (bv. laag 0 = winkel, lagen 1–5 = wonen). De bruto vloeroppervlakte (BVO) per functie = grondoppervlak × aantal lagen.
- Het **3D-massamodel** toont het resultaat, met schaduw en optioneel de OSM-omgeving. Draai, kantel en verplaats de zon met de knoppen; klik een gebouw om ernaartoe te springen.

### 3 · Ruimtebalans
- Verdeling van het terrein over gebouwen, privé, publiek, wegen en parkeren, plus een overzicht van het programma. Teken de zones in tab 1.

### 4 · Verkeer & parkeren
- **Scenario:** reductie door mobiliteitsmaatregelen (%), combinatiefactor voor gedeeld parkeren, parkeernorm (krap, basis, ruim), deelwagens en hoeveel privéwagens elke deelwagen vervangt, en de piekuren.
- **Resultaten:** auto's in de ochtend- en avondspits (in/uit), AADT, etmaalprofiel, modal split, verkeer per functie, parkeerbehoefte, en productie en attractie per gebouw.
- **⚙ Kencijfers (MOBER) configureren** toont alle kencijfers uit het Richtlijnenboek (hfst. 9). Je kunt ze per functie aanpassen; **↺ RLB-standaard** zet ze terug.

### 5 · Financieel
- Bouwkosten per functie (€/m² BVO), grond, wegen, parkeren (ook ondergronds) en ereloon + onvoorzien. De tool maakt er een kostenraming van.
- De bouwkosten zijn indicatieve richtprijzen (België, 2025): pas ze aan het project aan.

## Bewaren en exporteren

| Knop | Wat je krijgt |
|---|---|
| **⬇ ANYWAYS** | GeoJSON-puntlaag: per gebouw een punt met productie, attractie en AADT, om in ANYWAYS te laden |
| **⬇ GeoJSON** | alle getekende vormen (gebouwen, zones, wegen) als polygonen |
| **⬇ CSV** | het bouwprogramma als tabel |
| **💾** | het volledige project als `.json` |
| **📂** | een opgeslagen project openen |
| **🗑** | alles wissen |

## Tips

- **Bewaar met 💾.** De automatische opslag zit in de browser en per website: wat je lokaal maakte, zie je online niet, en omgekeerd. Met het `.json`-bestand neem je een project overal mee.
- **Kencijfers zijn richtwaarden.** Gebruik projectspecifieke cijfers als je ze hebt, en vermeld welke je gebruikte.
- Kies eerst het juiste **gebiedstype**: de kencijfers en de parkeernormen hangen ervan af.
