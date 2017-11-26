Nedre grense på sammenligningsbaserte algoritmer er n * lg(n). Dette kan forbigås med ikke sammenligningsbaserte algoritmer. En sorteringsalgoritme sies å være stabil om ved to like elementer, så blir rekkefølgen de var i den originale sekvensen beholdt. Counting sort fungerer kun på heltall, mens bucket og radix sort sort også fungerer på strenger.

# Sorteringsalgoritmer

## Counting sort
* Counting sort krever at du har nøkler innenfor en gitt range. 
* Algoritmen
  * Første iterasjon: Initialiser et array i lengde n med 0
  * Andre iterasjon: Telle antall forekomster av hvert tall
  * Tredje iterasjon: Sorter sekvensen
* Viktig at rangen er liten, da det blir laget et array som er like stort som rangen av tall. Feks 10 tall emllom 1 og 100000 ville hatt elendig kjøretid.
* Tidskompleksitet O(n + k)
* Plass kompleksitet O(n + k)


## Bucket sort
* Bucket sort er nyttig når input er jevnt fordelt over en mengde
* Sett input inn i ulike "bøtter" etter hvilken verdi de har. Deretter sorter hver enkelt bøtte ved hjelp av insertion sort. Siden vi må sortere så små mengder med insertion sort, blir kjøretiden lineær. Dette er grunnen til at input må være uniformt fordelt, hvis ikke blir kjøretiden nærmere n^2.

## Radix sort
* Sorter hvert siffer etter hverandre
* Kan også sortere strenger siden bokstaver kan bli gjort om til tall fra 1-29
* Kjøretid O(n * k), noe som vil si at den er kvadratisk ved k = n, som feks ved n tall i et n-talls system