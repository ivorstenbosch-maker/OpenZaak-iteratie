# OpenZaak-iteratie
Doorontwikkeling OpenZaak/Enterprise architectuur Dienstverlening

## Zakenregistratie (ZRC)

Onafhankelijke AGM-baselineproef voor bestaande registraties. Geen officiële Open Zaak-publicatie en geen wijziging aan de upstreamsoftware of VNG-standaard.

## Baseline
Bevroren [Open Zaak-commit ee0766ec](https://github.com/open-zaak/open-zaak/tree/ee0766ec6ffa08d244e42843cdab2a7a43bfe155), main-snapshot 24 december 2026, Zaken API 1.7.0. Dit is geen getagde release. De originele bronsnapshots in `baseline/` zijn afkomstig uit Open Zaak (EUPL-1.2); zie `baseline/LICENSE.md`. De Git-blob-ID's worden in de adapter bij iedere bouw gecontroleerd. De bronlock borgt daarnaast de projectcommit en lokale hashes.

## Methode
- AS-IS: OAS en geselecteerde Python-modeldeclaraties, zonder uitvoering van broncode.
- Gereconstrueerd: modelklassen en directe relaties als technische representatie, niet als geaccepteerd logisch/conceptueel ontwerp.
- Delta: afzonderlijke `publicatie/wijzigingsvoorstellen.json`. Een feedbackpunt leidt pas na beoordeling tot een voorstel of besluit. Geen wijzigingen in de bevroren bron.
- Feedback: bestaande AGM-iteratieservice met exacte project-ID, baselinecommit, bronselector/JSON-pointer en bronhash; ontvangstbevestiging in `publicatie/feedbackafhandeling.json`. Publiceer geen feedbacktekst in het afhandelbestand.
- Scope: uitsluitend de Zaken API en vier geselecteerde modelbestanden. Andere componenten, runtimegedrag, formele bedrijfsregels en historische ontwerpbesluiten zijn niet gevalideerd.

## Bouwen
Gebruik de generieke viewer van AGM 2.0. Geen eigen viewerimplementatie.
```sh
python ../AGM2.0/activiteiten/Subtooling/modelviewer/genereer-compact.py --config publicatie/modelviewer.json --lock
python ../AGM2.0/activiteiten/Subtooling/modelviewer/genereer-compact.py --config publicatie/modelviewer.json
python ../AGM2.0/activiteiten/Subtooling/modelviewer/genereer-compact.py --config publicatie/modelviewer.json --check
```

Commit bij een volgende iteratie eerst de baseline-/delta-/feedbackbronnen, pin de broncommit in de viewerconfiguratie, bouw, controleer en publiceer de gegenereerde `index.html`. De baseline upstreamcommit blijft gelijk totdat bewust een nieuwe baseline wordt gekozen.
