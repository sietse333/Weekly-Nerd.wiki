## TypeScript

Sommige talen laten programma's met fouten helemaal niet toe. Fouten in code detecteren zonder deze uit te voeren, wordt statische controle genoemd . Bepalen wat een fout is en wat niet is gebaseerd op het soort waarden waarop wordt gewerkt. Dit staat bekend als statische typecontrole.

TypeScript controleert een programma op fouten voordat het wordt uitgevoerd en doet dit op basis van het soort waarden. 
Het is een statische typecontrole. Hier onder is een voorbeeld van een fout die TypeScript zal vinden. 

Hier een spel fout in Heigth
```
const obj = { width: 10, height: 15 };
const area = obj.width * obj.heigth;
```
En hier het antwoord van TypeScript
```
const obj = { width: 10, height: 15 };
const area = obj.width * obj.heigth;

Property 'heigth' does not exist on type '{ width: number; height: number; }'. Did you mean 'height'?
```

Het laat ook andere fouten zien zoals:

```
let a = (4
')' expected
```

In TypeScript kan je variabelen ook een vaste waarde geven zodat er niet iets anders gebruikt kan worden.

```
Var naam:string = 'Sietse'
const hobbies:string[] = ['gamen', 'muziek', 'Lezen']

```
Dit is super handig in teamverband. Al werk je met ze 6e in hetzelfde verband is het bijna logisch dat je je variabelen soms verkeerd krijgt. Nu hoef je alleen je muis erop te houden en het zal je precies laten zien wat TypeScript verwacht. Of al maak je wel een fout krijg je gelijk in je editor al te zien wat je fout hebt gedaan. 

Ik hoop in mijn stage ook met TypeScript te werken want dit is volgens mij heel handig al heb je het onder de knie

## Screenreaders

### Wat is een screenreader

Een screenreader werkt door de informatie die op het scherm staat om te zetten naar spraak met een computergestuurde stem. Het gebruik kan ook gecombineerd worden met een brailleleesregel, zodat de gebruiker de tekst kan lezen. Hierbij leest de screenreader niet alleen lopende tekst, maar ook de tekst in bijvoorbeeld knoppen, links en menu's. Hierdoor wordt het mogelijk om alle functionaliteit van de computer te ontsluiten als de maker hierop bedacht is. Het is goed om te beseffen dat het gebruik van een screenreader in het begin vaak als overweldigend en intensief wordt ervaren. Vooral de ogenschijnlijke stortvloed aan woorden zijn we niet gewend te verwerken, maar ook op het gebied van bediening komt er veel op je af.

Daarom als developer moet je het zo gemakkelijk mogelijk maken.

### Wat kan je doen?

Als eerste moet je zorgen dat je HTML goed is opgebouwd en semantisch correct. Dit geeft logische structuur waar een screenreader veel aan heeft. Verder is het handig om een skiplink toe te voegen. Een skiplink is een onzichtbare link bovenaan de DOM die de gebruiker direct naar de belangrijke content zal verplaatsen. Dit is super handig al heb je terugkerende gebruikers zodat ze niet de heletijd door de navigatie heen moeten tabben. 

Dat is het volgende punt. Veel mensen gebruiken de tab knop om je pagina te navigeren. Test dit en zorg dat je hele website werkt hiermee. Ook moet je testen dat alles werkt doormiddel van de enter knop. Het kan zijn dat bepaalde functies niet goed reageren op de tab knop. Ook sommige pop up boxes kan de screenreader niet lezen en daar zou de gebruiker nooit uit kunnen komen.

Koppen, landmarks, links en zoeken binnen een pagina behoren tot de meest gebruikte methoden om snel inhoud te vinden.

De drie belangrijkste stukjes informatie zijn:

* Naam: Dit kan een zichtbare tekst zijn zoals een label in een knop, maar het kan ook onzichtbaar gekoppeld zijn als er bijvoorbeeld een icoontje gebruikt wordt.
* Rol: Met welk type element hebben we te maken? Bijvoorbeeld een knop, afbeelding, menu of het venster van een programma.
* Waarde: De status van het element. Is het actief, geselecteerd of juist uitgeschakeld.

### Hoe test ik het?

Dat is heel simpel. Windows heeft een ingebouwde screenreader genaamd verteller. Al zet je het aan krijg je een menu die exact uitlegt wat het kan en de verschillende key commands. Apple heeft ook zoiets in het toegankelijkheid menu. Maar er zijn uiteraard ook andere opties. Ik heb een project afgelegd met een slecht ziende vrouw en zei gebruikte JAWS. JAWS is wel heel duur dus dat kan soms wat moeilijk zijn om mee te testen.



