# Lighthouse test van chocomel.nl
![Screenshot_20221025_121108](https://user-images.githubusercontent.com/81859699/197747156-131a6e3f-50f7-4bab-acae-aa4c5ee63218.png)

## Het probleem is dat de background en foreground hebben niet genoeg contrast ratio.
<img width="960" alt="Screenshot_20221025_122745" src="https://user-images.githubusercontent.com/81859699/197750413-0086925c-aa06-42da-adb3-1f9fe9bf754d.png">
<img width="960" alt="Screenshot_20221025_122755" src="https://user-images.githubusercontent.com/81859699/197750476-bdd7988f-70c7-41cd-a18d-24786afecaaa.png">
<img width="960" alt="Screenshot_20221025_122803" src="https://user-images.githubusercontent.com/81859699/197750510-5302ff5d-4709-45b8-a589-f7e1a994c754.png">
<img width="960" alt="Screenshot_20221025_122811" src="https://user-images.githubusercontent.com/81859699/197750531-c5f4f5f6-8d04-4e8c-8597-71d18cb3aceb.png">

Wat ging goed:
# Alle elementen goed uitgelegd

```html
### [aria-*] attributes match their roles
Niet alle ARIA role-attribute combinaties zijn geldig. Deze regel controleert of elke rol is voorzien van toegestane attributen.

### [aria-hidden="true"] is not present on the document <body>
Documentinhoud is niet toegankelijk voor ondersteunende technologie als <body aria-hidden="true">.


### [role]s have all required [aria-*] attributes
ARIA-widgetrollen moeten de juiste kenmerken hebben die de status of eigenschappen van de widget beschrijven.


 ### [role] values are valid
Waarden die zijn toegewezen aan ARIA-rolwaarden moeten geldig zijn. Rolwaarden moeten correct worden gespeld, overeenkomen met bestaande ARIA-rolwaarden, en mogen geen abstracte rollen zijn om het doel van het element correct bloot te leggen

 ### [aria-*] attributes have valid values

ARIA-attributen die beginnen met aria- moeten geldige waarden bevatten. Deze waarden moeten correct worden gespeld en overeenkomen met waarden die voor een bepaald kenmerk zinvol zijn om de beoogde toegankelijkheidsfunctie uit te voeren.

 ### [aria-*] attributes are valid and not misspelled
 ARIA-attributen die beginnen met aria- moeten geldige namen hebben. Het verwijzen naar een verkeerd gespeld attribuut of naar een attribuut dat niet bestaat zal resulteren in een ongeldig attribuut en dus in het falen van deze regel.


 ### Buttons have an accessible name
Knoppen moeten duidelijke tekst bevatten die de bestemming, het doel, de functie of de actie voor gebruikers van schermlezers duidelijk beschrijft.

De regel voor de naam van de invoerknop scheidt functionaliteit van de regel voor de naam van de knop om ervoor te zorgen dat de invoerknoppen duidelijke tekst bevatten; het advies dat relevant is voor de namen van de invoerknoppen was onjuist voor knopelementen.



 ### ARIA IDs are unique
Zorgt ervoor dat elke ID die wordt gebruikt in ARIA-attributen en voor attributen op een label uniek is


 ### Image elements have [alt] attributes
Alle beelden moeten alternatieve tekst hebben om hun doel en betekenis aan de gebruikers van de schermlezer over te brengen.



 ### [user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.

Het document mag de parameter user-scalable="no" in het element <meta name="viewport"> niet gebruiken, omdat het het schalen en zoomen van tekst uitschakelt, wat essentieel is voor gebruikers met weinig zicht.

 ### The page contains a heading, skip link, or landmark region
Elke pagina moet een hoofdoriëntatiepunt hebben om een mechanisme te bieden om herhaalde blokken van inhoud of interface-elementen (zoals header en navigatie) te omzeilen en snel bij de hoofdinhoud te komen.

 ### Document has a <title> element

Het HTML-document moet een titelelement hebben om gebruikers een overzicht van de inhoud te geven, en als het aanwezig is mag het niet leeg zijn.

 ### [id] attributes on active, focusable elements are unique
De waarde die is toegewezen aan actieve ID-kenmerken op focusbare elementen moet uniek zijn om te voorkomen dat de tweede instantie wordt genegeerd door ondersteunende technologie. Op een andere manier kunnen actieve ID-kenmerken niet meer dan één keer worden gebruikt op focusbare elementen in hetzelfde document; actieve elementen die voor focuswerk kunnen worden gebruikt, vereisen unieke ID's voor ondersteunende technologie om het ene element van het andere te onderscheiden.

 ### <html> element has a [lang] attribute
Het HTML-documentelement moet een geldig lang-kenmerk bevatten of moeten overeenkomen met een geldige lange-code voor gebruikers met een meertalige schermlezer die mogelijk een andere taal dan de standaardtaal gebruiken.


 ### <html> element has a valid value for its [lang] attribute
Zorgt ervoor dat elk HTML-document een lang- of xml:lang-attribuut heeft en dat de waarde van het attribuut een geldige waarde is.

 ### Links have a discernible name
Zorgt ervoor dat elke koppeling een toegankelijke naam heeft.




 ### Lists contain only <li> elements and script supporting elements (<script> and <template>).
Zorgt ervoor dat lijsten correct zijn gestructureerd.


 ### List items (<li>) are contained within <ul> or <ol> parent elements
Zorgt ervoor dat li-elementen semantisch worden gebruikt.

### No element has a [tabindex] value greater than 0
Zorgt ervoor dat expliciete tabindexkenmerken die groter zijn dan 0 nooit worden gebruikt



 ### Heading elements appear in a sequentially-descending order
Zorgt ervoor dat de volgorde van de koppen semantisch correct is.




```
# Keyboard check
Tabben gaat volgens de visuele volgorde.
Er bestaan op de linkekant onzichtbare knoppen om te scrollen.
voor de rest is alles op volgorde

# Screenreader test

Alle links hebben een duidelijke naam, nav tab werkt prima, alleen de links op de linke kant zijn zonder beschrijving omdat onzichtbaar.
## Interactive elementen
Als ik op de menu click da word de pagina wat donkerer
Het logo is clickbaar en van daar kom je op de home pages De social media iconen werken prima
er zijn 4 clickbaare knoppen op de linke kant maar ze zijn niet zichtbaar 

## Headings and landmarks
Hele goede HTML hiërarchie te zien.
 Er is alleen ```html
een <h1> die mist en 2 <h2> die leeg zijn.
Landmarks zitten goed eruit.
```



