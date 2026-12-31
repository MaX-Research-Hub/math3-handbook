---
title: Misura di Haar
source: content/G12-lie-groups/05-haar-measure/index.md
source_hash: "ad9c6fb2"
translator: agent
reviewed_by: ""
---

Un programma al computer deve ruotare una sfera in modo casuale, in modo che nessuna posizione sia preferita. Potresti scegliere l'asse in modo casuale sulla sfera e poi un angolo tra $0^\circ$ e $180^\circ$ in modo casuale. Sembra equo, ma non lo è. Le rotazioni piccole escono troppo spesso. Per una scelta equa l'angolo ha densità $(1 - \cos\theta)/\pi$ su $[0, \pi]$ e la sua media è circa $126.48^\circ$ (@fig:lhaa-opening).

::: figure fig:lhaa-opening {fig=g12-lhaa-opening width=1.0}
La densità dell'angolo $\theta$ di una rotazione casuale, per due leggi. La tratteggiata è la legge con angolo uniforme, con media $90^\circ$. La curva piena $(1 - \cos\theta)/\pi$ appartiene all'unica legge che non preferisce nessuna rotazione e la sua media è $126.48^\circ$.
:::

La scelta equa è una misura sul gruppo $SO(3)$ che non cambia se moltiplichiamo per una rotazione fissa. Ogni gruppo di Lie ha una simile misura, ed essa è unica a meno di un fattore. Con essa possiamo prendere medie su un gruppo compatto. Una media trasforma qualsiasi prodotto scalare in uno che il gruppo conserva. Questo è lo strumento per i prossimi capitoli.

Le Sezioni 5.1 e 5.2 costruiscono la misura invariante e dimostrano che è unica. La Sezione 5.4 contiene formule in coordinate, la Sezione 5.3 confronta la moltiplicazione a sinistra e a destra, e la Sezione 5.5 trasporta la misura a $G/H$. La Sezione 5.6 prende medie su un gruppo compatto. Le Sezioni 5.7 e 5.8 generano matrici ortogonali casuali.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere la misura di Haar a sinistra e a destra di un gruppo di Lie in coordinate;
- calcolare la funzione modulare e decidere se un gruppo è unimodulare;
- decidere se $G/H$ ammette una misura invariante e integrare su $G$ in due passi;
- rendere invariante un prodotto scalare rispetto a un gruppo compatto;
- decidere se un'algebra di Lie appartiene a un gruppo compatto;
- generare una matrice ortogonale casuale e verificare il programma.

## Prerequisiti

Dal Capitolo 1: la rappresentazione aggiunta. Dal Capitolo 2: la derivata dell'applicazione esponenziale. Dal Capitolo 3: sottogruppi chiusi e la varietà $G/H$. Da N6: il teorema di Fubini, il cambio di variabili e il teorema di Riesz nel Capitolo 12. Da G4: le forme differenziali e i loro integrali. Dall'A9: la forma di Killing.
