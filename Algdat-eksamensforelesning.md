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

## Dynamisk programmering
* 0-1 knapsack er et eksempel på dynamisk prgrammering
* Brukes blant annet i fibonacci tall, for å få ut riktig resultat. Fibonacci blir eksponentielt
* Løser problemer som er satt sammen av tidligere løste problemer.
* Vi må ha:
  * Optimal substruktur
  * Overlappende delproblemer
* Flere DP algoritmer fra andre deler av pensum:
  * Floyd Warshall
  * Bellman Ford
  * DAG shortest path
  * For å ha optimal substruktur må delproblemene være uavhengig

## Grådighet
* Aktivitetsutvalg
* Må ha optimal substruktur.
* Ved å ta lokalt optimale valg, vil summen av optimale grådige lokale valg bli det globalt beste valget.
* En grådig algoritme er optimal hvis
  * Problemet har grådighetsegenskapen
  * Problemet har optimal susbtruktur (Løs problemet og sett det sammen i dag. 
* Fractional knapsack er et eksempel på en grådig algoritme.
* Huffman codes
  * Brukes til bla komprimering
    * Ser på frekvensen av forekomster av noder.
    * Kan feks komprimere tekst.

## Sortering
* Nedre grense for sammenligningsbasert sortering er Omega(n * lg(n))
* Sortering i lineær tid har begrensninger som kun heltall og innenfor en gitt range eller sannsynlighetsfordeling
* Radix Sort
  * Radix betyr siffer
  * Består av to sorteringsalgoritmer
  * Sorterer siffer etter siffer, og bruker counting sort som en subrutine for sorteringen
  * Tre sorteringsalgoritmer medlineær kjøretid, radix, bucket og counting sort
### Seleksjonsproblemet
* Finn det n-te elementet i en usortert sekvens
  * Randomized Select: average case O(n)
  * Select: Average case O(n)
  * Bruker samme partition, men velger pivot på forskjellig måte

## NP
### Problemer og probleminstanser
* Problem: Et generelt problem. Feks shortest path, knapsack, TST
* Probleminstans: En spesiell utgave av input

### Beslutningsproblem vs optimaliseringsproblemer
* Beslutningsproblem: Krever et ja/nei svar. Finnes det en vei med lengde d fra u til v
* Optimaliseringsproblem: Finn korteste vei fra u til v

### Problemklasser
* **NP**: Problemer som kan verifiseres i polynomisk tid (gitt en løsning)
* **P**: Problemer som kan løses (og dermed verifiseres) i polynomisk tid
* **NPH** (NP hard): Problemer som er minst like vanskelig som alle andre problemer i NP
* **NPC**: Problemer som er minst like vanskelig som alle andre problemer i NP, og kan verifiseres i polynomisk tid

### Reduksjoner
* Gitt to problemer, A og B, hvor vi ønsker å redusere B til A. Å redusere B til A betyr at vi kan gjøre om en instans av problem B til en instans av problem A
* Reduser fra et kjent NP problem til ditt eget problem
* **NB!** Viktig å redusere riktig vei!
* **NB!** Begge problemer må gi samme svar (ja/nei) for en gitt instans

### Clique
* Gitt en graf G, finnes det en subgraf G´av størrelse k der for hvert par av noder i G, går det en kant mellom dem

### Vertex Cover


### TSP (Traveling salesman problem)


### Subset Sum







