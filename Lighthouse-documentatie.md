
<img width="1278" alt="image" src="https://user-images.githubusercontent.com/112856292/199007781-ddcbcdb3-12ba-4854-9fb7-a8a35c0c2c95.png">

<img width="576" alt="image" src="https://user-images.githubusercontent.com/112856292/197477478-65c20b87-dd7c-4e1a-96c1-fb48d2e1230b.png">

# Lighthouse Audit

## Goede uitkomsten
<BR>
De mobiele versie van Thuisbezorgd.nl scoort een 98 voor Accessibility, wat erg hoog is. De volgende punten zijn door de tests doorgekomen:

* Het bevat een `<title>` element
<BR>--> De titel geeft screen reader gebruikers een duidelijk overzicht van de pagina. Daarnaast is het ook goed voor gebruikers van zoekmachines om te bepalen of een pagina relevant is naar hun zoekopdracht

* Achtergrondkleur bevat een goede contrast ratio
<BR>--> Een laag contrast tekst is moeilijk of onmogelijk te lezen voor veel gebruikers

* `<html>` heeft een `[lang]` attribuut 
<BR>--> Anders neemt de screen reader aan dat de pagina de standaard taal gebruikt en mocht dat niet het geval zijn, zal de screen reader de tekst op de pagina niet goed kunnen tonen

* ARIA ID's zijn uniek 
<BR>--> De ID waardes die gebruikt worden in ARIA mogen niet meer dan een keer gebruikt worden in hetzelfde document om het verschil tussen elk element te tonen

* ARIA attributen hebben valide waardes 
<BR>--> Screen readers kunnen geen Aria attributen interpreteren met invalide waardes.

* De buttons hebben toegankelijke namen 
<BR>--> Als een button ontoegankelijk is, zullen screen readers het lezen als "button", waardoor het gebruik screen readers niet bruikbaar is.

* `[aria-hidden="true"]` zit niet in het document `<body>` 
<BR>--> Screen readers werken inconsistent wanneer `[aria-hidden="true"]` in de `<body>` zit.

* De `<form>` input elementen hebben bijbehorende labels
<BR>--> Labels zijn nodig voor screen reader gebruikers om de input te kunnen identificeren, anders weten ze niet wat voor soort data input verwacht wordt.

## Problemen
Echter waren er alsnog problemen ondervonden zoals: "_button, link, and menuitem elements do not have accessible names._" 

``<div class="WwnkL" role="button" tabindex="0" data-qa="multi-cuisine-tooltip-action">``

Als een element een ontoegankelijke naam heeft, zullen screen readers automatisch een algemene naam daarvoor gebruiken, waardoor het voor screen reader gebruikers onbruikbaar wordt. In dit geval mist er een waarde dus daarom kan er geen element gevonden worden.

# Handmatige test

### Toetsenbord test <BR>
<img width="518" alt="image" src="https://user-images.githubusercontent.com/112856292/197499266-1be8d895-8d4f-4e03-babf-e2aed66efde6.png">

Op bovenstaand screenshot is de focus ring niet goed weergegeven voor de navigatie bar bij het tabben met het toetsenbord.
 <BR><BR>
<img width="840" alt="image" src="https://user-images.githubusercontent.com/112856292/197501894-8580a845-a231-479b-889c-764bdfb46720.png">
<BR> Voor de rest wordt er voor elke controle element een focus ring weergegeven die erg duidelijk is met een zwarte dikke border.

### Screen reader test
De screen reader zat automatisch op de standaard taal Engels, dus de uitspraak klopte niet helemaal. Pas nadat ik handmatig de screen reader taal naar het Nederlands veranderde werkte de uitspraak zoals behoren. Toen ik ging navigeren in de lijst van de restaurantopties, werd constant na elk restaurant letterlijk "Toon menu voor favoriete restaurant [restaurantnaam]" uitgesproken, dus dat is zeker niet de bedoeling, want niet elk restaurant is per se een favoriet. Daarnaast was het niet mogelijk om over de afbeelding te hoveren voor de alt text, dus de afbeelding is alleen voor presentatie. Verder werd de screen reader in de goede volgorde getoond, eerst navigatie bovenin en daarna pas de restaurantopties.
<BR>

### Interactive elements, heading en landmarks
<img width="164" alt="image" src="https://user-images.githubusercontent.com/112856292/197506491-db3ed573-4b8d-4714-8201-0d78773e18f0.png">

De interactieve elementen zoals links bevatten allemaal een hover, maar die is niet erg duidelijk aangezien het een lichtgrijze kleur is op een witte achtergrond (zie bovenstaande afbeelding). Ook verandert de cursor naar een pointer bij de hover. 
Het probleem is echter dat het interactieve element zoals een link helemaal niet duidelijk is aangegeven zonder hover, aangezien het linkje bijvoorbeeld niet standaard underlined is en dat is niet handig voor touchscreen apparaten.
<BR><BR>

<img width="786" alt="image" src="https://user-images.githubusercontent.com/112856292/199010384-5562d0f3-992b-4a97-bc0b-c679b5cc15af.png">
<BR>
Zoals te zien kloppen de H1 en H2 headings niet, er staat dat er een heading mist. Voor de rest is alles compleet.
