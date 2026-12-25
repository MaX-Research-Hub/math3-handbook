---
title: Matrici
source: content/A1-linear-algebra/03-matrices/index.md
source_hash: "eece7514"
translator: agent
reviewed_by: ""
---

Un videogioco disegna una casa sullo schermo. Il giocatore ruota la casa, la inclina e la ingrandisce. Ognuna di queste trasformazioni manda ogni punto $(x, y)$ dell'immagine in un nuovo punto, e il programma deve calcolare milioni di nuovi punti al secondo. Per le trasformazioni di questo capitolo, le componenti del nuovo punto sono somme di multipli di $x$ e $y$. Per esempio, la trasformazione $(x, y) \mapsto (2x - y, x + y)$ della @fig:matrices-opening ruota e dilata il piano. Bastano quattro numeri per descriverla, e li scriviamo in una tabella, una matrice.

::: figure fig:matrices-opening {fig=a1-matrices-opening width=0.95}
Una matrice agisce su tutto il piano. (a) La griglia, il quadrato unitario e i vettori $\mathbf{e}_1$ e $\mathbf{e}_2$. (b) Dopo l'applicazione $(x, y) \mapsto (2x - y, x + y)$: le linee della griglia restano dritte, parallele ed equidistanti, e il quadrato unitario va nel parallelogramma generato da $(2, 1)$ e $(-1, 1)$. Le due colonne della matrice sono questi due vettori.
:::

Nel Capitolo 2 una matrice era un modo abbreviato di scrivere un sistema di equazioni. In questo capitolo una matrice è un oggetto a sé stante, e agisce: prende un vettore e restituisce un vettore. Seguono allora tre domande. Che cosa succede quando eseguiamo una trasformazione e poi un'altra? Possiamo annullare una trasformazione? Possiamo scomporne una difficile in altre più semplici? Le risposte sono il prodotto tra matrici, l'inversa di una matrice e la fattorizzazione $A = LU$, che è l'eliminazione scritta come prodotto. L'ultima sezione conta le passeggiate in una rete mediante le potenze di una matrice.

## Obiettivi

Dopo questo capitolo saprai:

- leggere una matrice come un'applicazione su $\mathbb{R}^n$, e trovare e disegnare la matrice di una rotazione, di una riflessione, di uno scorrimento, di una dilatazione o di una proiezione del piano;
- moltiplicare matrici in quattro modi, e spiegare perché in generale $AB$ e $BA$ sono diversi;
- stabilire se una matrice quadrata è invertibile, e trovare la sua inversa con l'eliminazione di Gauss-Jordan;
- scrivere un'operazione per righe come matrice elementare, e una matrice invertibile come prodotto di matrici elementari;
- usare le regole della trasposta, e moltiplicare matrici a blocchi;
- fattorizzare una matrice come $A = LU$ o $PA = LU$, e usare i fattori per risolvere molti sistemi con una sola eliminazione;
- contare le passeggiate di una data lunghezza in un grafo mediante le potenze della sua matrice di adiacenza.

## Prerequisiti

Ti servono i [[vector|vettori]] e le [[linear-combination|combinazioni lineari]] del Capitolo 1, e il [[matrix-vector-product|prodotto matrice-vettore]], le [[row-operation|operazioni per righe]] e la [[reduced-echelon-form|forma a scala ridotta]] del Capitolo 2. Dal volume F1 sulle dimostrazioni, questo capitolo usa le [[function>|funzioni]], la loro composizione e le loro inverse, e le dimostrazioni per induzione.
