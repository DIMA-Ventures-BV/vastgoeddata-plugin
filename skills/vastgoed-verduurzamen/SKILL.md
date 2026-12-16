---
name: vastgoed-verduurzamen
description: 'Rekent verduurzaming van een Nederlandse woning door vanaf de plattegrond: warmteverlies van gevel, dak, vloer, ramen en ventilatie, dan per maatregel (spouwmuur, gevel, dak, vloer, HR++/triple glas, kierdichting, HR-ketel, hybride of volledige warmtepomp, zonnepanelen) de besparing in m³ gas en euro, kosten, ISDE-subsidie, terugverdientijd en het energielabel daarna, geijkt aan het echte gasverbruik. Gebruik bij "verduurzamen", "isoleren", "huurwoning verduurzamen", "SVOH", "meer huurpunten door een beter label", "energielabel verbeteren", "van label E naar B", "wat levert spouwmuurisolatie op", "warmtepomp", "hoeveel gas bespaar ik", "is deze woning goed geïsoleerd" of een Funda-link met de vraag wat verduurzamen kost en oplevert.'
---

# Verduurzamen doorrekenen

Doel: per woning laten zien welke maatregel het meeste oplevert per euro, wat het label daarna wordt, en hoe zeker
dat is. Kort en eerlijk: geen schijnprecisie.

**Feiten uit de tools, kennis uit deze skill.** Staat iets er niet: zeg "onbekend" of vraag het, verzin niets. Ook geen details die geen tool noemt (wijk, "verhuurd", "rapport", "ligt hoger"). Een conclusie mag, met waar die op rust.

## Werkwijze

1. **`verduurzaming_doorrekenen`** met de Funda-link (beste) of het adres. De tool haalt zelf op:
   - **Interactieve plattegrond:** buitenmuren (met en zonder ramen), ramen (m² en aantal), buitendeuren en inhoud
     per verdieping. Ramen in binnenmuren tellen niet mee.
   - **3DBAG (huizen):** buitenmuur-m², gedeelde muur met de buren (geen warmteverlies), dak en grondvlak. Dat is
     de situatieschets: tussenwoning, hoek of vrijstaand volgt uit de gedeelde muren.
   - **Funda-kenmerken:** isolatie, glas, verwarming, cv-ketel (bouwjaar), ventilatie, soort dak, inhoud, woonlaag.
   - **BAG:** bouwjaar, gebruiksoppervlakte, aantal adressen in het pand. **EP-Online:** label en EP2.
     Woningtype: de klant, anders de advertentie, anders een schatting uit de BAG: meer woningen in het pand
     (winkel- en bergingsadressen tellen niet) = appartement, tenzij 3DBAG geen gedeelde muur ziet en het er
     hooguit 3 zijn (bv. een boerderij). De `aannames` zeggen welke bron besliste; staat er een zin over het
     woningtype in `te_controleren`, vraag het na.
   - **Groot pand, kleine woning** (woonboerderij met stal, woning met bedrijfsdeel): de 3DBAG-maten worden dan niet
     gebruikt en de tool vraagt de m² van gevel, dak en vloer.
   - **CBS:** het gemeten gasverbruik van vergelijkbare woningen (type, m², bouwjaar), als controle.
2. **Status `gegevens_nodig`:** stel de `vragen` in één bericht, kort en zonder veldnamen. Typisch:
   - Gevel: lege spouw, gevulde spouw, massief of geïsoleerd? (Funda's "spouwmuur" zegt niet of hij gevuld is.)
   - Glas, dak en vloer als Funda ze niet noemt. **Niet genoemd is onbekend, niet ongeïsoleerd.**
   - Appartement: ligt het onder het dak, op de begane grond? Grenst de muur zonder ramen aan de buren of een
     trappenhuis?
   - Ramen: geen interactieve plattegrond? Bekijk `advertentie_fotos` (ook `soort: "plattegrond"`), tel de ramen, stel een m² voor
     en laat de klant bevestigen. Nooit zelf vastzetten.
   - Weet de klant het niet: bied `onbekend_volgens_bouwjaar=true` aan ("ik reken met de standaardwaarden voor het
     bouwjaar, zoals een energieadviseur dat ook doet bij onbekend"). Alleen met een ja van de klant.
3. **Vraag altijd het gasverbruik van de jaarafrekening** (`gasverbruik_m3_per_jaar`) als de klant er woont of het
   kan opvragen. Dat is het beste ijkpunt. Anders rekent de tool met een praktijkfactor en vergelijkt de uitkomst
   met het CBS-verbruik van vergelijkbare woningen (`ijking.vergelijk_cbs`; buiten P10-P90 staat er een `let_op`). Is het een huis
   waarvan de vorm onbekend is, dan staan de huisvormen met CBS-cijfers samen (meestal alle vier; `ijking.cbs_bereik.per_vorm` noemt ze;
   laagste P10 tot hoogste P90, mediaan per vorm):
   een ruimer bereik, geen gekozen vorm. Weet de gebruiker de vorm, geef dan `woningtype` mee.
4. **Verhuur of belegging:** `eigenaar_bewoner=false` (geen ISDE). Dan geeft de tool `svoh_subsidie_eur` (SVOH)
   en de WWS-energiepunten: `huidig.energiepunten_wws` en per maatregel en pakket `energiepunten_erbij`, met
   `max_huur_erbij_eur_per_maand`: wat die punten aan maximale huur toevoegen (nieuw contract, huurprijstabel uit
   `max_huur_erbij`). Een getal als de klant de WWS-punten van nu geeft (`wws_punten`, in `aannames`), anders een
   van-tot; `naar_vrije_sector`: daarna boven de middenhuurgrens, geen maximum. WOZ-cap en huurprijsopslag zitten er
   niet in. Verder
   `huurverhoging_na_verbetering_eur_per_maand` (zittende huurder, rekenmethode Huurcommissie; wat er niet in zit staat
   in `huurverhoging_zonder`), `label_eis_huur` (het minimumlabel voor huurwoningen met zijn status) en
   `routes_per_label`: per haalbaar label de goedkoopste combinatie (netto). Vraagt de klant "goedkoopst naar label X"
   of "naar N punten": pak de eerste rij die dat haalt; een ander criterium (meeste huur, minste werk) gaat voor, dan
   zelf kiezen uit `per_maatregel`/`pakketten` of doorrekenen met `maatregelen`. Heeft de klant
   offertes: `offertes` per maatregel; die gaan vóór de kengetallen.
5. **Daarna, als het past:**
   - Verhuur: `huurpunten_berekenen` met `energielabel` = het `label_na` van het gekozen pakket (punten en maximale
     huur gaan omhoog met het label).
   - Kopen en verbouwen: kosten van het pakket als post in `opknapper_doorrekenen`.
   - Monument of beschermd gezicht: `pand_opzoeken` met onderdeel `monument` (gevel- en kozijnwerk is dan vaak
     vergunningplichtig).

## Zo presenteer je het

**[Adres]** · label nu [X] (bron) · [m³] m³ gas/jaar (geijkt met [eigen verbruik / CBS]) · grootste lek: [bouwdeel]

| Maatregel | Kosten | Subsidie | Bespaart/jaar | Terug in | Label |
|---|---|---|---|---|---|
| (gesorteerd op terugverdientijd, max 6 regels) |

Verhuur: zet `energiepunten_erbij` en `max_huur_erbij_eur_per_maand` in de tabel; de besparing is van de huurder.

**Pakket isoleren:** €[netto] → €[x]/jaar, label [Y]. **+ hybride warmtepomp:** …
- Trias energetica (eerst de schil: dak, spouw, vloer, glas, kieren, dan de installatie) is een vuistregel: noem
  hem als achtergrond, de volgorde kiest de gebruiker.
- Noem `aannames` en `te_controleren` in max 3 punten, en de `let_op`.
- Bronnen met link onderaan (uit `bronnen` en `kengetallen.bronnen`).

## Kanttekeningen (altijd kort meegeven waar ze gelden)

- **Indicatie, geen energielabel.** Dit is een rekenmodel (warmteverlies × graaddagen), geen NTA 8800-berekening.
  Een label registreren kan alleen een gecertificeerd energieadviseur na een opname. Het `label_na` is een
  richting, geen belofte. Grenzen: A++++ ≤ 0, A+++ ≤ 50, A++ ≤ 75, A+ ≤ 105, A ≤ 160, B ≤ 190, C ≤ 250,
  D ≤ 290, E ≤ 335, F ≤ 380 kWh/m², daarboven G.
- **Theorie overschat bij oude woningen.** Mensen stoken slecht geïsoleerde huizen zuiniger dan de theorie zegt
  (PBL 2024, TNO, Majcen 2013). Daarom rekent de tool met een praktijkfactor, of beter met het eigen gasverbruik.
  Wijkt het model sterk af (`ijking.let_op`): check de m² en de staat van de isolatie.
- **Gevalideerd:** de theorie zit binnen ±12% van de NTA 8800-warmtebehoefte van de RVO-voorbeeldwoningen; de
  besparing per maatregel binnen ±35% van Milieu Centraal (dak ±5%, spouw -12% tot -25%, vloer -17% tot +30%).
- **De spreiding is groot.** Dezelfde maatregel bespaart bij het ene huishouden veel meer dan bij het andere. Noem
  het CBS-bereik (`vergelijkbare_woningen_cbs`, P10-P90) als de klant wil weten waar de woning staat.
- **Kosten zijn kengetallen** (bron per maatregel) tenzij de klant een offerte heeft. Vraag bij een echt plan
  altijd 2-3 offertes.
- **ISDE** alleen voor eigenaar-bewoners (verhuurders, particulier of zakelijk, niet), met minimale m², eisen aan
  Rc/U-waarde en een erkend bedrijf.
  Twee of meer isolatiemaatregelen binnen 24 maanden = dubbel bedrag per m². Warmtepomp: bedrag hangt af van de
  meldcode. Laat de klant de voorwaarden bij RVO checken.
- **SVOH** (verhuurders): de voorwaarden staan in `let_op`, de aanname in `aannames_gebruikt.svoh`. Leeg de woning
  of is het budget op: reken met `kosten_eur` in plaats van `netto_kosten_eur`.
  Wanneer aanvragen (vooraf met offertes of achteraf met facturen) staat in `let_op`. Een verhuurd appartement met
  een VvE: de VvE kan voor het gebouw SVVE aanvragen (vóór de uitvoering); de voorwaarden staan in `let_op`, de tool
  rekent dat bedrag niet uit.
- **Regels (label, ISDE, warmtepomp):** het artikel per regel staat in `regels`; wat de meeste delen (bron,
  nagekeken, status, beoordeling, zekerheid) staat één keer in `regels_gedeeld`. Een regel met een eigen waarde
  (ook `null`) gaat daarvoor.
- **Verhuur: wat een beter label oplevert** (de voorwaarden van punten en SVOH staan in `let_op`).
  - Een label uit 2015-2020 zonder energie-index telt niet voor de punten.
  - Nieuwe huurder of zittende huurder: bij een nieuw contract tellen de punten (maximale huur); bij een zittende
    huurder de huurverhoging na verbetering (art. 7:255 BW). Die is een plafond: de huurder of verhuurder kan het
    binnen 3 maanden na afronding aan de Huurcommissie voorleggen, en onderhoud of vervanging telt niet mee.
  - `label_eis_huur.status` `ontwerp`: noem het als voorstel, niet als plicht; welke rij dat label haalt, zie je aan
    `label_na`. Telt de regel, dan staat er een `uitkomst` en per rij `haalt_label_eis`. Het startjaar van de werkzaamheden
    (rente) staat in `keuzes`.
  - `label_eis_huur.uitzondering`: een monument (rijks, provinciaal, gemeentelijk) valt volgens het ontwerp buiten de
    eis, een beschermd stadsgezicht niet; bij een appartement geldt de eis niet als de VvE moet besluiten en de
    verhuurder een redelijk voorstel steunt of zelf inbrengt. De eis geldt voor de hele woning, ook bij kamerverhuur.
    Neem `let_op` over; zolang het ontwerp is, is het geen plicht en ook geen zekere vrijstelling.
  - Monument verhuurd: SVOH geeft voor glas het monumentenbedrag (regel `energie.svoh.monumentenglas` in `regels`).
  - Renovatie van tien of meer woningen in één gebouw met zittende huurders: het voorstel geldt als redelijk als 70%
    instemt (art. 7:220 lid 3 BW); wie niet instemt, kan binnen acht weken naar de rechter.
  - Zeer zuinige woning (nul-op-de-meter of bijna): die kan in aanmerking komen voor een EPV bovenop de huur; of
    hij voldoet, bepaalt een gecertificeerd bedrijf. Het maximum, ook dat van 2027 (fors lager), staat in
    `huurpunten_berekenen` › `energieprestatievergoeding_max`.
  - Waarde: [Kadaster/CBS (2026)](https://www.kadaster.nl/-/invloed-van-energielabel-op-huizenprijs-4-conclusies)
    vindt ±2-3% prijsverschil per labelstap; in de vrije huursector vond
    [Colliers (2023)](https://nos.nl/l/2466756) geen hogere huur voor een beter label. Onderzoek over veel woningen,
    geen belofte voor dit pand.
- **Appartement in appartementsrechten:** gevel, dak, kozijnen en vaak de verwarming zijn van de VvE. Isoleren gaat
  via een VvE-besluit (en het meerjarenonderhoudsplan). Eén eigenaar van het hele pand: die beslist zelf.
- **Spouwmuurisolatie:** alleen bij een droge, schone spouw van minstens ±5 cm. Laat dat eerst inspecteren.
- **Vloerisolatie:** vraagt een kruipruimte van minstens ±35 cm. De tool rekent met een vloer boven een
  kruipruimte; bij een betonvloer op zand, een kelder of een vloer boven een onverwarmde ruimte of doorgang wijkt
  het af: noem dat.
- **Kengetallen zijn landelijk gemiddeld** (graaddagen De Bilt, zonopbrengst, kosten). Zonder eigen gasverbruik ligt
  het verbruik in Noord- en Oost-Nederland iets hoger en aan de kust iets lager.
- **Na isoleren goed ventileren:** een luchtdichter huis zonder ventilatie geeft vocht en schimmel.
- **Volledige warmtepomp** werkt pas goed bij lage temperatuur. `interpretaties` › `warmtepomp_schil` is onze lezing
  van dak, gevel en glas daarvoor, met de grenzen in `uitleg`; de `let_op` op de rij warmtepomp zegt alleen dat de
  berekening de lagere SCOP gebruikte (`scop`). De gasaansluiting eruit scheelt ook vastrecht.
- **Zonnepanelen:** de salderingsregeling stopt op 1 januari 2027. Teruggeleverde stroom levert daarna weinig op;
  de tool rekent 30% eigen gebruik. Meer eigen gebruik (warmtepomp, laadpaal, thuisbatterij) maakt het gunstiger.
- **Stadswarmte:** de besparing staat in GJ. Euro's alleen met de prijs van de leverancier (`warmteprijs_per_gj`);
  het ACM-maximum in `let_op` is een bovengrens, geen prijs.
- **Asbest:** woningen van vóór 1994 kunnen asbest hebben (dakbeschot, kit, vloerplaten). Laat dat checken voor
  het slopen of boren.
- **Energieprijzen:** standaard de rekenprijzen van Milieu Centraal voor 2026-2040 (gas €1,37/m³, stroom
  €0,21/kWh). Nieuwe contracten liggen nu hoger: geef `gasprijs_per_m3`/`stroomprijs_per_kwh` (in `aannames`) als de klant die kent.
- **Eigen parameters:** noemt de klant vaste waarden ("onthoud mijn gasprijs", "ik verhuur altijd", "mijn aannemer
  rekent €24 per m² spouwmuur", "mijn panelen zijn 450 Wp"): vraag "Zal ik dit onthouden?" (bij "onthoud" niet nodig),
  dan `mijn_aannames`. Ze gelden daarna voor
  elke berekening van deze klant; een offerte of een waarde in de vraag gaat altijd voor. Wat gebruikt is, staat in
  `kanttekening`.
- **Eigen rekenmodel:** een energieadviseur of installateur kan ook de kengetallen zelf aanpassen (graaddagen,
  rendement van de ketel, SCOP van de warmtepomp, Rc per staat, U-waarde per soort glas, luchtwisselingen,
  praktijkfactor): eenmalig met `rekenmodel` (naam en waarde) of vast met `mijn_aannames`. Het antwoord noemt dan
  welk kengetal is aangepast (`kengetallen.aangepast` en de `kanttekening`): zeg dat erbij, want de uitkomst wijkt
  af van het standaardmodel.
- **Monument of beschermd gezicht:** buitengevelisolatie en nieuwe kozijnen zijn vaak niet of alleen met een
  vergunning mogelijk. Binnenisolatie en voorzetramen wel.

## Nooit

- Geen m², isolatie, glas of ketel verzinnen of een "gangbare" woning aannemen. Ontbreekt het: vragen, of met
  instemming rekenen met de standaardwaarden voor het bouwjaar (dat staat dan in `aannames`).
- Geen besparing zonder de bron van de ijking te noemen.
- Geen label als zeker brengen.

## Klopt iets niet?

Zegt de gebruiker dat iets fout is (of juist goed): vraag of je het aan het team mag doorgeven, dan
`feedback_geven`, kort: per fout de tool met invoer en het foute stuk uitvoer, niet het gesprek. Kwam het door een aanwijzing hier:
`skill: vastgoed-verduurzamen` en de zin uit deze skill.
