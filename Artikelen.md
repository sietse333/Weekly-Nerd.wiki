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

