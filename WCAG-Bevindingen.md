![Schermafbeelding 2024-10-14 120229](https://github.com/user-attachments/assets/972a8d75-7e3d-45d7-9859-0de2006bb865)

<h2>Problemen:</h2>

- 1. [user-scalable="no"] wordt gebruikt in het <meta name="viewport">-element of het [maximum-scale]-kenmerk is minder dan 5.
(Dit betekent dat de website instelt dat gebruikers niet kunnen in- of uitzoomen op de pagina, of dat de maximale zoom is beperkt tot minder dan 5 keer vergroten. Dit kan problematisch zijn voor de toegankelijkheid, omdat sommige gebruikers het scherm mogelijk willen vergroten om de inhoud beter te kunnen zien.)

- 2. De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende.

(Dit houdt in dat de kleuren van de tekst en de achtergrond niet genoeg van elkaar verschillen. Dit kan het moeilijk maken voor mensen, vooral met visuele beperkingen, om de tekst goed te lezen. Een goed contrast is belangrijk voor de leesbaarheid.)

- 3. Links hebben geen herkenbare naam.

(Dit betekent dat links op de pagina geen duidelijke of beschrijvende tekst hebben. Voor gebruikers van schermlezers kan het moeilijk zijn om te begrijpen waar een link naartoe leidt als deze bijvoorbeeld alleen "klik hier" of iets vaags zegt, zonder context.)

- 4. Select-elementen hebben geen gekoppelde label-elementen.

(Dit betekent dat dropdown-menu's (de <select>-elementen) niet duidelijk gelinkt zijn aan een beschrijving (label). Voor toegankelijkheid is het belangrijk dat elke invoeroptie een bijbehorend label heeft, zodat gebruikers, vooral degenen die schermlezers gebruiken, weten wat ze moeten selecteren.)

- 5. Lijsten bevatten niet alleen <li>-elementen en elementen voor scriptondersteuning (<script> en <template>).

(Dit houdt in dat er in een lijst (<ul> of <ol>) elementen staan die geen lijstitems (<li>) zijn, wat de structuur van de lijst breekt. Alleen <li>-elementen en scriptondersteuningselementen zoals <script> en <template> mogen in lijsten staan om de juiste HTML-structuur te behouden.)

- 6. Gebruikt ARIA-rollen voor incompatibele elementen.

(Dit betekent dat ARIA-rollen (die helpen bij de toegankelijkheid) worden toegepast op elementen die niet geschikt zijn voor die rol. ARIA-rollen worden gebruikt om schermlezers te vertellen wat de functie van een element is, maar als ze verkeerd worden gebruikt, kan dit verwarrend zijn voor de gebruiker.)

<h2>Oplosssingen:</h2>

- 1. <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">

- 2. <p style="color: #000000; background-color: #ffffff;">Goed leesbare tekst</p>

- 3. <a href="index.html">Klik hier</a>

- 4. <label for="keuzes">Kies een optie:</label>
     <select id="keuzes">
     <option value="1">Optie 1</option>
     <option value="2">Optie 2</option>
     </select>

- 5. <ul>
     <li>Item 1</li>
     <li>Item 2</li>
     </ul>

- 6. <button>Klik hier knop</button>

<h2>Goede uitkomsten:</h2> 

- [aria-*]-kenmerken komen overeen met hun rollen
- [aria-hidden="true"] is niet aanwezig in het document <body>
- [role]-elementen bevatten alle vereiste [aria-*]-kenmerken
- [aria-*]-kenmerken bevatten geldige waarden
- [aria-*]-kenmerken zijn geldig en niet verkeerd gespeld
- Knoppen hebben een toegankelijke naam
- Afbeeldingselementen bevatten [alt]-kenmerken
- button- link- en menuitem-elementen hebben toegankelijke namen
- ARIA-kenmerken worden gebruikt zoals aangegeven voor de rol van het element
- [aria-hidden="true"]-elementen bevatten geen focusbare onderliggende elementen
- Elementen gebruiken alleen toegestane ARIA-kenmerken
- [role]-waarden zijn geldig
- ARIA tooltip-elementen hebben toegankelijke namen
- Document bevat een <title>-element
- <html>-element bevat een [lang]-kenmerk
- <html>-element bevat een geldige waarde voor het [lang]-kenmerk
- Formulierelementen hebben bijbehorende labels
- Links zijn te onderscheiden zonder afhankelijk te zijn van kleur.
- Lijstitems (<li>) zijn geplaatst tussen bovenliggende <ul>-, <ol>- of <menu>-elementen
- Geen element dat een [tabindex]-waarde heeft die groter is dan 0
- Tikdoelen zijn groot genoeg en hebben voldoende lege ruimte.
- Kopelementen worden weergegeven in aflopende volgorde
- Er worden geen beëindigde ARIA-rollen gebruikt
- Afbeeldingselementen hebben geen [alt]-kenmerken die overbodige tekst bevatten.

<h2>Handmatig testen:</h2>

<h3>Documentatie</h3>

<h2> -1. Keyboard navigatie:</h2>

Tabvolgorde: De tabvolgorde volgt over het algemeen de DOM-structuur, maar er zijn gevallen waar de focus niet duidelijk is.
Focus-indicatoren: Interactieve elementen missen een duidelijke focusindicator, wat het moeilijk maakt om te weten waar de focus zich bevindt.

<h2> -2. Screen Reader-test (NVDA/VoiceOver):</h2>

Navigatie: De screen reader kan sommige knoppen in het menu niet goed lezen.
Afbeeldingen: Niet alle afbeeldingen hebben alternatieve tekst, wat verwarrend is voor schermlezers.
Kopteksthiërarchie: De volgorde van de koppen is niet consistent, waardoor de navigatie voor schermlezers moeilijk is.

<h2> -3. Interactieve elementen:</h2>

Headings: De kopstructuur volgt niet de aanbevolen hiërarchie. Bepaalde koppen zoals <h4> worden zonder duidelijke reden overgeslagen.
Landmarks: Niet alle secties van de pagina zijn duidelijk gemarkeerd met landmarks zoals <nav>, <main>, en <footer>, wat navigatie met een screen reader kan bemoeilijken.

<h2> -4. Headings en Landmarks:</h2>

Focusbaar maken: Niet alle knoppen en interactieve elementen zijn correct gefocust. Sommige elementen zijn visueel aanwezig, maar niet toegankelijk via het toetsenbord.





