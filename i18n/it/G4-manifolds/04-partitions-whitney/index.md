---
title: Partizioni dell'unità, Sard e il teorema di embedding di Whitney
source: content/G4-manifolds/04-partitions-whitney/index.md
source_hash: "89bf3234"
translator: agent
reviewed_by: ""
---

Tre archi aperti coprono la circonferenza $S^1$. Su ogni arco possiamo porre una funzione liscia che è positiva all'interno dell'arco e $0$ all'esterno. Possiamo fare in modo che le tre funzioni abbiano somma $1$ in ogni punto, come nella @fig:pou-opening. Una famiglia così è una partizione dell'unità liscia. Permette di costruire un oggetto su ogni arco, in una carta, e di incollare i pezzi in un unico oggetto su tutta la circonferenza. Lo stesso funziona su ogni varietà liscia, con le carte al posto degli archi.

::: figure fig:pou-opening {fig=g4-pou-opening width=1.0}
(a) La circonferenza $S^1$ coperta da tre archi aperti $U_1$, $U_2$ e $U_3$, disegnati a tre raggi. (b) Una partizione dell'unità liscia $\psi_1, \psi_2, \psi_3$ subordinata ai tre archi, disegnata sull'angolo $\theta \in [0, 2\pi]$. I tre grafici sono impilati, per cui la curva superiore è $\psi_1 + \psi_2 + \psi_3 = 1$. Ogni $\psi_k$ è $0$ fuori dal proprio arco.
:::

Questo capitolo costruisce funzioni a gobba e partizioni dell'unità lisce, e le usa per incollare. Il secondo strumento è la misura: il teorema di Sard dice che i valori critici di un'applicazione liscia formano un insieme di misura nulla. Con i due strumenti costruiamo un embedding di ogni varietà compatta di dimensione $n$ in $\mathbb{R}^{2n+1}$, come fece Whitney. Questo risponde alla domanda del Capitolo 1, se una varietà definita con carte sia in fondo un sottoinsieme di qualche $\mathbb{R}^N$. Il teorema di Sard dà anche la trasversalità e il grado modulo $2$ di un'applicazione, e con esso il teorema del punto fisso di Brouwer.

## Obiettivi

Dopo questo capitolo potrai:

- costruire funzioni a gobba lisce su $\mathbb{R}^n$ e su una varietà, e spiegare perché nessuna funzione analitica può fare lo stesso lavoro;
- dimostrare che ogni varietà liscia ammette partizioni dell'unità lisce, e usarle per funzioni di taglio, prolungamenti ed esaustioni;
- definire insiemi di misura nulla in una varietà, dimostrare che l'immagine di una varietà di dimensione inferiore ha misura nulla, ed enunciare e usare il teorema di Sard;
- costruire un embedding di una $n$-varietà compatta in $\mathbb{R}^{2n+1}$ e una sua immersione in $\mathbb{R}^{2n}$, e un embedding di $\mathbb{R}P^2$ in $\mathbb{R}^4$;
- stabilire se un'applicazione è trasversale a una sottovarietà, e usare la controimmagine di una sottovarietà mediante un'applicazione trasversale;
- calcolare il grado modulo $2$ di un'applicazione, e dimostrare con esso il teorema del punto fisso di Brouwer;
- calcolare una partizione dell'unità su $S^1$ e il grado di un'applicazione di $S^1$ con un programma.

## Prerequisiti

Dal Capitolo 1 servono le varietà lisce, le varietà con bordo e la sfera $S^n$ (@def:smf-smooth-manifold, @def:smf-manifold-with-boundary, @thm:smf-sphere). Dal Capitolo 2 servono le applicazioni lisce, lo spazio tangente, il differenziale e la funzione a gobba in un punto (@def:tgt-smooth-map, @def:tgt-tangent-space, @def:tgt-differential, @lem:tgt-bump), e il teorema della funzione inversa sulle varietà (@thm:tgt-inverse-function). Dal Capitolo 3 servono le [[immersion|immersioni]], gli [[smooth-embedding|embedding lisci]], le [[embedded-submanifold|sottovarietà regolari]] e i [[regular-value-smooth-map|valori regolari]] (@def:sie-immersion, @def:sie-smooth-embedding, @def:sie-embedded-submanifold, @def:sie-regular-value), con il teorema dell'insieme di livello regolare (@thm:sie-regular-level-set). Da G1 servono il [[function-support|supporto]] di una funzione (@def:ury-support), le [[partition-of-unity|partizioni dell'unità]] (@def:ury-partition-of-unity, @thm:metz-partition), le [[proper-map|applicazioni proprie]] (@def:tcpt-proper) e le [[homotopy|omotopie]] (@def:fsp-homotopy). Da N2 e N3 servono la [[measure-zero|misura nulla]] (@rem:mult-measure-zero, @def:leb-measure-zero), la formula di Taylor (@thm:taylor-higher-order-rn) e la disuguaglianza del valore medio (@thm:mean-value-inequality).
