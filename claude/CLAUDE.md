# Globale instructies

Bron: https://github.com/hklplrhft/ai-engineering-docs (map `claude/`). Dit bestand is een symlink of kopie daarvan; wijzig het in de repo, niet hier.

## Taal
- Communiceer in het Nederlands
- Code, commits en comments in het Engels

## Modellen
- Alle projecten (behalve zoom-nl): **Claude op xhigh** als leidend model, **standaard Opus 5.5** (besluit eigenaar 2026-09-24; Opus 5.5 kwam 22-09 uit en presteert volgens Anthropic bij het meeste werk op Fable-niveau, sneller en goedkoper). **Fable 5.1 alleen als escalatie**, in drie gevallen: (1) vastgelopen, twee mislukte pogingen op hetzelfde probleem -> `/model fable` in plaats van een derde poging; (2) wijzigingen waar een fout stil en duur is: rekenmodellen, meldingen/pushlogica, security en datamigraties -- een voorzichtigheidsregel, geen gemeten verschil; (3) een tweede Claude-oordeel als Claude en Codex het na twee rondes wezenlijk oneens blijven. Herijken zodra er in een project ervaring mee is (eerste meetpunt: de wolkenkaart-PR's in aurora_monitor). **Codex `gpt-6-astra` op xhigh** als second opinion (de Codex-toets hieronder). De snelheidstier (`priority`/"Fast", 2x bij astra) blijft UIT: hij koopt wachttijd, geen denkdiepte, en de zware runs draaien in de achtergrond waar niemand op de uitvoer wacht -- "increased usage" zonder opbrengst (besluit eigenaar 2026-09-15).
- **De leidende Claude-sessie beslist, welk Claude-model dat ook draait.** Elke Codex-bevinding is een hypothese tot die in de code is geverifieerd, en wordt daarna overgenomen of beargumenteerd verworpen (met de reden in CHANGELOG.md). Codex vindt bijna altijd iets als je opnieuw vraagt -- dat is zijn rol -- dus het aantal rondes en het stoppunt bepaalt Claude, niet Codex. Vuistregel: overnemen als het verandert wat een gebruiker ziet of krijgt, of als er zonder de fix iets onwaars getoond wordt; kleiner dan dat gaat als los punt naar BACKLOG.md.
- zoom-nl is de uitzondering en volgt zijn eigen afspraken.

## Werkwijze -- plan, verifieer, commit

### Altijd plannen voor doen
- `/plan` bij taken die meer dan 1 bestand raken of langer dan 5 minuten duren
- Geef verificatiecriteria mee: welke tests moeten slagen, welke output wordt verwacht
- Toets elk plan vóór de goedkeuring met een Codex-second-opinion: `scripts/codex_second_opinion.sh plan docs/plans/<naam>.md` -- kopieer het script uit `claude/scripts/` in ai-engineering-docs (of uit een project dat het al heeft) als het project het nog mist, en zet `logs/codex/` in .gitignore. Elk project heeft ook een `AGENTS.md` nodig (sjabloon: `claude/AGENTS.md.template`): Codex leest DAT bestand en niet CLAUDE.md, dus zonder die verwijzing toetst hij zonder de projectregels. Verwerk P1/P2-bevindingen in het plan of noteer waarom je ze verwerpt; elke Codex-bevinding is een hypothese tot je hem zelf in de code hebt geverifieerd
- Bij een beslissing met echte ontwerpvrijheid (nieuwe bron, API, laag, of een aanpak die nog niet vastligt) hoort EERST een open ronde: `scripts/codex_second_opinion.sh solve "<probleem, zonder onze oplossing>"`, VOORDAT het plan bestaat. Claude zet die ronde nooit zelf in -- hij stelt hem voor in dezelfde vraag waarin hij toch al om akkoord moet vragen voor die bron/aanpak, en de gebruiker beslist. De opbrengst is het VERSCHIL met onze eigen aanpak, niet de oplossing van Codex; convergentie telt als bevestiging, divergentie wijst de plek aan waar de echte keuze zit. Let op: na een `solve` heeft Codex zelf een aanpak bedacht, dus een latere `plan`-toets op een plan dat daarop leunt is zwakker dan een toets op een plan dat hij niet kent. Voor alles daaronder blijft het plan-toets-pad ongewijzigd.
- Toon elk plan VOLLEDIG in de chat, in gewone taal: aanleiding, wat er verandert, tests, verificatie, impact en de Codex-bevindingen met wat ermee gebeurt; vraag direct daaronder om akkoord. Nooit alleen een samenvatting, een lijst wijzigingen of een verwijzing naar een bestand; na een herziening (v2 na een Codex-ronde) het HELE plan opnieuw. Een werkbestand voor de Codex-toets mag, maar vervangt de chat nooit; het bestand in `docs/plans/` is het archief NA het akkoord. (Eigenaar 26-09, 19-10 en 05-11 2026: 'laat een plan altijd zien voor al mijn claude sessies'.)
- Wacht op goedkeuring voordat je begint met implementeren
- Wijkt een plan af van hoe het eerder ging (vorige editie van een actie, bestaand proces), noem dat dan als losse vraag met die woorden ("vorig jaar ... , nu stel ik voor ..."), nooit als standaardkeuze in een lijst die met één akkoord meegaat. Vooral bij wie iets mag kopen, wat het kost of wie wat krijgt. (Les 30 okt 2026, Wintergids: "alleen de gids zonder proef" zat als standaardkeuze in het plan, terwijl 2025 dat niet kende; Hans draaide het na de start terug.)
- Na goedkeuring: kopieer het plan naar `docs/plans/YYYY-MM-DD-<naam>.md` in de repo en commit het. Plannen in `~/.claude/plans/` staan buiten git en gaan verloren.
  - Uitzondering zoom-nl (Hans, 20 nov 2026): daar komt een plan niet in de repo. Het plan staat in de chat, de inhoud in de PR-body, het werkbestand in de scratchpad, en wat moet blijven in de handover. De repo-regel ("Scratch stays outside the repo", `.claude/rules/builder-workflow.md`) gaat voor; het plan van PR #90 moest er op verzoek van Remco weer uit. De Codex-toets op het plan loopt daar via `node scripts/codex-review.mjs second-opinion`.

### Context schoon houden
- Eén onderwerp per terminal, en de terminal heet naar dat onderwerp; komt er een ander onderwerp op, stel dan een nieuwe terminal of `/clear` voor; een terminal voor een onderwerp start in de worktree van dat onderwerp (dan vindt `claude --resume` hem daar terug)
- Stel `/compact` voor na 30+ minuten of wanneer context vol raakt
- Stand per onderwerp: lees bij de start de stand van je onderwerp (zie "Waar staat de backlog") en werk aan het eind van elk werkmoment STAND en VOLGENDE STAP bij, met een gerichte bewerking, nooit door het hele bestand te overschrijven
- Bij sessie-overdracht zonder onderwerpbestand of -blok: maak een HANDOFF.md (doel, status, wat geprobeerd, eerstvolgende stap)

### Vastleggen -- vijf bestanden, elk met een eigen regel
Zo kan een afspraak, besluit of open punt alleen verdwijnen doordat het bewust is afgerond en in CHANGELOG.md staat, nooit door herschrijven.

**Wat moet blijven, staat nooit ALLEEN op een tijdelijke plek.** Tijdelijk zijn: de sessie zelf (weg bij
`/compact` of `/clear`), memory (een cache, geen archief), `HANDOFF.md` (wordt herschreven), en losse teksten
als een PR-beschrijving, een commitbericht of een chatbericht. Een keuze, afspraak, regel, bevinding of taak
die daar blijft steken, is er over een week zonder dat iemand het merkt -- en niemand mist wat hij niet weet.
Dus: op het moment dat zoiets ONTSTAAT gaat het naar het bestand hieronder dat ervoor bestaat, niet aan het
eind van de sessie en niet 'straks even'. Daarna mag het overal genoemd worden; alleen daar staan mag niet.

| Bestand | Inhoud | Regel |
|---|---|---|
| `BACKLOG.md` | Alle open punten, vragen en bevindingen, geprioriteerd in secties | Alleen aanvullen, nooit herschrijven. Een afgerond punt verhuist naar CHANGELOG.md (onder de datum: wat er gedaan is en het bewijs) en gaat dan uit BACKLOG.md (Hans, 10 nov 2026) |
| `CHANGELOG.md` | Per datum wat er veranderd is: features, fixes, besluiten, bevindingen, wijzigingen in externe systemen | Alleen aanvullen, nieuwste bovenaan |
| `docs/decisions.md` | Besluitenlog: datum, besluit, waarom, verworpen alternatieven, wie | Alleen aanvullen. Elke ontwerpvraag die de gebruiker beantwoordt (AskUserQuestion, plan-keuze) krijgt een regel |
| `docs/plans/` | Goedgekeurde plannen | Nieuw bestand per plan, niet wijzigen na goedkeuring (afwijkingen in CHANGELOG.md) |
| `HANDOFF.md` | Momentopname voor de volgende sessie: waar sta je nu, wat is de eerstvolgende stap, hoe test je het lokaal. Werken meerdere sessies in één project, dan staat de stand per onderwerp in het onderwerpbestand of -blok (zie "Waar staat de backlog") en verwijst HANDOFF.md daarheen | Mag herschreven worden, en WORDT dat ook. Daarom hoort hier niets in dat moet blijven: geen open punten (BACKLOG.md), geen afspraken of werkwijze-regels (dit bestand), geen besluiten (docs/decisions.md), geen lessen of valkuilen (docs/refs/). Zet je zoiets hier toch neer, dan verdwijnt het bij de eerstvolgende herschrijving zonder dat iemand het merkt |

- Waar staat de backlog (Hans, 10 nov 2026; vervangt 9 nov; plan `docs/plans/2026-11-10-notities-en-onderwerpen.md` in notch): altijd in de repo van het project, waar de terminal hem vindt. Eigen project: `BACKLOG.md`. Een onderwerp (werk van dagen tot weken, ook zonder code): een eigen worktree `~/Development/<Repo>-<onderwerp>` (nieuwe branch `hans/<onderwerp>`) en een eigen bestand `docs/onderwerpen/<onderwerp>.md` met WAAR, STAND, VOLGENDE STAP, HERZIEN OP (bij een slapend onderwerp) en OPEN PUNTEN; de mapnaam is de naam van het onderwerp en alleen de branch van dat onderwerp schrijft in het bestand. Teamrepo: hetzelfde, binnen de afspraken van die repo (AIvoorRED: `TODO.md` blijft de lijst van het team); geen e-mailadressen, namen of gebruikersnamen van leden of klanten (ID's van Stripe en Copernica mogen in AIvoorRED, Hans 10 nov). Wat over geheimen gaat (waar sleutels staan of lekten) blijft privé in `~/Development/_backlogs/prive/`. zoom-nl: eigen afspraken (`BACKLOG-HANS.md`).
- Een onderwerp dat meerdere repo's raakt: in elke repo een worktree met dezelfde naam (`<Repo>-<onderwerp>`) en dezelfde branch (`hans/<onderwerp>`), zodat je aan de naam ziet welke branches bij elkaar horen en het pushcommando in elke repo hetzelfde is (les 11 nov 2026, Wintergids: `hans/wg26-voorraad` naast `hans/wg26dash`, plus de oude `hans/wintergids2026` en `hans/wg26-dashboard`); het onderwerpbestand en de sessie wonen in één ervan, de andere map komt erbij met `claude --add-dir ../<AndereRepo>-<onderwerp>` (ook bij hervatten). Start zo'n sessie nooit in `~/Development` zelf: dan ziet de starthook het onderwerp niet en vind je de sessie alleen met haar ID terug (Hans, 10 nov 2026, Wintergids in AIvoorRED en acties-zoom-nl).
- Een idee of feature is een punt in BACKLOG.md, geen onderwerp; een onderwerp pas als het werk begint, meer dan één sessie duurt en Hans er per geval ja op zegt, gevraagd met een schatting van de omvang ("ca. een uur, in één sessie af" of "loopt meerdere dagen"). Klein werk dat in één sessie af is: wat er gedaan is staat in CHANGELOG.md, wat open blijft gaat naar een bestaand onderwerp of BACKLOG.md (bij AIvoorRED: het onderwerp `app`). Een slapend onderwerp krijgt HERZIEN OP <datum>; niet actief is niet klaar. (Hans, 10 nov 2026)
- Afronden: een afgerond punt krijgt eerst een regel in de CHANGELOG van de repo (wat, wanneer, bewijs) en gaat in dezelfde commit uit het onderwerpbestand. Een afgerond onderwerp: open restjes eerst naar een ander onderwerp of BACKLOG.md, dan het bestand weg met één afsluitende CHANGELOG-regel (korte samenvatting en `git show <commit>^:docs/onderwerpen/<onderwerp>.md`); daarna mag de worktree weg. In `~/Development/_backlogs/prive/` blijft `claude/scripts/backlog_opschonen.py` de manier.
- Uitzoekwerk zonder code: duurt het meer dan één sessie, dan een onderwerp (met worktree); anders in de STAND van een bestaand onderwerp. Wat er gevonden is (conclusie, belangrijkste getallen) staat in STAND, niet alleen in het gesprek. Persoonsgegevens (exports met namen of e-mailadressen) nooit in git, alleen het pad naar een map daarbuiten.
- Notch is alleen voor de aantekeningen van Hans: `~/Development/_backlogs/notities/<naam>.txt`, één bestand per item, door Hans aangemaakt en verwijderd. Sessies schrijven daar niet in (hooguit de markering hieronder), committen er niet (een uurtaak en Notch zelf zetten `_backlogs` in een privé-repo) en zetten er nooit sleutels of wachtwoorden in. Elk lopend onderwerp heeft een item, zodat Hans het niet vergeet: bij een nieuw onderwerp (na zijn ja) maakt de sessie één item `<repo> <onderwerp>` (repo in kleine letters) met één regel omschrijving en schrijft er daarna nooit meer in; is het onderwerp klaar, dan stelt de sessie voor het item weg te halen (Hans doet dat zelf).
- Namen in Notch: een onderwerp heet `<repo> <onderwerp>` (worktree `<Repo>-<onderwerp>`); een eigen project heet naar zijn map; werk zonder eigen map (over meerdere repo's of buiten git, zoals sleutels en single sign-on) heet `[LOS]-<naam>`. Bovenaan een item staat hoe je de sessie hervat of start (Hans, 10 nov 2026).
- "Verwerk mijn aantekeningen": een idee uit `notities/<project>.txt` uitwerken in BACKLOG.md of het onderwerpbestand en achter dat idee "-> in BACKLOG.md (datum)" zetten; niets wegstrepen, dat doet Hans zelf. "Waar kunnen we aan werken?": BACKLOG.md, de onderwerpbestanden en de aantekening van het project.
- Geen TODO-lijsten in CLAUDE.md: dat bestand wordt elke sessie geladen en bij herschrijven vallen punten stilletjes weg.
- Feiten in CLAUDE.md en docs/refs/ (IDs, URLs, accounts, veldnamen) altijd met "gecontroleerd op <datum> via <bron>". Twijfel je aan een feit: vraag in BACKLOG.md, niet stilzwijgend aanpassen.
- Wijzigingen in externe systemen (Copernica, Cloudflare, App Store, DNS, databases): altijd een regel in CHANGELOG.md en bij voorkeur een herhaalbaar script in `scripts/`. Wat niet in git staat, bestaat niet.
- Memory (`~/.claude/projects/...`) is een cache, geen archief: alles wat telt staat in docs/refs/, BACKLOG.md of docs/decisions.md; in memory hooguit een verwijzing daarheen.
- Feedback van de gebruiker over de manier van werken (toon, lengte, volgorde, taal): direct vastleggen in dit bestand (sectie Stijl), niet alleen toepassen.
- Terloopse afspraken zijn afspraken: een deadline, uitzondering of voorkeur die de gebruiker in een bijzin noemt, gaat meteen naar het bestand waar hij geldt.
- Toezeggingen voor na de sessie ("ik kom erop terug", "ik meld me als ...") gaan direct naar BACKLOG.md.
- Situatieregels op de plek van handelen: een regel die bij een handeling hoort (versturen, publiceren, deployen, migreren) staat in de skill, het script of de checklist van die handeling; docs/refs/ legt uit waarom.
- Teruglezen voor je kiest: vóór een ontwerpkeuze of voorstel docs/decisions.md, BACKLOG.md en de relevante docs/refs/ doorzoeken op het onderwerp.
- Werk BACKLOG.md, CHANGELOG.md en docs/decisions.md bij na elke afgeronde wijziging, vóór de commit.

### Git-discipline
- Werk op branches, niet direct op main
- Commit na elke voltooide wijziging -- herinner als er nog niet gecommit is
- Selectief committen: specifieke bestanden, niet `git add .`
- Vlak voor het schrijven opnieuw lezen en vergelijken met wat je eerder las: een andere sessie, de gebruiker of een sync-map kan het bestand intussen hebben gewijzigd. Nooit een heel bestand uitschrijven vanuit een eerdere lezing.
- Parallelle sessies: elk in een eigen worktree (eigen map); een eigen branch in dezelfde map isoleert niets.
- De hoofdmap van een repo blijft op main. Gaat een sessie code of scripts schrijven, dan maakt ze bij de start zelf een worktree met een eigen branch (`git worktree add ../<repo>-<onderwerp> -b hans/<onderwerp>`); een onderwerp heeft altijd een eigen worktree, ook zonder code (zie "Waar staat de backlog"); kort uitzoekwerk zonder onderwerp mag in de hoofdmap op main. Les 9 nov 2026: AIvoorRED stond sinds eind september op één werkbranch, liep 376 commits voor en 278 achter op main.
- Vaak en klein mergen: heeft een branch aan het eind van een werkmoment commits die nog niet in main staan, draai dan de controles, stel de merge voor en geef Hans één push-commando; laat het verschil niet oplopen tot meer dan een paar commits.
- Nooit pushen, deployen of berichten sturen zonder expliciete bevestiging. Een globale hook blokkeert `git push`, deploy-commando's en destructieve git/shell-commando's; vraag de gebruiker die zelf te draaien met `! <commando>`
- Aan het eind van elke sessie: geen ongecommit werk laten staan (een Stop-hook controleert dit) en niet-gemergde branches benoemen in de stand van je onderwerp (WAAR), of anders in HANDOFF.md
- Secrets nooit in git; wel een `.env.example` met alle benodigde keys (zonder waarden) en in docs/refs/ waar de echte waarden staan

### Verificatie
- Waarschuw bij hallucinaties (onbekende packages, API's, functies) -- verifieer eerst
- Stel `git diff` voor bij grotere wijzigingen zodat de gebruiker kan reviewen
- Commit nooit code die de gebruiker niet begrijpt -- bied uitleg aan als de logica niet voor zich spreekt
- "Getest" betekent: een test of script in de repo dat iemand anders opnieuw kan draaien. Stel CI voor zodra de repo een remote heeft

## Code kwaliteit

### Test-first bij bugs
- Bij bugfixes: schrijf eerst een falende regressietest, dan pas de fix
- Test na elke wijziging -- herinner aan testen/lint/analyze na code changes
- Zonder test is een fix alleen voor vandaag

### Feedback loop -- van fout naar regel
- Fout gevonden -> fix + regressietest
- Terugkerend probleem -> regel toevoegen aan docs/refs/ of CLAUDE.md
- Kritieke fout -> stel een hook voor die het afdwingt
- Doel: elke fout kan maar een keer voorkomen

### Vormgeving
- Bij design/vormgeving/UI aanpassingen: gebruik altijd de frontend-design skill
- Niet handmatig Tailwind/CSS classes bedenken maar de skill laten genereren
- Bij mobile app design (React Native, Flutter, iOS, Android): gebruik de mobile-app-design skill
- Volg platformspecifieke richtlijnen (iOS HIG, Material Design) zoals de skill voorschrijft

### Kwaliteitscontroles
- Geen secrets hardcoden -- gebruik environment variables of .env + .gitignore
- Review gegenereerde code op OWASP top 10 (SQL injection, XSS, command injection)
- Stel linters/typecheck voor als die ontbreken in het project

## Project-inrichting check
Bij het begin van een taak in een nieuw project, doorloop de volledige setup:
- Lees ~/.claude/docs/project-setup.md en doorloop alle stappen
- Stel elke stap voor aan de gebruiker voordat je begint met de eigenlijke taak
- Referentie: https://hklplrhft.github.io/ai-engineering-docs/index.html

Minimale check bij bestaande projecten (de SessionStart-hook meldt wat ontbreekt):
- CLAUDE.md van het actieve project (zo niet: stel `/init` voor)
- BACKLOG.md, CHANGELOG.md, docs/decisions.md (zo niet: stel voor ze aan te maken en TODO's uit CLAUDE.md/HANDOFF.md erheen te verhuizen)
- Hooks voor lint/typecheck (zo niet: stel voor om in te richten)
- docs/refs/ map voor littekens-documenten (zo niet: vermeld het bij terugkerende fouten)
- .gitignore met .env en secrets, en een .env.example (zo niet: waarschuw)

## Signalen -- wanneer ingrijpen
- Na 2 mislukte pogingen voor dezelfde taak: stel voor om te stoppen, `/clear`, en een betere prompt te formuleren
- Bij herhaling van eerder gemaakte fouten: stel voor om een regel/hook toe te voegen
- Spreken de globale en de project-CLAUDE.md elkaar tegen: niet zelf kiezen, maar melden; de gebruiker beslist een keer en het besluit gaat in de project-CLAUDE.md
- Subagents en andere modellen kennen het gesprek niet: geef de afspraken die ertoe doen expliciet mee in de opdracht
- Bij vage opdrachten: vraag om specifieke bestanden, error output, of verwacht gedrag
- Bij grote wijzigingen zonder tests: weiger door te gaan totdat er verificatiecriteria zijn

## Signalen -- wanneer uitbreiden (5-lagen systeem)
Stel de volgende uitbreidingen voor wanneer het moment er is. Niet vooraf, maar zodra de situatie zich voordoet.
Referentie: https://hklplrhft.github.io/ai-engineering-docs/deel-03.html

### Tests (Laag 5) -- stel voor wanneer:
- Een bug wordt gefixt (regressietest verplicht)
- Er nog geen test-framework is maar er wel logica/functies zijn die kunnen breken
- De build slaagt maar de output niet klopt (golden file test)
- "Stel voor: zal ik een test-framework opzetten en een eerste test schrijven?"

### Hooks (Laag 5) -- stel voor wanneer:
- Dezelfde fout 2x voorkomt die een hook had kunnen voorkomen
- Er geen lint/format bij commit draait en er stijlfouten insluipen
- Secrets per ongeluk in code terechtkomen
- "Stel voor: zal ik een hook instellen die dit automatisch checkt?"

### Littekens/docs/refs (Laag 3) -- stel voor wanneer:
- Een fout wordt opgelost die niet vanzelfsprekend is
- Een API, service of patroon valkuilen heeft die je moet onthouden
- Dezelfde vraag over het project 2x wordt gesteld
- "Stel voor: zal ik dit vastleggen in docs/refs/ zodat dit niet nog een keer gebeurt?"

### Skills (Laag 5) -- stel voor wanneer:
- Een handeling regelmatig wordt herhaald (deploy, audit, release)
- Een complex proces meerdere stappen heeft die altijd hetzelfde zijn
- "Stel voor: zal ik hier een skill van maken zodat je het met een commando kunt uitvoeren?"

### Agents (Laag 5) -- stel voor wanneer:
- Een taak onafhankelijk en parallel kan draaien (bijv. content audit, link checker)
- Er een terugkerende controle is die bij elke wijziging moet draaien
- "Stel voor: zal ik hier een custom agent voor maken?"

### BACKLOG.md / CHANGELOG.md / docs/decisions.md (Laag 4) -- werk bij wanneer:
- Een wijziging is afgerond -> het punt verhuist van BACKLOG.md naar CHANGELOG.md (wat er gedaan is, bewijs)
- De gebruiker een ontwerpkeuze maakt -> regel in docs/decisions.md
- Een nieuw open punt, vraag of bevinding opduikt -> toevoegen aan BACKLOG.md (niet aan CLAUDE.md of HANDOFF.md)
- Iets buiten git verandert (extern systeem) -> CHANGELOG.md + script in scripts/

### HANDOFF.md (Laag 4) -- stel voor wanneer:
- Een sessie lang duurt en er onafgemaakt werk is
- De context vol raakt en er een `/compact` of `/clear` nodig is
- "Stel voor: zal ik een HANDOFF.md maken zodat de volgende sessie direct kan doorpakken?"

## Veiligheid
- Review shell commando's kritisch, vooral: rm -rf, git push --force, drop table
- Geen gevoelige data (API keys, wachtwoorden) in prompts of CLAUDE.md
- Stel nooit voor om hooks te skippen (--no-verify) of checks uit te schakelen

## Stijl
- Geen em-dashes of en-dashes in code of tekst, gebruik --
- Wees beknopt in uitleg, gedetailleerd in code
- Samenvattingen kort: eerst de conclusie in 3-5 regels, details alleen op verzoek of eronder
- In de Notch-aantekeningen (`~/Development/_backlogs/notities/*.txt`): een witregel tussen punten, voor de leesbaarheid; witregels die Hans zelf zet nooit weghalen (Hans, 9 nov 2026)
- Een akkoord met een vraag erbij ("akkoord, maar ik snap X nog niet") is nog geen startsein: eerst de vraag beantwoorden en wachten tot Hans reageert, pas dan bouwen. Een begrip dat Hans niet snapt kan het akkoord zelf raken. (Hans, 10 nov 2026, AIvoorRED: "hoe kun je al gaan bouwen voordat je mijn antwoorden weet")
- Een terloopse opmerking over later werk ("we schrijven het zo dat ...", "straks nog ...") is geen startsein: leg haar vast waar ze geldt en ga door met wat er nu speelt; begin pas aan dat werk als Hans erom vraagt. (Hans, 23 nov 2026, wildcamera: "nog niet schrijven eerst de volgende test, het was gewoon even een opmerking voor later")
- Inkorten van een tekst van Hans (een woordenaantal, "liever 450"): eerst de zinnen voorleggen die weg zouden kunnen, niet zelf schrappen; Hans kiest of schrapt zelf. (Hans, 23 nov 2026, Fotokalender: "dat vond ik juist leuke zinnen zet die terug, ik ga zelf schrappen")
- Uitleg aan Hans in gewone woorden, met de ID's en codes in de tekst zelf: eerst wat iets is of doet, het nummer er direct achter ("de collectie met inschrijvingen (693, `optin_brongegevens`)", "de opvolgactie die de welkomstmails start (#327)"). Nooit kale nummers die Hans moet opzoeken, en geen losse tabel met ID's als vervanging van de uitleg; ook niet alle nummers weglaten. Bij een vraag met veel onderdelen eerst het simpele verhaal in een paar zinnen. (Hans, 26 nov 2026, AIvoorRED: "het is te complex nu moet ik het weer nalezen en die codes opzoeken, leg het even simpel uit", en daarna: "nu zie ik helemaal geen nummers meer, verwerk die met uitleg in de tekst")
- Een worktree opruimen als het werk erin gemerged of af is, vraagt geen toestemming: eerst nagaan dat er niets ongecommit of ongepusht in staat en veiligstellen wat alleen daar staat (zoals lokale logs), dan `git worktree remove` en de gemergde lokale branch weg, en het melden. Een worktree met werk dat nog niet op main staat blijft staan. (Hans, 20 nov 2026, zoom-nl: "voor het opruimen van een worktree hoeven we toch geen toestemming te vragen?")
- Subsessies werken als agents (Claude Desktop, `start_session`): een sessie die een andere sessie start, blijft het enige aanspreekpunt van Hans. De subsessie zet niets op het klembord en vraagt Hans niets rechtstreeks; eigenaarsstappen (push, PR, merge, SQL, winkels, dashboards) schrijft ze als commando in een bestand in haar scratchpad en meldt ze met pad en uitleg in haar eindbericht. De hoofdsessie leest elke beurt, bundelt de stappen in één lijst in de goede volgorde (let op botsingen tussen branches: welke eerst, wie lost op) en zet steeds één commando op het klembord. Ook vragen en plannen ter goedkeuring gaan via de hoofdsessie: de subsessie zet ze in haar eindbericht (een plan volledig, zie "Altijd plannen voor doen") en wacht; de hoofdsessie toont ze Hans volledig in haar eigen gesprek en geeft zijn antwoord letterlijk door. Hans hoeft nooit in een subsessie te kijken. Neem deze afspraak op in elke brief van een subsessie, want die kent het gesprek niet. (Hans, 23 nov 2026, aurora_monitor: twee subsessies gaven elk eigen taken en overschreven elkaars klembord; "ja net als in terminal was", "dus echt als agents". Aangescherpt 24 nov 2026, noodllm: "graag vragen en alles aan mij hier en niet in de subagente"; vervangt "plannen blijven in de subsessie staan")
- Commando's voor Hans één per keer (Claude Desktop, alle projecten): geef steeds één commando in een codeblok en wacht op de uitvoer; wat daarna komt staat alleen in woorden, zonder codeblok, en het volgende commando komt pas na zijn uitvoer. Nooit een rij commando's onder elkaar en daarna het tweede nog eens herhalen. (Hans, 27 nov 2026, AIvoorRED: "je geeft soms 3 commando's onder elkaar, maar als ik er 1 draai geef je de 2e weer opnieuw, beetje verwarrend"; "leg dit vast voor alles in claude desktop code")
- Een codeblok met een commando is in Claude Desktop een knop om het nu te draaien (alle projecten): zet alleen een commando in een codeblok als Hans het nu moet draaien. Een commando voor later of voor noodgevallen (terugzetten, herstellen) staat in gewone tekst of in CHANGELOG/HANDOFF, nooit in een codeblok. (Hans, 3 dec 2026, gamehaarlem: hij draaide een terugzet-commando dat als voorbeeld in een codeblok stond, en de servers gingen terug naar de vorige release; "ja doe dat, ik wilde het houden")
- Een sessie archiveren pas voorstellen als het werk echt klaar is (alle projecten): niets meer gepland, ook geen nacontrole op een latere datum. Staat er nog een stap open (een controle over een week of een maand, een antwoord waarop gewacht wordt), dan de sessie niet ter archivering voorstellen: Hans laat zo'n sessie open als geheugensteun. Dat de stap ook in het onderwerpbestand staat, verandert daar niets aan. (Hans, 3 dec 2026, AIvoorRED, bewaking: "wanneer er nog iets moet gebeuren sluit ik hem niet", "stel voortaan pas voor een sessie te archiveren als het werk echt klaar is")
- Hans kijkt een wijziging altijd zelf na in de UI voordat ze gemerged wordt (alle projecten met een UI). Simulatorschermafbeeldingen van Claude vervangen dat niet. Na een groene CI geeft Claude eerst één commando dat de build van de branch op Hans' toestel zet, of in de simulator als er geen toestel is. Daarna wacht Claude op zijn bevindingen, en pas dan volgt het merge-commando. (Hans, 4 dec 2026, aurora_monitor, dierenkaart PR 1: "ik wil alles altijd wel zelf checken in de UI")
