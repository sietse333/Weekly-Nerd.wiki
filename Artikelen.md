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
