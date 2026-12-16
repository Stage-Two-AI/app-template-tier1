# Verder werken aan deze app

Dit is de enige route waarlangs werk in deze app terechtkomt. Hij geldt voor iedereen,
ook voor een kleine tekstwijziging, want de route is precies wat het veilig maakt om
zonder programmeerkennis te bouwen.

## Stap 1: Weet wat je gaat maken

Vraag door tot je één zin kunt opschrijven die begint met "na deze wijziging kan de
gebruiker …". Lukt dat niet, dan is het verzoek nog niet scherp genoeg en is dit het
moment om het te vragen, niet halverwege.

Gaat het om een fout die in productie optreedt? Kijk dan eerst in Sentry, via de
Sentry-koppeling in claude.ai: daar staat welke fout, waar in de code en hoe vaak. Is die
koppeling er niet, vraag de gebruiker dan om de melding of een schermafbeelding.

**Lees bij de start stil het logboek mee.** In de architectuur-repo van het bedrijf staat
`docs/logboek.md`: per gemergde pull request wat er met de hand is ingesteld, welke besluiten
vielen en wat andere onderdelen raakte. Lees de laatste regels, als achtergrond bij je werk:

```bash
gh api repos/<org>/architectuur/contents/docs/logboek.md -H "Accept: application/vnd.github.raw" | tail -n 20
```

In Claude Code doet de skill verder-werken van de plugin dit al. Lees het niet voor en vat
het niet samen voor de gebruiker, tenzij hij erom vraagt of er iets in staat dat zijn vraag
direct raakt. Geen logboek of geen toegang: ga gewoon door.

Is het verzoek groter dan één zin? Knip het op. **Eén pull request = één onderwerp.**
Grote PR's zijn niet te beoordelen en er verdwijnt van alles ongemerkt in. De uitzondering is
een schetsronde ("Eerst schetsen, dan bouwen", hieronder): die wordt één pull request, na
de migratie als er een tabel of kolom bij komt.

Komt er een tabel of kolom bij en wordt die in dezelfde wijziging ook gebruikt? Knip dan
in tweeën: eerst de migratie, dan het gebruik. De preview van een pull request ziet een
nieuwe migratie pas na de merge (zie `docs/routes/databasewijziging.md`).

## Stap 2: Begin op een eigen branch

```bash
git checkout main
git pull
git checkout -b <korte-omschrijving>
```

Nooit rechtstreeks op `main` werken. Dat kan ook niet: de repo weigert het.

## Eerst schetsen, dan bouwen

Gaat het werk vooral over hoe een scherm eruitziet of werkt, en wil de gebruiker het zien en
bijsturen voordat het echt gebouwd wordt? Dan kan het in twee rondes. In de schetsronde wijzig
je alleen het scherm, op deze computer: elke stap is binnen een seconde te zien, zonder
controles in GitHub, en van gedachten veranderen kost niets. In de bouwronde maak je af wat
blijft: de opslag, de rechten en de tests, één keer.

**Wanneer.** Als de gebruiker erom vraagt ("laat eerst zien", "eerst alleen het scherm",
"alleen visueel"), of als jij het één keer voorstelt bij schermwerk waarvan de vorm nog niet
vaststaat. Een fout repareren of een kleine wijziging gaat de gewone weg, vanaf stap 3.

**De schetsronde**

- Wijzig alleen de code van het scherm (`src/`), op de branch uit stap 2. Nog geen migratie,
  geen route in `worker/`, geen tests en geen pull request.
- De gebruiker kijkt mee op deze computer: in de Claude-app in de preview naast het gesprek,
  anders volgens `docs/routes/lokaal-kijken.md`. Dat adres begint met `localhost` en werkt
  alleen hier. Tijdens een schets is dat goed; opleveren gaat later via de pull request.
  "Laat eerst zien" is de vraag om lokaal te kijken: start zonder het nog eens te vragen, en
  loop de schets zelf na voordat de gebruiker kijkt.
- Bestaande gegevens komen uit de lokale database (de kopie van afgelopen nacht). Gegevens
  die nog niet bestaan (een nieuw veld, een nieuwe lijst) bewaar je zolang in de browser
  (`localStorage`). Zet bij elk zo'n stuk een opmerking in de code die begint met `SCHETS:`
  en zegt wat er in de bouwronde in de database komt. Sla die opmerking nooit over: daaraan
  vind je het stuk straks terug.
- Zet ook `SCHETS:` bij al het andere dat zo niet live kan: voorbeeldrijen in de code, of een
  bestaande route in `worker/` die je leent terwijl hij in productie achter een andere deur
  staat. Lokaal is er geen deur, dus daar merk je dat niet.
- Zeg de gebruiker één keer dat wat hij in de schets invult alleen in deze browser staat.
- Laat zien, verwerk wat de gebruiker zegt, en herhaal dat tot hij zegt dat het goed is. Begin
  niet uit jezelf aan de bouwronde.
- Leg elke afgeronde stap vast (`git commit`) en zet de branch aan het eind van de dag op
  GitHub (`git push`): dan is het werk niet weg als deze computer uitvalt. Draai in de
  schetsronde `pnpm typecheck` en `pnpm lint`, niet `pnpm check`: die is rood zolang er geen
  tests zijn, en de tests komen in de bouwronde.
- Een pull request komt er pas in de bouwronde, ook geen concept: zonder tests zijn de
  controles rood en komt er geen preview. Een collega die niet achter deze computer zit,
  kijkt dus mee na de bouwronde.

**De bouwronde.** Zegt de gebruiker dat het goed is ("bouw het", "zet maar live"), dan maak
je alles echt:

1. Zoek elk schetsstuk op met `grep -rn "SCHETS:" src worker`, en loop daarnaast elk scherm na dat in
   de schets is gemaakt of gewijzigd: bewaart het iets, dan moet dat na deze ronde echt worden
   opgeslagen. Zeg de gebruiker in één lijst wat je gaat bouwen. Hij zei al dat het goed is:
   je wacht niet op antwoord.
2. Komt er een tabel of kolom bij, dan gaat de migratie eerst, in een eigen pull request
   (`docs/routes/databasewijziging.md`): de preview ziet haar pas na de merge. Maak daarvoor
   een nieuwe branch vanaf `main`, niet de schetsbranch, want daar staat de schets nog op.
   In die pull request is niets te zien: zet hem op klaar (stap 7) en zeg de gebruiker dat de
   rest verder kan zodra deze is gemerged. Haal daarna `main` binnen op de schetsbranch
   (`git merge origin/main`).
   Intussen kun je lokaal doorbouwen: `pnpm db:lokaal` zet de kolom al in de database op deze
   computer.
3. Geef elk stuk echte opslag (`docs/routes/databasewijziging.md`, met een route in `worker/`) of haal het weg, en
   haal de opmerking weg. Daarna vindt de zoekopdracht uit punt 1 niets meer.
4. Volg de route verder vanaf stap 3: de afspraken, de tests (stap 4, ook voor wat in de
   schets is ontstaan) en `pnpm check`.
5. Al het andere van de schetsronde wordt één pull request, ook als hij groot is. Zet in de
   tekst apart wat de gebruiker niet in het scherm heeft gezien: nieuwe tabellen en kolommen, nieuwe routes in de
   servercode, wie wat mag zien, en gegevens die worden omgezet.

Laat nooit een schets live gaan. Een knop die werkt maar niets bewaart, ziet er voor de
gebruiker uit als af.

## Stap 3: Bouw de wijziging

Houd je aan de afspraken uit `AGENTS.md`. De belangrijkste, omdat ze het vaakst
misgaan:

- Geen `any`, geen `@ts-ignore`, geen uitroepteken om een typefout weg te drukken.
  Los de echte fout op.
- Alles wat van buiten komt, valideer je met Zod, ook in de servercode: de browser is geen
  beveiliging. Leg de regels één keer vast in `src/lib/validation.ts` en gebruik ze aan
  beide kanten (zie `worker/routes/items.ts`).
- Een nieuwe route in de servercode komt **onder** de inlog-middleware in
  `worker/index.ts`, zodat hij alleen werkt voor iemand die is ingelogd. Mag een gebruiker
  alleen zijn eigen gegevens zien, filter dan op `c.var.gebruiker.email`.
- Moet een pad publiek worden (een galerij, een contactformulier, een apparaat dat iets
  aanroept)? Dan op twee plekken: de route **boven** de inlog-middleware, en het pad onder
  `publiek` bij deze app in `toegang.json` van de beheer-repo (`<org>/stagetwo-beheer-tier1`), met
  een eigen pull request daar die je zelf mag mergen. Noem het in de PR-tekst.
- Een machine die de servercode aanroept, krijgt een apparaatsleutel:
  `pnpm apparaat:nieuw <naam>`, en in de route `welkApparaat(request, ["<naam>"])` uit
  `worker/lib/apparaat.ts`. De sleutel verschijnt één keer; die zet de gebruiker op het
  apparaat, nooit in git of een chat.
- Geheime sleutels horen nooit in de schermen. Alleen de Sentry DSN mag in een
  `VITE_`-variabele; die is expres publiek. Een sleutel van een ander systeem (Stripe,
  Resend, een AI-dienst) leest de servercode uit `c.env`; zet hem als optioneel in
  `worker/env.ts` en geef een duidelijke fout als hij ontbreekt. Het geheim zelf zet de
  owner van de organisatie, niet jij: zeg de gebruiker dat.
- Iets bewaren gaat in D1 (gegevens) of R2 (bestanden). Andere opslag houdt
  `guard:cloudflare` tegen. Een bestand lees je met `leesBestand` uit
  `worker/lib/bestanden.ts`, niet rechtstreeks met `c.env.BESTANDEN.get`: dan werkt het ook
  op je eigen computer met de echte bestanden.
- Verstuurt de app mail? Haal elke mail eerst door `bepaalOntvangers` uit
  `worker/lib/mail.ts`. In de preview en op je eigen computer staan echte gegevens; zo gaat
  daar elke mail naar het testadres in `wrangler.jsonc` in plaats van naar een klant. Is dat
  adres nog leeg, vraag de gebruiker dan naar welk adres testmails mogen, en zet het als
  `vars.TESTMAIL_ADRES` bovenaan `wrangler.jsonc` (de preview ziet het pas na de merge).

Raakt je wijziging de database (een tabel, kolom of index)? Lees dan nu
`docs/routes/databasewijziging.md` in zijn geheel en volg die stappen erbij.

**Kijk eerst lokaal.** In de Claude-app start de preview vanzelf (`.claude/launch.json`):
de app op deze computer, zonder inlog, als de testgebruiker `lokaal@voorbeeld.nl` en met
een kopie van de echte gegevens van afgelopen nacht. Daar controleer je je eigen werk,
scherm voor scherm, voordat je iets pusht. Met een andere assistent:
`docs/routes/lokaal-kijken.md` en `pnpm data:test`. Zie je weinig omdat de testgebruiker
geen rol heeft? Zet de rol in `scripts/lokaal-rol.sql`. De Cloudflare-preview hieronder is
het laatste nakijken, door de mens; het is ook de oplevering.

## Stap 4: Schrijf de test erbij

Niet achteraf, en niet "later". Bij deze werkwijze zijn de tests de enige verplichte
beoordelaar van je werk, dus wat de tests niet dekken, dekt niemand.

- **Nieuwe functionaliteit?** Leg het nieuwe gedrag vast in een test.
- **Bug opgelost?** Schrijf eerst een test die de bug reproduceert, en repareer dan
  tot hij groen is. Anders komt dezelfde bug over drie maanden terug.
- **Servercode gewijzigd?** Een test naast de route, in `worker/`, die in Node draait met
  de nagebootste D1 uit `tests/helpers/d1.ts`. Het bestand begint met
  `// @vitest-environment node`; het patroon staat in `worker/index.test.ts`. Test ook
  wat er níet mag: zonder gebruiker een 401, en gebruiker B ziet de gegevens van A niet
  (per tabel `controleerAfscherming` uit `tests/helpers/afscherming.ts`).
- **Nieuw scherm?** Een test in `src/` naast het scherm, of breid de end-to-end test in
  `e2e/` uit als het de belangrijkste route raakt.
- **Nieuw onderdeel (een eigen hoofdscherm met een eigen pad)?** Een regel in
  `src/onderdelen.ts`. De browsertest `e2e/onderdelen.spec.ts` opent het dan vanzelf en kijkt
  of het zonder fout opent en zijn kop toont; `tests/unit/onderdelen.test.ts` is rood als een
  nieuw pad in de router niet in die lijst staat.

De CI blokkeert een PR die productiecode wijzigt (in `src/`, `worker/` of `migrations/`)
zonder één enkele test aan te raken.

## Stap 5: Draai de poort lokaal

```bash
pnpm check
```

Dat is typecontrole, lint, unittests en de guards in één keer. Alles groen? Door. Rood?
Repareren, niet omzeilen.

## Stap 6: Open een concept-PR en laat de gebruiker meekijken

De eerste keer dat er iets te zien is:

```bash
git push -u origin <branch>
gh pr create --draft
```

**In de cloud** (een thread op claude.ai) werkt `gh pr` niet. Open de pull request daar met
`gh api repos/<eigenaar>/<naam>/pulls -X POST -f title="..." -f head=<branch> -f base=main -F body=@<bestand> -F draft=true`,
of met de GitHub-koppeling van de sessie (met `draft: true`).

Altijd als concept (draft). Zolang de PR een concept is, draait bij elke push alleen de
snelle check `Code`; is die groen, dan zet de workflow `Preview uitrollen` de nieuwe versie
online (is `Code` rood, dan komt er geen nieuwe preview: repareer eerst). De zware check
`Database en end-to-end` wacht tot stap 7, en start dan pas als `Code` groen is. Zo kost een tussenstap minuten in plaats van
een volle poort, en ziet de gebruiker geen rode tussenstanden.

Vul het PR-formulier volledig in. De regel `Cloudflare-preview:` is niet optioneel: die
link is de enige geldige manier om werk te laten zien. Wacht tot `Preview uitrollen` de links
als reactie in de PR heeft gezet en plak de PR-link erin. Die reactie noemt er twee:

- **de preview van deze PR** (`pr-<nummer>-...`): precies deze wijziging;
- **het vaste adres van de app** (`actueel-...`): altijd de laatst gepushte PR. Dit adres
  verandert nooit. Geef het de gebruiker één keer; hij kan het open laten staan, ook op een
  tablet, en hoeft na een push alleen te verversen.

Moedig de gebruiker (en de klant) aan om daar zelf in te loggen en rond te klikken. Hij logt
in zoals in productie en heeft daar dezelfde rechten: de testdatabase is een kopie van
productie van afgelopen nacht, en rollen die aan een mailadres hangen gaan mee. Wat hij er
verandert, raakt productie niet en is de volgende ochtend weer weg. Mail gaat er alleen naar
het testadres.

**Kijk zelf eerst.** Je hebt het lokaal al gezien; loop de wijziging hier nog één keer na.
Open de preview in de browser die je assistent heeft (in de Claude-app
het paneel in de zijbalk, anders bijvoorbeeld Claude in Chrome) en loop de wijziging na voordat je de
gebruiker vraagt te kijken. Zie je het inlogscherm van Cloudflare Access, vraag de gebruiker
dan één keer in te loggen met zijn werkaccount, in die browser; die onthoudt dat voor
alle apps. Lukt geen van beide, geef dan de link en zeg dat je hem niet zelf kon openen.

De preview draait achter dezelfde login als productie, met een eigen testdatabase en eigen
testbestanden: een kopie van productie van afgelopen nacht. Twee dingen zie je daar pas na de merge: nieuwe migraties uit deze PR, en
wijzigingen aan `wrangler.jsonc`. Zeg dat erbij als de gebruiker ze in de preview wil proberen.

**Push per afgerond stukje, niet per kleine wijziging.** Kleine stappen bekijk je
lokaal (in de Claude-app in de preview, die direct ververst); elke push kost een run in GitHub.

Lever nooit werk op met een adres op localhost. Een ander kan het niet openen en het
bewijst niet dat de gebouwde versie werkt. Meekijken op deze computer terwijl je bouwt
(`docs/routes/lokaal-kijken.md`) is iets anders: dat mag, en in een schetsronde is het de
bedoeling.

## Stap 7: Op klaar zetten, wachten en repareren

Zegt de gebruiker dat het goed is ("prima", "zo laten", "zet maar live"), dan gaat de pull
request op klaar. Vul eerst zelf het kopje **Voor de architectuur** in de PR-tekst in, zonder
de gebruiker iets te vragen: haal het uit het gesprek en de wijziging
(`gh pr edit <nummer> --body-file <bestand>`). Drie regels: wat er met de hand is ingesteld
(wat en waar, bijvoorbeeld een geheim dat de owner zette of een instelling in een dashboard),
of hier een besluit viel (welk, in één zin), en of dit een ander onderdeel of een andere app
raakt (welk). Niets van toepassing: `nee`. Na de merge komt het in het logboek van de
architectuur-repo. Daarna:

```bash
pnpm test:e2e      # de hele keten in een echte browser, lokaal, geen Docker nodig
gh pr ready        # nu draait de volledige poort, ook Database en end-to-end
gh pr checks --watch
```

**In de cloud** gaan deze stappen zo: de PR-tekst bijwerken met
`gh api repos/<eigenaar>/<naam>/pulls/<nummer> -X PATCH -F body=@<bestand>`; op klaar zetten
met de GitHub-koppeling van de sessie (de pull request bijwerken met `draft: false`; lukt dat
niet, vraag de gebruiker dan om op GitHub op **Ready for review** te klikken); en de checks
volgen met `gh run list --branch <branch> --limit 10 --json name,status,conclusion,url`, tot ze
allemaal klaar zijn.

`pnpm test:e2e` bouwt de app, zet een lokale database klaar met alle migraties en klikt de
belangrijkste route door. De eerste keer vraagt Playwright misschien om een browser:
`pnpm exec playwright install chromium`.

Wacht zelf tot alle checks klaar zijn. Wordt er een rood, lees dan de melding
(`gh run view <run-id> --log-failed`), repareer het, push, en wacht opnieuw. Vraag de
gebruiker nooit wat hij met een rode check moet; dat is jouw werk. Alleen als het echt niet
lukt, of als een melding om een besluit vraagt (zoals `guard:migrations` of
`guard:secrets`), leg je het hem uit, met jouw advies.

## Stap 8: Klaar is klaar

Een taak is klaar als, en alleen als:

1. de pull request open staat en geen concept meer is,
2. **alle** checks groen zijn,
3. de Cloudflare-preview-link in de beschrijving staat en werkt, en
4. er geen `SCHETS:` meer in de code staat (`grep -rn "SCHETS:" src worker` vindt niets).

Niet eerder. Meld niet "het is af" bij een rode check, een concept-PR of een ontbrekende
preview; meld dan wat er nog mist.

## Na de merge

Er is geen aparte stap om live te zetten: de workflow `Uitrollen` doet het bij de merge,
in deze volgorde: migraties op de testdatabase, migraties op productie, dan de nieuwe code.
Wil je zien of het gelukt is:

```bash
gh run watch "$(gh run list --workflow uitrollen.yml --branch main --limit 1 --json databaseId -q '.[0].databaseId')"
```

Faalt een migratie, dan stopt de uitrol en blijft de vorige versie draaien. Repareren gaat
met een nieuwe pull request, nooit met de hand bij Cloudflare.

Hoorde er een publiek pad of een nieuwe persoon bij, kijk dan of de pull request op
`toegang.json` in de beheer-repo ook gemerged is. Hoorde er een sleutel van een ander
systeem bij, dan werkt die functie pas als de owner het geheim heeft gezet.

## Als een check rood staat

| Check | Wat het betekent |
|---|---|
| `typecheck` | de code klopt niet met zichzelf. Er zijn twee delen: de schermen (`tsconfig.json`) en de servercode (`tsconfig.worker.json`) |
| `lint` | opmaak of stijl. `pnpm lint:fix` lost het meeste vanzelf op |
| `test` | gedrag is stuk, of de test klopt niet meer. Kijk eerst welke van de twee |
| `guard:tests` | je wijzigde code zonder test. Voeg er een toe |
| `guard:secrets` | er staat mogelijk een sleutel in de code of in de bundel. **Altijd zelf naar kijken**, dit is de gevaarlijkste |
| `guard:escapes` | er is een typefout weggemoffeld (`any`, `@ts-ignore`, `as unknown as`). Los de echte fout op |
| `guard:migrations` | je migratie kan data vernietigen; lees de melding en bevestig bewust |
| `guard:tabellen-tests` | een tabel heeft geen A/B-test (`controleerAfscherming`) en staat niet in `open_tabellen` in `stack.config.json`. In deze versie nog een waarschuwing, vanaf de volgende uitgave rood. Voor een tabel die er al stond, schrijft `/stagetwo-tier1:updaten` de test in de update-PR; een nieuwe tabel krijgt hem van jou |
| `guard:template` | je wijzigde een bestand van de gedeelde template. Draai het terug en los het op in de eigen code van de app; is het echt bewust, zet dan `Bevestigd: templatebestanden gewijzigd` in de PR-tekst. Wil je de nieuwste versie van de template, dan is dat `/stagetwo-tier1:updaten` |
| `guard:cloudflare` | `wrangler.jsonc` houdt zich niet aan de afspraken: andere opslag dan D1 en R2, geen eigen D1 en R2 voor de preview, een tweede adres naast het adres achter Access, of `OMGEVING=lokaal`. De melding zegt welke |
| Database en end-to-end | de belangrijkste route werkt niet in de gebouwde app, of een migratie faalt op een lege database. Draai `pnpm test:e2e` en kijk wat er misgaat. Bij een concept-PR staat de zware job op overgeslagen, onder een technische naam (de formule uit `ci.yml`), en bestaat `Database en end-to-end` nog niet. Dat is de bedoeling: hij draait bij `gh pr ready`, en tot hij groen is kan er niets mergen |

**Een regel in de PR-tekst toegevoegd** (`Geen tests nodig: ...`, `Bevestigd: ...`) terwijl
de pull request al open staat? Een aangepaste PR-tekst start de controles niet vanzelf opnieuw,
zodat de previewlink plakken of een vinkje zetten geen nieuwe run kost. Start de rode job
daarna zelf opnieuw: `gh run rerun <run-id> --failed`.

Een rode check omzeilen door hem uit te zetten is nooit het antwoord. De check is
er niet om jou te hinderen, maar omdat er verder niemand meekijkt.
