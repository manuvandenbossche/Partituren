# Partituren zoeken

Zoekpagina voor de partiturenbibliotheek van Anmusa (https://manuvandenbossche.github.io/partituren/).
De pagina bevat zelf geen partituren: na aanmelden met een Anmusa-account leest ze live, alleen lezen, uit SharePoint.

## Bronnen
1. **Site Digitaal, lijst `Catalogus_Partituren`**: alle stukken (Nr, Titel, Componist, Arrangeur, Uitgever, Genre, Moeilijkheid, Status). Kolommen worden op weergavenaam gezocht, dus interne namen als `field_0` maken niet uit.
2. **Site Digitaal, bibliotheek `Partijen`**: één map per stuk, `0003 Arsenal`, met
   `00_Titel_directie.pdf`, `NN_Instrument.pdf` (Engelse namen uit `instrumenten.json`) en `99_Alle_partijen.pdf`.
   De pagina toont de Nederlandse naam (Clarinet_Bb_1 → Klarinet Bb 1) en groepeert per sectie.
3. **Overgang:** stukken die nog niet in `Partijen` staan, worden uit de oude map "Muziekstuk - Anmusa - Database" getoond (met de melding "Oude map"). Zet `oudeMap` in `CONFIG` op `''` als alles overgezet is.

Zoeken: titel, componist of nummer in het eerste veld; instrument in het tweede (Nederlands, Engels of alias: "klarinet", "clarinet", "bugel", "flugel").

## Instellingen
Bovenaan `index.html` in `CONFIG`. De instrumentenlijst staat in `instrumenten.json` (zelfde bestand als in de beheerapp).

## Voor de Microsoft 365-beheerder
Bestaande app-registratie (client-id in `CONFIG`), type *Single-page application*:
- Redirect-URI: `https://manuvandenbossche.github.io/partituren/`
- Gedelegeerde Graph-machtigingen: `Sites.Read.All`, `Files.Read.All`, met *Beheerderstoestemming verlenen*.
- Geen geheimen of certificaten nodig. De pagina leest alleen, met de rechten van wie aanmeldt.
- Wie zoekt, moet minstens leesrechten hebben op de site Digitaal.
