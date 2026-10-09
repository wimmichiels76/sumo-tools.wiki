# SUMO Network Link Manager

Vergelijkt twee SUMO-netwerken en neemt geselecteerde wijzigingen over naar het doelnetwerk. Handig om een aanpassing uit één netvariant (bv. een nieuw kruispunt in netedit) over te zetten naar een ander net, zonder alles opnieuw te tekenen.

**Openen:** https://wimmichiels76.github.io/sumo-tools/sumo_link_manager.html

## Wat je nodig hebt

- **Source:** het net met de wijzigingen (`.net.xml`).
- **Target:** het net dat je wilt bijwerken (`.net.xml`).
- Beide nets moeten hetzelfde coördinatenstelsel hebben (gebouwd uit hetzelfde gebied).

## Werkwijze

1. Laad **Source (modified)** en **Target (to update)**.
2. De kaart toont de verschillen: **rood** = nieuw in source, **oranje** = gewijzigd.
3. Blader door de tabbladen **Edges**, **Junctions**, **Connections** en **TL Logic** en selecteer wat je wilt overnemen:
   - **Select all added on this tab**: alle nieuwe elementen op dit tabblad.
   - **+ all modified**: ook alle gewijzigde.
   - **Add related ⤵**: vult de selectie aan met wat erbij hoort (knopen aan de uiteinden, verbindingen, interne edges, verkeerslichten).
4. **Export merged target.net.xml** en sla het resultaat op.

## Tips

- Gebruik altijd **Add related** na het selecteren van edges of knopen. Anders mis je verbindingen of interne elementen en is het net ongeldig.
- Open het resultaat in netedit en controleer het (F5 herberekent het net).
- Werk op een kopie van je target-net.
