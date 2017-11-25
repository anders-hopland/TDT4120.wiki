# Datastrukturer
Lenkede lister
* Pekere til neste objekt
* Kan lenke både fram, tilbake og begge
* Lett å sette inn og ta ut, bare endrer pekere

## Prioriteteskøer
* LIFO eller FIFO
* Stakk eller kø

## Hashing
* Brukes til adressering og komprimering
* Kollisjonshåndtering i hashing
  * Chaining med lenket liste
  * Dette kan bli tregt om du må chaine mange elementer etter hverandre, noe som kan medføre lineær oppslagstid
  * Extendable hashing
    * Påføre ny hashfunksjon
  * Øke adresserommet
  * En god hashfunksjon unngår kollisjoner

## Rotfaste rotstrukturer
* En heap blir representert som et fancy array
* Heapegenskapen: I en max heap har alle barnenoder lavere verdi enn foreldrenoden
* Max heapify
* Heap sort bruker lite minne, mye mindre enn feks merge sort

## Binærsøketre
* Binærsøketreegeneskapen: I et binærsøketre har alle noder i det venstre subtreet til en node mindre verdier enn noden selv.

## Traversering av grafer
* Dybde først søk
  * Går så langt den kommer, så går den bak og prøver neste i veikrysset
  * Topologisk sortering, rekkefølge på hva som må skje etter hverandre
* Bredde først søk
  * Går et steg i alle retninger den klarer i hver iterasjon, sikrer å finne korteste vei i ikke vektede grafer
* Dijkstra
* DAG shortest path
* Minimale spenntrær
  * Kruskal, finne billigste kanter, ikke sekvensielt
  * Prim, finne billigste kant, sekvensielt
  * Begge er grådige algoritmer

## Relaxing (Ikke spesielt avslappende)
* Bellman Ford bruker Relax på alle kanter. Kan ha negative sykler
* Bellman Ford kan brukes til å finne ut om en graf har negative sykler

## Korteste vei - alle til alle
* Kan kjøre Dijkstra eller Bellman Ford fra alle noder, men det finnes bedre løsninger.
* Floyd Warshall er den beste algoritmen i dette tilfellet, og har kjøretid Theta(V^3)
  * Distansematrise
  * Sekvensmatrise



