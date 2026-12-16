---
name: vastgoed-financiering
description: 'Rekent vastgoedbeleggingen in Nederland door en zoekt wie ze financiert: financiering (rente, LTV, DSCR, ICR, BAR, NAR, cashflow, NPV, IRR, overdrachtsbelasting), actuele rentes per aanbieder, eigen standaardaannames en opknappers (kopen, verbouwen, verkopen of verhuren, maximaal bod). Gebruik bij "reken de financiering door", "wat is het rendement", "kan dit uit", "wat is de rente nu", "wie financiert dit", verhuurhypotheek, bridge, "onthoud mijn aannames", een opknapper of "wat kan ik maximaal bieden".'
---

# Financiering en rendement

**Feiten uit de tools, kennis uit deze skill.** Staat iets er niet: zeg "onbekend" of vraag het, verzin niets. Ook geen details die geen tool noemt (wijk, "verhuurd", "rapport", "ligt hoger"). Een conclusie mag, met waar die op rust.

## Altijd

- Verzin geen bedragen (kosten, verbouwing, huur, waarde): neem ze over van de gebruiker of vraag ze.
- Noem altijd de `kanttekening`: met welke standaardwaarden is gerekend (en welke eigen standaard van de gebruiker).
- Sluit af met de `bronnen` als klikbare links. Indicatief, geen financieringsadvies.
- Kort, ook bij rentes en financiers: 1 zin + max 3 punten, tabellen op verzoek. Ziet een vlag of getal er fout uit: zeg dat (laat het niet
  stilzwijgend weg) en vraag of je het aan het team mag doorgeven (`feedback_geven`).

## Financiering

`financiering_berekenen` met koopprijs, huur, soort (belegging_woning / niet_woning / gemengd met `bedrijfsdeel_pct`)
en, als bekend, de offerterente (`rente_pct`), het eigen geld (`eigen_geld_eur`) of anders LTV/marge.

- Eerst de situatie: soort pand (`objecttype`: zelfstandige woning, appartement, kamerverhuur, zorg, gemengd,
  winkel, kantoor…), rentevaste periode, LTV en bedrag. Weet je het soort pand niet, vraag het: kamerverhuur of
  zorg kost meer en niet elke financier doet het. Geef het energielabel mee als het bekend is (groene korting).
- Feiten, geen winnaar: `financiers` zet alle financiers naast elkaar voor dit pand. Noem hoeveel kan / navragen /
  kan niet; vraagt de gebruiker de details, toon dan een tabel: ✅ kan / ❓ navragen / ❌ kan niet, financier, rente met opslagen (bv. "5,60 + 0,20 onder €1 mln = 5,80%"), max LTV, min
  lening, en kort waarom (wat je moet navragen of waarom niet). De gebruiker kiest zelf. Het is dezelfde toets als
  financier_matchen (aankoop): per financier `max_lening_eur`, en `max_lening` geeft de bandbreedte (laagste en
  hoogste) van wie kan of navragen is. Wat bij elke financier open staat, staat één keer in `open_bij_elke_navragen`
  of `waarom_bij_allen`. De DSCR van een financier wordt alleen getoetst met een aflossing die de gebruiker koos; de looptijd
  staat in de reden (kan onze standaard zijn).
  `tabelrente_pct` staat er alleen als opslagen of kortingen de rente anders maken; de bron en stand die de
  meeste rijen delen staan één keer in `financiers.gedeeld` (een rij met een eigen waarde gaat voor).
- De berekening rekent met de goedkoopste ✅/❓ (`rente_bron` zegt welke); wil de gebruiker een andere, geef
  `financier`. Staat er iets onder `aangenomen` (soort pand, label, koper, huur), vraag dat: het bepaalt wie het doet.
  Bedrijfspand: standaard 5 jaar vast.
- Invoer: "x% eigen geld" → `ltv_pct` = 100 − x (kosten koper komen erbovenop; noem de totale eigen inbreng uit
  het antwoord). `eigen_geld_eur` alleen als de gebruiker een totaalbedrag noemt; notaris, taxatie en makelaar zitten in
  `bijkomende_kosten_pct`, of als bedrag in `bijkomende_kosten_eur` als de gebruiker euro's noemt (tel de posten op); "netto rendement" = NAR. Overdrachtsbelasting hangt af van het jaar van overdracht: vraag
  of geef `leverdatum` en noem de vlag als het tarief volgend jaar anders is.
- Laat DSCR, ICR, eigen inbreng en de stresstest zien en noem de vlaggen.
- `interpretaties` is onze lezing (rentedekking, schuldendienst, rentegevoeligheid, hefboom, renteruimte, ltv_markt,
  offerte_vs_markt, marktdiepte, kostenratio): noem `oordeel` met de schaal en waar het op rust, niet als besluit.
  `ltv_markt` gaat over hoeveel producten van banken en verhuurfinanciers tot die LTV gaan, niet over hun rente;
  bridge, crowdfunding en debtfondsen staan apart in de waarschuwing. Geen huur (0): de dekkingen zijn onbekend. Een eigen norm of LTV-grens van de
  gebruiker (`dscr_norm`, `icr_norm`, `ltv_*`) gaat voor.
- Prognose (`prognose`): noem cashflow jaar 1, eerste jaar met positieve cashflow, NPV en IRR, en de aannames erachter.
- Kosten per post (`vaste_lasten_eur`, `onderhoud_pct`, `beheer_pct`) en eigen aannames (`huurgroei_pct`,
  `waardegroei_pct`, `disconteringsvoet_pct`, `horizon_jaar`) neem je over van de gebruiker, in `aannames` als {naam, waarde}. Vergeet erfpachtcanon
  en VvE-bijdrage niet als die er zijn.
- De standaardpercentages (exploitatiekosten, leegstand, verkooptijd) zijn landelijke gemiddelden. In regio's met
  lage huren of krimp zijn de kosten een groter deel van de huur en duurt verkopen langer: zeg dat, en reken liever
  per post.
- Huurpunten bekend (woning)? Geef ze mee als `wws_punten` (in `aannames`).
- Lening van familie of een achtergestelde lening naast de bank: `tweede_lening_eur` + `tweede_lening_rente_pct`
  in `aannames` (aflossingsvrij). De DSCR blijft die van de bank; noem ook `dscr_incl_tweede_lening`.
- Meerdere huren naast elkaar (puntenhuur, met opslag, vrije sector): `huur_scenarios`. "Wat als de rente
  stijgt/daalt": `rente_gevoeligheid`. Op verzoek als tabel.
- Rendement zoals veel beleggers het simpel rekenen (cashflow + aflossing + waardegroei, gedeeld door eigen geld):
  `rendement_eigen_geld_jaar1_pct`. Rekent iemand zonder aflossing, dan `aflossing` = aflossingsvrij.
- In Claude verschijnt ook een rekenhulp met schuifjes: noem dan alleen de hoofdpunten.

## Eigen parameters van de gebruiker

Elke rekenhulp rekent per gebruiker: wat in de vraag staat > de eigen standaard van de gebruiker > de standaard.
Wil de gebruiker vaste eigen waarden ("onthoud", "reken voortaan met", "mijn bank rekent 2,4% opslag", "ik verhuur
altijd"): `mijn_aannames`. Zonder invoer laat die tool zien wat er nu staat en wat er per onderdeel in te stellen is:

- Financiering: LTV, rentevast, eigen rente (`rente_pct`) of opslag van de eigen bank (`marge_pct`), looptijd,
  aflossing, leegstand, kosten, groei, disconteringsvoet, horizon, en de DSCR-/ICR-norm van de eigen bank.
- Opknapper: onvoorzien, verkooptijd, doelwinst en waarover (`doelwinst_basis`), eigen bridge (rente, % koop, % verbouwing, kosten) en eigen
  bouwprijzen per m².
- Verduurzamen en zon: gas-, stroom- en warmteprijs, terugleververgoeding, eigen gebruik van zonnestroom, vermogen
  per paneel, bewoners, verhuur of eigen bewoning (ISDE), glas in het pakket, eigen prijs per maatregel.
- Splitsen en optoppen: eigen BAR voor de eindwaarde, m² per woning, bruikbaar deel van een extra laag.
- Deals: hoeveel procent onder de geschatte waarde een deal minstens moet zitten, en vanaf hoeveel procent daling een
  prijsverlaging meetelt.
- Herbouwwaarde: eigen bouwkosten per m³.
- De kengetallen in de rekenmodellen zelf (`rekenmodel`: naam en waarde): de stappen van de rente-stresstest, de
  rentestappen van de gevoeligheidstabel, de LTV-grenzen van de eigen bank, de grootte van de stresstest bij een opknapper, en bij verduurzamen en zon de
  graaddagen, het rendement van de ketel, de SCOP van de warmtepomp, Rc- en U-waarden, paneelmaat, bruikbaar deel
  van het dak, systeemverlies, en de drempels bij optoppen. De namen, standaarden en grenzen geeft `mijn_aannames`
  zonder invoer. Voor één berekening kan hetzelfde met `rekenmodel` op de rekentool zelf.

Staat er `voorstel_eigen_standaard` in een antwoord: vraag aan het eind in één zin of de gebruiker dat voortaan als
vaste waarde wil; alleen bij ja `mijn_aannames` met precies `opslaan_met.invoer`. Alles zien en aanpassen kan ook op
de instellingenpagina (link in het antwoord); geef die link als de gebruiker wil kijken of veel wil aanpassen.

Sla geen eenmalige wens op. Noem in het antwoord de `kanttekening`: daar staat wat de standaard was, wat de eigen
standaard van de gebruiker en welk kengetal van het rekenmodel is aangepast. Alles wat wij zelf als getal gekozen
hebben is in te stellen; wat niemand kan kiezen niet: wettelijke tarieven en regels (overdrachtsbelasting,
huurpunten, box 3, ISDE-bedragen) en gemeten gegevens (BAG, WOZ, CBS).

## Rentes

`marktrentes` voor alleen de actuele rentes: eerst de tarieven per aanbieder (`aanbieders`, per soort pand), dan de
ECB-cijfers als achtergrond.

## Wie financiert dit?

`financier_matchen` bij "wie financiert dit", "welke bank/financier", "krijg ik dit gefinancierd", bridge, AltFin.
- Vraag eerst wat de uitkomst bepaalt: privé of BV, hoe oud de BV is en of er winst was, hoeveel panden al in bezit,
  leeg of verhuurd, soort pand, leenbedrag, huur en label. Wat ontbreekt staat in `nodig`.
- Met een adres, vóór het matchen zelf opzoeken in plaats van vragen:
  - woning: `gemeenteregels_zoeken` op opkoopbescherming → geef `opkoopbescherming` mee (in `aannames`); `financier_matchen` zegt
    wie dan afvalt (verhuren mag dan alleen met een vergunning van de gemeente). Is uit de regels niet op te maken
    of dit pand eronder valt: zeg "onbekend" en laat het open;
  - woning met huur: `huurpunten_berekenen`. Ligt de huur boven het WWS-maximum, geef dan de maximale huur als
    `huur_per_jaar`: financiers rekenen met de laagste van contracthuur en wat mag. Geeft de tool `kamers_nodig`: haal de kamers uit
    `advertentie_fotos` (`soort: "plattegrond"`) of vraag ze, en noem de match tot dan voorlopig;
  - energielabel en woonbestemming uit `pand_opzoeken` / `omgevingsplan_opzoeken`.
- Per fase drie groepen, de uitkomst van de gepubliceerde voorwaarden per product: `voldoet` (allemaal gehaald),
  `onbekend` (een voorwaarde niet vast te stellen; welke staat per rij in `onbekend`: navragen) en `voldoet_niet` (met
  `redenen`). `opmerkingen` zijn kosten bij een voorwaarde die wel gehaald wordt (boete bij verkoop). Voldoet is geen
  toezegging: de financier beslist.
- Antwoord kort: wie voldoet (max lening, rente, kosten), bij wie iets onbekend is en wat je moet navragen, en wie niet
  voldoet gegroepeerd per reden op één regel; hooguit 4 onbekende bij naam. Een `voldoet_niet`-rij met
  `afwijzing_hangt_af_van` is geen vast nee: noem de invoer die het nog kan veranderen. Staat er nog iets in
  `nodig_bepalend` (per soort financier), dan is de uitkomst voorlopig: zeg dat. Met bouwkosten: per fase (bridge, daarna herfinanciering).
- Bridge met plan houden: de exit telt pas als een product in de fase herfinanciering voldoet voor het bridgebedrag;
  anders is de bridge `onbekend`, ook als de financier verder voldoet. `looptijd_maanden` geldt dan alleen de bridge.
- Per fase `interpretaties` (financierbaarheid: hoeveel producten voldoen; bij aankoop en herfinanciering alleen banken
  en verhuurfinanciers, de rest staat in de waarschuwing) en per rij kort rentedekking (ICR op de
  bruto huur, `icr_bruto`) en clausule_belang; schaal, uitleg en wat voor elke rij gelijk is (`voor_alle`) één keer in `leesregels`.
- De `regels` per product noemen de regel waarop een reden rust; wat de meeste delen (bron, nagekeken, status,
  beoordeling, zekerheid) staat één keer in `regels_gedeeld`. Een regel met een eigen waarde (ook `null`) gaat voor.
- Noem bij wie voldoet `let_op` en de `voorwaarden_link`. Vraagt de gebruiker naar de kleine lettertjes van een paar
  financiers: opnieuw `financier_matchen` met `details` (hun namen).
- Stichting of fonds als koper: geef `lenertype` mee; de meeste financiers noemen die niet, dat is navragen, geen nee.
  Bedrijf zit er deels zelf in: `gebruik` eigen_bedrijf met `eigen_gebruik_pct` (in `aannames`).
- Privé (box 3): noem dat advies alleen via een adviseur met AFM-vergunning mag. Verzin geen voorwaarden of rentes.
- Gekozen financier: `financier_matchen` met `wat: "stukken"` en `filters` als {naam, waarde}: `financier` (verplicht),
  `situatie` en `taxateur`; plus `lenertype`. Dat geeft de stukken, de taxatie-eisen en of een taxateur op zijn lijst staat. Geen lijst bekend: zeg dat, vul niet aan uit een andere financier.

## Opknapper (kopen, verbouwen, verkopen of verhuren)

`opknapper_doorrekenen`.
- Verbouwkosten per post komen van de gebruiker (offertes of eigen schatting). Geen offertes: vraag welke
  bouwsoort het is en geef `bouwsoort` (kengetal van Dima Ventures per m² excl. btw: nieuwbouw €2.500, zware
  renovatie €1.800, lichte renovatie €1.000, likje verf €450) met `m2` of `adres` (BAG). Nooit zelf de bouwsoort
  kiezen of andere "gangbare" prijzen invullen. Zeg dat het een kengetal is. Vraag ook de bouwtijd.
- Standaard gefinancierd met een bridge (eigen bridge-offerte gaat voor). Daarna verkopen, of houden: herfinancieren
  op de waarde in verhuurde staat (`waarde_verhuurd_na_eur`). Noem de bridge- en herfinancieringscijfers uit het
  antwoord (`financiering_project`, `verhuren.herfinancieren`), niet uit je hoofd: per financier de nieuwe lening,
  hoeveel eigen geld terugkomt en hun `let_op` (boete bij snel verkopen, bouwdepot pas achteraf). De herfinancier
  toetst de bruto huur tegen de rente (`icr_norm`): `icr_bruto`/`dscr_bruto` zijn op de bruto huur, `icr_op_noi`/
  `dscr_op_noi` op de netto huur (NOI). Noem bij elk getal welke het is; wijken ze af, noem beide.
- Waarde na verbouwing: van de gebruiker, of zoek verkochte opgeknapte referenties (`advertentie_bekijken` (`onderdeel: "vergelijkbaar"`),
  `waarde_schatten`) en laat de gebruiker kiezen. Daarmee: winst, rendement op eigen geld en het maximale bod.
- Winst staat als % van de kosten (`winst_pct_van_kosten`) én van de verkoopwaarde (`winst_pct_van_opbrengst`);
  noem de maatstaf die de gebruiker gebruikt. Rekent hij zijn doelwinst over de verkoopwaarde of het eigen geld:
  `doelwinst_basis` (`opbrengst`, `eigen_geld` over het hele project, of `eigen_geld_per_jaar`), anders is het
  maximale bod over de totale kosten. Per jaar telt de looptijd mee: `doelwinst_over_project_pct` is wat dat over dit
  project betekent (20% per jaar over 6 maanden is 9,5%); noem het als de looptijd niet precies een jaar is.
- Huur na verbouwing (woning: check met `huurpunten_berekenen`): dan ook houden en verhuren, en hoeveel eigen geld
  terugkomt bij herfinancieren.
- Antwoord kort: winst bij verkoop, maximaal bod, eigen geld nodig, de stresstest en de `kanttekening`. Ook hier:
  voldoet een financier nog voorlopig (`nodig`), zeg dat, en noem het als hun kosten of rente afwijken van de berekening. Noem
  `controleer_ook` (vergunningen, monument, fundering) als er aan constructie, gevel of dak gewerkt wordt.

## Rekenregels

- `prijs_per_m2` staat op de meetlat die `prijs_per_m2_op` noemt (wat dat betekent: skill `vastgoed-analyse`,
  Rekenregels). Noemt de gebruiker zelf m², reken daarmee.
- BAR (bruto aanvangsrendement) = huur per jaar ÷ vraagprijs × 100.

## Klopt iets niet?

Zegt de gebruiker dat iets fout is (of juist goed): vraag of je het aan het team mag doorgeven, dan
`feedback_geven`, kort: per fout de tool met invoer en het foute stuk uitvoer, niet het gesprek. Kwam het door een aanwijzing hier:
`skill: vastgoed-financiering` en de zin uit deze skill.
