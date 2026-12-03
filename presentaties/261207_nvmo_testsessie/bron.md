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
- 13:00 Welkom en aanleiding (NVMO-werkgroep, ETHO) · 10 min
- 13:10 NKO · 10 min
- 13:20 CEDA: het vervolg en uitleg van de tool · 25 min
- 13:45 Ronde 1: demodata en nabespreking · 35 min
- 14:20 Pauze · 25 min
- 14:45 Ronde 2: eigen route · 35 min
- 15:20 Feedback · 25 min
- 15:45 Afsluiting: wie gaat verder? · 15 min
Notes: ref-a-agenda. Ruim de helft van de middag werken de deelnemers zelf. Koppel = selectie-expert + dataprofessional van dezelfde opleiding. Bron programma: uitnodigingsmail (inleiding, uitleg, aan de slag, feedback); tijden zijn een voorstel van CEDA. Het vervolg staat bewust vooraan: deelnemers weten dan de hele middag waar het heen kan, en aan het eind vragen we alleen nog wie verder wil.

## Slide 2 — Het woord aan **NKO**
type: sectie
deel: Uitleg
Nationaal Kennisinstituut Onderwijs. 10 min.
Notes: ref-a-scheider (roze), illustratie presentator. 13:00-13:10 eerst de aanleiding door de NVMO-werkgroep en ETHO (bij de agenda). 13:10-13:20: Moment voor NKO om te vertellen; inhoud door NKO zelf.

## Slide 3 — Voorspelt onze selectie **wie doorstroomt?**
type: sectie
deel: Uitleg
Deel 1. Die vraag krijgt elke selecterende opleiding, en hij is lastig te beantwoorden.
Notes: ref-a-scheider (groen), illustratie verrekijker. 13:20, na NKO. Start van deel 1 en het CEDA-blok: de vraag van vandaag; daarna stelt CEDA zich voor (vaste slides Wie is CEDA en Wie zijn wij), dan het vervolg.

## Slide 4 — Na vandaag: **wie wil verder?**
type: kaarten
deel: Uitleg
label: CEDA · HET VERVOLG
- Eigen evaluatie: opleidingen die verder willen, helpen we met hun eigen data.
- Doorontwikkeling: onder andere vakresultaten als uitkomst, cohorten vergelijken, kandidatenpool.
- Jullie feedback: we bundelen de punten en delen ze met de werkgroep.
Denk er vandaag over na: aan het eind vragen we wie verder wil.
Notes: Begin van het CEDA-blok (13:20-13:45: vervolg en uitleg; geen live demo). CEDA leidt het vervolg vooraf in, zodat deelnemers tijdens het werken al kunnen nadenken of hun opleiding verder wil. Doorontwikkelpunten uit het voorstel "Evaluatietool Selectie: het vervolg" (deel 1 en 2). Peil kort de interesse (handen omhoog); de namen halen we aan het eind op.

## Slide 5 — Drie bestanden erin, **een dashboard eruit**
type: kaarten
deel: Uitleg
label: HOE HET WERKT
1. Selectiescores: scores per kandidaat van een eerder cohort.
2. Config: welke kolommen scores zijn; de tool stelt hem voor.
3. 1CijferHO: DUO-inschrijvingen, gekoppeld via een BSN-vertaaltabel.
Notitie: lokaal, de gegevens blijven op je eigen laptop.
Notes: ref-a-kaarten. Bron: README "Wat doet deze tool" en de deelnemersmail. Stap 3 is voor de dataprofessional het meeste werk.

## Slide 6 — Per opleiding zie je **drie van de vier groepen**
type: kaarten
deel: Uitleg
label: DE UITKOMST
- Niet gestart: afgewezen, niet begonnen of elders begonnen.
- Gestart, niet naar jaar 2: geen inschrijving in het jaar erna.
- Naar jaar 2 (bachelor): ingeschreven in het tweede jaar.
- Diploma gehaald (master): diploma binnen het eerste jaar.
De tool vergelijkt gestarte studenten met en zonder vervolg.
Notes: Bron: CLAUDE.md "The four groups", gecontroleerd op de demo's. Een bachelor heeft geen diplomakolom, dus nooit 'Diploma gehaald'; een master meestal geen 'Naar jaar 2'. De analyses vergelijken twee groepen: succes (jaar 2 of diploma) tegen gestart zonder vervolg; 'Niet gestart' is alleen een telling en omvat ook wie niet te koppelen was. Diploma telt van september van het startjaar tot september erna. Doorstroom naar jaar 2 is retentie, geen studiesucces in brede zin: herkansers tellen als doorgestroomd, switchers niet.

## Slide 7 — Elk tabblad beantwoordt **één vraag**
type: tabel
deel: Uitleg
label: HET DASHBOARD
| Tabblad | Vraag |
|---|---|
| Introductie | Wat doet de tool, en hoe lees je hem? |
| Wat valt op | Wat zijn de belangrijkste bevindingen? |
| Selectiescores | Scoorden doorstromers hoger dan wie stopte? |
| Demografie | Verschilt doorstroom naar geslacht en vooropleiding? |
| Verschiltoets | Welke verschillen zijn groter dan toeval? |
| Correlatie | Welke onderdelen meten hetzelfde? |
| Regressie | Welke onderdelen voorspellen samen doorstroom? |
Notes: Bron: CLAUDE.md "Dashboard tabs". Plus een PDF-rapport met alles bij elkaar, om te delen met de selectiecommissie.

## Slide 8 — Hoger op de collegetoets, **vaker naar jaar 2**
type: image
deel: Uitleg
label: ZO LEES JE HET · 1/2
image: img/dashboard_scoregroep.png
alt: Schermafbeelding van het tabblad Verschiltoets, tabel Aandeel Doorgestroomd per scoregroep. Omkaderd: de vier scoregroepen van de collegetoets, 76, 94, 98 en 93 procent.
caption: Echte tool · tabblad Verschiltoets, onderaan: "Aandeel 'Doorgestroomd' per scoregroep" · fictieve demo Geneeskunde, 166 gestart
Kaart: 76% naar jaar 2 in de laagste groep. In de andere drie: 93 tot 98%. (kolom Aandeel, rijen Collegetoets)
Notes: Schermafbeelding van het echte dashboard (demo Geneeskunde geladen, tabblad Verschiltoets, naar beneden scrollen). Het kader staat om de vier rijen van de collegetoets: 45-65 → 76%, 66-71 → 94%, 72-80 → 98%, 81-100 → 93%. De kaart "76%" verschijnt pas na een klik; het getal staat letterlijk in de kolom Aandeel (blauw kader): eerst de percentages laten lezen, dan de conclusie. Begin bij percentages, niet bij statistiek: dit is de tabel die een commissie direct kan lezen. Cijfers: retentie_per_scoregroep op demo_geneeskunde_2026 (148 doorgestroomd, 18 niet naar jaar 2; per groep 37/49, 33/35, 40/41, 38/41; mondeling toe te voegen: 12 van de 18 stoppers zitten in de laagste groep). Het patroon is geen rechte lijn: boven de laagste groep maakt de score weinig uit, typisch voor een drempel. Demodata zijn fictief; het patroon is erin gelegd. Snel doorheen: zeg dat er statistiek bij komt kijken en ga er niet diep op in.

## Slide 9 — Is dat verschil **groter dan toeval?**
type: image
deel: Uitleg
label: ZO LEES JE HET · 2/2
image: img/dashboard_verschiltoets.png
alt: Schermafbeelding van het tabblad Verschiltoets met de toetstabel. Collegetoets: effectgrootte +0,49 matig, p gecorrigeerd 0,007 met twee sterretjes. MMI-station ethisch redeneren: p gecorrigeerd 0,258 ns.
caption: Echte tool · tabblad Verschiltoets, de tabel bovenaan · fictieve demo Geneeskunde (met de tabbalk erboven: img/dashboard_tabs.png)
1. Effectgrootte. +0,49: in 3 van de 4 paren doorstromer-stopper scoort de doorstromer hoger.
2. p (gecorrigeerd). 0,007 is onder 0,05: zelden toeval, ook na correctie.
3. ns: niet aangetoond. Niet hetzelfde als "werkt niet": maar 18 stoppers.
Notes: Schermafbeelding van het echte dashboard, bovenaan hetzelfde tabblad; het tabblad Verschiltoets is omkaderd. De drie uitlegstappen komen één voor één (pijl-rechts); bij elke stap licht het bijbehorende kader op in de schermafbeelding (1 Effectgrootte en Sterkte van de collegetoets, 2 p (gecorrigeerd) van de collegetoets, 3 ns bij MMI ethisch). Effectgrootte is de rank-biseriale correlatie r; de kans dat een willekeurige doorstromer hoger scoort dan een willekeurige stopper is (r+1)/2 = 0,745, dus ongeveer 3 van de 4. 95%-BI collegetoets +0,28 tot +0,69. De correctie is Benjamini-Hochberg over de negen items; de ruwe p is < 0,001. MMI ethisch: −0,27 betekent dat stoppers daar iets hóger scoorden, maar met 18 stoppers is dat niet aan te tonen (BI −0,56 tot +0,02). Bruggetje naar de volgende slide: geen verschil is geen afkeuring. Snel doorheen, niet te diep.

## Slide 10 — Geen verschil is **geen afkeuring**
type: inzichten
deel: Uitleg
label: LEES VOORZICHTIG
- Bereik, alleen toegelaten studenten: wie is afgewezen, heeft geen uitkomst. Dat drukt elk verband. (let op)
- Kleine aantallen: de tool toont het kleinste effect dat je kunt aantonen. (let op)
- Toetsen, veel tegelijk: de tool corrigeert voor toevalstreffers. (geregeld)
- Kleine groepen: cellen onder 5 personen worden niet getoond. (geregeld)
Notes: Bron: CLAUDE.md "Policy framing" en "Multiple testing". Belangrijk voor de selectie-experts: een nulresultaat is geen reden om een onderdeel te schrappen. Bereiksbeperking is het grootste probleem bij elke selectie-evaluatie.

## Slide 11 — Wat de tool **wel en niet kan**
type: kaarten
deel: Uitleg
label: VERWACHTINGEN
- Dit kan: eén selectiecohort evalueren: scores naast doorstroom naar jaar 2 (master: diploma); per onderdeel zien welk verschil groter is dan toeval; scoreverschillen naar geslacht en vooropleiding (gestarte studenten); een PDF-rapport voor de selectiecommissie, lokaal op je eigen laptop.
- Dit kan (nog) niet: Loting: zonder selectiescores valt er niets te evalueren; Selectie- en lotingcohorten of meerdere jaren vergelijken; Andere uitkomsten, zoals cijfers of vakresultaten; Iets zeggen over afgewezen kandidaten: zij hebben geen uitkomst.
Notes: Verwachtingen managen. Bron: CLAUDE.md (data flow, de vier groepen, policy framing) en de doorontwikkelpunten. Loting komt in de middag terug bij de lotingslide. Cohorten vergelijken en vakresultaten staan op de lijst voor doorontwikkeling. Data blijft lokaal: de tool draait op de eigen laptop, er gaat niets naar CEDA.

## Slide 12 — Jullie demodata: **Geneeskunde** in twee rondes
type: sectie
deel: Uitleg
Fictief: 500 kandidaten. Ronde 1 toetsen voor iedereen, ronde 2 drie MMI-stations voor wie doorgaat.
Opzet geïnspireerd op de selectie Geneeskunde van de VU, een cohort van jaren geleden. Hier klikken jullie straks zelf doorheen.
Notes: Geen live demo; deelnemers klikken er in ronde 1 zelf doorheen. Kondig hier alleen de dataset aan. ref-a-scheider (groen), illustratie laptop-dashboard. demo_geneeskunde_2026 ("Universiteit Middelland", fictief; 500 aanmelders, 260 door naar ronde 2, 166 gestart). Inspiratie: de opzet (twee rondes: eerst toetsen voor iedereen, dan MMI-stations voor wie doorgaat) komt van de selectie Geneeskunde van de VU, een cohort van jaren geleden. Alle namen, scores en uitkomsten zijn verzonnen; er zitten geen VU-gegevens in.

## Slide 13 — Zelf aan de slag, **in koppels**
type: sectie
deel: Aan de slag
Deel 2. De dataprofessional bedient de tool, de selectie-expert leest mee en trekt de conclusie.
Notes: ref-a-scheider (oranje), illustratie team-rond-idee. Rollen naar het voorbeeld van de DAIR-workshop (vaste rollen per koppel): zo blijft de selectie-expert aan het denken in plaats van aan het klikken. CEDA loopt rond.

## Slide 14 — Eerst installeren: **twee stappen**
type: stappen
deel: Aan de slag
label: EENMALIG INSTALLEREN
1. Installeer uv: open PowerShell en plak `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`. Sluit het venster daarna.
2. Download: download de ZIP van github.com/cedanl/selectie-evaluatietool (groene knop Code) en pak hem uit. Met git: `git clone`.
Notitie: al gedaan? Ga direct door naar opstarten.
Notes: Eenmalig; liefst vooraf, anders tijdens de uitleg. Bron README "Stap 1". Mac: uv via Terminal met curl -LsSf https://astral.sh/uv/install.sh | sh, dan cd naar de map.

## Slide 15 — De tool openen: **drie stappen**
type: stappen
deel: Aan de slag
label: OPSTARTEN
1. Start: open de map, typ `powershell` in de adresbalk en daarna `uv run python app.py`.
2. Open: wacht op "Running on…" en ga naar localhost:8050.
3. Laad: kies bij "Nog geen eigen data?" de Demo Geneeskunde 2026 en klik Laden.
Notitie: lukt het niet? Steek je hand op, of schuif aan bij een ander koppel.
Notes: Bron: README "Stap 1. Installeren en de demo bekijken" en "Iets werkt niet". De eerste start duurt een paar minuten (uv haalt alles op). Veelvoorkomend: "uv wordt niet herkend" (PowerShell sluiten en opnieuw openen) en "port 8050 in use" (de tool draait al in een ander venster). Laat de deelnemers dit tijdens de uitleg al doen, zodat ronde 1 direct kan beginnen.

## Slide 16 — Ronde 1: **de demodata verkennen**
type: werkvorm
deel: Aan de slag
label: IN KOPPELS · 30 MIN
Timer 30 minuten. Invulvelden:
- Wat valt op? Welk onderdeel hangt het sterkst samen met doorstroom?
- Klopt het? Vind je dat terug in de Verschiltoets, ook na correctie?
- Overlap: welke onderdelen meten volgens de Correlatie hetzelfde?
- Samen: wat blijft over in de Regressie, en wat valt af?
- Onduidelijk: wat snapte je niet tijdens het klikken?
Notes: ref-a-werkvorm. 13:45-14:15, daarna 5 minuten nabespreken. Antwoord voor begeleiders: in de Geneeskunde-demo voorspelt de collegetoets doorstroom. De laatste rij is de feedback die we zoeken.

## Slide 17 — Nabespreking: **de collegetoets springt eruit**
type: kaarten
deel: Aan de slag
label: PLENAIR · 5 MIN
- Wat zagen jullie? Twee koppels vertellen wat hun opviel.
- Het antwoord: alleen de collegetoets verschilt ook na correctie.
- Onduidelijk? Noem één ding dat je niet snapte.
Notes: 14:15-14:20. Zelfde cijfers als de leesvoorbeelden (Verschiltoets: +0,49, p gecorrigeerd 0,007; alle andere onderdelen ns). Vraag eerst de koppels, onthul daarna het antwoord. Wat onduidelijk was, is directe feedback op de tool: notuleer het.

::: html
Timer (T start/pauze, R reset) en invulvelden; antwoorden blijven in de browser en gaan mee in het verslag.
:::

## Slide 18 — Pauze, **om 14:45 verder**
type: statement
deel: Aan de slag
Timer 25 minuten.
Notes: 14:20-14:45. Bewust een lange pauze (25 min): tijd om bij te praten en om de tool alsnog te installeren als dat niet lukte.

## Slide 19 — Loting-opleidingen: **de tool werkt per selectiecohort**
type: split
deel: Aan de slag
label: LOTING
- Cohort dat via selectie binnenkwam: te evalueren met de selectiescores van toen.
- Cohort dat via loting binnenkwam: geen scores, dus niets te evalueren.
- Een selectiecohort naast een lotingcohort zetten: kan nog niet.
- Jullie input bepaalt of dat er komt: wat zou je willen vergelijken?
Notes: Vraag uit de uitnodigingsmail. Eén regel: de tool evalueert een cohort met selectiescores. Een opleiding die van selectie naar loting ging (of omgekeerd) kan dus alleen de selectiejaren evalueren. Eerlijk antwoord over vergelijken: vergelijking van selectie- en lotingcohorten op samenstelling en doorstroom zit niet in de huidige tool (staat als wens bij doorontwikkeling, "cohorten vergelijken"). Laat deze groep in ronde 2 route B of C doen en vraag concreet welke vergelijking ze zouden willen.

## Slide 20 — Ronde 2: **kies je eigen route**
type: werkvorm
deel: Aan de slag
label: IN KOPPELS · 35 MIN
Timer 35 minuten.
- A. Eigen data: alleen als jullie 1CijferHO al gekoppeld is; start met de config-wizard.
- B. Andere demo: Farmacie-master (Leiden) of Psychologie-bachelor (Radboud).
- C. Rapport: download de PDF. Geschikt voor je selectiecommissie?
Eigen data is niet verplicht en blijft op je eigen laptop.
Notes: ref-a-opties. 14:45-15:20. Route A kan alleen als het 1CijferHO-bestand vooraf met de BSN-vertaaltabel is omgezet (README stap 2); dat lukt niet in 35 minuten. Koppels met eigen data krijgen voorrang bij hulp: daar leren we het meest van (kolomnamen, koppeling, formaat). Bron demo's: CLAUDE.md "Demo data".

## Slide 21 — Wat werkt, **en wat mist?**
type: sectie
deel: Feedback
Deel 3. Jullie feedback stuurt de doorontwikkeling.
Notes: ref-a-scheider (blauw), illustratie gesprek. 15:20.

## Slide 22 — Feedback per rol: **schrijf het op**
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
Notes: 15:20-15:45. Eerst 10 min per koppel invullen, dan 15 min plenair ophalen. Iemand van CEDA notuleert in dit deck.

## Slide 23 — Afsluiting: **wie gaat verder?**
type: werkvorm
deel: Feedback
label: VERVOLG · 15 MIN
Zoals aan het begin gezegd: we helpen opleidingen met hun eigen data en delen de feedback met de werkgroep.
Invulvelden: wie wil verder met eigen data; belangrijkste wens. Knop: download verslag (.md).
Notes: 15:45-16:00. Het vervolg is om 13:20 al ingeleid; hier de namen ophalen, de belangrijkste wens noteren en ruimte laten voor een afsluitend woord van de werkgroep en NKO. Daarna Blijf in contact. Noteer welke opleidingen verder willen. Download daarna het verslag (knop of toets D). Vragen achteraf: Aslam Tanjung, CEDA.
