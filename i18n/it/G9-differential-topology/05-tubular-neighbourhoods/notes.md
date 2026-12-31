---
title: Note
source: content/G9-differential-topology/05-tubular-neighbourhoods/notes.md
source_hash: "4b3a7d7e"
translator: agent
reviewed_by: ""
---

## Storia

Whitney costruì la teoria delle varietà in $\mathbb{R}^N$ nel 1936 e usò un intorno di una sottovarietà con una proiezione su di essa [@whitney1936, Parte IV]. Thom fece del tubo di una sottovarietà uno strumento: nel suo articolo del 1954 le applicazioni verso una sfera e le sottovarietà con un riferimento si ricavano l'una dall'altra [@thom1954]. Il Capitolo 8 racconta questa storia. Il teorema di prolungamento dell'isotopia risale anch'esso a Thom. Cerf lo afferma nell'introduzione del suo lungo articolo sugli spazi di embedding, dove dimostra un teorema più generale [@cerf1961]. Palais e Cerf trovarono in modo indipendente il teorema del disco, e la nota di Palais ha quattro pagine [@palais1960].

Il teorema di Ehresmann sulle submersioni si trova nella sua lezione sulle connessioni al Séminaire Bourbaki [@ehresmann1951]. Il suo enunciato richiede una varietà compatta in alto, oppure fibre compatte e connesse, e la dimostrazione ha bisogno di un'applicazione propria. Il reach è dovuto a Federer [@federer1959]. lo introdusse per insiemi chiusi, non solo per sottovarietà, e trovò la formula nella parte 4 del @thm:tubn-reach. Il risultato dell'@exr:tubn-tischler è dovuto a Tischler [@tischler1970].

## Dove porta

Il Capitolo 6 usa il metodo del @thm:tubn-ehresmann per una funzione su una varietà compatta. Tra due valori critici non succede nulla, poiché lì la funzione è una submersione propria. Il Capitolo 7 costruisce varietà da manici. Incolla lungo una parte del bordo, quindi ha bisogno della @prop:tubn-corners, e per la @prop:tubn-isotopic-gluing conta solo la classe di isotopia dell'applicazione di incollaggio. Il Capitolo 9 allontana una sottovarietà da un'altra. Il movimento è dapprima un'isotopia di un disco, e il @thm:tubn-isotopy-extension lo prolunga alla varietà intera. Nel Capitolo 10 le applicazioni di incollaggio di due dischi danno varietà omeomorfe a una sfera ma non diffeomorfe ad essa.

Un nodo è una circonferenza in $S^3$ a meno di isotopia ambiente, e il @cor:tubn-complements fa del complementare del nodo un invariante. G18 studia i nodi in questo modo. L'incollaggio di un toro solido nell'esterno di un nodo comincia da lì con l'@ex:tubn-solid-tori.

Mathlib [@mathlib2026] contiene embedding lisci, partizioni dell'unità, l'unicità delle soluzioni di un'equazione che dipende dal tempo e fibrati. Non contiene tubi, non contiene contorni, non contiene isotopie e non contiene reach.

## Altri libri

Hirsch [@hirsch1976, Capitoli 4 e 8] tratta tubi, contorni e isotopie, e lavora con applicazioni di classe $C^r$. Kosinski [@kosinski1993, Capitoli 3 e 6] passa dalle isotopie direttamente alle somme connesse e ai manici. incolla due varietà lungo un disco forato invece che lungo una sfera, così non serve un contorno. Lee [@lee2013, Capitoli 6 e 9] contiene i tubi in $\mathbb{R}^n$, i flussi che dipendono dal tempo e il teorema del contorno, con tutti i dettagli. Milnor [@milnor1965] sposta un punto in un altro con un'isotopia, e per il grado questo lemma basta.
