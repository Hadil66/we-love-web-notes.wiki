# Code en documentatie review

**Het doel van deze opdracht is om meer inzicht te krijgen in mijn eigen capaciteiten, en die van anderen. Ik heb bij drie studenten in hun repositories gekeken. Ik heb gekeken naar de HTML, CSS en de documentatie.**
 
## [Jason](https://github.com/Jason2426)

### Documentatie

Als eerst heb ik de repository van Jason bekeken, specifiek [the client website](https://github.com/Jason2426/the-client-website). Wat mij meteen opviel was de READ.ME. Ik heb zelf niet vaak een READ.ME geschreven en dat heeft Jason wel. Alles is duidelijk beschreven en hij laat zien hoe hij te werk is gegaan. Ook heeft hij een bronnenlijst toegevoegd.

![6SqvX0KUSF](https://github.com/Hadil24A/we-love-web-notes/assets/144008714/3adf7b57-2bf9-41ad-9f00-6ab24734ea05)

### CSS

Ook heb ik in de code gezien dat Jason bij de grid template een minmax gebruikt. Ik heb dat nooit gebruikt en weet nu dat het betekent dat een kolom kan stretchen tot er genoeg ruimte is voor een andere kolom.

Jason heeft ook aan CSS nesting gedaan. Dat hebben we deze week gehad, maar ik wist er zelf niks over en heb het zelf ook nog niet gebruikt.

`   & a {`

`grid-template-columns: repeat(2, minmax(0, 1fr));`

### HTML

In de HTML ben ik niets bijzonders tegengekomen.

### BRONNEN

* https://github.com/Jason2426/the-client-website/tree/d12751a82a289456264d11ce697373dd1fe1bba5
* https://github.com/Jason2426/the-client-website/blob/d12751a82a289456264d11ce697373dd1fe1bba5/styles/styles.css#L58-L59
* https://github.com/Jason2426/the-client-website/blob/d12751a82a289456264d11ce697373dd1fe1bba5/styles/styles.css#L16-L34


## [Gita](https://github.com/gitazeinstra)

Ik heb in [the client website](https://github.com/gitazeinstra/the-client-website) repository van Gita gekeken, de HTML en CSS.

### HTML

Ik heb gezien dat dat ze ID selectors gebruikt. Daar heb ik zelf niet aan gedacht. Ik heb alleen class selectors gebruikt. Ook zag ik dat Gita `data-aos` en `blockquote` in haar code heeft staan. Ik heb geleerd dat aos animation on scroll betekent, het maakt het mogelijk om elementen te animeren terwijl je naar boven en naar boven scrolt. `blockquote` laat zien dat een de tekst een quote is. 

### CSS

Ook zag ik dat Gita media screen gebruikt, terwijl ik alleen media gebruik voor de media query. Media screen is specifiek voor schermen.
` media screen @media  screen and (max-width: 700px)`
Ik zag ook clip-path in de CSS van Gita. Ik heb het opgezocht op [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/clip-path) en ik ben te weten gekomen dat je daarmee de vorm van een SVG defineert.
 
`clip-path: polygon(100% 0%, 0% 0% , 0.00% 97.54%, 2.00% 97.47%, 4.00% 97.26%, 6.00% 96.92%, 8.00% 96.46%, 10.00%
    95.89%, 12.00% 95.22%, 14.00% 94.48%, 16.00% 93.67%, 18.00% 92.83%, 20.00% 91.98%, 22.00% 91.13%, 24.00% 90.32%,
    26.00% 89.56%, 28.00% 88.87%, 30.00% 88.28%, 32.00% 87.79%, 34.00% 87.42%, 36.00% 87.18%, 38.00% 87.08%, 40.00%
    87.12%, 42.00% 87.29%, 44.00% 87.60%, 46.00% 88.04%, 48.00% 88.59%, 50.00% 89.23%, 52.00% 89.96%, 54.00% 90.75%,
    56.00% 91.59%, 58.00% 92.44%, 60.00% 93.29%, 62.00% 94.11%, 64.00% 94.89%, 66.00% 95.59%, 68.00% 96.21%, 70.00%
    96.72%, 72.00% 97.12%, 74.00% 97.39%, 76.00% 97.52%, 78.00% 97.52%, 80.00% 97.37%, 82.00% 97.10%, 84.00% 96.69%,
    86.00% 96.17%, 88.00% 95.54%, 90.00% 94.83%, 92.00% 94.05%, 94.00% 93.22%, 96.00% 92.37%, 98.00% 91.52%, 100.00%
    90.69%);`

Gita heeft ook scroll up button gemaakt, wat ik een goed idee vind en eigenlijk zelf ook in mijn site wilde doen. Ik heb nu gezien hoe dat moet:
` <a href="#home" class="scroll-up">↑</a>`

![f26lAZaJ1r](https://github.com/Hadil24A/we-love-web-notes/assets/144008714/f2d3ac86-c601-4742-9175-474e138fdfe1)

### DOCUMENTATIE

In de wiki van the client website laat Gita zien dat ze veranderingen aanbrengt aan de HTML nadat ze het door de validator heeft gehaald. Ik heb dat niet zo gedaan. Gita laat de veranderingen zien terwijl ik de errors laat zien.
### BRONNEN

* https://github.com/gitazeinstra/the-client-website
* https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/index.html#L272
* https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/index.html#L272
* https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/styles/styles.css#L490-L505
* https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/styles/styles.css#L129-L139
* https://github.com/gitazeinstra/the-client-website/wiki/%F0%9F%A7%AA-Testen 

## [Jesse](https://github.com/OvenMagnetron)

### CSS

Ik heb naar de [look and feel custum properties](https://github.com/OvenMagnetron/look-and-feel-custom-properties) repository van Jesse gekeken. Wat mij opviel is dat hij voor de input ook nog andere elementen gebruikt zoals value en checked. Checked geeft aan dat een <input>-element vooraf geselecteerd moet zijn wanneer de pagina wordt geladen.
Ook gebruikt Jesse een (var) voor meerdere dingen. Niet allen de kleur. [Zie hier. ](https://github.com/OvenMagnetron/look-and-feel-custom-properties/blob/15384d281dd020010093bcec9c4b67a90cd7f299/styles/style.css#L156) [Nog een voorbeeld.](https://github.com/OvenMagnetron/look-and-feel-custom-properties/blob/15384d281dd020010093bcec9c4b67a90cd7f299/styles/style.css#L187)

Wat ik nog meer opviel was de carousel. Ik heb geleerd hoe je dat moet maken. [Zie hier de carousel](https://github.com/OvenMagnetron/look-and-feel-custom-properties/blob/15384d281dd020010093bcec9c4b67a90cd7f299/styles/style.css#L228-L262)

### HTML

In de HTML zie ik dat Jesse een `<i>` tag gebruikt. Ik heb het op [MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i) opgezocht en ik ben te weten gekomen de `<li>` geeft aan dat de tekst afwijkt van de normale tekst.

`<i class='bx bx-bell icon'></i>`

### BRONNEN

* https://github.com/OvenMagnetron/look-and-feel-custom-properties
* https://github.com/OvenMagnetron/oba/blob/73b8fd0258fd2840e060a88a76e7259e82ac05d8/welkom/index.html#L72

## Wat heb ik bij mijzelf opgemerkt dat anderen niet hebben.

Wat ik bij mijzelf heb gezien en niet bij andere is de toggle button voor dark mode en contrast mode. Ik heb de huisstijl behouden, maar toch toegankelijk gemaakt door het maken van een contrast mode. 


### BRONNEN
