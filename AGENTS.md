# <projectnaam>

<!-- Vervang <projectnaam> en de regel hieronder bij het opzetten van een project.
     Alles boven de markering hoort bij dít project en wordt bij /stagetwo-tier1:updaten
     nooit overschreven. -->

<!-- Wat deze app doet, in één zin, vanuit de gebruiker geschreven. -->

<!-- Welke paden zijn publiek (staan ook in toegang.json van de beheer-repo)? Welke
     apparaten roepen de servercode aan? Noem ze hier, zodat niemand ze vergeet. -->

<!-- stack:begin -->

Dit bestand geldt voor elke agent die in deze repo werkt: Claude Code, Codex, Cursor, Copilot
of een mens zonder agent. Voor deze repo is dit de enige tekst over hoe de app is opgebouwd en
hoe werk erin terechtkomt.

**Voor wie dit geschreven is.** Voor de bouwer: iemand die aan de app werkt zonder
beheersleutels. Werkt hier de eigenaar of de beheerder van de omgeving, dan staat dat in een
`CLAUDE.md` boven deze repo of in de instructie van het Project, met wat voor hem anders is (wie
merget, welke sleutels er zijn). De controles hieronder gelden voor iedereen.

## Klaar is

Een pull request die geen concept meer is, **alle** checks groen, en de Cloudflare-preview-link
in de PR (de workflow `Preview uitrollen` zet hem erbij). Een rode check repareer je zelf. Een PR
begint als concept; is de gebruiker tevreden, dan zet je hem op klaar en wacht je op de checks.
De hele route staat in `docs/routes/verder-werken.md`.

## Wat de controles afdwingen

De Kwaliteitspoort houdt een pull request tegen die hieroverheen gaat.

- Geen geheime sleutel in de app-bundel of in een `VITE_`-variabele: een sleutel van een ander
  systeem is een geheim van de Worker (`guard:secrets`).
- Een databasewijziging is een nieuwe migratie in `migrations/`, met het volgende nummer; een
  migratie die al in `main` staat, pas je nooit meer aan (`guard:migrations`). Een nieuwe tabel
  krijgt een test (`guard:tabellen-tests`).
- Geen `any`, `@ts-ignore`, `as unknown as` of non-null `!`: los de echte typefout op
  (`guard:escapes`).
- Wie code wijzigt, wijzigt ook een test; bij een bugfix eerst de test die de bug laat zien
  (`guard:tests`).
- Opslag alleen in D1 en R2: geen KV, Durable Objects, queues of een database van buiten. De
  preview heeft een eigen database en eigen bestanden, en de app heeft één adres, achter Access
  (`guard:cloudflare`).
- De gedeelde bestanden van de template wijzig je niet per project (`guard:template`).
- Naar `main` pushen kan niet. Uitrollen en migreren gebeurt door te mergen, nooit met de hand
  (`wrangler deploy`, `wrangler d1 migrations apply --remote`, `wrangler secret put`).

## Wat geen controle afdwingt, maar wel geldt

- Opleveren gaat via de Cloudflare-preview van de pull request, nooit via een
  `localhost`-adres. `pnpm dev` weigert daarom; dat is geen storing. Meekijken op de eigen
  computer mag wel: wil de gebruiker eerst het scherm zien en bijsturen, volg dan "Eerst
  schetsen, dan bouwen" in `docs/routes/verder-werken.md`.
- Lokaal staan echte gegevens (de kopie van afgelopen nacht). Kopieer ze nooit naar een chat,
  issue, test of bestand in git; verzin testgegevens zelf. De lokale testgebruiker krijgt zijn
  rol via `scripts/lokaal-rol.sql`, nooit via een uitzondering in de servercode.
- Invoer van buiten valideer je met Zod in de servercode, ook als het formulier het al doet. De
  regels staan één keer in `src/lib/validation.ts`.
- De deur staat voor alles: elke route ná de inlog-middleware in `worker/index.ts` weigert een
  verzoek zonder geldige gebruiker. Zet nooit een route vóór die middleware zonder dat de
  gebruiker dat pad publiek wil hebben.
- Mail gaat altijd door `bepaalOntvangers`, bestanden lees je met `leesBestand`. Buiten productie
  gaat mail dan alleen naar het testadres.
- Een fout uit productie bekijk je eerst in Sentry, via de koppeling in claude.ai.
- Migraties zijn aanvullend: een kolom erbij in de ene PR, gebruiken in de volgende.
- Eén pull request is één onderwerp, met in de tekst wat er is gewijzigd en waarom.

## Lees dit voordat je eraan begint

| Je gaat | Lees |
|---|---|
| iets wijzigen, toevoegen of repareren | `docs/routes/verder-werken.md` |
| een tabel of kolom wijzigen | `docs/routes/databasewijziging.md` |
| servercode: een publiek pad, een machine die de app aanroept, een sleutel van een ander systeem, mail of bestanden | `docs/routes/servercode.md` |
| de app lokaal bekijken buiten de Claude-app | `docs/routes/lokaal-kijken.md` |
| weten waarom het zo is | `docs/WERKWIJZE.md` |

Een compleet nieuwe app begint niet hier, maar met `/stagetwo-tier1:nieuwe-app` in een lege map.

## Commando's

`pnpm check` (typecontrole, lint, unittests en guards), `pnpm build`, `pnpm test`,
`pnpm test:e2e`, `pnpm db:lokaal` (alle migraties op de lokale D1), `pnpm data:test` (de kopie
van afgelopen nacht lokaal), `pnpm apparaat:nieuw <naam>`. De rest staat in `package.json` en in
de routes.

## Stack

Tier 1: één Cloudflare Worker per app. Schermen in `src/` (Vite + React + TypeScript strict,
Tailwind + shadcn/ui, React Router, Zod), servercode in `worker/` (Hono, alles onder `/api`),
database Cloudflare D1 (`migrations/`), bestanden Cloudflare R2 (binding `BESTANDEN`), geplande
taken met de cron van Cloudflare, de deur Cloudflare Access plus de controle in
`worker/lib/access.ts`, fouten in Sentry. Servercode test je in Node met `tests/helpers/d1.ts`.

## De gedeelde bestanden

`.github/workflows/`, `.claude/`, `scripts/` (behalve `scripts/lokaal-rol.sql`),
`worker/lib/access.ts`, `worker/lib/apparaat.ts`, `worker/lib/bestanden.ts`, `worker/lib/db.ts`,
`worker/lib/fouten.ts`, `worker/lib/mail.ts`, `tests/helpers/`, de tests van de template in
`tests/unit/`, `docs/WERKWIJZE.md`, `docs/routes/` en dit blok komen uit de template en worden
bijgewerkt met `/stagetwo-tier1:updaten`, als pull request. Los een probleem eerst op in de eigen
code van de app. Moet een gedeeld bestand echt anders, dan kan dat bewust, met de regel
`Bevestigd: templatebestanden gewijzigd` in de PR-tekst; de volgende update slaat dat bestand dan
over. Wil je dat de verbetering voor elk project komt, geef het dan door aan Stage Two.

<!-- stack:end -->
