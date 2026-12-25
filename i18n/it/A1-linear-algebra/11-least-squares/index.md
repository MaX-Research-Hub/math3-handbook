---
title: Minimi quadrati
source: content/A1-linear-algebra/11-least-squares/index.md
source_hash: "4bc63b0b"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 il sistema con le colonne $\mathbf{a}_1 = (1, 1, 0)$ e $\mathbf{a}_2 = (0, 1, 1)$ e il termine noto $\mathbf{b} = (1, 0, 0)$ non aveva soluzione, perché $\mathbf{b}$ non appartiene al piano delle colonne. In questo capitolo troviamo l'$\hat{\mathbf{x}}$ che ci va più vicino. È $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$, e $A\hat{\mathbf{x}} = (\tfrac23, \tfrac13, -\tfrac13)$ è il piede della perpendicolare da $\mathbf{b}$ al piano, come mostra la @fig:least-squares-opening. Il resto $\mathbf{b} - A\hat{\mathbf{x}} = (\tfrac13, -\tfrac13, \tfrac13)$ ha lunghezza $1/\sqrt3$, e nessun altro $\mathbf{x}$ ne dà uno più corto.

::: figure fig:least-squares-opening {fig=a1-least-squares-opening width=0.7}
Il sistema $A\mathbf{x} = \mathbf{b}$ con le colonne $\mathbf{a}_1 = (1, 1, 0)$ e $\mathbf{a}_2 = (0, 1, 1)$ e $\mathbf{b} = (1, 0, 0)$ non ha soluzione. La soluzione ai minimi quadrati $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$ porta $A\hat{\mathbf{x}}$ sulla proiezione $\mathbf{p}$ di $\mathbf{b}$ su $C(A)$, e il residuo $\mathbf{r} = (\tfrac13, -\tfrac13, \tfrac13)$ è ortogonale al piano.
:::

I dati producono di continuo sistemi di questo tipo. Ogni misura dà un'equazione, e le misure sono più delle incognite, così gli errori delle misure possono compensarsi. Le equazioni allora discordano un po' tra loro, e nessun $\mathbf{x}$ le soddisfa tutte. Il metodo dei minimi quadrati prende l'$\mathbf{x}$ che rende la somma dei quadrati degli errori il più piccola possibile. Nel linguaggio del Capitolo 10 proietta $\mathbf{b}$ sullo spazio delle colonne. Questo capitolo ricava le equazioni normali da quella figura, adatta ai dati rette, polinomi, circonferenze e orbite, e risolve il problema in modo stabile con $A = QR$. Approssima funzioni con somme di seni e coseni mediante le stesse proiezioni, e si conclude con una prima occhiata a come gli errori nei dati spostano la soluzione.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare che cos'è una soluzione ai minimi quadrati, e perché è la proiezione del Capitolo 10 in altre parole;
- scrivere e risolvere le equazioni normali $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$, e stabilire quando la soluzione è unica;
- adattare una retta di regressione, un polinomio, una circonferenza o una conica a dati;
- risolvere un problema ai minimi quadrati con la fattorizzazione $A = QR$, e spiegare perché un computer la preferisce alle equazioni normali;
- trovare la migliore approssimazione di una funzione campionata con una somma di seni e coseni, tramite i coefficienti di Fourier;
- stimare quanto un errore nei dati può cambiare una soluzione ai minimi quadrati.

## Prerequisiti

Ti servono il [[inner-product|prodotto interno]], il [[orthogonal-complement|complemento ortogonale]], l'[[orthogonal-projection|proiezione ortogonale]] e la [[projection-matrix|matrice di proiezione]] del Capitolo 10, con il teorema della migliore approssimazione e la [[qr-factorization|fattorizzazione QR]]. Dai Capitoli da 3 a 5 ti servono la [[transpose|trasposta]], lo [[column-space|spazio delle colonne]], lo [[null-space|spazio nullo]], l'[[linear-independence|indipendenza lineare]] e il [[rank-of-matrix|rango]]. La @sec:normal-equations usa una volta il [[determinant|determinante]] del Capitolo 7, per misurare aree.
