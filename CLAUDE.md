# Forever Add-ons (nettside)

> Nettsiden for WoW Forever-add-onene (Forever Finance, Sellsword): veiledninger og nedlasting av prishjelperen.
> Opprettet 2026-12-31 av Sekretæren på Tommys bestilling. Second Brain-peker: kommer via innboksen.

## Hva dette er
- Statisk side i `docs/` (HTML + én CSS), publisert med GitHub Pages fra grenen `main`, mappa `/docs`.
  Repo: https://github.com/tommy8832/forever-addons (offentlig). Adresse: https://tommy8832.github.io/forever-addons/
- Tommy 31.12: «Jeg har ikke lyst til å mikse TommyBerge.no med andre ting som gaming … lage en egen side for det. Bare gi ned
  developer domain eller noe sånt i mellomtiden.» GitHub Pages ble brukt fordi Cloudflare-innloggingen (wrangler) var utløpt.
- `docs/downloads/ForeverFinance-PriceHelper.zip` bygges i `../forever-finance` med `node helper/build.js` og kopieres hit.
- Prishjelperen kan ikke ligge i CurseForge-pakken (CurseForge stopper kjørbare filer), derfor ligger den her.

## Oppdatere
1. Endre filene i `docs/` (eller bygg ny hjelper-zip og kopier den inn).
2. `git add -A`, `git commit`, `git push`: GitHub Pages legger ut på et par minutter.

## TODO
- [ ] Eget domene når Tommy vil (da: `docs/CNAME` og DNS), eller flytte til Cloudflare Pages når `wrangler login` er gjort.
- [ ] Skjermbilder fra spillet når Tommy har testet.
