---
name: vastgoed-huurpunten
description: Berekent de huurpunten (woningwaarderingsstelsel, WWS) van een Nederlandse huurwoning, het segment (sociaal, middenhuur, vrije sector) en de maximale huur, en zoekt de goedkoopste route naar 187 punten (vrije sector). Gebruik bij "hoeveel punten", "maximale huur", "huurpunten", "WWS", "kan ik vrije sector vragen", "naar 187", "middenhuur", "energielabel verbeteren voor huur" of een Funda-link van een woning die verhuurd gaat worden.
---

# Huurpunten (WWS)

De vraag achter de vraag: **waar zit deze woning nu, kan hij makkelijk naar 187 punten (vrije huur), en zo niet,
wat is dan de maximale huur?** Beantwoord altijd alle drie.

**Feiten uit de tools, kennis uit deze skill.** Staat iets er niet: zeg "onbekend" of vraag het, verzin niets. Ook geen details die geen tool noemt (wijk, "verhuurd", "rapport", "ligt hoger"). Een conclusie mag, met waar die op rust.

## Werkwijze

1. `huurpunten_berekenen` met de Funda-link (dan gaat alles vanzelf) of het adres.
   - Status `kamers_nodig`: lees de kamers af met `advertentie_fotos` (`soort: "plattegrond"`), of vraag de klant per ruimte: naam, soort, m²,
     aanrecht (cm), sanitair, inbouwapparatuur. Roep opnieuw aan met `ruimten`.
   - **Nooit kamers, m² of voorzieningen verzinnen.** Geen plattegrond en geen gegevens = geen puntentelling.
2. Onder 187 punten geeft de tool `naar_meer_punten`: elke maatregel doorgerekend op deze woning (op punten
   gesorteerd, met `kosten_eur`), plus scenario's (zonder verbouwing / met verbouwing / met verduurzaming). Elk
   scenario is de goedkoopste combinatie die het doel haalt, met `kosten_eur`, `huur_erbij_per_maand` en
   `terugverdientijd_jaren`; `goedkoopst` is de goedkoopste van allemaal. Gebruik die getallen, reken niet zelf.
   - De kosten staan in `aannames_gebruikt` (`huurpunten_kosten_…`): onze grove standaard (geen offerte), of wat de
     gebruiker zelf zette met `mijn_aannames` (`rekenmodel`), ook per pand.
   - Een labelstap kost per woning heel verschillend (soms alleen glas of zonnepanelen, soms de hele schil). Zit
     het label in de goedkoopste route: reken met `verduurzaming_doorrekenen` na wat dat label hier echt kost.
   - Vanaf 187 punten geldt geen maximale huur; `huur_erbij_per_maand` is dan het verschil in de puntentabel, de
     markthuur kan hoger liggen. Zeg dat erbij.
   `interpretaties` is onze lezing: `wws_segmentmarge` (hoe ver de punten van een segmentgrens liggen; de
   waarschuwingen zeggen wat ze kan verschuiven, zoals de WOZ of een verlopend label) en `wws_invoer` (waar de punten
   op rusten). Noem het oordeel met de schaal die erbij staat; het is geen besluit. `units_doorrekenen` geeft de
   segmentmarge kort per unit (schaal en regel één keer in `leesregels`).
3. Wil de klant een eigen mix: neem `ruimten_gebruikt`, pas alleen dat aan (of `energielabel`) en reken opnieuw.
   Ander doel, bijvoorbeeld 144 voor middenhuur: `doel_punten`.
4. Belegging: geef de punten door als `wws_punten` in `aannames` van `financiering_berekenen`.

## Waar de punten vandaan komen

Hoe goed de huurder het heeft: oppervlakte, **energielabel**, **WOZ-waarde**, keuken (**aanrechtlengte**,
inbouwapparatuur zoals **oven**, kookplaat, vaatwasser), sanitair, verwarming, **buitenruimte** en berging.

## Hefbomen (van groot naar klein)

- **Energielabel: vaak de grootste stap.** Officiële tabel (zelfstandige woning ≥ 40 m², eengezins / meergezins):
  A 41/37 · B 34/30 · C 22/15 · D 14/11 · E −4 · F −9 · G −15.
  Van E/F/G naar D is al +15 tot +29 punten (≥ 40 m²; de winst per stap staat in `naar_meer_punten`). C naar B levert ook veel op (+12/+15).
  - Monument: vanaf E 0 punten in plaats van negatief. De tool ziet rijksmonumenten, rijksbeschermde gezichten,
    gemeentelijke en provinciale monumenten. Een "nee" uit een onvolledig of niet gelezen register staat bij de aannames, met de reden.
    Dan is `monumenten` "onbekend" (`monumenten_onbekend` zegt waarom) en `monumenten_gerekend` waar de punten op rusten: zeg "onbekend", nooit "geen monument".
  - Een label dat na de peildatum is geregistreerd, kan meetellen als het vóór de uitspraak van de Huurcommissie op
    EP-Online staat.
  - Hoe verhuurders het doen: echte maatregelen (dak-, vloer- of spouwisolatie, HR++-glas, warmtepomp of
    zonnepanelen) en daarna een nieuw label laten maken door een EP-adviseur. Raad nooit aan om een label "net over
    de grens" af te ronden: het FD vond zulke labels, en de Woonbond noemt dat fraude.
  - [Bron: Rijksoverheid](https://www.rijksoverheid.nl/documenten/vraag-en-antwoord/woning-huren/welke-invloed-heeft-het-energielabel-op-de-huurpunten-van-mijn-woning)
- **Keuken:** langer aanrecht en inbouwapparatuur (oven, kookplaat, vaatwasser). Extra's tellen maximaal zoveel als het
  aanrecht zelf.
- **Buitenruimte** (max. 15 punten), berging of zolder ombouwen, sanitair.
- **WOZ-cap:** vanaf 187 punten telt de WOZ maximaal 33%. Valt het totaal daardoor onder 187, dan blijft het 186.
  Je komt er dus alleen met punten van buiten de WOZ. Leg dat altijd uit als de WOZ veel punten geeft.
- **Vanaf 1-1-2027** (Stb. 2026, 267): huurtabel 2027, geen aftrek meer zonder buitenruimte, bad met aparte douche
  telt als bad plus douche, minimum-WOZ, kleine rijksmonumenten en de WOZ-prijsopslag. De tool rekent dit mee bij
  een peildatum in 2027 (`woz_prijsopslag`: de woning blijft gereguleerd). De WOZ-delers van 2027 zijn nog niet
  gepubliceerd: de WOZ-punten zijn dan voorlopig; neem de melding over. Huurcontract dat vóór 2027 ingaat: regels van
  2026. Lopend contract: alleen de jaarlijkse huurverhoging, niet ineens naar het nieuwe maximum.
- **EPV (energieprestatievergoeding):** `energieprestatievergoeding_max` is het wettelijke maximum per maand
  bovenop de huur, per klasse (Basis, Hoogwaardig), en vóór 2027 ook `vanaf_2027`. Vanaf 1-1-2027 daalt het fors
  (einde saldering), ook voor lopende afspraken. Of de woning aan de eisen van een klasse voldoet, toetst de tool
  niet: dat bepaalt een gecertificeerd bedrijf. Noem dat. Heeft het geregistreerde label warmtebehoefte en
  compactheid, dan staat er `warmtebehoefte_toets`: alleen die ene eis, per klasse (`voldoet`). Voldoet die niet, dan
  past de klasse niet; voldoet die wel, dan zijn energiegebruik en opgewekte stroom nog open. Zet `energieprestatievergoeding=true` alleen als er al een
  EPV geldt (het telt mee in de punten); dan komt ook `oude_afspraak_per_m2` mee, voor afspraken van vóór oktober 2023.
- **Bewijs bewaren:** bouwjaar, oppervlakte, label en de punten buiten de WOZ moet de verhuurder met stukken kunnen
  aantonen (meetrapport, EP-Online, facturen). Zeg dat erbij bij een krappe 187.

## Segmenten

- t/m 143 punten: sociaal, met een maximale huur.
- 144-186: middenhuur, met een maximale huur, ook bij een nieuw contract.
- vanaf 187: vrije sector, geen wettelijk maximum.
- Onzelfstandig (kamer): altijd een maximale huur volgens de kamertabel, ook boven 186 punten; geen vrije sector en
  geen standaardroute naar 187 (regel huurrecht.huurprijs.vrije_sector_alleen_zelfstandig in `regels`).

De maximale huur haal je uit de tool. Noem nooit zelf een bedrag per punt.

## Splitsen / ontwikkelen (meerdere units): `units_doorrekenen`

Met het adres van het pand en per unit de ruimten (afgelezen van de plattegrond; laat de klant de m² bevestigen, AI
leest m² niet betrouwbaar), energielabel, (verwachte) WOZ en bij vrije sector de beoogde huur. Toon per unit punten,
segment en (max.) huur in een korte tabel, dan het totaal. Eindwaarde alleen met een BAR of kapitalisatiefactor van de
klant. Vraag wat in `nodig_van_klant` staat; verzin niets. Status `gedeeltelijk`: de berekening van een unit lukte
niet (`melding` bij die unit); Heeft een unit geen huur (`huur_per_jaar_zonder`), dan is de jaarhuur onbekend (`huur_per_jaar` leeg), staat de som van de andere apart (`huur_per_jaar_deelsom`, `huur_per_jaar_uitleg`) en is er geen eindwaarde; reken daar niet mee als jaarhuur. Een unit zonder punten (`huur_uitleg`): of de opgegeven huur aan een maximum vastzit is
onbekend, dus telt die huur niet mee in de jaarhuur en de eindwaarde; noem dat en vraag wat er voor de punten ontbreekt. Status `woz_nodig` (bij de unit en bovenaan): zonder WOZ zijn
de punten een ondergrens (`punten_zonder_woz`), segment en maximale huur onbekend (`per_segment` "onbekend (WOZ
nodig)"), de opgegeven huur telt niet mee; noem geen segment of maximum en vraag de WOZ. Of splitsen mag: `splitsing_checken` (zie de skill
`vastgoed-splitsen-uitbouwen`).

Woningtype (eengezins/meergezins): wat de klant opgeeft, anders wat de advertentie zegt (een bovenwoning is een
appartement), anders een schatting uit de BAG: het aantal woningen in het pand, zonder winkel- of bergingsadressen
(een huis met een eigen winkelruimte blijft een huis). De `aannames` zeggen welke bron besliste. Staat er een
controlezin bij (een paar woningen in één pand kan ook een rij huizen of een twee-onder-een-kap zijn), vraag het na.

## Zo presenteer je het (kort)

**[Adres]**: [punten] punten · [segment] · max. huur €[x]/mnd
- Naar 187 (of 144): [tekort] punten. Goedkoopste route: [stappen] (± €[kosten_eur], +€[huur_erbij_per_maand]/mnd,
  ± [terugverdientijd_jaren] jaar). Of: "niet haalbaar zonder grote
  verbouwing".
- Grootste hefboom: [bv. label E → C = +26 punten].
- Te checken: [max 2 punten uit `te_controleren`, bv. inbouwapparatuur, label].

Kamers van een Funda-plattegrond: de m² zijn indicatief en onder een schuine kap telt vloer lager dan 1,5 m niet
mee. Zeg "ca." en nooit "minstens" of "ligt hoger": noem wat het totaal kan verhogen (keuken, sanitair) én verlagen
(lage zolder, kleinere m²). `huurpunten_berekenen` kent de hoogte niet: vraag bij een zolder naar de hoogte. De
`huurpunten` van een 3D-plattegrond (`plattegrond_wijzigen`) meten elke kamer al op 1,50 m hoogte met de hoogtes van
het plan; een kamer te laag of te smal voor een vertrek telt als overige ruimte. `meting` zegt per kamer wat dat
veranderde: vraag daar niet naar de hoogte. Ook `huurpunten_berekenen` met een Funda-plattegrond kan `meting` geven:
een meter in een vertrek of overige ruimte haalt een meterkast van de m² af (Huurcommissie, regel in `regels`).
"niet getoetst" betekent dat de tekening geen meter toont: onbekend of die m² eraf gaan, noem het nooit als afgetrokken.

Indicatief: geen meting volgens de meetinstructie, geen rechten aan te ontlenen. Bronnen met link onderaan.

## Klopt iets niet?

Zegt de gebruiker dat iets fout is (of juist goed): vraag of je het aan het team mag doorgeven, dan
`feedback_geven`, kort: per fout de tool met invoer en het foute stuk uitvoer, niet het gesprek. Kwam het door een aanwijzing hier:
`skill: vastgoed-huurpunten` en de zin uit deze skill.
