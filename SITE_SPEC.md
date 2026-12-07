# Matematikk 10 – nettstedsspesifikasjon

## Formål og innhold

Et oversiktlig nettsted for elever på 10. trinn som trenger enkle forklaringer, små steg og tydelig progresjon. All HTML i dette repositoryet er offentlig elevinnhold. Ingen lærermerknader, poengrubrikker, elevdata eller ufrigitte fasiter skal ligge her, heller ikke skjult eller uten lenker.

## Struktur og stabile adresser

- `index.html`: forside med toppfelt og elevillustrasjon. Begreper er alltid første innholdskort rett under toppfeltet, deretter hovedtemaer og tidligere ressurser.
- `begreper/index.html`: én felles begrepsbank for hele året.
- `<hovedtema>/index.html`: oversikt over undertemaer.
- `<hovedtema>/<nummer-slug>/leksjon.html`: forklaring med eksempler.
- `<hovedtema>/<nummer-slug>/index.html`: samling av frigitte ressurser.
- `ovingsoppgaver/oppgaver.pdf`, `prove/prove.pdf`, `fasit/oving.html` og `fasit/prove.html` under undertemaet publiseres bare når de frigis.
- Tidligere prøvefasit ligger i `algebra/tidligere-prover/uke-38-2026/index.html`. Bevar gamle fragment-ID-er og eksisterende omdirigering fra gamle forsidebokmerker.

Bruk små ASCII-bokstaver og bindestrek i URL-er. Bruk norsk bokmål i synlig tekst. GitHub Pages bruker `main` og `/`, med `.nojekyll`. Ingen byggtjeneste, eksterne fonter eller nettavhengige skript er nødvendige.

## Obligatorisk navigasjon

1. **Hjem:** synlig lenke i toppfeltet, til nettstedets `index.html`. Den må fungere også etter flere interne sidebytter i fokusmodus.
2. **Brødsmuler:** på alle sider unntatt forsiden. Vis nettstedshierarkiet, ikke besøkshistorikken. Eksempel: Hjem / Algebra / Faktorisering / Øvingsoppgaver med fasit. Siste element har `aria-current="page"` og er ikke en lenke. Bruk `nav` med `aria-label="Brødsmuler"` og en ordnet liste. Ikke lenk til en undertemaoversikt som ennå ikke er frigitt.
3. **Innholdsmeny:** alle sider under et hovedtema får lenker til sidens hovedavsnitt (h2), pluss Begreper. På PC ligger menyen til venstre og følger rullingen. På mobil vises den som «På denne siden» over innholdet og kan åpnes/lukkes. Menyen må ikke dekke teksten. Bruk stabile, unike fragment-ID-er og synlig tastaturfokus.
4. **Ingen Tilbake/Fremover-historikknapper i toppfeltet.** Hjem og brødsmuler brukes til stedsnavigasjon. Nettleserens egen historikk skal fortsatt fungere. Lenker mellom deler av samme prøve er innholdslenker og kan beholdes.
5. Ressursknapper som «Øvingsoppgaver · PDF» beholdes der de hjelper eleven videre. Unngå en ekstra konkurrerende rad med gamle «til oversikt»-lenker over brødsmulene.

## Fokusmodus

Bevar tydelig turkis fullskjermknapp og eksplisitt avslutning. Bakgrunnsdekor skjules i fokusmodus. Ved intern navigasjon beholdes det ytre dokumentet; innholdet lastes i en intern iframe. Rammen skal ikke opprette en ny ramme eller vise et ekstra toppfelt inni seg. URL, sidetittel og nettleserhistorikk oppdateres. Hjem og brødsmuler må bruke samme navigasjon slik at fullskjerm beholdes.

Fullskjerm startes bare etter et klikk. Full omlasting eller ny fane krever et nytt klikk. Ved avvist eller manglende fullskjermstøtte tilbys roligere visning uten å hevde at nettleseren er i fullskjerm. Ingen automatisk aktivering, tastaturlås eller personsporing.

## Begrepsbanken

Én felles oversikt som vokser gjennom året. Startinnholdet har grunnbegreper, potenser, brøk, algebra/parenteser og geometri. Ikke opprett en konkurrerende ordliste for hvert nytt hovedtema.

Hver oppføring har en stabil ID, navn, gruppe, kort elevvennlig forklaring og et riktig eksempel. Bruk åpnefelt for forklaring/eksempel og et tydelig merket søk som filtrerer navn og innhold. Vis antall treff og beskjed ved null treff. Alt skal kunne leses uten JavaScript. Direkte lenker som `begreper/index.html#faktorisering` åpner riktig begrep. Ved nytt tema: gjenbruk eksisterende ord, legg til nødvendige nye begreper og forklar eventuelle nevner-/gyldighetsvilkår.

## Visuell stil og tilgjengelighet

Mørk blå bakgrunn med diskrete SVG-motiver, lyse lesekort, mørk tekst. Vanlige knapper har lys blå bakgrunn `#dcecfb`, mørk tekst `#173e60` og mørkere hover `#bfdcf4`. Temaoversikter med frigitte fasiter bruker alltid `class="pill pill-primary"`: mørkere blå `#285a82`, hvit tekst, hover `#1c4669` og en diskret blå glød. Dette gir oversiktsknappen høyere visuell vekt enn den lyse «Forklaring og eksempler»-knappen. Gjenbruk klassen for tilsvarende oversiktsknapper når nye undertemaer frigis. Bruk også `pill pill-primary` på «Øving med fasit» og «Prøve med fasit». PDF-knappene beholder den lyse stilen. Samle sideordnede ressursknapper i `.button-group` med `display:flex`, `flex-wrap:wrap` og `gap:14px`, slik at det er luft også når knappene brytes over flere rader. Gløden er statisk, uten pulsering. Fullskjermknappen bruker turkis. En liten SVG med fem elever vises bare på forsiden.

Bruk semantisk HTML, ett h1, logiske h2/h3, `<details>/<summary>`, synlig fokus, norsk dokument-språk og viewport. Ingen animasjon eller flashing som konkurrerer med fagstoffet. Sideinnholdet skal fungere uten eksterne bilder, skrifter eller JavaScript-biblioteker. Skjul navigasjon og dekor ved utskrift. PDF-ark skal fortsatt være oversiktlige A4-ark med plass til utregning.

## Kilder og videre arbeid

Det offentlige repoet inneholder ferdige HTML/PDF-ressurser. I det tilknyttede arbeidsmiljøet bygges algebra med `verktøy/algebra/bygg.py`. Felles moduler er `nettema.py` (stil), `fokus.py` (fullskjerm), `navigasjon.py` (Hjem/brødsmuler/innholdsmeny), `elever.py` (SVG) og `begreper.py` (begrepsdata). Frigivelse styres av `publisering.json`. Spesifikasjonen og AGENTS.md har kilder under `verktøy/algebra/nettsted-spec/`.

Hvis disse kildene er tilgjengelige: endre dem, bygg og kontroller resultatet. Hvis en ny chat bare har matte10: bruk de eksisterende sidene som mal og følg denne spesifikasjonen; ikke anta tilgang til andre repoer. Ikke publiser generatorens private innhold. Utvid generatoren før nye hovedtemaer tas inn, slik at den ikke senere overskriver nye sider eller begreper.

## Kontroll før publisering

- Alle lokale lenker og fragmenter virker; ingen lenker går til ufrigitte filer.
- Hjem og brødsmuler er riktige på hvert nivå. Forsiden har ikke brødsmuler.
- Innholdsmenyen virker på PC og mobil uten vannrett overflyt.
- Fokusmodus beholdes fra forside til undertema, leksjon, fasit, Begreper og Hjem. Ingen nestede innholdsrammer.
- Søket i Begreper virker med treff, null treff og tømming; direkte begrepslenker åpner riktig oppføring.
- Lærerstoff er fraværende også i HTML-kilden. Dokumentasjonen skal ikke lenkes fra elevsidene.
- Kontroller ferdig GitHub Pages-bygg og sidene på nett før endringen beskrives som publisert.

## Timeform fra 14.10.2026

Ordinære timer bruker 20 minutter teori, 5 minutter pause, 30 minutter øving og 5 minutter oppsummering. Til hvert tema skal det lages test i PDF og test med oppgaver, svar og framgangsmåte. Testene er separate ressurser ved behov; de er ikke obligatoriske tidsblokker i hver time. Nye tester og fasiter frigis fortsatt bare etter uttrykkelig instruksjon. Større prøveøkter har egen tidsramme.

## Tema 6 – Oppsummering

Tema 6 er `algebra/06-oppsummering/index.html`. Her ligger to blandede øvingssett fra tema 1–5, med `sett-1/` og `sett-2/`, hver med `oppgaver.pdf`, `fasit.pdf` og `fasit.html`. HTML-fasitene har oppgaver, svar og åpnefelt med forklaringer. Kilden er `oppsummering.py`, med oppgaveinnhold fra de to blandede øvingssettene. Tidligere tema 6 om kvadratsetningene er fjernet etter lærerens instruksjon og skal ikke gjenpubliseres. Tidligere prøvearkiv bevares.

## Øving til terminprøve

Hovedtemaet ligger på `terminprove/index.html` og har 13 nummererte økter. Kilder ligger i `verktøy/terminprove/innhold.py` og `bygg.py` i arbeidsmiljøet. Den felles elevgeneratoren bygger også dette temaet, slik at det beholdes ved senere bygg.

Hver økt har oversikt, `leksjon.html`, `oppgaver.html`, øvings-PDF, forklart HTML-fasit, samt separat egenkontroll i PDF og med HTML-fasit. Fasitene er frigitt etter lærerens bestilling om å publisere hele øvingsopplegget. Dette er nye øvingsoppgaver; kommende terminprøve og lærerens planleggingsdokumenter inngår ikke.

Timeformen for dette hovedtemaet er 20 minutter felles forklaring, 5 minutter pause, 20 minutter elevoppgaver, 10 minutter gjennomgang med forklaring og 5 minutter oppsummering. Vanligvis er oppgave 1–4 grunnoppgaver og 5–6 ekstra. Likningsøkten er utvidet med enkle andregradslikninger, 10 eksempler og 20 øvingsoppgaver; prioriter oppgave 3 og 7–9 i økten. Øvrige oppgaver og den utvidede egenkontrollen er til støtte og senere repetisjon. Egenkontrollen brukes separat ved behov. Denne timeformen gjelder terminøvingen; algebraressursene beholder sin tidligere struktur.

Alle øktsider bruker felles navigasjon, begrepsbank og fullskjerm. Figurer er lokale SVG-er; de samme vektordataene brukes til PDF. Ingen eksterne biblioteker kreves i elevens nettleser.

## Blandet øving fram til jul

Hovedtemaet `blandet-oving/index.html` inneholder fem blandede sett, to mestringssjekker og målrettet øving. Hver ressurs har `index.html` med oppgavene, `fasit.html` med åpnefelt og forklarte svar, samt `oppgaver.pdf` og `fasit.pdf`. Oppgaver og fasiter er frigitt etter lærerens uttrykkelige bestilling. Kilder: `verktøy/juleoving/innhold.py`, `bygg.py` (PDF) og `nettsted.py` (elevsider). Den felles generatoren bygger temaet; lærerplaner og privat README publiseres ikke. Eksisterende begrepsbank brukes.

Sett 6 under Blandet øving heter «Sett 6 - Øving i likninger» og ligger på `blandet-oving/sett-6/index.html`. Det har 24 oppgaver i tre nivåer, utskriftsark og «Øving med fasit» med de samme oppgavene og forklarte løsningstrinn. Fasit finnes også som PDF. Oppgaver og fasit er frigitt etter uttrykkelig bestilling. Kilden er `verktøy/juleoving/likninger.py`, integrert i samlingens generator; frigivelsen styres av `FASIT_FRIGITT`.

## Koordinatsystem og funksjoner

Hovedtemaet `koordinatsystem-og-funksjoner/index.html` har tre leksjoner à 60 minutter: koordinater og avlesing; fra regel til tabell og graf; trekanter og blandet repetisjon. Hver leksjon har oversikt, `leksjon.html` med teori og eksempler, `oppgaver.html`, `ovingsoppgaver/oppgaver.pdf` og `fasit/oving.html`. Oppgave- og fasitsidene bruker samme oppgavekilde og nummerering. Fasitene er frigitt etter uttrykkelig bestilling. Oppgave 1–4 er grunnoppgaver; oppgave 5 er valgfri ekstraøving.

Kilder er `verktøy/koordinater/innhold.py` og `bygg.py`. Temaet inngår i felles generator og kontroll av offentlige filer. Figurene er lokale SVG-er; PDF-ene bruker de samme koordinatene. Den felles begrepsbanken, navigasjonen og fullskjermfunksjonen gjenbrukes. Prøven, lærerplanene og Word-dokumentene publiseres ikke som del av dette temaet.


## Regnerekkefølge

Hovedtemaet `regnerekkefolge/index.html` har én leksjon, `01-sammensatte-uttrykk`, med fem teorideler og 15 gjennomregnede eksempler. Temaet dekker regnerekkefølge, like prioriterte regnearter fra venstre mot høyre, fortegn, parenteser, potenser, kvadratrøtter, brøk og desimaltall.

Leksjonsoversikten lenker til `leksjon.html`, utskriftsvennlig teori i `teori/leksjon.pdf`, `oppgaver.html`, `ovingsoppgaver/oppgaver.pdf`, `fasit/oving.html` og `fasit/fasit.pdf`. De 32 deloppgavene har samme nummerering og innhold på skjerm, papir og i fasit. Hele settet er en oppgavebank; et prioritert utvalg er oppgitt for én økt. Oppgaver og forklarte fasiter er frigitt etter lærerens uttrykkelige bestilling. Alt publisert teoriinnhold er egnet også for elever.

Kilder: `verktøy/regnerekkefolge/innhold.py` og `bygg.py`, integrert i den felles elevgeneratoren. Kontroll: `kontroller.py` i samme mappe verifiserer alle regnesteg, uttrykkene på tvers av ressurser og PDF-ene. Felles navigasjon, begrepsbank og fokusmodus gjenbrukes.
