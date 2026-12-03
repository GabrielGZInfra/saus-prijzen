# saus-prijzen

Prijzen en acties van SAUS (bijsaus.nl), elk kwartier gelezen uit de openbare bestelsite van SiteDish (besluit 60).

- Uitkomst: https://gabrielgzinfra.github.io/saus-prijzen/prijzen.json
- Bron: repo-variabele `PRIJZEN_BRON`. Op 14 november 2026 staat die nog op https://www.anytymeveldwijk.nl/; dat adres stuurt door naar https://bestellen.bijsaus.nl/, dus de gegevens komen van de bestelsite. Zonder variabele leest het script https://bestellen.bijsaus.nl/.
- De taak staat sinds 3 december 2026 op elk kwartier (minuut 7, 22, 37 en 52). GitHub voert geplande runs niet gegarandeerd uit: op elk uur draaide hij eind november nog maar 1 à 2 keer per dag, en tussen 2-12 18.32 en 3-12 17.30 niet. De taak draait ook direct na een wijziging in scripts/ of in de taak zelf, en kan met de hand gestart worden (Actions > Prijzen ophalen > Run workflow).
- Commit alleen bij een wijziging, en minstens eens per 12 uur een nieuw tijdstip. De site toont geen prijzen als de data ouder is dan 48 uur.
- Bij een fout of minder dan 50 gerechten faalt de taak en blijft de vorige versie staan.

## Wat er in prijzen.json staat

- `gerechten`: per gerecht `id`, `naam`, `categorie` en `prijs`, en waar van toepassing:
  - `foto`: de foto van de bestelsite;
  - `uitverkocht`: `true` als het gerecht op de bestelsite op uitverkocht staat;
  - `actie`: het actielabel uit SiteDish (`label`, bijvoorbeeld "1 kopen, 1 gratis."), een korte versie voor de site (`kort`: "1+1 gratis" of "2e halve prijs"), de `soort` (gratis, half of anders) en de `titel` en `omschrijving` van de actiebalk die erbij hoort. Een korting zonder label, waarbij de bestelsite alleen de oude prijs doorstreept, wordt een label als "15% korting"; `prijs` is dan de prijs met korting.
- `acties`: de actiebalken van de bestelsite met `titel`, `omschrijving`, `soort`, `doel` (het product of de categorie waar de balk naar springt) en de `gerechten` die eronder vallen, in de volgorde van de bestelsite. Loopt de omschrijving door op de titel (begint met een kleine letter), dan staat de titel ervoor: "Tweede halve prijs op alle Smash Burgers". Een gerecht valt onder een balk op product, naam of categorie, ook als de balk naar een ander gerecht in dezelfde categorie springt.

Sinds 14 november 2026 (optie C uit "SAUS aanbiedingen op bijsaus.nl"). Een actie aanpassen gaat in SiteDish; na de volgende run staat het in prijzen.json. Lukt het lezen van de acties niet, dan gaan de prijzen gewoon door, zonder acties.

Het lezen van de bestelsite staat in `scripts/bestelsite.mjs`; `node scripts/test-bestelsite.mjs` controleert het zonder internet.

Deze repo bevat alleen prijzen en acties, geen andere gegevens.
