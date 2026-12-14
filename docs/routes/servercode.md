# Route: servercode

Lees dit voordat je in `worker/` iets doet met de deur, een publiek pad, een machine die de app
aanroept, een sleutel van een ander systeem, mail of bestanden. Hoort bij
`docs/routes/verder-werken.md`: de pull request, de checks en de preview gaan zoals daar staat.

## De deur staat voor alles

Cloudflare Access laat alleen mensen op de lijst binnen, en `worker/index.ts` controleert het
bewijs van Access nog een keer: elke route ná de inlog-middleware weigert een verzoek zonder
geldige gebruiker. Zet nooit een route vóór die middleware zonder dat de gebruiker dat pad
publiek wil hebben.

## Een pad publiek maken

Dat gaat op twee plekken: de route vóór de inlog-middleware in `worker/index.ts`, en het pad
onder `publiek` bij deze app in `toegang.json` van de beheer-repo (een pull request daar; de
bouwer mag die zelf mergen). Noem het in de PR.

## Een machine die de servercode aanroept

Een server, een Pi of een script logt niet in als mens. Hij krijgt een apparaatsleutel:
`pnpm apparaat:nieuw <naam>` zet de vingerafdruk in `worker/apparaten.json` en toont de sleutel
één keer. De route staat publiek (zie hierboven) en controleert de sleutel met
`welkApparaat(request, ["<naam>"])` uit `worker/lib/apparaat.ts`, altijd met de namen van de
apparaten die déze route mogen gebruiken. Zet de sleutel zelf nooit in git of een chat; de
gebruiker zet hem op het apparaat.

## Een sleutel van een ander systeem

Een sleutel van Stripe, Resend, een AI-dienst of een ander systeem is een geheim van de Worker.
Dat zet de owner, niet de bouwer: het is een architectuurwijziging. Lees hem in de servercode uit
`c.env`, zet hem als optioneel in `worker/env.ts`, geef een duidelijke fout als hij ontbreekt, en
zeg de gebruiker dat de owner hem moet zetten. Zet geen geheim in een `VITE_`-variabele: die
zitten in de bundel die iedereen downloadt.

## Mail

Mail gaat altijd door `bepaalOntvangers` uit `worker/lib/mail.ts`, vóór de aanroep van de
maildienst. Buiten productie stuurt die alles naar `vars.TESTMAIL_ADRES` in `wrangler.jsonc`, of
niets. Stuur nooit mail om die functie heen.

## Bestanden

Bestanden lees je met `leesBestand` uit `worker/lib/bestanden.ts`, niet rechtstreeks met
`c.env.BESTANDEN.get`. Lokaal haalt die een ontbrekend bestand op uit de testbestanden.

## Testen

Servercode test je in Node met `tests/helpers/d1.ts` (het bestand begint met
`// @vitest-environment node`).
