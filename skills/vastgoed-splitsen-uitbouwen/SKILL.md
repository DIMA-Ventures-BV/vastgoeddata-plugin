---
name: vastgoed-splitsen-uitbouwen
description: 'Beoordeelt of je bij een Nederlands pand meer woningen of meer m² kunt maken: splitsen, optoppen (extra laag, dakopbouw), dakterras, dakkapel, uitbouw of aanbouw. Kijkt altijd naar de buren (hoogte, bouwlagen, vergunningen in de straat) en de regels van de Omgevingswet, en geeft een onderbouwde inschatting. Gebruik bij "mag ik splitsen", "kan ik optoppen", "extra verdieping", "dakterras", "dakkapel", "uitbouw", "aanbouw", "garage ombouwen tot woonruimte", "meer woningen maken", "ontwikkelpotentie" of "wat kan ik met dit pand".'
---

# Splitsen en uitbouwen

Doel: zeggen wat er waarschijnlijk kan, met de onderbouwing erbij. Onze lezing staat per onderwerp in
`interpretaties` (`optoppen` van de buren, `splitsen_regels`; `optoppen_onderbouwing`: de buren naast de verleende
optoppingen, in `buren_opzoeken` zonder de bouwhoogte van het plan; in `pand_onderzoeken` ook `bouwhoogte` (en
leest `optoppen_onderbouwing` die mee) en `splitsen_beeld`; bij `vergunningvrij_berekenen` `vergunningvrij_zekerheid`, bij `vergunning_checken`
`vergunningcheck_zekerheid`), elk blok met zijn eigen `schaal`. Noem het `oordeel`
op die schaal en waar het op rust (`op_basis_van`), verhoog het nooit en maak geen eigen schaal; noem wat de gebruiker nog moet checken. Ontbreekt een gegeven: "onbekend". Hangt de conclusie af van het aantal bouwlagen,
een kap of een aanduiding op de plankaart: lees de begripsbepaling en de kaart, of zeg dat het daarvan afhangt
(bv. "mits de bovenste verdieping in de kap ligt"). Maakt het plan bestaande dakopbouwen in de straat leidend en is
het precedent onbekend (bron uit): zeg dat het precedent onbekend is en kijk zelf met `woning_beelden`.

**Regels.** `wij_lezen` bij een regel is hoe wij hem toepassen, niet wat de gemeente of de wet schrijft:
zeg "wij lezen". `bijgehouden` zegt hoe de regels actueel blijven; bij een open punt of `onbekend` kun je noemen dat
het opnieuw wordt nagekeken (datum `nagekeken`).

**Feiten uit de tools, kennis uit deze skill.** Staat iets er niet: zeg "onbekend" of vraag het, verzin niets. Ook geen details die geen tool noemt (wijk, "verhuurd", "rapport", "ligt hoger"). Een conclusie mag, met waar die op rust.

## De buren (optoppen, dakkapel, uitbouw)

`buren_opzoeken` met het adres. Daarmee heb je in één keer de aangrenzende panden en de panden in de buurt (hoogte,
bouwlagen, daktype), het optop-signaal, monument en beschermd gezicht, de vergunningen in de straat per soort, en
wat vergunningvrij kan. Wat de buren al hebben, is je sterkste argument. `opbouw`: of het pand al een laag erop
heeft (`al_opgetopt`: ja / mogelijk / nee) en al zo hoog is als zijn rij (`op_rijhoogte`), uit de rij (3DBAG,
een schatting); 'mogelijk' is geen ja: een rij kan in twee hoogtes gebouwd zijn. De advertentietekst leest hij niet.
Zegt `interpretaties.optoppen` iets anders over de hoogte: `opbouw` is het gemeten feit, de lezing is onze lezing.

## Precedent naast de regels

Lees de regels naast wat er in de straat al vergund is: zonder precedent lees je ze te streng.

- Zoek per onderwerp: `vergunningen_zoeken` met `hele_straat=true` + `zoekwoord` (bv. "dakterras", "dakopbouw",
  "bouwlaag"), daarna `straal_m=300` + `zoekwoord`. Dat gaat 10 jaar terug. Noem per vergunning de afstand tussen panden
  (`pandafstand_m`) of, als die ontbreekt, de afstand tot de bekendmaking (`afstand_m`).
- `zelfde_blok=true` betekent aaneengesloten panden, ook om de hoek. Een steeg of alleen een raakpunt onderbreekt
  het blok. Ontbreekt het veld, dan is het onbekend. Leid het nooit af uit `rij` of `straat`.
  `bouwblok_bereik_m` geeft het bereik van de BAG-kaart rond het pand.
- Zeg pas "geen precedent" na die twee zoekacties, en noem hoe ver je terugkeek. Vergunningvrij werk (veel
  dakkapellen achter en uitbouwen) staat niet in bekendmakingen: kijk ook op de luchtfoto (`woning_beelden`) en
  Street View wat de buren al hebben.
- `vergunningen_straat.op_dit_adres`: dakwerk-vergunningen op dit adres zelf (datum, status, link; `soorten` telt mee,
  `niet_geteld` met `reden` niet). Een getelde verleende optopping daar is geen voorbeeld in de straat maar de
  eigen vergunning: `optoppen_onderbouwing` is dan `al_vergund`. Noem
  hem met datum en link; of hij onherroepelijk is en bij de koop overgaat, staat niet in de bekendmaking. Heeft de
  verlening `niet_geteld` met reden "later ingetrokken: de vergunning geldt niet meer", dan geldt hij niet meer: er moet
  een nieuwe aanvraag komen. `status: "ingetrokken"` alleen kan ook een aanvraag zijn die is ingetrokken of buiten
  behandeling gesteld: lees de `titel`. Zeg nooit "al vergund" of "al gebouwd" zonder dit na te gaan.
- `buren[].optoppen_vergunningen`: de optoppen-vergunningen op het adres van die buur. De hoogtes zijn van
  `pand.ahn_jaar`: een buur met een vergunning uit dat jaar of later kan al hoger zijn dan de hoogtes tonen
  (`vergelijking.vergund_na_meting`).
- `buren_opzoeken` › `per_soort` › `verleend_panden`: de dichtstbijzijnde verleende vergunningen (eerst in dit pand,
  dan bij de buren; max. `buren_rijen_max`, de rest geteld in `verleend_panden_weggelaten`; `verleend` telt ze
  allemaal) met `afstand_m`, `pand_eenheden`
  (woningen in dat pand; 1 = een huis) en `zelfde_pand`. Leg dat naast `pand.eenheden` van dit adres: een dakkapel op
  een huis 500 m verderop zegt weinig over een flat. Ontbreekt een veld, dan was het pand niet te vinden;
  `pand.eenheden` null = onbekend (BAG-pand niet gelezen), niet één woning. Ook `pand_bouwjaar`; bij optoppen
  `pand_dak_type`, `pand_bouwlagen`, `pand_ahn_jaar`, `jaar` (van de vergunning) en `werk` (extra_bouwlaag,
  dakopbouw, kap_verhogen: uit de tekst). Het dak is gemeten in `pand_ahn_jaar`: is dat `jaar` of later, dan is
  het misschien al het nieuwe dak. `hoger_na_werk` (ja/nee) en de telling `verleend_hoger` zijn een rekensom, geen
  oordeel: is dat pand na het werk minstens `precedent_hoger_m` hoger dan dit pand (grootste deel van het dak,
  `pand_dak_70p_m`, 3DBAG), tot `precedent_hoger_max_m`; de waarden staan in `keuzes` (mijn_aannames). Een huis dat
  alleen tot de hoogte van dit pand werd opgetopt telt daar niet. `verleend_hoger: 0` naast `verleend_hoger_onbekend`
  of `verleend_zonder_plek` is onbekend, niet "geen"; `verleend_verder_weg` = verder dan de grens. Bij splitsen ook `splits_naar` (woningen na het splitsen, uit de tekst) en
  `pand_woningen_voor` (schatting: de BAG nu min wat erbij kwam; de BAG telt de nieuwe woningen al): de lezing
  vergelijkt dat pand van vóór het splitsen met dit pand. De lezing per vergunning zet `bouwjaar_verschil` en `zelfde_daktype` erbij;
  of een ander dak of bouwjaar telt, is het criterium van de gebruiker.
  Elke rij heeft onze lezing `precedent` in `interpretaties` (zelfde_pand / zelfde_soort / ander_soort / onbekend:
  het soort pand: geen woning, huis, klein gebouw (bovenwoningen, portiek) of groot appartementengebouw, niet de
  afstand); de schaal staat één keer in `vergunningen_straat.leesregels`. Afstand en of
  `onbekend` meetelt zijn het criterium van de gebruiker.
- Per soort werk staat onze lezing `precedent_beeld` in `vergunningen_straat.interpretaties` (`over` = de soort): bij_buren /
  zelfde_soort_pand / verleend_soort_onbekend / alleen_ander_soort_pand / alleen_geweigerd / geen_gevonden / onvolledig /
  onbekend. `bij_buren`: verleend in dezelfde rij (`plek` rij), op een pand van dezelfde soort; een buur van onbekende soort staat in de
  waarschuwingen. `geen_gevonden` zegt tot wanneer gelezen is; `onvolledig` is geen "niets gevonden". Verder zit
  afstand er niet in.
  `schatting` op een vergunning: de titel noemt geen werk, de soort komt van het zoekwoord in de tekst. Open de link
  voordat je er een conclusie op bouwt.
- Met `zoekwoord` geeft `vergunningen_zoeken` ook `precedent_beeld` in `interpretaties` (`over` = het woord; het soort
  pand is daar niet vergeleken, dus verleend = verleend_soort_onbekend). `geen_gevonden` geldt voor die ene zoekactie
  in dat gebied, niet voor de twee zoekacties (straat en straal).
- `vergunningen_straat.ai_check`: een AI-model las de tekst van de verleende vergunningen. `ai` op een vergunning is
  de kans dat de tekst dit werk noemt. Hoeveel de AI afwees staat in `ai_check.niet_geteld_weggelaten`; de lijst zelf
  (`ai_check.niet_geteld`, met link) komt alleen met een eigen `buren_rijen_max` (welke waarde ook). Vraagt de
  gebruiker waarom een vergunning niet meetelt: zet `buren_rijen_max` tijdelijk, of vergunningen_zoeken. `schatting: "AI leest dit werk in de tekst"`: alleen de AI zag
  dit werk, de titel niet; open de link voordat je erop bouwt. De grenzen staan in `ai_check.grenzen` (voor iedereen
  dezelfde, gemeten). `verleend_regels` per soort telt zonder de AI-check, `verleend` erna. Heeft de gebruiker een eigen
  precedent-criterium (grenzen, afstand, soort pand), dan staat de telling daarmee in
  `vergunningen_straat.jouw_criteria`: noem die eerst, de gewone telling staat ernaast als feit. Wat de gebruiker niet
  zelf zette telt daar met onze standaard (`aannames_gebruikt` zegt per deel welke, ook afstand en soort pand); wat
  niet telde staat in `niet_geteld` met de reden (max. `buren_rijen_max` per soort, de rest geteld in `niet_geteld_weggelaten`), een ongeldige instelling in `genegeerd`.
  `verleend` telt huizen: twee verleende vergunningen voor hetzelfde werk op één adres tellen één keer.
  Per soort staat hoeveel verleende vergunningen niet apart meetelden in `ai_niet_geteld_panden_weggelaten`; de
  rijen zelf (`ai_niet_geteld_panden`) alleen met een eigen `buren_rijen_max`, met hun `ai` en
  `reden`: de AI telde ze niet mee, een andere bekendmaking van dezelfde `zaak` telt al (een zaak telt één keer), een
  andere vergunning op hetzelfde adres telt al, of de tekst sluit het werk uit (`uitgesloten`, bv. een balkon
  dichtgezet "door een optopping": geen extra hoogte; bij splitsen kamerverhuur, een juridische splitsing in
  appartementsrechten, alleen een onttrekking of een kantoor naar woningen: geen woning gesplitst, wel een feit voor wie
  verkamert of uitpondt; een verwijderde dakkapel, een opbouw op garage of berging, een hal of winkel gesplitst). `buren_weggelaten` en `vergunningen_straat.zonder_soort_werk` tellen wat niet in de lijst
  staat (met `reden`): noem hoeveel er zijn weggelaten als je de buren of vergunningen samenvat;
  `ai_check.niet_gelezen_waarom` zegt waarom een vergunning niet door de AI gelezen is (daar telt de lezing van de regels).
- Elke vergunning heeft een `plek`: `dit_adres`, `rij` (zelfde rij of aangrenzend, de hele rij), `straat` of
  `elders` (straten eromheen, tot `ook_rond_m`); `per_soort` › `per_plek` telt verleend en geweigerd per plek.
  `per_plek.onbekend`: verleend of geweigerd zonder straat en huisnummer in de bekendmaking; kan in de rij of de
  straat liggen, lees het nooit als 'geen'. `bij_buur` en `bij_buren` zijn de rij, geen straal. `nummers`: de
  bekendmaking noemt meer huisnummers (een reeks als '2 t/m 40' of een lijst); noem die reeks als je hem de vergunning
  van dit adres noemt. Een vergunning op een andere huisletter van dit nummer (10A bij 10) is `rij`, niet `dit_adres`.
  Welstand weegt een dakopbouw tegen het ensemble (rij, bouwblok, straatwand), niet tegen een straal. Wie op afstand
  weegt, heeft `afstand_m` op elke vergunning.
- `vergunningen_straat.straat_volledig: false`: de eigen straat is niet helemaal (alle jaren, alle soorten werk)
  doorzocht, of een deel kwam niet door (`niet_gelezen`), dus "niets gevonden" kan ook "niet gezien" zijn. Zeg dat erbij. Staat er `archief`, dan komt het uit ons
  eigen archief van alle bekendmakingen: daarin zitten alleen de `archief.soorten` werk; `archief.nog_bezig` zijn soorten die er wel in zitten maar waarvoor
  het archief nog extra zoekwoorden leest, dus er kan meer bijkomen en "niets gevonden" is voor die soort nog niet zeker. `zonder_plek` telt
  bekendmakingen zonder plek, die een zoektocht op afstand niet vindt. `vergunningen_straat.weggelaten` (eigen straat) en
  `rond_weggelaten` (straten eromheen) tellen wat de zoektocht wegliet, met waarom.
- Zegt `let_op` dat de gemeente "pas vanaf" een jaar publiceert (bv. Amsterdam 2021, Eindhoven 2022), dan ontbreekt
  ouder precedent in de bron. Zeg dat erbij; het betekent niet dat er niets vergund is.
- De uitkomst wordt uit het besluit gelezen als de titel hem niet noemt. Staat er nog `afgehandeld`, dan lukte dat
  niet: open de link (`document_lezen`) voordat je het meetelt. Eén regel per zaak (aanvraag + besluit).
- Gevelbreedte en maten: `advertentie_fotos` (`soort: "plattegrond"`) geeft `gevelbreedte` (binnen en buiten) en `maten` per verdieping.
  Gebruik die getallen; lees ze niet van het plaatje af. De gevelbreedte is de korte kant van de plattegrond: klopt
  voor een tussenwoning, niet altijd voor een hoekwoning, vrijstaand huis, bungalow of galerijflat. Check het dan.
- Ouder precedent (van vóór het huidige plan) blijft een sterk argument; noem alleen dat de regels sindsdien
  veranderd kunnen zijn.

## Regels lezen: "verboden, tenzij" is geen nee

Staat er in het plan "niet toegestaan, tenzij met een afwijking/omgevingsvergunning", dan betekent dat: **kan met
een vergunning**. Schrijf dan "kan met vergunning", niet "kan niet" of "kan niet zomaar". "Nee" alleen als het plan
het zonder uitzondering verbiedt (of het een monument is waar het echt niet kan) én er geen precedent in de buurt is.

## Erfpacht: het blok `erfpacht`

`splitsing_checken` (splitsen) en `buren_opzoeken` (meer bouwen) geven een blok `erfpacht`:
- `eigendom.waarde`: erfpacht, volle_eigendom, opstalrecht of onbekend, met `waarom`. Bronnen: de advertentie, en in
  Den Haag en Utrecht de open erfpachtkaart van de gemeente (`kaart`). Niet op die kaart is geen "geen erfpacht": een
  andere grondeigenaar kan erfpacht geven. `tegenspraak`: advertentie en kaart verschillen; noem allebei.
  `grondeigenaar`: de advertentie noemt de gemeente als grondeigenaar (met `tekst`; uit een zin een `schatting`;
  zonder naam: deze gemeente). Dan gelden de gemeenteregels, met `grondeigenaar_uit` op die regels. De akte (Kadaster) beslist. `mandelig`: een perceel dat de eigenaar samen met de
  buren bezit (BW 5:60, een pad of muur), naast het eigen perceel. Het zegt niets over het eigen perceel.
- `regels`: per regel de `uitkomst` voor dit adres. `geldt`; `geldt_niet` (een bron noemt volle eigendom, of
  `opstalrecht`: geen erfpacht, de voorwaarden staan in de opstalakte);
  `onbekend` met `reden`: `eigendom_onbekend`, `grondeigenaar_onbekend` (erfpacht, maar of de gemeente de
  grondeigenaar is staat in de akte), `grondeigenaar_andere_gemeente` (de advertentie noemt een andere gemeente; de
  akte beslist) of `niet_bevestigd` (nog niet nagekeken: noem geen inhoud; citaat via
  `gemeenteregels_zoeken` met de regel-id als `onderwerp`).
- Bedragen (splitsingskosten, beheerkosten, ontheffingsvergoeding per m² bvo) alleen uit `waarde`, met hun jaar
  (`geldig_tot`). Een tarief in `verlopen` (of een regel/leges met `waarde`/`tarief` `onbekend`) geldt niet meer:
  zeg "onbekend" met `waarom` (bv. tarief 2027 nog niet gepubliceerd of nog niet gevonden); `laatst_bekend` is historisch, niet van nu.
- `dekking` `niet_bekeken` is niet nagekeken, niet "geen regels". `andere_erfpachtregels`: hoeveel erfpachtregels
  van de wet en de gemeente niet over dit plan gaan (canon, omzetten, opzegging).
- Welke algemene bepalingen het recht binden en of de canon is afgekocht, staat in de erfpachtakte, niet in het blok.
- De toestemming van de grondeigenaar (BW 5:106 lid 7) staat los van de splitsingsvergunning van de gemeente.

## Vuistregels

- **Optoppen** is altijd vergunningplichtig. In een rij of gesloten bouwblok beslissen vooral de buren; bij
  vrijstaand, 2-onder-1-kap, een boerderij of in het buitengebied is er geen rij: dan beslissen bouwvlak, goot- en
  bouwhoogte in het omgevingsplan, en zijn de buren alleen context. De feiten staan in `vergelijking`, onze lezing in
    `interpretaties` (het blok `optoppen`, met `op_basis_van`).
  - In een rij gaat het om de **rij**: dezelfde straat, dezelfde kant. Achterburen, schuurtjes, de overkant en hoekpanden in
    een zijstraat tellen niet als buur. `vergelijking.rij` zegt hoeveel panden in de rij een laag hoger zijn.
  - `oordeel` **sterk**: een zijbuur in de rij is een laag hoger; je sluit aan op de buren.
  - **matig** (alleen verderop in de rij is iemand hoger): kijk of dat vergunde optoppingen zijn.
  - **zwak**: niemand in de rij is hoger; je zou de eerste zijn.
  - **geen_rij** (`bebouwing` vrijstaand): er is geen rij om op aan te sluiten. Leg de hoogte direct naast het omgevingsplan.
    Bij `twee_onder_een_kap` is de "rij" alleen de andere helft.
  - **`waarschuwingen` altijd noemen**, ook in een lijst met kandidaten: hele rij even hoog, de hogere buur is een
    ander soort pand (flat, ander bouwjaar), of een buur is maar een kap hoger.
  - Verhoog het signaal nooit zelf op basis van `bouwlagen`: dat is een schatting van 3DBAG. De tool rekent met de
    hoogte (top en 70%-dakhoogte).
  - Precedent telt het zwaarst in dezelfde rij. De overkant, een andere straat of een nokverhoging is zwakker; zeg
    dat erbij.
  - Leg de hoogte daarna naast het omgevingsplan: `omgevingsplan_opzoeken`, dan `document_lezen` op `regels_link`
    met zoekterm `bouwhoogte` / `goothoogte` / `bouwlagen`. Is het plan niet digitaal (oud, vaak van vóór 2010),
    dan staat het aantal bouwlagen alleen op de plankaart: `omgevingsplan_opzoeken` (`wat: "plankaart"`) geeft een uitsnede rond het pand. Kijk ook of de gemeente beleid voor dakopbouwen heeft
    (`gemeenteregels_zoeken` met "dakopbouw"). Dat beleid verschilt per gemeente; veel gemeenten hebben er geen.
  - Een aanduiding als "specifieke bouwaanduiding - dakopbouw" in `bouwaanduidingen_op_deze_plek` zegt alleen dat
    het plan hier iets over een dakopbouw regelt. Wat (toestaan, uitsluiten, hoe hoog, onder welke voorwaarden) staat
    in de regels: `document_lezen` op `regels_link` met de naam van de aanduiding als zoekterm.
  - `pand_onderzoeken` rekent het door in `potentie.optoppen.doorrekening` als de maatvoering van het plan bekend is:
    `ruimte_m` tot de grens, `lagen_binnen_plan`, `beperkt_door`, `per_laag` (BVO en GBO), `woningen` en
    `aannames_gebruikt`. Zo lees je het goed:
    - GBO staat er altijd twee keer: `gbo_m2` / `extra_gbo_m2` volgens NEN 2580 (een trapgat van 4 m² of meer telt
      niet; dezelfde meetlat als de m² en €/m² in advertenties) en `gbo_incl_trapgat_m2` /
      `extra_gbo_incl_trapgat_m2` inclusief het trapgat. Noem beide; vergelijk alleen `gbo_m2` met advertentie-m².
    - Bij een appartement is het grondvlak dat van het hele pand, niet alleen het dak boven deze woning.
    - Plat dak: gerekend vanaf het hoogste dakpunt tot de **laagste** van bouw- en goothoogte (de dakrand is de goot).
      Schuin dak: vanaf de goot (3DBAG LoD1.3, geschat); de kap moet er daarna nog op passen.
    - Geeft het plan alleen een maximum aantal bouwlagen, dan is `ruimte_m` leeg en telt `lagen_binnen_plan` de lagen
      (bouwlagen nu volgens 3DBAG, een schatting). Een hoogte kan dan nog in de planregels staan.
    - `meting` geeft het AHN-jaar en de modelfout van 3DBAG (`hoogte_fout_m`). Staat er in `waarschuwingen` dat de
      ruimte binnen de meetfout valt, zeg dan "laat inmeten", niet "past" of "past niet".
    - Het plan meet vanaf **peil** (begripsbepalingen van het plan), 3DBAG vanaf het maaiveld: noem dat bij een krappe uitkomst.
    - Laaghoogte, GBO-deel en woninggrootte zijn standaardwaarden (`mijn_aannames`: `optop_ruimte_max_hoogte_m`,
      `optop_gbo_bvo_pct`, `optop_trapgat_m2`, `optop_woning_m2`). De woninggrootte is anders het minimum van de gemeente uit de
      huisvestingsverordening (`woningen.bron`). Een terugligging aan de voorgevel is nog niet afgetrokken.
  - `potentie.optoppen.hoogte` geeft de ruimte onder het maximum en hoeveel hele lagen passen (met de gebruikte
    laaghoogte `laaghoogte_m`, bron in `laaghoogte_bron`; bij een plan met alleen bouwlagen: `ruimte_m` leeg, geen laaghoogte); `potentie.optoppen.interpretaties` heeft twee lezingen: `bouwhoogte` (leest `hoogte`) en
    `optoppen_onderbouwing` (leest de buren, de bouwhoogte en de verleende optoppingen in de rij of de straat, `per_plek`; die in de straten
    eromheen telt hij niet mee en noemt hij apart; dat aantal telt
    alleen als het zoeken volledig was, met de AI-grenzen erbij). Noem ze met hun `schaal`; heeft de gebruiker een eigen minimale ruimte: laat de lezing staan en zeg ernaast of `hoogte.ruimte_m` (of bij alleen bouwlagen `hoogte.lagen_binnen_plan`) daaraan voldoet.
  - `potentie.optoppen.routes` geeft per route (`binnen_plan`, `buitenplans` = BOPA, `planwijziging`) de procedure
    en de wettelijke termijnen met `artikelen`; `vergunning_checken` geeft bij "vergunning nodig" hetzelfde in
    `procedure`. `gemeentepraktijk` in `vergunning_checken`: wat de gemeente zelf zegt over elk plan (contact,
    vooroverleg, welstand, sneltoets dakkapel) met bron, en `vooroverleg_leges` uit de legestabel. De volgorde is geen voorkeur. Een beslistermijn is geen doorlooptijd: vooroverleg, aanvullingen en
    bezwaar komen erbij. Staat een regel in `niet_bevestigd`, noem die termijn dan niet.
    Heeft een route `zoals` (bv. BOPA `zoals: binnen_plan`), dan gelden de termijnen en `regels` van die route ook;
    de route zelf geeft alleen wat erbij komt.
  - `potentie.optoppen.gemeente` (en `gemeentepraktijk` in `splitsing_checken`): wat de gemeente zelf zegt (optopteam
    of contact, eerst een omgevingsoverleg, verplichte participatie buiten het plan, beleid, erfpacht bij optoppen),
    elk met `id` en `bron`. Een kader zonder juridische werking is beleid, geen regel. `woningvorming_bij_optoppen`:
    `ja`/`nee` alleen als de gemeente het zelf zegt; `niet_gezegd` = onbekend. De wet (`wet`, art. 21 e) noemt het
    verbouwen van een woonruimte: zeg niet zelf dat een nieuwe woning op het dak er buiten valt, vraag het de gemeente.
    `komt_eraan` (ontwerp, later in werking) geldt nog niet; `open` en `dekking: niet_bekeken` zijn onbekend, geen "geen regels".
  - Voor- en achterhuis kunnen een andere bestemming, maatvoering of bouwvlak hebben. `omgevingsplan_opzoeken`
    met `wat: "vlakken"` geeft elk vlak van het oude bestemmingsplan op het perceel met `m2_perceel` en
    `m2_per_pand`. `dekking.enkelbestemming_pct` gaat alleen over de bestemming: ook bij volledige dekking kan een
    bouwvlak, maatvoering of aanduiding kleiner dan `raster_m` gemist zijn. `geldend: false` is een ontwerp, geen
    geldende regel. Staat er `enkelbestemming_uit_meer_plannen`, noem beide plannen: welk deel vervangen is, staat
    in de regels van het nieuwere. Het nieuwe deel van het omgevingsplan staat er niet in.
- **In de 3D tekenen** (`plattegrond_wijzigen`, in een variant, nooit in bestaand):
  - Elke 3D-variant is één plan in de rekensom van het dossier (zelfde naam en volgorde). Een variant maken of weghalen
    doet dat ook met het plan; `dossier_rekensom` met minder plannen haalt hun varianten weg (`plattegrond_3d_weg`).
  - Optoppen: `add_storey`. `setback_front`/`setback_back` gelden vanaf de gevels van het pand (`gevels_y_cm` in het
    antwoord), niet vanaf een balkon of trappenhuis. Maten uit een tekening: `depth` (buitenmaat van de opbouw),
    `x_from`/`x_to` (zijmuren). Check `depth_cm`, `width_cm` en de m² tegen de tekening voor je ze noemt.
  - `wonen_m2` (en in `overzicht` `erbij_wonen_m2`) is GO volgens de meetinstructie, binnenmuren inbegrepen: hetzelfde
    getal als plattegrond_bekijken met `wat: "maten"`. Een trapgat of vide vanaf de maat uit het regelboek (4 m²) telt niet, ook de trap die `add_storey` mee omhoog neemt. Is er zo'n gat, dan staat de waarde inclusief trapgat
    ernaast (`wonen_incl_trapgat_m2`, `erbij_wonen_incl_trapgat_m2`); noem beide. Ontbreekt die, dan zijn ze gelijk.
  - `op_lager_dak` = de opbouw staat deels boven een lager dak (trappenhuis, deel van een ander): kleiner maken met
    `x_from`/`x_to` of `depth`, of noemen. Het controlepunt `andere_eigenaar` zegt hetzelfde.
  - De controlepunten toetsen meteen: `optoppen` (`voorgevel_cm`, `achtergevel_cm`, de dakopbouwregels van de
    gemeente als die in het regelboek staan), `uitbouw` (`diepte_cm`, `hoogte_cm` tegen de zone bij het hoofdgebouw uit het regelboek),
    `bouwhoogte`. Noem `uitkomst` met `voldoet_niet_aan` en altijd `niet_getoetst`: dat is niet 'ok'.
  - Hoogte: de 3D zet de opbouw op het dak zoals 3DBAG het mat (vanaf maaiveld); een bouwtekening meet vanaf peil.
    Een verschil van een halve meter is dat, geen fout in de tekening.
- **Dakterras** is bijna altijd vergunningplichtig, ook op een nieuwe laag. Een vergund dakterras in de straat of
  buurt is een precedent, geen toezegging: zoek met `zoekwoord="dakterras"` en noem afstand en datum. Let op privacy: binnen 2 m van de erfgrens mag je
  niet zomaar op het erf van de buren kijken (art. 5:50 BW), dus terugliggend hekwerk of schermen. Neem het mee in
  dezelfde aanvraag als een optopping.
- **Dakkapel achter** (of in een zijdakvlak dat niet naar openbaar gebied kijkt) mag vaak vergunningvrij: plat dak,
  max 1,75 m hoog, onderkant 0,5-1 m boven de dakvoet, 0,5 m van nok en zijkanten (Bbl art. 2.29). Bij een monument
  niet. In een rijksbeschermd gezicht alleen in het achterdakvlak en als dat niet naar openbaar gebied kijkt; een
  zijdakvlak nooit (Bbl art. 2.30 lid 3).
- **Dakkapel voor** heeft meestal een vergunning nodig, zeker in een stads- of dorpsgezicht. Kijk of de buren er een
  hebben (precedent).
- **Dakkapel: wat het oplevert en wat er al is.** Meer m² komt uit de Meetinstructie: onder 1,5 m vrije hoogte telt
  niet, en een zolder is pas woon-m² met een vaste trap, stahoogte en daglicht; anders is het overige inpandige
  ruimte. Een dakkapel kan zo de hele zolder van "overig" naar "wonen" brengen, of weinig toevoegen: reken het op de
  plattegrond (`plattegrond_bekijken`); een vuistregel per meter mist die grens van 1,5 m. `werkmogelijk` zegt of een dakkapel hier
  kan (eigen dak, niet alleen plat); `bronnen.dakkapel_aanwezig` is een dakkapel die de advertentietekst al noemt
  (schatting): noem hem, maar het is geen nee (het andere dakvlak kan er nog een krijgen). Een dakkapel op een
  bouwwerk dat zonder vergunning is gebouwd of gebruikt, is nooit vergunningvrij (Bbl 2.22).
- **Uitbouw achter** (ook een halve of L-vormige) volgt het omgevingsplan (de bruidsschat, tot eind 2031), dus de
  gemeente kan afwijken.
  - Vergunningvrij (bruidsschat art. 22.27/22.36): in het achtererfgebied, > 1 m van openbaar gebied, max 4 m diep
    vanaf de **oorspronkelijke** achtergevel (een bestaande uitbouw telt mee), max 0,3 m boven de vloer van de 1e
    verdieping, max 5 m, geen dakterras. Alle bijgebouwen samen max 50% van het achtererf (boven 100 m² erf minder,
    max 150 m²); niet te verwarren met het maximum uit het bestemmingsplan (pand_onderzoeken `planregels`). Hoekwoning of vrijstaand: welk deel "achtererf" is, hangt af van de ligging t.o.v. de weg. Verder
    dan 4 m: alleen berging/garage, geen woonruimte; een ruimte die deels verder ligt, geheel. Daar ook max 3 m hoog,
    tenzij met een schuin dak van twee of meer dakvlakken (dakvoet max 3 m, max 55°, nok max 5 m en lager dichter bij
    de erfgrens: (afstand nok-erfgrens × 0,47) + 3 m; art. 22.36, [IPLO-stappenplan](https://iplo.nl/thema/bouw/bouwen-vergunning-melding/bijbehorende-bouwwerken/stappenplan-bepaling-vergunningvrij-bouwen/)).
    Sites die "3 m diep bij een rijtjeshuis" of "zijkant altijd vergunning" zeggen, gebruiken oude regels: negeer.
  - **Hoeveel m² precies:** `vergunningvrij_berekenen` (adres) rekent het op het perceel uit (achtererfgebied,
    staffel of de eigen regel van de gemeente, min bestaande bijgebouwen en uitbouw, 4 m-zone vanaf het
    oorspronkelijke huis) en tekent het op de luchtfoto. Een lage aanbouw uit de 3D-gegevens rekent hij als latere
    uitbouw: vraag of die met het huis is meegebouwd (`uitbouw_origineel`) of geef de echte m² mee
    (`bestaande_uitbouw_m2`). Ook monument (ook gemeentelijk en "bij" een monument), rijksbeschermd gezicht,
    archeologie (< 50 m² per bouwwerk) en of de grond erf is. Laat de gebruiker checken of de voorkant (blauw) en het
    oorspronkelijke huis (rood) kloppen; zit de voordeur aan een andere kant, reken opnieuw met `voorkant`. Bij een
    hoekhuis geeft hij beide uitkomsten: noem ze allebei. Een geel vlak = dak op de hoogtekaart dat nergens
    geregistreerd staat: vraag wat het is (schuur telt mee als bestaand). Leadlijst: `kansen_zoeken` met
    `vergunningvrij_bijbouwen`.
    De regels erachter staan in `regels` en `regels_niet_toegepast`; wat de meeste delen (bron, nagekeken, status,
    beoordeling, zekerheid) staat één keer in `regels_gedeeld`. Een regel met een eigen waarde (ook `null`) gaat voor.
  - Monument (rijks, provinciaal, gemeentelijk, ook voorbeschermd), ook een schuur **bij** een monument: vergunning
    (22.28/22.38). Rijksbeschermd gezicht: de staffel geldt niet; alleen achter het huis, niet naar openbaar gebied en
    binnen het oude bestemmingsplan (22.28 lid 3): noem dan geen m². Een sloot of achterpad is geen openbaar gebied.
    Eerder zonder vergunning gebouwd: niets vergunningvrij.
  - Dieper of hoger: vergunning (8 weken, eenmaal +6). Zoek precedent met `zoekwoord="uitbouw"` en `"aanbouw"`. De
    gemeente en rechter wegen de bezonning van de buren; er is geen vaste maximale diepte.
  - Burenrecht: geen ramen of deuren binnen 2 m van de erfgrens die op de buren uitkijken (art. 5:50 BW), tenzij
    vast en ondoorzichtig of met toestemming. Speelt vooral bij een halve uitbouw die niet tegen de erfgrens staat.
  - Appartement of benedenwoning in appartementsrechten: toestemming van de VvE, ook als het vergunningvrij is.
    Erfpacht: meer m² is een wijziging, de canon kan omhoog; zie het blok `erfpacht` in `buren_opzoeken` (hierboven).
    Sommige gemeenten eisen regenwateropvang bij meer bebouwing.
  - Loont het? Leg de bouwkosten naast de prijs per m² in de buurt (`advertentie_bekijken` (`onderdeel: "vergelijkbaar"`)). Bouwkosten alleen van
    de gebruiker (offerte), of `opknapper_doorrekenen` met `bouwsoort` (vraag welke); noem zelf geen bedragen per m²
    of waardestijging. Maten alleen van de gebruiker of `advertentie_fotos` (`soort: "plattegrond"`) (`gevelbreedte`); verzin geen maten.
    Verhuur: een m² vertrek telt 1 huurpunt, een m² overige ruimte (berging, zolder) 0,75, hal en overloop 0;
    laat `huurpunten_berekenen` of `units_doorrekenen` het rekenen.
- **Garage bij de woning trekken.** `werkmogelijk.garage` zegt of de woning een garage heeft om om te bouwen (de
  soort uit de advertentie; of hij al woonruimte is). `pand_onderzoeken` geeft het scenario `garage`: per soort de
  route, met de wet erachter in `regels` (artikel, bron, nagekeken), en de eigen regels van de gemeente (bijgebouw
  niet als woonruimte, mantelzorg, parkeerplaats in stand houden), elk met id. `vergunning_checken` met een
  garage-werkzaamheid geeft die gemeenteregels als `gemeente_garage`. Lezen:
  - Een regel die alleen in een deel van de gemeente geldt (`niet_gecontroleerd`), geldt niet zeker op het adres;
    `niet_bekeken` is onbekend, geen "mag". Oude bestemmingsplannen kunnen per buurt een eigen verbod hebben:
    `omgevingsplan_opzoeken`.
  - De afstand telt tot het oorspronkelijke huis, niet tot een latere uitbouw: `vergunningvrij_berekenen`.
  - De vrije hoogte van de garage staat in geen bron: laat hem nameten.
  - m²: een inpandige garage zit al in de BAG-oppervlakte (overige inpandige ruimte); na ombouw blijven de BAG-m²
    gelijk. Reken de waarde dus niet met BAG-m² × €/m² erbij.
- **Splitsen: begin met `splitsing_checken`.** Die legt de woning naast het Bbl en de regels van de gemeente (elke
  gemeente is nagekeken; huisvestingsverordening én omgevingsplan): vergunningen, minimum
  m² nu en per nieuwe woning, stopgebieden, uitzonderingen zoals wonen boven winkels, kadastraal splitsen en
  opkoopbescherming. Per regel de uitkomst (voldoet / voldoet_niet / geldt / geldt_niet / onbekend / niet_getoetst) met artikel +
  link; onze lezing van het geheel staat in `interpretaties` (`splitsen_regels`: geen_belemmering_gevonden / onzeker /
  belemmerd / alleen_landelijk_getoetst / onbekend). Wat de check zelf niet kon vaststellen staat met naam in `onzeker`
  (bv. `bevoegdheid`: B&W mogen ook weigeren als aan alles is voldaan); noem die punten. Toets `Buitengebied`
  (en `onzeker.buitengebied`): noem welke kernregels buiten hun werkingsgebied of bij een onduidelijke ligging niet
  zijn getoetst. Plannamen zijn een aanwijzing; de werkingsgrens staat op de officiële kaart. Een weigeringsgrond met
  `gemeten` is per CBS-wijk nagemeten (`bron`, `eis`): noem wijk, jaren en waarden. `gemeten.metingen[].klasse` is
  de klasse 1-9 van de wijk (7 = goed), niet `leefbaarometer_klasse` van de buurt (afwijking t.o.v. NL). Een open wijk zegt niets over het omgevingsplan, dat splitsen
  apart kan verbieden. Hoe actueel onze regels voor
  die gemeente zijn staat apart in het blok `regeldekking` (actueel / mogelijk_verouderd / opvolger_aangekondigd /
  niet_nagekeken / onbekend; op `regels_gemeente.dekking`, de einddatum van de bronnen, en bij 'geen eigen
  regels' `regels_gemeente.zoektocht_nu` en de datums in `regels_om_te_lezen`): noem het bij alles behalve
  actueel, en noem de `waarschuwingen` (ook bij actueel: `aangekondigd` van de gemeente en een einddatum verder weg).
  Per splitsing in `plattegrond.varianten_per_verdieping` staan twee lezingen (`over` = de splitsing): `splitsen_toegang`
  (trapkern / korte_gang / lange_gang / onbekend) en `splitsen_voorzieningen` (zelfstandig_aanwezig / aan_te_leggen /
  onbekend; ook als `plattegrond.zelfde_niveau` twee verdiepingen op één hoogte noemt of `plattegrond.m2_plattegrond` ver van `pand.oppervlakte_m2` ligt:
  dan is de verdeling over de woningen niet te lezen, zeg dat). Met drie of meer verdiepingen is er ook een variant met één woning per verdieping; `geen_verdieping` noemt tekeningen (tuin, berging) die niet meetellen, `dubbel_getekend` een verdieping die twee keer getekend is (één keer geteld), `niet_als_woonlaag` per verdieping waarom die geen eigen woonlaag is (kelder of vliering met alleen bergruimte, lager dan de Bbl-hoogte; dat is de verdieping zoals hij nu is), `trappen_niet_op_route` welke trappen niet in de gang-lengte tellen, `inrichting_niet_gelezen` waar keuken, sanitair en trappen onbekend zijn: noem die, zeg nooit dat iets ontbreekt. `aanrecht_zonder_kooktoestel` noemt kamers met een werkblad of spoelbak maar zonder getekende kookplaat of oven: die tellen niet als keuken; de kookplaat kan alleen niet getekend zijn (pantry, eenvoudig keukenblok): staat daardoor `keuken` in `nieuw_nodig`, zeg 'keuken niet zeker', niet 'geen keuken'. `conclusie` zonder varianten zegt waarom: één woonlaag, geen woonlaag, of m² niet te lezen (dan is het aantal woonlagen onbekend, niet één). Staat `pand.hele_pand_te_koop`, dan is `pand.oppervlakte_m2` het hele pand (dit adres: `oppervlakte_m2_dit_adres`). Er is geen totaalcijfer per variant: noem beide naast elkaar; weeg alleen als de gebruiker zegt wat telt. Elke gemeente is anders: sommige
  verbieden splitsen, soms tijdelijk (voorbeschermingsregel) of met uitzonderingen; noem wat de check daarover zegt. `route: omgevingsplan (afwijken)` zonder vaste
  maten = maatwerk: noem dat en adviseer een vooroverleg. Status `geen_gemeentetabel`: lees de verordening met
  `document_lezen` en noem alleen wat er staat. Panden in meer gemeenten: check elke gemeente apart; neem nooit
  regels mee van een andere gemeente, uit je geheugen of uit een eerder gesprek.
  - Zonder units rekent de check het aantal woningen uit in `woningen_doorgerekend`: BAG-m² min het splitsverlies
    (`verlies_pct`, standaard 10%, eigen waarde via `mijn_aannames` `splits_verlies_pct`) gedeeld door het minimum
    van de gemeente, met een `tabel` voor één woning minder en meer. De toets "Grootte nieuwe woningen" rekent bruto;
    noem het aantal na verlies. Met een plattegrond (`units_m2`) tellen de echte m², niet deze schatting.
  - Geef een eigen meting van de bestaande woonruimte vóór de verbouwing mee als `bestaand_m2` met
    `bestaand_meetlat`. Gebruik `woonoppervlakte` alleen voor een meting volgens de definitie van de gemeente.
    Met eigen GBO rekent de toets ook de gelijkmatige verdeling door. Voor het plan na verbouwing blijft
    `units_m2` de maat per woning. Zet `kelder_als_woonruimte` aan wanneer de gebruiker de getekende kelder wil
    verbouwen. Lees dan `plattegrond.kelderscenario` en noem de punten die nog moeten worden gecontroleerd.
  - In Delft voldoet de oppervlakte voorlopig als zowel de BAG-GBO als de geadverteerde woonoppervlakte
    het minimum halen. Voor de vergunning is een meting van de bestaande woonoppervlakte volgens NEN 2580 nodig.
  - Geef bij `units_m2` altijd `units_meetlat`: welke m² het zijn. `GBO` (NEN 2580, met berging), `BVO`,
    `plattegrond` (GO wonen volgens NEN 2580 gemeten op de plattegrond), `woonoppervlakte` (uit de advertentie);
    de vloer-m² van Floorplanner of een getal zonder meetlat is `onbekend`. Een te kleine woning is alleen
    `voldoet_niet` als die m² minstens zoveel vloer tellen als de eenheid van het minimum (`min_nieuwe_woning`:
    `eenheid` en, als het geen GBO is, `meetlat`); anders `onbekend`. Zeg dan welke m² ontbreekt; reken niet zelf
    om, tenzij de gebruiker een eigen omrekening of meting geeft (geef die dan als `units_m2` met die meetlat). Dat geldt ook voor de BAG-GBO tegen een minimum in BVO, NVO, woonoppervlakte of een eigen definitie.
  - `pand.oppervlakte_m2_advertentie` staat er als de m² van de advertentie onverklaard afwijkt van de BAG
    (`oppervlakte_verschil`). Ligt een grens (minimum nu, nieuwe woningen, uitzondering stopgebied) ertussen, dan is
    die toets `onbekend` met beide m²: noem beide, kies er geen; een meetrapport (NEN 2580) beslist, tenzij de
    gebruiker er een kiest of een eigen meting geeft: zeg dan op welke m² de toets rust.
  - `route` met "(woondeel); transformatie (deel met …)": het adres is een woning en volgens de BAG ook iets anders
    (kantoor, zaal, winkel). Splitsen van het woondeel is woningvorming; een woning in het andere deel is
    transformatie (de bestemming beslist). Welke het wordt, hangt af van waar de woningen komen.
  - `parkeren.regelboek`: de parkeerregels van de gemeente uit ons regelboek, per deel (`norm`, `vrijstelling`,
    `salderen`, `oplossen`, `afkoop`, `parkeervergunning_nieuw_adres`, `overig`), elk met id, waarde, artikel en `geldig_sinds`
    (`regels_gedeeld`: bron en beoordeling die de meeste delen; `concept` = één keer nagelezen). De normtabel heeft
    een kolom per gebied; in welk gebied het adres ligt weten we niet: noem elk gebied of vraag het, kies er nooit
    zelf een. `alleen_in`: geldt voor een deel van de gemeente (`adres_ligt_erin`: de regel geldt hier; welke kolom nog steeds niet);
    `niet_hier`: regels voor een andere woonplaats, weggelaten (Weesp bij Amsterdam). "niet in het regelboek" is
    onbekend, niet "geen regel". Een tabel met `min` en `max` per gebied: het minimum is de eis, het maximum wat je
    op eigen terrein mag maken; `maatwerk` is geen getal, de gemeente beslist.
  - `parkeren.regelboek.oplossen`: waar de plekken mogen liggen. `oplossingen` noemt de wegen die het beleid noemt,
    in de volgorde van het beleid: `eigen_terrein`, `nieuwe_plekken_openbaar_eigen_kosten`, `garage_gemeente`
    (abonnementen), `particulier_elders` (huren of kopen bij een ander), `openbare_ruimte_restcapaciteit` (met
    parkeeronderzoek), `afkoop_parkeerfonds`, `nulvergunning` (geen parkeervergunning voor het nieuwe adres),
    `mobiliteitsmaatregelen`, `maatwerk_hardheidsclausule`. Die volgorde is vaak een trap: een latere weg geldt pas
    als de eerdere niet kan; dat en de voorwaarden (contractduur, bezetting, wie beslist) staan in `eigen_terrein`.
    `restcapaciteit`: de hoogste bezetting voor openbare plekken; `parkeerruimte_omgeving`: wat de gemeente zegt over
    plekken in de omgeving. Staat alleen `eigen_terrein` erin, dan noemt het beleid geen andere weg; een afwijking
    alleen als `maatwerk_hardheidsclausule` of `parkeren.regelboek.overig` die noemt. Staan er meer wegen, dan is eigen grond niet de
    enige weg: noem die wegen met hun voorwaarden; of de gemeente het toestaat en of er plek is in een garage, weten
    we niet.
  - `parkeren.vrijstelling`: een vrijstelling op m² (Rotterdam: geen parkeereis onder 300 m² gbo aan woningen in het
    plan) getoetst op de m² van het plan: `geldt` (geen parkeereis, geen balans nodig; komt er m² bij, dan telt die
    mee), `geldt_niet` of `onbekend` (de tekst zegt wat beslist: de m² van BAG en advertentie, het woondeel naast
    een kantoor, jouw units).
- **Leges**: de check geeft per vergunning de leges van de gemeente (tarieventabel). Bouwleges zijn een
  percentage van de bouwkosten: reken pas uit als de klant de bouwkosten geeft. Verbouw, advies en notaris
  verschillen per project: vraag offertes, reken nooit met eigen kengetallen (Kadastertarieven: `kosten_en_fiscaal`).
- **Kosten en fiscaal** (`kosten_en_fiscaal` in `splitsing_checken`, kort in `potentie.optoppen`): de wettelijke
  bedragen en tarieven uit het regelboek, elk met id, waarde, artikel en `van`/`tot` (een jaarbedrag geldt alleen dat
  jaar). `verkoop_per_woning` geeft beide regimes naast elkaar: `bestaande_woning` (overdrachtsbelasting) en
  `nieuw_vervaardigd` (btw binnen de termijn na eerste ingebruikneming, dan geen overdrachtsbelasting). Welk regime
  hier geldt is onze lezing `nieuw_of_bestaand` in `interpretaties` (opbouw nieuw_vervaardigd, splitsen bestaand,
  een woning met een kantoor of zaal erbij open: per woning, opslag en btw onbekend tot het plan zegt waar de
  woningen komen); de Belastingdienst beslist per woning. `nutsaansluiting` noemt de maxima van álle
  netbeheerders: welke hier zit weten we niet, kies er geen. `woz_en_heffingen.gemeente` met `beoordeling: concept` is
  één keer nagelezen: zeg dat. `offerte` (notaris, tekening, drinkwater buiten Dunea) heeft geen bedrag: vraag het,
  noem geen kengetal. `niet_nagekeken`: dat bedrag is onbekend, neem niet dat van een ander jaar.
- **Landelijk (Bbl) bij splitsen = verbouw, geen nieuwbouw**: buitenruimte en berging zijn landelijk níet verplicht,
  wel 30 minuten brandscheiding tussen de woningen. Strengere m²-eisen komen altijd van de gemeente.
- **Monument:** `buren_opzoeken`, `splitsing_checken` en `vergunningvrij_berekenen` zien hetzelfde: rijksmonumenten,
  rijksbeschermde gezichten, gemeentelijke en provinciale monumenten; buren en splitsen zetten ze in het blok
  `monument`. `false` zonder `_dekking` is zeker (zie `_bron`); `gemeentelijk_monument` false met
  `gemeentelijk_monument_dekking` = niet in de Wkpb gevonden, die niet volledig is: geen bewijs van "geen monument".
  Waar de gemeente een open register of lijst heeft (zo'n 280 gemeenten) staat het in `_bron`; met
  `gemeentelijk_monument_register_onvolledig` is ook zijn "nee" geen bewijs, met de reden (minder dan de Wkpb,
  provinciale laag of kopie, oude laag of lijst, geen officiële lijst, adres niet eenduidig op de lijst);
  `gemeentelijk_monument_register_telling` geeft beide aantallen en de datum van het register.
  Staat het in `nog_checken` of `altijd_checken`, noem het.
- **Buitengebied** (agrarische bestemming, woonboerderij, verspreide woning): check of het een bedrijfswoning is (mag
  niet door derden bewoond worden), en kijk naar de provinciale omgevingsverordening en het waterschap (bouwen bij
  een dijk of watergang) in `omgevingsplan_opzoeken`. Een extra woning of een boerderij splitsen gaat via
  provinciaal en gemeentelijk beleid (functieverandering, ruimte-voor-ruimte), niet via precedent in de straat.
- **Woonboot of woonwagen** (ligplaats/standplaats): geen pand, dus buren en optoppen werken niet. Hoofdzaak is de
  ligplaats- of standplaatsvergunning.
- **Splitsen levert vaak meer op per m²**, maar niet altijd: kleine units zakken snel onder 187 punten (gereguleerde
  huur), zeker bij een lage WOZ, en buiten de steden is minder vraag naar kleine woningen. Reken het door:
  - eerst de m²-balans: bestaand − gedeelde ruimte (trap, hal, overloop) + uitbouw + dakkapel = verkoopbare m².
    Daarna pas kosten tegen opbrengst per extra m².
  - prijs per m² van kleine tegenover grote woningen in de buurt: `advertentie_bekijken` (`onderdeel: "vergelijkbaar"`) of `site_zoeken` (`site: "funda"`) met
    m²-filter;
  - per unit punten, segment en huur, plus totaal en eindwaarde: `units_doorrekenen`, alleen met echte kamers en
    m² (van de plattegrond of de klant); vraag wat in `nodig_van_klant` staat. Bij het totaal staat onze lezing
    `eindwaarde_t_o_v_woz`: de eindwaarde naast de som van
    de opgegeven WOZ-waarden; de eindwaarde rust op de BAR of factor (`totaal.kapitalisatiefactor`).
  - Splitsregels staan op twee plekken; kijk in allebei: de huisvestingsverordening (`gemeenteregels_zoeken`:
    splitsingsvergunning, omzettingsvergunning, opkoopbescherming) én het omgevingsplan (`omgevingsplan_opzoeken`,
    dan `document_lezen` met "splitsen", "woninggrootte" of "kamerverhuur"; vaak een apart paraplu- of facetplan).
    Niet elke gemeente heeft zulke regels. Een minimum m² of quotum noem je alleen als het in de tekst staat.
    Niets gevonden = niet gevonden, niet "mag".
- **Meer adressen in één pand** (`eenheden` > 1) is niet altijd een VvE. Alleen bij appartementsrechten
  (splitsingsakte) beslist de VvE over dak en gevel; één eigenaar (winkel met bovenwoning, niet-gesplitst pand)
  beslist zelf. Een BAG-pand kan ook een hele rij woningen zijn.
- **Interpreteer, maar check dubbel.** Regels verschillen per gemeente en het omgevingsplan gaat voor. Zoek bij
  twijfel online hoe gemeenten en vakpartijen het uitleggen, en noem de bron.

## Zo presenteer je het (kort)

**[Adres]**: [optoppen / dakterras / dakkapel / uitbouw / splitsen]: [`oordeel` uit `interpretaties`, met de schaal]
- Buren: [x van y aangrenzend hoger, hoogste buur z m tegenover dit pand w m]
- Precedent straat en buurt: [n vergund, waarvan bij de buren …, zoveel jaar terug] met link
- Regels: [vergunningvrij of vergunning, waarom]
- Nog checken: [max 3 punten, bv. omgevingsplanhoogte, VvE, constructie, gemeentelijk monument]

Bronnen met link onderaan. Indicatief, geen juridisch advies.

## Klopt iets niet?

Zegt de gebruiker dat iets fout is (of juist goed): vraag of je het aan het team mag doorgeven, dan
`feedback_geven`, kort: per fout de tool met invoer en het foute stuk uitvoer, niet het gesprek. Kwam het door een aanwijzing hier:
`skill: vastgoed-splitsen-uitbouwen` en de zin uit deze skill.
