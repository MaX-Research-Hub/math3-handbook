---
title: Note
source: content/G1-topology/03-subspaces-products-quotients/notes.md
source_hash: "8139f375"
translator: agent
reviewed_by: ""
---

## Storia

Il nastro di Möbius è più antico della topologia generale. Johann Benedict Listing descrisse un nastro con una sola faccia in un articolo del 1862 sul censimento dei complessi spaziali [@listing1862]. August Ferdinand Möbius descrisse la stessa superficie in un articolo del 1865 sul volume dei poliedri [@mobius1865]. Tutti e due la trovarono incollando gli estremi di una striscia dopo mezzo giro, l'incollamento della @fig:spq-gluing-words (d).

I prodotti di infiniti spazi arrivarono dopo. Nel 1930 Andrey Tychonoff prese il prodotto di qualsiasi famiglia di copie dell'intervallo chiuso $[0, 1]$. Gli diede la topologia in cui un aperto della base vincola un numero finito di coordinate, e dimostrò che questo prodotto è compatto [@tychonoff1930]. Usò questi cubi per mostrare che ogni spazio completamente regolare si immerge in uno spazio compatto. Questa è la topologia prodotto della @def:spq-product, e l'@exr:spq-tychonoff mostra perché la topologia box non andrebbe bene. Il Capitolo 9 dimostra il suo teorema per qualsiasi prodotto di spazi compatti.

## Dove porta questo capitolo

I Capitoli 4 e 5 si chiedono quali proprietà passano a sottospazi, prodotti e quozienti. La connessione passa a prodotti e quozienti, e la compattezza a sottospazi chiusi, prodotti e quozienti. La proprietà di Hausdorff passa a sottospazi e prodotti ma non ai quozienti, come mostra la retta con due origini. Il Capitolo 6 confronta queste proprietà per il piano di Sorgenfrey, un prodotto di due rette di Sorgenfrey. Il Capitolo 7 immerge spazi nei cubi $[0, 1]^S$, come fece Tychonoff, e il Capitolo 9 dimostra che i cubi sono compatti. Il Capitolo 10 stabilisce quali prodotti di spazi metrici sono metrizzabili.

## Altri libri

[@munkres2000, Capitoli 2 e 3] tratta le topologie di sottospazio, prodotto, box e quoziente al livello di questo capitolo, con molti esempi di applicazioni quoziente e gruppi topologici. Mathlib dà a un sottotipo la topologia di sottospazio, `instTopologicalSpaceSubtype`, e a un tipo prodotto `∀ i, X i` la topologia prodotto, con `continuous_pi_iff` per la sua proprietà universale e `isOpenMap_eval` per le proiezioni. Un quoziente `Quot r` o `Quotient s` ha la topologia quoziente, con `continuous_quot_mk`, e le applicazioni quoziente sono `Topology.IsQuotientMap`. I gruppi topologici sono `IsTopologicalGroup`, e lo spazio delle orbite di un'azione è `MulAction.orbitRel.Quotient` [@mathlib2026].
