---
name: vastgoed-projectflow
description: 'Loopt een vastgoedproject stap voor stap door in plaats van één lange lap: pand en aankoop, wat mag hier, waarde toevoegen, bouwkosten, eindwaarde, financiering en winst, go/no-go. Stopt na elke stap zodat de gebruiker kan inzoomen of eigen info toevoegen (gesprek gemeente, prijs bouwer, info verkoper); die info telt mee in de volgende stappen en blijft in het dossier staan. Gebruik bij "loop dit project door", "stap voor stap", "neem me mee door dit pand", "is dit een project", "waar waren we", "geef de samenvatting tot nu toe", of bij een zoekopdracht naar projecten (meerdere panden vergelijken en er één kiezen).'
---

# Projectflow: een project stap voor stap

Andere skills gaan dieper op één onderwerp: `vastgoed-analyse`, `vastgoed-splitsen-uitbouwen`,
`vastgoed-huurpunten`, `vastgoed-waardebepaling`, `vastgoed-financiering`. Gebruik hun aanwijzingen binnen een stap.

**Feiten uit de tools, kennis uit deze skill.** Staat iets er niet: schrijf "onbekend", verzin niets. Een
aanname mag alleen als je die markeert met "(aanname)", en nooit voor bouwkosten, m² of bouwsoort: die komen van de
gebruiker of uit een tool.

## Spelregels

- **Het eigen kader van de gebruiker gaat voor.** Eigen stappen, criteria, drempels of een eigen rekensom:
  volg die. De stappen en standaarden hieronder gelden alleen waar de gebruiker niets zegt.
- **Eén stap per antwoord, dan stoppen.** Sluit elke stap af met precies deze vraag:
  "Wil je hier verder op inzoomen, iets aanvullen of corrigeren, of door naar stap X?" en wacht.
  Van A tot Z in één keer alleen als de gebruiker daar uitdrukkelijk om vraagt.
- **Vorm per stap:** eerst één kernzin (het antwoord op de vraag van de stap), dan max 3 punten, elk met een getal
  en de bron als link (uit `bronnen` van het antwoord). Geen lappen tekst.
- **Getallen:** € met punt als duizendtal, zonder spatie (€412.500; verlies -€24.400), % met komma (5,4%). Varianten naast elkaar in één tabel.
- **Eigen info gaat voor openbare data.** Vertelt de gebruiker iets (gesprek met de gemeente, prijs van zijn bouwer,
  info van de verkoper of makelaar): houd je het dossier bij (zie hieronder), sla het op met `dossier_blok`, titel "Eigen info: <onderwerp>" (bv.
  "Eigen info: vergunning", "Eigen info: bouwer", "Eigen info: verkoper"). Zelfde titel = bijwerken. Zeg in de stap
  waar je eigen info gebruikt ("volgens jouw gesprek met de gemeente") en waar die afwijkt van de openbare data.
- **Dossier = geheugen.** Vraag bij de start of je de stappen in het dossier mag bijhouden; alleen dan het volgende.
  Bestaat het dossier nog niet: eerst `dossier_opslaan` met het adres. Begin elke stap met
  `dossiers_bekijken` (adres): de eigen blokken komen terug met hun inhoud; gebruik ze. Sla na elke stap het
  resultaat op met `dossier_blok`, titel "Stap N: <naam>" (stap 6: "Stap 6: Financiering"), als korte lijst: kernzin,
  de punten, open vragen. Getallen van de som horen in `dossier_rekensom`, niet in een blok.
- **"Waar waren we?"** `dossiers_bekijken`, kijk welke "Stap N"-blokken er zijn, noem in één regel per stap de kern
  en vraag of je verder gaat met de eerstvolgende stap.
- **"Geef de samenvatting tot nu toe":** één overzicht van de afgeronde stappen (per stap de kernzin en het
  belangrijkste getal), plus de eigen info die meetelt. Geen nieuwe stap beginnen.

## Zoekmodus (meerdere panden)

Vraagt de gebruiker naar projecten in een gebied of geeft hij een lijst: zoek met `aanbod_bekijken` (alle sites),
`nieuwe_deals`, `offmarket_zoeken` of `panden_opzoeken`; `site_zoeken` voor filters die alleen één site heeft. Geef eerst een korte lijst, één regel per pand:
**adres · plan in 3 woorden · onze lezing (`oordeel` uit `interpretaties`, als het antwoord er een heeft; anders
"onbekend") · vraagprijs · grove winstindicatie · link**.
Volgorde: die van de gebruiker; zonder eigen volgorde die van de tool, en zeg welke dat is. Valt een pand af op de
criteria van de gebruiker: één regel waarom. Grove winstindicatie alleen uit
een tool (`opknapper_doorrekenen`) met de bouwsoort of kosten van de gebruiker of zijn flow, als "(grof)"
gemarkeerd; anders "onbekend". Laat de
gebruiker er één kiezen; dan begint stap 1.
Doel splitsen of transformeren en panden in meer gemeenten: `splitsing_checken` per gemeente en filter alleen op wat
die teruggeeft. Nooit regels van de ene gemeente op de andere toepassen, en nooit regels uit je geheugen of een
eerder gesprek.

## Een vast zoekkader als flow

Wil de gebruiker een zoekkader vastleggen (gebied, bronnen, wat afvalt, score, rekensom): `flows`, met alleen zijn
eigen getallen. Maken, aanzetten, wijzigen, draaien en verwijderen gaat alleen in de chat; het scherm (`scherm`) toont,
live: elke wijziging, en blok voor blok een run op een adres. `voorbeeld` na opslaan is het adres van de laatste run
(nog van vóór de wijziging): opnieuw draaien kun je aanbieden, niet vanzelf doen.
Zie `flows(actie='blokken')` voor wat kan:
- Wijzigen: eerst `actie='lijst', id=` (de hele flow), dan `opslaan` met id en alleen wat verandert. `nieuw_aanbod`
  wijzigt alleen de genoemde velden (null wist er één); `blokken` en `criteria` vervangen de hele lijst.
- `reken`: zijn som op waarden van blokken (`$dak.plat_m2`), te lezen als `$<id>.waarde`.
  `dak.plat_m2` is het dak van het hele pand; `dak.eenheden` zegt onder hoeveel adressen. Het dak boven déze woning
  (voor een laag erop): `pand.dak_boven_woning_m2`, alleen bij één adres in het pand; leeg: `meet_waarom` zegt waarom.
  `dak.plat_bovenop_m2`: het platte dak op de hoogte van het pand, zonder uitbouw, garage of lager dakterras (het
  hele pand; leeg: `meet_waarom`). `dak.plat_bovenop_woning_m2`: het deel daarvan boven déze woning in een pand van meer
  adressen, huis of appartement (de dakvlakken op haar eigen perceel, gemeten; reikt de bovenste verdieping uit de
  Funda-plattegrond tot het dak en is ze kleiner, dan die (twee bovenste flats naast elkaar op één perceel); is het
  perceel van een complex of onbekend, of is de woning volgens haar plattegrond een laag deel van het pand: die
  verdieping, BVO; een zolder of dakterras telt niet; leeg zonder: `meet_waarom`), bij één adres het hele pand (`feiten` noemt de bron). Bij een
  appartement is het het dak van zijn deel van het gebouw; of het bovenin ligt, zegt `buren.bovenste_laag`. `dak.plat_bovenop_mansarde` ja: dat plat is de top van een
  mansardekap (schatting); de laag eronder kan al de extra laag zijn, 3DBAG ziet het verschil niet. Of dat telt, kiest
  de flow.
- Een criterium met `of`: één voorwaarde is genoeg. `bevat`: een woord in een tekst (`advertentie.tekst`).
  `alleen_als` bij een voorwaarde: die telt alleen als ook dát geldt, anders onbekend (geen afval), bv. een korting
  alleen bij `waarde.betrouwbaarheid` >= redelijk.
- Een criterium met `punten` laat niets afvallen maar telt punten (ook min); `vol`/`nul` voor een schaal; `let_op`
  komt mee als hij geldt. Onbekend = geen punten, apart geteld.
- `advertentie`: eigendom, erfpacht en VvE (appartementsrecht) uit de advertentie, als schatting waar het uit de tekst komt.
- `pand.een_monument` = nee is vaak onbekend: de Kadaster Wkpb mist gemeentelijke monumenten en niet elke provincie
  heeft een open register; alleen waar het monumentblok zeker is (`false` zonder `_dekking`) is het nee. `pand.monument` toetst alleen rijksmonumenten (RCE); "nee" zegt
  niets over gemeentelijk of provinciaal. Leg die keuze (alleen rijks, of de eis laten vallen) aan de gebruiker voor.
- Beschermd gezicht: `pand.beschermd_gezicht` is alleen het rijksbeschermde (RCE-kaart); `pand.gemeentelijk_gezicht`
  alleen waar de gemeente een open kaart heeft (anders onbekend); `pand.een_gezicht` is elk van beide, dus nee is vaak
  onbekend. Zelfde keuze voor de gebruiker als bij monumenten.
- `nieuw_aanbod.dagen`: alleen wat zoveel dagen terug online kwam (2-90); zonder: bij aanzetten alles wat online staat. De ronde (elke paar minuten) leest
  dezelfde aanbod-database als `aanbod_bekijken` (één regel per pand); `niet_gedraaid` telt wat wegviel onder de
  namen van die tool (`boven_max_prijs`, `ander_type`, `herplaatst`, ...). `ook_herplaatst`: ook opnieuw geplaatste
  advertenties. Nieuwbouw (bouwjaar dit jaar of later, of een nieuwbouwproject op Funda) draait niet en telt als
  nieuwbouw; `nieuwbouw_meenemen`: toch meenemen. Een woonboot of woonwagen (ligplaats of standplaats in de BAG) heeft geen pand, dus geen feiten om op te beoordelen: draait niet en telt onder die reden. `volgende_ronde_per_soort`: niet weggevallen, nog niet beoordeeld; die komen in de volgende ronde (`na_update`: alleen onze code veranderde, de vorige uitkomst blijft staan tot ze opnieuw berekend zijn; `gewijzigd`: na een flowwijziging blijft de vorige uitkomst ook staan, en staat er 'vorige berekening' in `reden`: dat is de uitkomst onder de oude eisen). Bij een off-market-run gaan goedkope blokken eerst (gratis, dan
  één bron, dan `waarde` met de WOZ van tot 90 buren, dan buren en het volledige rapport): haalt een adres een eis al niet, dan staan de duurdere blokken in `overgeslagen` (met de eis); draai de flow op dat adres voor alles.
  Aanzetten of wijzigen: de tab beoordeelt binnen minuten alles wat online staat en door de filters komt, op feiten
  die al bewaard zijn. Wacht een eis nog op een feit, dan staat het pand er als `wacht` met de bron; eerst worden de
  goedkoopste ontbrekende feiten opgehaald, de duurdere pas als het pand dan nog past (de reden zegt welke). De balk op
  Aanbod telt hoeveel van wat online staat al een uitkomst heeft. Niets valt weg zonder telling: wat nog niet beoordeeld is telt
  de balk. Heeft de flow geen enkel criterium, dan haalt de wachtrij voor
  hem geen feiten op; met mijn_aannames `flow_inhalen_trage_stappen` = 1 wel (goedkoopste eerst, een stap per dag).
  Alleen eisen gewijzigd: de bewaarde runs én de uitkomsten op nieuw aanbod worden opnieuw beoordeeld op wat de
  blokken al maten, zonder ophalen of blokken te draaien
  (`herbeoordeeld` telt het, met de datum van meten; `oud_oordeel_bewaard`: kon niet zo, houdt zijn oude oordeel, en
  `keuzes` op die run zegt dat het op de flow van vóór de wijziging rust).
  In `resultaten` staan keuzes die alle getoonde resultaten delen één keer in `keuzes_bij_alle`, niet per resultaat.
  Leest de tab de snelle uitkomsten, dan geeft `resultaten` hetzelfde als de tab: per pand `uitkomst` (kandidaat, wacht,
  onbekend, geen) met `reden`, bij geen `afgevallen_op`, bij wacht `wacht_op` (wordt opgehaald: nog geen oordeel, niet
  "afgevallen"); `id` alleen als er een run met details is. Runs uit de chat staan apart in `in_de_chat`.
  Met `wordt_bijgewerkt` (en `bezig.vorige`) rusten de uitkomsten met hun `reden` en `afgevallen_op` nog op de flow
  van vóór de laatste wijziging: noem ze zo, niet als uitkomst van de nieuwe eisen.
- Elke flow draait vanzelf op nieuw aanbod; `nieuw_aanbod.aan=false` zet dat uit.
- `nieuw_aanbod.begin`: `alles` (zonder waarde): al het aanbod. `standaard`: wat de Standaard-flow van Aanbod
  doorlaat (kandidaten en wat hij niet kan bepalen), met de eigen instellingen van de gebruiker (prijs t.o.v. de
  waarde). `niet_gedraaid` telt de rest: "geen kandidaat in Standaard" of "nog niet (beoordeeld) in Standaard"
  (Standaard heeft het pand nog niet beoordeeld; het komt later alsnog).
  Off-market bewaart een flow 500 runs; `opgeruimd` telt wat daarboven wegging (afgevallen en mislukte eerst, dan deels onbekende,
  dan `oud_oordeel`: runs met een oordeel van vóór een wijziging, die ook geen plek innemen; een mislukte komt terug).
  Veel `onbekend` in `opgeruimd`: een eis is voor dit aanbod vaak niet te beoordelen (bv. een waarde-eis op
  bedrijfspanden); dat los je op in die eis of met een filter op soort, niet door verder te zoeken.
- `nieuw_aanbod.offmarket`: zijn zoekopdrachten zoals `offmarket_zoeken` ze neemt (gebied plus eigen filters); de
  dagelijkse off-market-ronde gaat elke dag verder door het gebied, elk adres één keer. Off-market heeft geen vraagprijs: een
  koopprijs komt alleen uit zijn flow. `alleen_offmarket`: geen aanbod, alleen die zoekopdrachten.
- Een advertentie zonder het feit dat een filter leest (prijs, m², soort) draait niet en telt als `<feit>_onbekend`; `nieuw_aanbod.onbekend_meenemen` draait hem toch, de run zegt wat ontbrak.
Ontbreekt een getal van de gebruiker (bouwkosten, aandeel van het dak, rente): vraag het, vul het niet in.

## De stappen

**Stap 1. Pand en aankoop: kunnen we scherp kopen?**
`pand_onderzoeken` (adres + doel) of `pand_opzoeken`; te koop: `advertentie_bekijken` en `advertentie_fotos` (`soort: "plattegrond"`) (lees de
plattegronden zelf: indeling, m², wat er nu zit). Dossierpand met plattegrond: `plattegrond_bekijken`.
Signalen verkoper: `prijsverlagingen` (hoe vaak, hoeveel), looptijd, `let_op_uit_omschrijving`, `kadaster_eigenaar`
(koopsom en jaar, hypotheek), bij twijfel `insolventie_checken`. Vraagprijs naast `waarde_schatten` en €/m².

**Stap 2. Wat mag hier?**
Kernzin: onze lezing uit `interpretaties` waar een blok er een geeft (bv. optoppen, splitsen), met de schaal en één
zin waar het op rust; anders "onbekend". Daarna planregels (`omgevingsplan_opzoeken`, oud plan:
`omgevingsplan_opzoeken` (`wat: "plankaart"`)), beleid (`gemeenteregels_zoeken`, bij splitsen `splitsing_checken`), precedent
(`buren_opzoeken`, `vergunningen_zoeken`), wat er speelt (`bekendmakingen_zoeken`) en de route (vergunningvrij,
`vergunning_checken`, omgevingsvergunning of afwijking; procedure en wettelijke termijnen staan in `procedure` en
`potentie.optoppen.routes`). "Verboden, tenzij" = kan met vergunning (zie
`vastgoed-splitsen-uitbouwen`). Eigen info van de gemeente weegt zwaarder dan je eigen lezing van het plan.

**Stap 3. Waarde toevoegen**
2-3 varianten (bv. opknappen en verkopen, splitsen in 3 units, optoppen + 2 units) in één tabel: wat je maakt,
m² na, aantal units, en onze lezing uit `interpretaties` waar een blok er een geeft (bv. optoppen, splitsen); anders
"onbekend". Bij verhuur per unit WWS-punten en maximale huur uit `huurpunten_berekenen`
of `units_doorrekenen` (kamers van de plattegrond; vraag wat ontbreekt). Vraag welke variant(en) door moeten.

**Stap 4. Bouwkosten**
Eigen bouwerprijs ("Eigen info: bouwer") gaat altijd voor het kengetal. Geen prijs: vraag eerst de bouwsoort en
de m² van een opbouw, dan `opknapper_doorrekenen` met `bouwsoort` + `m2` en zeg dat het een kengetal is; vraag de
bouwtijd. Per variant: totaal en bouwkosten per m².

**Stap 5. Eindwaarde**
Per variant de verwachte verkoopwaarde uit `waarde_schatten` met `plan` (`staat` gerenoveerd, bij een
opbouw ook `extra_m2`; de stappen staan erbij) en `advertentie_bekijken` (`onderdeel: "vergelijkbaar"`) (verkochte, opgeknapte referenties), verhuur via `units_doorrekenen` of `waarde_verhuurd`. Noem verkoopprijs per m²
naast de buurt. Laat de gebruiker de waarde kiezen of bevestigen. Negatief en positief zijn standaard geen eigen
scenario's: de spreiding is `stress_waarde_pct` (± rond de verwachte waarde) en staat in de wat-als-matrix van de
rekensom. Wil de gebruiker ze toch apart: `dossier_rekensom` met `prijsvarianten_samenvoegen` false.

**Stap 6. Financiering en winst**
Rekenen doet `opknapper_doorrekenen`, niet jij: geen eigen sommen, neem de getallen uit het antwoord. Zet de som
daarna in het dossier met `dossier_rekensom` (elk plan een scenario).
- Standaard van de tool (bridge): lening 80% van de koop + 100% van de verbouwing, 8% rente over de hele lening incl.
  bouwdepot vanaf dag één, afsluitkosten 2% + fee 1% (min €3.500), winst op twee horizonnen: 12 en 18 maanden
  (groter project 18 en 24). Eigen bridge-offerte of vaste waarden van de gebruiker: via de invoer of
  `mijn_aannames`. Noem in de `kanttekening` waarmee gerekend is.
- Laat apart zien: eigen inbreng bij de notaris, rente totaal, LTV op de eindwaarde, verkoopprijs per m² en
  bouwkosten per m². Nooit een LTV op een historische koopsom uit het Kadaster.
- Zonder vergunning vóór de notaris financiert de bank op de koopprijs; met vergunning kan het hoger (op de waarde
  met vergunning). Scheelt dat veel: toon beide.
- Wie het financiert: `financier_matchen` (zie `vastgoed-financiering`).

**Stap 7. Go/no-go**
Kernzin: wat de cijfers zeggen tegen de criteria van de gebruiker (uit de vraag, `jouw_smaak` of zijn flow). Go of
no-go zegt de gebruiker; noem het alleen als hij zijn criteria gaf, en zeg op welke. Dan in punten: dekking
(eindwaarde vs. lening), betaalbaarheid (eigen inbreng en rente in de tijd), exit (verkopen of houden en
herfinancieren). Max 3 risico's,
één volgende stap, en max 5 vragen aan de verkoper. Sla op als "Stap 7: Go/no-go".

## Klopt iets niet?

Zegt de gebruiker dat iets fout is (of juist goed): vraag of je het aan het team mag doorgeven, dan
`feedback_geven`, kort: per fout de tool met invoer en het foute stuk uitvoer, niet het gesprek. Kwam het door een aanwijzing hier:
`skill: vastgoed-projectflow` en de zin uit deze skill.
