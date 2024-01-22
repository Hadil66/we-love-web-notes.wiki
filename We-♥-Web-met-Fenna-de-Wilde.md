Fenna de Wilde -> Creative frontend developed. Momenteel werkend bij Bakken & Beck

In de digitale wereld krijgen esthetiek en vloeiende animaties vaak alle aandacht. Toch is er een cruciaal aspect dat vaak over het hoofd wordt gezien maar wel onze volle aandacht verdient -> toegankelijk

### Toegankelijkheid waardes hoe je je website toegankelijker kan maken:
1. Focus state
2. Aria attributes
3. Kleurcontrast
5. Modal + overlay
6. Lettergroottes
7. Lijnlengtes
8. Alt-text
9. Semantische code

Focus state voor keyboard gebruikers
Interface met een muis of touch input

Je kunt een focus state toevoegen door :focus-visible te gebruiken. Dit is specifiek gericht voor toetsenbord gebruikers

Het is beter om geen globale styling te gebruiken, maar het per element te definiëren ook is het het duidelijkst als je in ieder geval altijd een outline gebruikt

Als je hover gebruikt moet je ook :focus-visible gebruiken

### Aria attributes

#### Aria-label 
Aria-label geeft een label of beschrijvende tekst voor een elementen die geen zichtbare label hebben. Het is handig voor ui-elementen zoals buttons met icons.

#### Aria-controle 
Aria controle attribuut wordt gebruikt om een bedieningselement te koppelen aan het element dat het controleert.

#### Aria-expandend 
Aria-expandend attribuut geeft de status aan van een element dat het kan worden uitgeklapt en ingeklapt, zoals dropdown menu

#### Aria-live 
Aria-live attribuut vertelt de screen reader om dynamische veranderingen aan te kondigen en kent 3 waardes:
- Off -> geen aankondigingen;
- Polite- eerst uitpraten daarna wijzigingen aankondigen;
- Assertive-> onmiddellijk aankondigen aanpassen;

### Carrousels
Carrousel container moet een role=“region” hebben of het semantische element section. Daarnaast moet het aria-roledescription=“carousel” hebben en een aria-labelledby of arialabel die bedacht is

De carrousel slide moet een role=“group” hebben. Daarnaast moet het een aria-roledescription=“slide1” hebben

Wanneer een slide niet zichtbaar is op het scherm, moet deze verborgen worden voor alle gebruikers door aria-hidden=“true” met een tabindex=“-1”

Geen listitems je gebruiken voor je carousel. Als je solides verbergt.

De carousel controle moet een role=“group” hebben. Daarnaast moet het ook een aria-label hebben die aangeeft waarvoor de controls bedoeld zijn