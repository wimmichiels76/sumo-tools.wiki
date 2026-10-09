# SUMO TLS Editor

Bouwt een verkeerslichtenregeling op in de browser: signaalgroepen → conflicten → tussengroentijden → standen → interfase → SUMO-fasen. Basisversie, gebruikt in modules 4 en 5 van de cursus.

**Openen:** https://wimmichiels76.github.io/sumo-tools/sumo_tls_editor.html

## Wat je nodig hebt

- Een SUMO-netwerk (`.net.xml`) met het kruispunt als verkeerslicht.
- Chrome of Edge. De tool werkt offline; er wordt niets doorgestuurd.

## Werkwijze

| Stap | Blok in de editor | Wat je doet |
|---|---|---|
| 1 | Load .net.xml | netwerk inladen, verkeerslicht kiezen |
| 2 | namenstrook (onder de matrix) | elke link een signaalgroep geven |
| 3 | Signal Groups & Conflict Matrix | conflicten en tussengroentijden |
| 4 | Phase Assignment | groepen over standen verdelen |
| 5 | Stage & Interstage Durations | groen, oranjegeel, interfase → SUMO-fasen |
| 6 | Phase Scheme · Export / Copy | nakijken en bewaren |

### 1 · Netwerk laden
- **Load .net.xml** (of sleep het bestand in de linkerkolom). Links verschijnen alle verkeerslichten; klik er een aan.
- **Junction Geometry** tekent het kruispunt. Eronder staat de linktabel: per `linkIndex` van welke rijstrook naar welke, en de richting (`r`, `s`, `l`).

### 2 · Signaalgroepen
- Typ in de namenstrook onder de matrix per link de naam van de signaalgroep. **Zelfde naam = zelfde groep.**
- Een oversteekplaats is een eigen link (achteraan, ·voet). **⊖ Lx** haalt een link uit zijn groep; **Clear names** maakt alles los.

### 3 · Conflicten en tussengroentijden
- **⚙ Detect from geometry** zet een ✕ waar twee banen kruisen.
- **Linksklik** op een cel: conflict aan/uit. **Rechtsklik**: tussengroentijden invullen (in beide richtingen, voor de hele groep).
- **🚲 Apply convergence rule** wist conflicten tussen fiets- of voetgangerslinks met dezelfde bestemming.

### 4 · Standen
- **✨ Auto-propose** zoekt verdelingen zonder conflicten; klik een voorstel aan.
- Of met de hand: **＋ Add stage** en klik in het rooster. De balk erboven meldt **✓ Assignment is conflict-free** of somt de conflicten op.

### 5 · Groen, oranjegeel en interfase
- Per stand **Min green** en **Max green**.
- **Yellow per signal group:** standaard uit de snelheid van de inkomende rijstrook (≤ 50 km/u 3 s, 70 km/u 4 s, 90 km/u 5 s; fietsers 3 s; voetgangers 0 s). Een eigen waarde wordt blauw.
- De **interfase** duurt minstens de grootste tussengroentijd. Elke kleurwissel wordt een eigen SUMO-fase; de Preview toont ze allemaal.
- **⚡ Generate SUMO phases** vervangt alle fasen. Afslagers met een conflict in dezelfde stand krijgen `g` (groen, voorrang verlenen).

### 6 · Bewaren
- **⬇ Export Modified XML:** het hele netwerk als `<naam>_tls_edited.xml`, met groepen, matrix en standen als parameters. Later opnieuw in te laden.
- **Copy (XML Preview):** alleen de `<tlLogic>`, om in een additional te plakken met een nieuwe `programID`.

## Waar let je op?

- **Nakijken, niet blind volgen.** De geometrie kent geen regels: mag een linksafslager samen met de tegenrichting groen krijgen (deelconflict), klik dat conflict dan weg.
- **Tussengroentijden zijn niet symmetrisch.** Een ✕ zonder getal telt als "alleen oranjegeel": vul de echte waarden in uit het V-plan, de regelaar of een berekening.
- **Oranjegeel** komt uit de snelheid in OSM; controleer tegen de regelaar.
- **Static of actuated:** bij `static` gebruikt SUMO alleen de duur, niet minDur/maxDur.
- **Save to XML** bewaart alleen in de editor; pas **Export** of **Copy** schrijft iets weg.
- Test het resultaat in sumo-gui: teleports, wachtrijen, krijgt elke groep groen?

**Kort:** laden → namen = groepen → Detect from geometry → deelconflicten wegklikken → tussengroentijden (rechtsklik) → Auto-propose → min/max groen → oranjegeel → Generate → type en G/g nakijken → Copy → testen.
