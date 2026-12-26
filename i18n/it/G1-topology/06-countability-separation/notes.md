---
title: Note
source: content/G1-topology/06-countability-separation/notes.md
source_hash: "e5986b53"
translator: agent
reviewed_by: ""
---

## Storia

Ernst Lindelöf dimostrò nel 1903 che ogni famiglia di insiemi aperti dello spazio euclideo ha una sottofamiglia numerabile con la stessa unione [@lindelof1903]. Questa è la proprietà di Lindelöf di $\mathbb{R}^n$, che il @thm:sax-second-countable ricava da una base numerabile. Felix Hausdorff inserì il primo e il secondo assioma di numerabilità nel suo libro del 1914 [@hausdorff1914]. I suoi assiomi per uno spazio includevano anche la separazione di due punti, quindi i suoi spazi erano quelli che la @def:tcpt-hausdorff chiama spazi di Hausdorff. Gli assiomi di separazione più deboli e più forti arrivarono nel decennio successivo, quando i topologi cominciarono a studiare spazi senza metrica.

F. Burton Jones dimostrò il suo lemma nel 1937 [@jones1937]. Mostrò che, supponendo $2^{\aleph_1} > 2^{\aleph_0}$, uno spazio di Moore normale separabile è metrizzabile, e così cominciò un lungo studio su una domanda: ogni spazio di Moore normale è metrizzabile? La risposta si rivelò indipendente dagli assiomi usuali della teoria degli insiemi. Robert Sorgenfrey presentò la sua retta e il suo quadrato in una nota del 1947 [@sorgenfrey1947]. Jean Dieudonné aveva chiesto se il prodotto di due spazi paracompatti è paracompatto, una proprietà che sta tra la compattezza e la normalità, e il piano di Sorgenfrey diede risposta negativa.

## Dove porta questo capitolo

Il Capitolo 7 trasforma la normalità in funzioni continue: il lemma di Urysohn dà una funzione continua che separa due insiemi chiusi disgiunti, e il teorema di Tietze prolunga le funzioni continue definite su insiemi chiusi. Il Capitolo 8 sostituisce le successioni con le reti, così il primo assioma di numerabilità non serve più per caratterizzare la chiusura e la continuità. Il Capitolo 10 dimostra che uno spazio regolare e secondo numerabile è metrizzabile, il teorema di metrizzazione di Urysohn, e così spiega il ruolo del secondo assioma di numerabilità nel @thm:sax-second-countable.

## Altri libri

[@munkres2000, Capitolo 4] tratta gli assiomi di numerabilità e di separazione, gli spazi normali e il piano di Sorgenfrey. [@engelking1989, Capitolo 1] tratta gli assiomi di separazione con molti esempi, e nel Capitolo 3 tratta gli spazi di Lindelöf. [@steen1978] è la fonte di molti esempi di questo capitolo, con una tabella di proprietà per 143 spazi. In Mathlib gli assiomi di numerabilità sono `FirstCountableTopology`, `SecondCountableTopology`, `SeparableSpace` e `LindelofSpace`, e `SecondCountableTopology.to_separableSpace` fa parte del @thm:sax-second-countable. Gli assiomi di separazione sono `T0Space`, `T1Space`, `T2Space`, `RegularSpace` e `NormalSpace`. Come dice la @sec:sax-t-axioms, `RegularSpace` e `NormalSpace` non contengono $T_1$; i nostri spazi regolari e normali sono `T3Space` e `T4Space`. I punti sono chiusi in uno spazio $T_1$ per `isClosed_singleton`, le successioni caratterizzano la chiusura con `mem_closure_iff_seq_limit`, e il @thm:sax-compact-normal e il @thm:sax-lindelof-normal sono `NormalSpace.of_compactSpace_r1Space` e `NormalSpace.of_regularSpace_lindelofSpace` [@mathlib2026].
