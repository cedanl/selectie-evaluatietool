---
titel: Evalueer je eigen selectie
project: NKO
publiek: selecterende opleidingen (geneeskunde, BMW, tandheelkunde, farmacie e.a.) van de NVMO-werkgroep selectie, met per opleiding een selectie-expert en een dataprofessional; 180 minuten
kernboodschap: Test vandaag de selectie-evaluatietool met je eigen opleiding en vertel ons wat werkt en wat mist
vorm: html
fancy: B
duur: 180
spreker: Aslam Tanjung (CEDA), Corneel den Hartogh; aanleiding NVMO-werkgroep en ETHO
datum: 2026-12-07
vaste-slides: ja
bronnen: uitnodigingsmail NVMO-werkgroep, deelnemersmail 7 december, README.md, CLAUDE.md, data/demo/
---

## Slide 1 — Vandaag: de tool testen met jullie opleiding
type: agenda
label: DOEL EN AGENDA
Kicker: Doel en agenda · 180 min. Uitkomst: jullie hebben de tool zelf gebruikt, wij weten wat werkt en wat mist.
- 13:00 Welkom en aanleiding · 15 min
- 13:15 Uitleg en live demo · 40 min
- 13:55 Ronde 1: demodata · 35 min
- 14:30 Pauze · 15 min
- 14:45 Ronde 2: eigen route · 35 min
- 15:20 Feedback · 30 min
- 15:50 Vervolg · 10 min
Notes: ref-a-agenda. Ruim de helft van de middag werken de deelnemers zelf. Koppel = selectie-expert + dataprofessional van dezelfde opleiding. Bron programma: uitnodigingsmail (inleiding, uitleg, aan de slag, feedback); tijden zijn een voorstel van CEDA.

## Slide 2 — Voorspelt onze selectie **wie doorstroomt?**
type: sectie
deel: Uitleg
Deel 1. Die vraag krijgt elke selecterende opleiding, en hij is lastig te beantwoorden.
Notes: ref-a-scheider (groen), illustratie verrekijker. Hier geeft de NVMO-werkgroep en ETHO de aanleiding (15 min). Daarna neemt CEDA de uitleg over.

## Slide 3 — Drie bestanden erin, **een dashboard eruit**
type: kaarten
deel: Uitleg
label: HOE HET WERKT
1. Selectiescores: scores per kandidaat van een eerder cohort.
2. Config: welke kolommen scores zijn; de tool stelt hem voor.
3. 1CijferHO: DUO-inschrijvingen, gekoppeld via een BSN-vertaaltabel.
Notitie: lokaal, de gegevens blijven op je eigen laptop.
Notes: ref-a-kaarten. Bron: README "Wat doet deze tool" en de deelnemersmail. Stap 3 is voor de dataprofessional het meeste werk.

## Slide 4 — Per opleiding zie je **drie van de vier groepen**
type: kaarten
deel: Uitleg
label: DE UITKOMST
- Niet gestart: afgewezen, niet begonnen of elders begonnen.
- Gestart, niet naar jaar 2: geen inschrijving in het jaar erna.
- Naar jaar 2 (bachelor): ingeschreven in het tweede jaar.
- Diploma gehaald (master): diploma binnen het eerste jaar.
De tool vergelijkt gestarte studenten met en zonder vervolg.
Notes: Bron: CLAUDE.md "The four groups", gecontroleerd op de demo's. Een bachelor heeft geen diplomakolom, dus nooit 'Diploma gehaald'; een master meestal geen 'Naar jaar 2'. De analyses vergelijken twee groepen: succes (jaar 2 of diploma) tegen gestart zonder vervolg; 'Niet gestart' is alleen een telling en omvat ook wie niet te koppelen was. Diploma telt van september van het startjaar tot september erna. Doorstroom naar jaar 2 is retentie, geen studiesucces in brede zin: herkansers tellen als doorgestroomd, switchers niet.

## Slide 5 — Elk tabblad beantwoordt **één vraag**
type: tabel
deel: Uitleg
label: HET DASHBOARD
| Tabblad | Vraag |
|---|---|
| Wat valt op | Wat zijn de belangrijkste bevindingen? |
| Selectiescores | Scoorden doorstromers hoger dan wie stopte? |
| Demografie | Verschilt doorstroom naar geslacht en vooropleiding? |
| Verschiltoets | Welke verschillen zijn groter dan toeval? |
| Correlatie | Welke onderdelen meten hetzelfde? |
| Regressie | Welke onderdelen voorspellen samen doorstroom? |
Notes: Bron: CLAUDE.md "Dashboard tabs". Plus een PDF-rapport met alles bij elkaar, om te delen met de selectiecommissie.

## Slide 6 — Hoger op de collegetoets, **vaker naar jaar 2**
type: scorebalken
deel: Uitleg
label: ZO LEES JE HET · 1/2
- Laagste kwart (45-65): 76%
- Tweede kwart (66-71): 94%
- Derde kwart (72-80): 98%
- Hoogste kwart (81-100): 93%
Kaart: Van de 18 studenten die stopten, zaten er 12 in de laagste groep.
Bron: tabblad Verschiltoets, "Aandeel per scoregroep" · fictieve demo Geneeskunde, 166 gestart.
Notes: De kaart "12 van 18" verschijnt pas na een klik: eerst de balken laten lezen, dan de conclusie. Uitgewerkt voorbeeld vóór de demo, zodat de selectie-expert weet waar hij naar kijkt. Begin bij percentages, niet bij statistiek: dit is de tabel die een commissie direct kan lezen. Cijfers: retentie_per_scoregroep op demo_geneeskunde_2026 (148 doorgestroomd, 18 niet naar jaar 2; per groep 37/49, 33/35, 40/41, 38/41). Het patroon is geen rechte lijn: boven de laagste groep maakt de score weinig uit. Dat is typisch voor een drempel: de toets vangt vooral wie het niet redt. Demodata zijn fictief; het patroon is erin gelegd.

## Slide 7 — Is dat verschil **groter dan toeval?**
type: tabel
deel: Uitleg
label: ZO LEES JE HET · 2/2
| Onderdeel | Effectgrootte | p (gecorrigeerd) |
|---|---|---|
| Collegetoets (proefstuderen) | +0,49 matig | 0,007 ** |
| MMI-station ethisch redeneren | −0,27 zwak | 0,258 ns |
1. Hoe groot? Doorstromer naast stopper: in 3 van de 4 paren scoort de doorstromer hoger.
2. Toeval? Onder 0,05: zelden toeval, ook na correctie voor negen toetsen.
3. ns: niet aangetoond. Niet hetzelfde als "werkt niet": er stopten maar 18 studenten.
Notes: De drie uitlegstappen komen één voor één (pijl-rechts); bij elke stap licht de bijbehorende kolom in de tabel geel op. Zelfde tabblad, de tabel erboven. Kolomnamen zoals in de tool (vergelijk_succes_per_item, demo_geneeskunde_2026). Effectgrootte is de rank-biseriale correlatie r; de kans dat een willekeurige doorstromer hoger scoort dan een willekeurige stopper is (r+1)/2 = 0,745, dus ongeveer 3 van de 4. 95%-BI collegetoets +0,28 tot +0,69. De correctie is Benjamini-Hochberg over de negen items; de ruwe p is < 0,001. MMI ethisch: −0,27 betekent dat stoppers daar iets hóger scoorden, maar met 18 stoppers is dat niet aan te tonen (BI −0,56 tot +0,02). Bruggetje naar de volgende slide: geen verschil is geen afkeuring.

## Slide 8 — Geen verschil is **geen afkeuring**
type: inzichten
deel: Uitleg
label: LEES VOORZICHTIG
- Bereik, alleen toegelaten studenten: wie is afgewezen, heeft geen uitkomst. Dat drukt elk verband. (let op)
- Kleine aantallen: de tool toont het kleinste effect dat je kunt aantonen. (let op)
- Toetsen, veel tegelijk: de tool corrigeert voor toevalstreffers. (geregeld)
- Kleine groepen: cellen onder 5 personen worden niet getoond. (geregeld)
Notes: Bron: CLAUDE.md "Policy framing" en "Multiple testing". Belangrijk voor de selectie-experts: een nulresultaat is geen reden om een onderdeel te schrappen. Bereiksbeperking is het grootste probleem bij elke selectie-evaluatie.

## Slide 9 — Live demo: **Geneeskunde** in twee rondes
type: sectie
deel: Uitleg
Fictieve opleiding, 500 kandidaten, twee selectierondes. 15 min.
Notes: ref-a-scheider (groen), illustratie laptop-dashboard. Demo met demo_geneeskunde_2026 ("Universiteit Middelland", fictief; 500 aanmelders, 166 gestart). Route: demodata laden, Wat valt op, Selectiescores, Verschiltoets, Regressie, PDF downloaden; kort de config-wizard.

## Slide 10 — Zelf aan de slag, **in koppels**
type: sectie
deel: Aan de slag
Deel 2. Selectie-expert en dataprofessional samen achter één laptop.
Notes: ref-a-scheider (oranje), illustratie team-rond-idee. Wie de tool niet heeft geïnstalleerd, schuift aan bij een ander koppel. CEDA loopt rond.

## Slide 11 — Ronde 1: vier vragen **aan de demodata**
type: werkvorm
deel: Aan de slag
label: IN KOPPELS · 35 MIN
Timer 35 minuten. Invulvelden:
- Wat valt op? Welk onderdeel hangt het sterkst samen met doorstroom?
- Klopt het? Vind je dat terug in de Verschiltoets, ook na correctie?
- Overlap: welke onderdelen meten volgens de Correlatie hetzelfde?
- Samen: wat blijft over in de Regressie, en wat valt af?
- Onduidelijk: wat snapte je niet tijdens het klikken?
Notes: ref-a-werkvorm. 13:55-14:30. Antwoord voor begeleiders: in de Geneeskunde-demo voorspelt de collegetoets doorstroom. De laatste rij is de feedback die we zoeken.

::: html
Timer (T start/pauze, R reset) en invulvelden; antwoorden blijven in de browser en gaan mee in het verslag.
:::

## Slide 12 — Pauze, **om 14:45 verder**
type: statement
deel: Aan de slag
Timer 15 minuten.
Notes: 14:30-14:45. Tijd om de tool alsnog te installeren als dat niet lukte.

## Slide 13 — Loting-opleidingen: **wat kan wel, wat nog niet**
type: split
deel: Aan de slag
label: LOTING
- Zonder selectiescores valt er niets te voorspellen: de tool heeft scores nodig.
- Het laatste selectiecohort kun je wel evalueren.
- Cohorten vergelijken, selectie tegen loting, kan nog niet.
- Jullie input bepaalt of dat er komt: wat zou je willen zien?
Notes: Vraag uit de uitnodigingsmail. Eerlijk antwoord: vergelijking van selectie- en lotingcohorten op samenstelling en doorstroom zit niet in de huidige tool (staat als wens bij doorontwikkeling, "cohorten vergelijken"). Laat deze groep in ronde 2 route B of C doen en vraag concreet welke vergelijking ze zouden willen.

## Slide 14 — Ronde 2: **kies je eigen route**
type: werkvorm
deel: Aan de slag
label: IN KOPPELS · 35 MIN
Timer 35 minuten.
- A. Eigen data: selectiebestand, config en 1CijferHO; start met de config-wizard.
- B. Andere demo: Farmacie-master (Leiden) of Psychologie-bachelor (Radboud).
- C. Rapport: download de PDF. Geschikt voor je selectiecommissie?
Eigen data is niet verplicht en blijft op je eigen laptop.
Notes: ref-a-opties. 14:45-15:20. Koppels met eigen data krijgen voorrang bij hulp: daar leren we het meest van (kolomnamen, koppeling, formaat). Bron demo's: CLAUDE.md "Demo data".

## Slide 15 — Wat werkt, **en wat mist?**
type: sectie
deel: Feedback
Deel 3. Jullie feedback stuurt de doorontwikkeling.
Notes: ref-a-scheider (blauw), illustratie gesprek. 15:20.

## Slide 16 — Feedback per rol: **schrijf het op**
type: werkvorm
deel: Feedback
label: PER KOPPEL · 10 MIN, DAN PLENAIR
Timer 10 minuten. Invulvelden:
- Begrijpelijk (selectie-expert): snap je de uitkomsten zonder uitleg?
- Bruikbaar (selectie-expert): helpt dit bij keuzes over je selectie?
- Wat mist (selectie-expert): andere uitkomsten, zoals cijfers of diploma?
- Installatie (dataprofessional): lukte het met de handleiding?
- Data (dataprofessional): past jullie selectiebestand in het formaat?
- 1CijferHO (dataprofessional): was de koppeling te doen?
Notes: 15:20-15:50. Eerst 10 min per koppel invullen, dan 20 min plenair ophalen. Iemand van CEDA notuleert in dit deck.

## Slide 17 — Van feedback **naar de volgende versie**
type: werkvorm
deel: Feedback
label: VERVOLG
- Feedback verwerken: we bundelen de punten en delen ze met de werkgroep.
- Eigen evaluatie: opleidingen die verder willen, helpen we met hun eigen data.
- Doorontwikkeling: onder andere vakresultaten als uitkomst, cohorten vergelijken, kandidatenpool.
Invulvelden: wie wil verder met eigen data; belangrijkste wens. Knop: download verslag (.md).
Notes: 15:50-16:00. Doorontwikkelpunten uit het voorstel "Evaluatietool Selectie: het vervolg" (deel 1 en 2). Noteer welke opleidingen verder willen. Download daarna het verslag (knop of toets D). Vragen achteraf: Aslam Tanjung, CEDA.
