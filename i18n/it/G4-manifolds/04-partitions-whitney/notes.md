---
title: Note
source: content/G4-manifolds/04-partitions-whitney/notes.md
source_hash: "74e8a670"
translator: agent
reviewed_by: ""
---

## Storia

Gli articoli di Whitney degli anni trenta resero la varietà astratta una disciplina a sé stante. Nel 1936 definì una varietà differenziabile mediante carte e dimostrò che ognuna ha un embedding in qualche $\mathbb{R}^N$, dapprima con $N = 2n + 1$ [@whitney1936]. La dimostrazione ricopre la varietà con un numero finito di carte nel caso compatto e costruisce funzioni lisce che valgono $1$ su un insieme e $0$ all'esterno di un altro, che sono le funzioni a gobba della @sec:pou-bumps. Nel 1944 abbassò la dimensione a $2n$ eliminando i punti doppi di un'immersione uno alla volta, il trucco di Whitney [@whitney1944]. Un anno prima dell'articolo del 1936 aveva costruito una funzione di classe $C^1$ sul piano che non è costante su un arco connesso dei suoi punti critici [@whitney1935b]. Questo esempio mostra che serve un po' di liscezza nel teorema di Sard.

La misura dei valori critici fu studiata da A. P. Morse per le funzioni e da Brown nel 1935, che dimostrò che i valori regolari di un'applicazione liscia sono densi [@brown1935]. Sard dimostrò nel 1942 che hanno misura nulla, sotto la condizione ottimale sulla regolarità della @sec:pou-sard [@sard1942]. La dimostrazione del @thm:pou-sard è quella del libro di Milnor del 1965 [@milnor1965], che dà anche il grado modulo $2$ e la dimostrazione del teorema di Brouwer della @sec:pou-degree-mod-2.

Brouwer dimostrò il suo teorema del punto fisso nel 1911, con il grado di un'applicazione che definì nello stesso articolo mediante l'approssimazione simpliciale [@brouwer1911]. Cairns triangolò le varietà lisce nel 1935 [@cairns1935] e Whitehead dimostrò nel 1940 che una varietà liscia ammette una triangolazione liscia unica a meno di suddivisione [@whitehead1940]. Boy trovò la sua immersione del piano proiettivo in $\mathbb{R}^3$ nella tesi del 1901, pubblicata nel 1903, da studente di Hilbert, che gli aveva chiesto di dimostrare che un'immersione così non esiste [@boy1903].

## Dove porta

Le partizioni dell'unità tornano in ogni capitolo successivo che ha bisogno di un oggetto globale costruito a partire da oggetti locali. Il Capitolo 5 estende i campi vettoriali da un insieme chiuso e usa una funzione di esaustione per stabilire quando i flussi sono completi. Il Capitolo 6 introduce un prodotto scalare liscio su ogni fibrato vettoriale, e il Capitolo 7 costruisce una metrica riemanniana su ogni varietà nello stesso modo. Il Capitolo 9 definisce l'integrale di una forma differenziale mediante una partizione dell'unità subordinata a un atlante orientato, e la usa per dimostrare il teorema di Stokes. L'approssimazione mediante applicazioni lisce e omotopie lisce della @sec:pou-transversality permette al Capitolo 10 di definire la coomologia di de Rham come invariante di omotopia e il grado intero di un'applicazione. Il teorema di Sard dà i valori regolari e quindi gli insiemi di livello regolari del Capitolo 3, per quasi ogni valore. Nella teoria di Morse mostra che quasi ogni funzione ha solo punti critici non degeneri.

## Altri libri

[@lee2013, Capitolo 2] tratta le funzioni a gobba, le partizioni dell'unità e le funzioni di esaustione come qui, e [@lee2013, Capitolo 6] tratta il teorema di Sard, l'embedding di Whitney, i teoremi di approssimazione e la trasversalità. [@tu2011, Capitolo 13] dà le partizioni dell'unità con più calcoli. [@milnor1965] è un libro breve che va dal teorema di Sard al grado modulo $2$, al grado intero e al teorema di Hopf, con pochi prerequisiti. [@guillemin1974] fa della trasversalità il suo strumento principale, con i numeri di intersezione modulo $2$ dell'@exr:pou-intersection-mod-2 e molti esercizi.

Mathlib contiene le funzioni a gobba della @sec:pou-bumps come `SmoothBumpFunction`, e le partizioni dell'unità lisce come `SmoothPartitionOfUnity`, con `SmoothPartitionOfUnity.exists_isSubordinate` per l'esistenza su una varietà modellata su uno spazio di dimensione finita [@mathlib2026]. Il lemma di Urysohn liscio della @prop:pou-cutoff è `exists_contMDiffMap_zero_one_of_isClosed`, oggetto dell'@exr:pou-lean. L'embedding di una varietà compatta in un qualche $\mathbb{R}^N$, come nella @prop:pou-compact-embedding, è `exists_embedding_euclidean_of_compact`. Per il teorema di Sard, Mathlib contiene il passo secondo cui un'applicazione di classe $C^1$ manda un insieme di misura nulla in un insieme di misura nulla, `MeasureTheory.addHaar_image_eq_zero_of_differentiableOn_of_addHaar_eq_zero`. Contiene anche il caso delle applicazioni il cui determinante jacobiano si annulla su un insieme, `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`, che dà il teorema di Sard quando le dimensioni sono uguali.
