# MenuBouwer-updates

Dit project bevat **alleen** de update-informatie van de MenuBouwer (`update.json`).
De applicatie leest dit bestand om te zien of er een nieuwe versie is; de nieuwe versie zelf
staat bij de releases van het bouwproject.

- `update.json` — nieuwste versie, downloadlink, vingerafdruk (sha256) en de notities.
- De workflow `bijwerken.yml` haalt elke vijftien minuten `version.json` op uit de nieuwste
  release van het bouwproject en zet dat hier neer als het veranderd is. Handmatig starten kan
  ook (Actions → Bijwerken → Run workflow).

Dit project is opzettelijk openbaar: de applicatie op iemands computer moet het kunnen lezen
zonder inloggegevens. Er staat niets in behalve versienummers en een link naar het pakket.

De MenuBouwer zelf: https://github.com/Theberas04/menu-bouwer
