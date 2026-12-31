---
title: Cobordismo
source: content/G9-differential-topology/08-cobordism/index.md
source_hash: "6acdf36d"
translator: agent
reviewed_by: ""
---

Prendi un paio di pantaloni e guarda solo gli orli. In alto c'è una sola circonferenza, in basso ce ne sono due. Il tessuto tra i due è una superficie compatta e le tre circonferenze sono il suo bordo. La @fig:cobd-opening lo mostra come un film: le sezioni orizzontali iniziano con una circonferenza, la circonferenza si stringe al centro, per un momento diventa un otto e poi ci sono due circonferenze.

::: figure fig:cobd-opening {fig=g9-cobd-opening width=1.0}
(a) Un paio di pantaloni $W$, una superficie il cui bordo è formato dalla circonferenza $M$ e dalle due circonferenze di $M'$. (b) Cinque sezioni di $W$, dall'alto in basso. La terza passa attraverso il punto di sella dell'altezza.
:::

Questo capitolo mette due varietà chiuse nella stessa classe se insieme sono il bordo di una varietà compatta. Un toro e una sfera sono allora uguali, mentre un piano proiettivo e una sfera non lo sono. La relazione dimentica molto, quindi le classi sono poche, e si possono sommare e moltiplicare. La stessa idea con i riferimenti conta le applicazioni da una sfera a una sfera di dimensione minore: un disegno di una circonferenza con il suo riferimento rappresenta un'applicazione $S^3 \to S^2$. Quante applicazioni ci sono, e quali numeri mostrano che una varietà non è bordo?

Se leggi da autodidatta, parti dalle Sezioni 8.1, 8.2, 8.3 e 8.6. Il Capitolo 9 si basa sui cobordismi e sui loro manici, e il Capitolo 10 richiede la segnatura e l'@eq:cobd-l-genus. Le Sezioni 8.4, 8.5 e 8.7 possono aspettare una seconda lettura. Nessun capitolo successivo di questo volume le richiede, e puoi prendere per buono ciò che la Sezione 8.6 cita dalla Sezione 8.5.

## Obiettivi

Dopo questo capitolo potrai:

- decidere se una varietà chiusa di dimensione al più $2$ è bordo, e calcolare con classi in $\mathfrak{N}_n$ e $\Omega_n$;
- trasformare un cobordismo in una catena di chirurgie, e rendere semplicemente connessa una varietà di dimensione almeno $4$ con chirurgie;
- passare da un'applicazione $M \to S^k$ a una sottovarietà con framing e viceversa;
- trovare la classe di un'applicazione $S^3 \to S^2$ da un numero di allacciamento, e la classe di un'applicazione $S^{n+1} \to S^n$ dai giri di un riferimento;
- spiegare come un'applicazione in uno spazio di Thom descrive una varietà chiusa a meno di cobordismo;
- calcolare la segnatura di una varietà e di una forma intera, e usarla per mostrare che una varietà non è bordo;
- trovare la dimensione di $\mathfrak{N}_n$ e il rango di $\Omega_n$ da funzioni generatrici.

## Prerequisiti

Dal Capitolo 2 servono i teoremi di trasversalità (@thm:trnv-extension, @thm:trnv-parametric), le controimmagini con bordo (@thm:trnv-preimage-boundary) e i dischi incorporati (@prop:trnv-discs). Dal Capitolo 4 servono il grado, il teorema di Poincaré-Hopf (@thm:oint-poincare-hopf) e il numero di allacciamento (@def:oint-linking-number). Dal Capitolo 5 servono i tubi (@thm:tubn-tubular) e l'incollaggio (@prop:tubn-gluing). Dal Capitolo 7 servono la chirurgia e la sua traccia (@def:hndl-surgery, @prop:hndl-trace) e la dualità per una varietà con bordo (@thm:hndl-duality).

Da G4 servono il teorema di Stokes (@thm:stk-stokes) e l'[[boundary-orientation|orientazione del bordo]]. Da G5 serve il [[fundamental-group|gruppo fondamentale]] con il teorema di van Kampen (@thm:svk-van-kampen), il [[cup-product|prodotto cup]], la [[fundamental-class|classe fondamentale]] e l'invariante di Hopf (@def:cup-hopf-invariant). Dall'algebra lineare serve la segnatura di una forma simmetrica (@def:form-signature).
