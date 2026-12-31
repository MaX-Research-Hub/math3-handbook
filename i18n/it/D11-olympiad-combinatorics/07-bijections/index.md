---
title: Biiezioni e identità combinatorie
source: content/D11-olympiad-combinatorics/07-bijections/index.md
source_hash: "3e786b34"
translator: agent
reviewed_by: ""
---

Taglia un esagono in quattro triangoli con tre diagonali che non si intersecano, come nel primo riquadro della @fig:bij-opening. Metti un punto in ogni triangolo e unisci i punti di due triangoli che condividono un lato. Il triangolo sulla base è una radice, e ogni triangolo ha al massimo due vicini sopra di esso, uno attraverso il lato sinistro e uno attraverso il lato destro. Così i punti formano un albero binario, disegnato di nuovo nel secondo riquadro. Nel terzo c'è il cammino di Dyck dello stesso albero, dal Capitolo 7 di D1. Ciascuno dei tre oggetti restituisce gli altri due, quindi le tre famiglie hanno la stessa cardinalità.

::: figure fig:bij-opening {fig=d11-bij-opening}
Un oggetto in tre forme. Primo riquadro: una triangolazione di un esagono con vertici da 0 a 5, e l'albero duale dei suoi triangoli, con la radice nel triangolo sulla base. Secondo riquadro: lo stesso albero binario con quattro nodi. Terzo riquadro: il suo cammino di Dyck $UUDUDDUD$, ottenuto dalla regola $w(T) = U \, w(L) \, D \, w(R)$.
:::

Una biiezione dimostra che due insiemi hanno la stessa cardinalità, e spesso spiega il perché. In un problema olimpico la biiezione di rado è data. Devi trovarla, e per cercarla ci sono poche mosse tipiche. Taglia un oggetto in un punto naturale, come il primo ritorno di un cammino. Ruota l'oggetto e scegli la rotazione buona. Accoppia oggetti di segno opposto, in modo che le coppie si cancellino. Oppure manda molti oggetti in uno solo e conta quanti vanno in ciascuno.

La Sezione 1 richiama la dimostrazione biiettiva e risolve le lampade dell'IMO 2008 con un'applicazione che è $2^{k-n}$ a 1. La Sezione 2 collega direttamente le famiglie di Catalan e dimostra il lemma del ciclo, che conta le rotazioni buone di una sequenza. La Sezione 3 trasforma somme alternate in conteggi con involuzioni, e dà due dimostrazioni sulle dismutazioni. La Sezione 4 dà il teorema di Glaisher sulle partizioni e la dimostrazione di Franklin del teorema pentagonale di Eulero. La Sezione 5 usa applicazioni che non sono biiezioni: un'iniezione per le permutazioni dell'IMO 1989, e una traslazione per i sottoinsiemi dell'IMO 1995.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che due insiemi hanno la stessa cardinalità con una biiezione, e trovare l'applicazione inversa per verificarlo;
- contare con un'applicazione che è $k$ a 1, come nelle lampade dell'IMO 2008, Problema 5;
- passare tra cammini di Dyck, alberi binari, parentesi e triangolazioni, e contare le rotazioni buone di una successione con il lemma del ciclo;
- valutare una somma alternata con un'involuzione che accoppia oggetti di segno opposto, e contare le dismutazioni in questo modo;
- dimostrare identità di partizioni con l'applicazione di Glaisher e con la mossa di Franklin sui diagrammi di Ferrers;
- dimostrare una disuguaglianza con un'iniezione, e dividere un insieme in orbite di una traslazione, come nell'IMO 1989, Problema 6 e nell'IMO 1995, Problema 6.

## Prerequisiti

Ti servono la [[bijective-proof|dimostrazione biiettiva]] e il [[double-counting|doppio conteggio]] del Capitolo 1 di D1, e i [[binomial-coefficient|coefficienti binomiali]] del Capitolo 7 di F1. La Sezione 2 usa i [[catalan-number|numeri di Catalan]], i [[lattice-path|cammini sulla griglia]] e il [[ballot-problem|problema del ballottaggio]] dei Capitoli 3 e 7 di D1, e il lemma del ciclo per la somma 1 del Capitolo 5. La Sezione 3 usa le [[permutation|permutazioni]], le [[derangement|dismutazioni]] e il [[inclusion-exclusion|principio di inclusione-esclusione]] dei Capitoli 2 e 5 di D1. La Sezione 4 usa le [[integer-partition|partizioni di un intero]] e la [[conjugate-partition|partizione coniugata]] dei Capitoli 7 e 8 di D1.
