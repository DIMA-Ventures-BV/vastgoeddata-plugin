# Vastgoeddata

Live data over Nederlandse panden in Claude: Kadaster, WOZ, BAG, energielabels, omgevingsplan, vergunningen,
gemeenteregels en het aanbod van Funda en andere sites, met rekenhulpen voor financiering, huurpunten,
verduurzamen en waarde.

Deze plugin bevat:

- **De Vastgoeddata-connector** (`https://vastgoed.dimaventures.nl/mcp`), een remote MCP-server.
- **Skills** die uitleggen wat elk blok teruggeeft en hoe je het goed leest: wetgeving, kanttekeningen bij de
  data en veelgemaakte fouten. Ze schrijven geen werkwijze voor.

## Wat je nodig hebt

Een account bij Vastgoeddata. Je logt in met je e-mailadres; we mailen je een code (OAuth). Nog geen account?
Kijk op [vastgoed.dimaventures.nl](https://vastgoed.dimaventures.nl).

## Voorbeeldvragen

- Wat weet je over Oudegracht 158 Utrecht?
- Wat staat er in Leiden te koop onder de 450.000 met minstens 3 kamers?
- Mag ik op Kerkstraat 10 Hilversum optoppen?
- Reken een financiering door: koopprijs 425.000, huur 24.000 per jaar.

## Wat de plugin verstuurt

De skills zijn alleen tekst; ze draaien geen code. De connector stuurt je vragen aan Vastgoeddata
(`vastgoed.dimaventures.nl`), die de openbare bronnen raadpleegt en het antwoord teruggeeft. Wat we bewaren en
waarom staat in ons [privacybeleid](https://vastgoed.dimaventures.nl/privacy).

Zeg je dat een antwoord niet klopt, dan vraagt Claude eerst of het dat aan ons team mag doorgeven. Bij ja
sturen we alleen een korte beschrijving van de fout, nooit het gesprek. Voorkeuren en eigen cijfers bewaren we
alleen als je daarom vraagt of ja zegt.

## Contact

support@dimaventures.nl
