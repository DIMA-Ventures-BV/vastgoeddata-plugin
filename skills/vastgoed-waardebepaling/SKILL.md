---
name: vastgoed-waardebepaling
description: 'Bepaalt de marktwaarde van een Nederlandse woning zoals een WOZ-taxatiemodel dat doet (eisen van de Waarderingskamer): 25+ vergelijkbare woningen in de buurt, gecorrigeerd voor m², type, kavel en bouwjaar, met onderbouwing per vergelijking. Ook om te checken of een WOZ-waarde klopt of een vraagprijs reëel is. Gebruik bij "wat is het waard", "waarde", "taxatie", "taxeren", "WOZ te hoog", "WOZ-bezwaar", "klopt de WOZ", "is de vraagprijs reëel", "marktwaarde", "referentiepanden" of "vergelijkbare woningen".'
---

# Waardebepaling woning

Doel: één onderbouwde waarde met bandbreedte, zoals de gemeente die voor de WOZ maakt, en uitleggen waar die vandaan
komt. Het blijft een indicatie, geen taxatie.

**Feiten uit de tools, kennis uit deze skill.** Staat iets er niet: zeg "onbekend" of vraag het, verzin niets. Ook geen details die geen tool noemt (wijk, "verhuurd", "rapport", "ligt hoger"). Een conclusie mag, met waar die op rust.

## Altijd zo

1. `waarde_schatten` met het adres. Heb je een Funda-link: geef die ook mee, dan komen er controles bij.
   Noemt de klant de woonoppervlakte, geef die mee. Verzin hem nooit.
2. `indicatie` is de marktwaarde: de verwachte verkoopprijs, in `stappen` (`wat`, `waarde`, `bron`). Alle cijfers
   zijn gemeten op Funda-vraagprijzen (geen verkoopprijzen), per soort woning en regio; de `bron` van elke stap noemt
   waar, hoeveel woningen en de ± (standaardfout). `nu` zegt wat we van de woning zoals hij is weten (label, staat,
   buitenruimte, parkeren, uit EP-Online en de advertentie); ontbreekt iets, dan is het onbekend.
   - basis: de eigen WOZ naar nu. Zonder eigen WOZ die bij deze m² hoort: het buurtmodel, anders verkochte
     referenties of de buurtprijs; de eerste stap zegt waarom.
   - zoals hij nu is (alleen op een WOZ-basis): wat de WOZ mist van het label en de staat (de woorden opknapper of
     gerenoveerd in de advertentie). Buitenruimte, tuin en parkeren zitten al in de WOZ. Let op: een geregistreerd
     label kan van vóór een renovatie zijn en een advertentielabel voorlopig. Zegt de gebruiker hoe hij nu is:
     `plan.staat_nu` / `plan.label_nu` (gaat voor advertentie en EP-Online, is geen plan). Eigen % of uit (0):
     `waarde_nu_pct` in mijn_aannames.
   - kalibratie (alleen op de eigen WOZ): per gemeente (anders COROP, provincie, NL) het gemeten verschil tussen deze
     rekensom en de laatste vraagprijs van verkochte en onder-bod-woningen; een gemeente met weinig woningen is naar
     haar regio getrokken, de stap noemt beide. Eigen % of uit (0): `waarde_kalibratie_pct`.
   - het `plan`, elke stap alleen het verschil tussen nu en het plan, het volle gemeten effect:
     - `extra_m2`: een m²-curve, waarde × (m² / m² basis)^e; e gemeten op woningparen van dezelfde soort in
       hetzelfde gebouw of dezelfde straat (per G4-stad, anders regio, anders NL en soort woning), de stap noemt het
       aantal paren en de ± (`aannames_gebruikt.waarde_m2_elasticiteit`). Over alle woningen is e hoger, want daar
       is een grotere woning vaak ook een betere; voor m² erbij aan dezelfde woning telt dat niet. Eigen m² van de
       woning zoals hij nu is (anders dan de WOZ) rekenen met die curve over alle woningen; de stap zegt welke. Bij
       e onder 1 kosten grotere woningen per m² minder. `m2_prijs` gemiddeld (e = 1, de bovenkant) alleen als de gebruiker het kiest. `extra_m2_als`
       uitbreiding (standaard): de woning wordt groter; eigen_woning: een aparte woning in hetzelfde pand (splitsen
       mag niet overal: `splitsing_checken`); vraag het als het niet duidelijk is.
     - `staat` (opknapper, neutraal, gerenoveerd) en `energielabel` (per letter); label nu onbekend: vanaf C, en de
       stap zegt het. Een letter met te weinig metingen (nu of in het plan) rekent als de klasse ernaast richting C (G als F);
       de stap zegt het. Gerenoveerd is gewogen met herverkochte woningen (Walter Living); de stap noemt beide
       metingen.
     - `dakterras_m2`, `tuin` en `parkeren`: indicatief. Heeft de woning het al, dan telt het niet; is het
       onbekend, dan rekent de stap alsof het er nog niet is en zegt dat. Dakterras en tuin van een huis en tuin en
       parkeren van een appartement zijn gemeten op woningparen in dezelfde straat of hetzelfde gebouw (over alle
       woningen is een woning met dakterras, tuin of parkeerplek vaak ook een andere woning); zegt de `bron` "niet te
       onderscheiden van 0", noem dat: het gemeten effect is dan geen bewijs dat het iets oplevert. Zonder gemeten
       standaard zegt `noten` het en waarom; een eigen % kan met `mijn_aannames`.
     - dakterras samen met `extra_m2` (bv. optoppen met dakterras): bovenop beide stappen telt alleen wat de
       woningparen meten als het van 0 te onderscheiden is; anders zegt `noten` wat ze gaven en telt het niet
       (`aannames_gebruikt.waarde_dakterras_bij_m2_pct`). Een eigen % voor die combinatie (bv. een penthouse-premie
       uit eigen verkopen): `waarde_dakterras_bij_m2_pct` in `mijn_aannames`.
   - overbieden: vraagprijs → verkoopprijs (`waarde_overbieden_pct`): per gemeente het NVM-cijfer van haar
     COROP-regio, een kwartaalcijfer; kan ook negatief zijn. Eigen cijfer voor één gemeente:
     `waarde_overbieden_pct_<gemeente>` in `mijn_aannames`. De stap noemt de laatste controle op echte
     verkoopprijzen (Kadaster); noem die als de gebruiker vraagt hoe goed de schatting is.
   - verhuurd (`plan.huur_per_maand`): `verhuurd.waarde` = huur × 12 / BAR, naast de leegwaarde, niet in plaats
     ervan; BAR van de gebruiker, anders gemeten: voor een losse woning op de laatste vraagprijs van verkochte
     losse verhuurde woningen (beleggingsaanbod) in de regio, voor een heel pand op beleggingen in de regio. Staat er `zekerheid` (zeer onzeker, op weinig woningen): noem
     `laag`–`hoog` met de waarde, en stel de `vraag` naar de eigen BAR. Is `verhuurd.waarde` leeg (`ontbreekt`
     bar_pct): noem geen waarde, stel de `vraag`. Indicatief. De fiscale leegwaarderatio is iets anders (`waarde_verhuurd`).
   - beleggingswaarde (`pand_onderzoeken` › `rapport.prijs_en_waarde.beleggingswaarde`, een beleggingspand zonder
     woningwaarde met een huur in de advertentie): huur × de factor (vraagprijs / huur) van de dichtstbijzijnde
     beleggingen in ons aanbod, als band. Noem `waarde.laag`–`waarde.hoog`, niet alleen `midden`, met waarop het rust
     (`vergelijkbaar`: aantal, verkocht, tot km) en `toets`. Vraagprijzen, geen verkoopprijzen.
     `deze_belegging.hoger_dan_pct_vergelijkbaar` is een plek tussen de vergelijkbare, geen oordeel over de prijs.
     Heeft de gebruiker een eigen BAR (`jouw_bar`), dan gaat die voor; eigen aantal en band:
     `beleggingswaarde_k`, `beleggingswaarde_band_pct` in `mijn_aannames`. `weggelaten` telt de beleggingen die
     buiten de grenzen voor vraagprijs en BAR vielen (plaatshouders; eigen grenzen: `beleggingswaarde_min_vraagprijs`,
     `beleggingswaarde_min_bar_pct`, `beleggingswaarde_max_bar_pct`).
   - meetlatten (`indicatie.meetlat`): de BAG-m² (wonen + inpandige berging; WOZ, buurtmodel, buren) en de
     woonoppervlakte van een advertentie (alleen wonen, meetinstructie; Funda-€/m², referenties, buurtprijs, de
     m²-curve) zijn twee meetlatten. Beide heten NEN 2580; geen van beide is een meetrapport. Elke basis rekent op die van haarzelf
     (antwoordveld `m2_meetlat`); een m² op de andere gaat om met de gemeten verhouding (`aannames_gebruikt.m2_advertentie_per_bag`:
     waarde en bron). `plan.extra_m2` is NEN 2580, als een
     plattegrond. Een verschil tot `m2_verschil_pct` is dezelfde woning, geen extra m². Groter (`meetlat.verschil`
     met de verklaring): onbekend welke klopt: dan staat er ook `volgens_funda_m2`; noem beide en wijs op de plattegrond.
     Is er een meetrapport gelezen (`meetrapport`, `oppervlakte_bron` meetrapport, `meetlat.gemeten_in`): dan komen
     beide m² gemeten uit dat rapport (BAG-meetlat = GO wonen + overig, advertentie = GO wonen), niet omgerekend, en
     zegt `meetrapport.verschil` hoe BAG en advertentie ervan afwijken. Bij een verkoop van het hele pand telt een
     rapport alleen als GO wonen + overig klopt met de BAG van alle adressen samen (binnen de meettolerantie van de
     BAG per adres); anders zegt `let_op` waarom niet (bv. het past bij één adres).
   - eigen m² (`woonoppervlakte_m2`): de parameter `m2_meetlat` (niet het antwoordveld) zegt op welke meetlat ze staan (`advertentie`: zoals een makelaar
     meet, `bag`: wonen + inpandige berging, `meetrapport`: GO wonen uit een rapport). Niet gezegd: advertentie, en
     `indicatie.meetlat.opgegeven_op` zegt "(niet gezegd)". Weet je de meetlat niet, vraag het of noem die aanname.
   Welke waarde voor elk cijfer gebruikt is en waar het vandaan komt: `aannames_gebruikt`. Eigen cijfers van de
   gebruiker gaan voor (`mijn_aannames`). De andere `methodes` zijn controles (`t_o_v_buurtmodel_pct`).
3. Status geen `ok`: noem geen waarde. Vraag wat ontbreekt: m², een Funda-link of de WOZ.
4. Waarde na een verbouwing (opknappen, optoppen): `plan` met wat de gebruiker noemt, bv. `staat` gerenoveerd, bij
   een opbouw ook `extra_m2` (woon-m² NEN 2580 van de gebruiker of een tekening; niet het dak uit `dak_bekijken`:
   dat is het dak van het hele pand, geen woon-m², en bij meer `eenheden_in_pand` van het hele gebouw; nooit
   "even groot als nu"). Noem midden (laag–hoog) met de stappen.

## Wat het buurtmodel doet (Waarderingskamer-eisen)

- **25+ vergelijkingen:** de WOZ-waarden van de woningen eromheen (WOZ-loket), dichtbij telt zwaarder.
  `voldoet_aan_25` false: zeg dat er in de buurt niet meer bruikbare woningen zijn, behalve bij `afgekapt` in het
  buurtmodel: dan is de BAG-lezing begrensd, zijn de buren niet zeker de dichtstbijzijnde en kunnen er meer zijn.
- **Naar nu:** elke WOZ-waarde gaat met de CBS-prijsindex van de regio naar het nieuwste kwartaal.
- **Kenmerken:** m², type (grondgebonden of appartement), kavel en bouwjaar-tijdvak. Wat niet meedoet staat in
  `kenmerken_in_model` en `weggelaten`.
- **Kadastrale objecten:** `kadastrale_objecten` per vergelijking telt wat de WOZ-waarde omvat. Een appartement
  met meer objecten dan de grens (`waarde_buurt_max_kadastrale_objecten`, of het eigen aantal van deze woning als dat
  hoger is; zie `keuzes`), bv. ook een parkeerplaats of berging, valt weg: te hoog per m²
  (`weggelaten_per_reden.meer_kadastrale_objecten`).
- **Eén complex:** `aantal_panden` telt de BAG-panden van de vergelijkingen. Liggen ze in weinig panden, dan zegt een
  kleine spreiding niets: de bandbreedte is ruimer (`waarde_band_max_panden`, zie `keuzes`) en onze lezing
  `waarde_betrouwbaarheid` zegt waar die zwak wordt.
- **Robuust:** meer m² of een grotere kavel geeft nooit een lagere waarde. Staat er `robuust`, dan is een effect
  begrensd; noem dat kort.
- **Afronding:** zoals een WOZ-waarde (€1.000 tot €250.000, €5.000 tot €1 mln, €10.000 daarboven).

Dus niet in het buurtmodel: staat, afwerking, energielabel, ligging in de straat (hoek, uitzicht, drukke weg),
erfpacht. Label en staat komen in de marktwaarde via de stappen hierboven. Vraag daarnaar als het verschil maakt. Pas de waarde zelf niet aan zonder gegevens van de klant.

**Buiten het bereik van de buurt** (`buiten_bereik`): villa tussen rijtjes, woonboerderij of groot erf in het
buitengebied, monument, heel klein appartement. Dan extrapoleert het model en is de bandbreedte ruimer gemaakt
(minstens ± `waarde_band_buiten_bereik_pct`, zie `keuzes`). Hoe vast de waarde dan staat, zegt onze lezing
`waarde_betrouwbaarheid`; noem hoe ver de vergelijkingen liggen (`afstand_m`). Welk kenmerk erbuiten valt en
hoeveel het de waarde verschuift staat in `buiten_bereik_kenmerken` (`kenmerk`, `eigen_m2`, `bereik_m2`, `effect_pct`):
een kleine kavel naast grotere tuinen verschuift vaak maar een paar procent, een groot erf veel. Woonboot of woonwagen: niet
vergelijken met woningen op het land.

**Referenties uit een andere wijk of plaats.** Het gemiddelde €/m² van de verkochte panden
(`gem_prijs_per_m2_recent_verkocht`, met `gem_prijs_per_m2_op_basis_van`) telt alleen die in dezelfde wijk (anders
dezelfde plaats) en van hetzelfde type als dat bekend is; `verkocht_niet_in_gemiddelde` telt de rest per reden. Rijen met `zelfde_wijk` false liggen in een andere wijk:
andere prijzen. `zelfde_wijk` null met `wijk_straten_onvolledig`: de stratenlijst van de wijk is niet compleet, dus onbekend; die rij blijft staan. Een woning uit de wijk zoeken kan met `site_zoeken` (`site: "funda"`, filter `wijk_van_adres`).
In `waarde_schatten` zijn plaats, wijk, type en de grootte (`waarde_max_m2_factor`) standaarden (`waarde_referenties_zelfde_*`, zie `keuzes`); de gebruiker kan ze met `mijn_aannames` ruimer zetten.

## Zo presenteer je het (kort)

**[Adres]: €[midden]** (bandbreedte €[laag] – €[hoog])
- Zo berekend: de `stappen` met bedrag en bron
- Buurtmodel: [n] woningen in de buurt, [kenmerken]
- Spreiding: COD [x]%; onze lezing is het blok `waarde_betrouwbaarheid` in `interpretaties` (sterk, redelijk, zwak,
  onbekend): noem het oordeel en waar het op rust
- 3 beste vergelijkingen in een tabel: adres, m², bouwjaar, waarde nu, correcties, gecorrigeerd
- Wat-als: +30 m² → €[x]
- Controle: eigen WOZ naar nu [±%], Funda [±%] (alleen als die er zijn)

Bronnen met link onderaan. Indicatie uit openbare cijfers, geen taxatie.

## WOZ-check of bezwaar

- Staat de woning in de BAG nog als in aanbouw (`woz_geindexeerd.in_aanbouw`, `bag_status`), dan is de eigen WOZ
  mogelijk die van de woning in aanbouw: `woz_t_o_v_model` is dan niet_vergelijkbaar. Gebruik hem niet als bewijs.
- Eigen WOZ (naar nu) naast het buurtmodel: `t_o_v_buurtmodel_pct` is het verschil, `woz_t_o_v_model` in
  `interpretaties` onze lezing (`woz_veel_hoger` pas vanaf de drempel in de leesregel; daaronder
  `geen_grote_afwijking`, geen oordeel dat de WOZ klopt). Of de WOZ te hoog is, beslist de gebruiker. Noem de 3
  vergelijkingen die het sterkst lager uitkomen.
- `woz_ontwikkeling`: onze lezing is het blok `woz_ontwikkeling` in `interpretaties` (loopt_voor, volgt_de_buurt,
  blijft_achter, onbekend). Loopt deze woning voor op de buurt, dan moet de gemeente dat kunnen uitleggen
  (verbouwing, ander kenmerk).
- Bezwaar kan tot 6 weken na de datum van de WOZ-beschikking. De gemeente moet haar waarde onderbouwen met
  vergelijkbare verkopen. Vraag het taxatieverslag op (gratis).
- Check de kenmerken bij de gemeente: m², bouwjaar, kavel. Een fout daarin is de meest voorkomende oorzaak.

## Vraagprijs reëel?

`vraagprijs_t_o_v_midden_pct` met Funda-link. Staat `hele_pand_woningen` er, dan ontbreekt die %: de waarde
rekent de woningen als één woning (`vraagprijs_let_op`). `prijs_t_o_v_waarde` geeft die % per meetlat (BAG, advertentie,
opgegeven, meetrapport) met m², waarde en `waarom`; de maat is die met `model` (de m² waarop de waarde is gemaakt),
noem de andere ernaast en nooit als de maat. Of het telt als de meetlatten verschillen, zegt de lezing. Onze lezing is het blok `vraagprijs_t_o_v_waarde` in `interpretaties`
(onder, binnen of boven de bandbreedte); `referenties` zegt hoeveel verkochte referenties er dichtbij zijn. Een
vraagprijs is geen verkoopprijs. Ligt hij buiten de bandbreedte: zoek de reden (staat, afwerking, erfpacht, fundering
via `pand_opzoeken`). Of dat duur of goedkoop is, beslist de gebruiker.

## Klopt iets niet?

Zegt de gebruiker dat iets fout is (of juist goed): vraag of je het aan het team mag doorgeven, dan
`feedback_geven`, kort: per fout de tool met invoer en het foute stuk uitvoer, niet het gesprek. Kwam het door een aanwijzing hier:
`skill: vastgoed-waardebepaling` en de zin uit deze skill.
