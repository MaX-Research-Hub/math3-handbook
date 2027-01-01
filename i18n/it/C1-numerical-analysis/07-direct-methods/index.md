---
title: Metodi diretti per i sistemi lineari
source: content/C1-numerical-analysis/07-direct-methods/index.md
source_hash: "df73753c"
translator: agent
reviewed_by: ""
---

Risolvi il sistema $10^{-20} x_1 + x_2 = 1$, $x_1 + x_2 = 2$. La sua soluzione è $x_1 \approx x_2 \approx 1$ e la matrice è lontana dall'essere singolare: il suo numero di condizionamento è circa 2.6. L'eliminazione di Gauss nell'ordine dato dalle equazioni sottrae $10^{20}$ volte la prima riga dalla seconda. In doppia precisione la seconda riga diventa $-10^{20} x_2 = -10^{20}$, quindi $x_2 = 1$, e la sostituzione all'indietro dà $x_1 = (1 - 1)/10^{-20} = 0$. La @fig:dls-opening mostra le due rette e i due punti calcolati. Scambiare prima le equazioni dà $x_1 = x_2 = 1$. Un buon problema è stato rovinato da un cattivo algoritmo.

::: figure fig:dls-opening {fig=c1-dls-opening width=0.8}
Le due rette $10^{-20} x_1 + x_2 = 1$ (quasi orizzontale) e $x_1 + x_2 = 2$ si incontrano vicino a $(1, 1)$. L'eliminazione senza scambi di righe restituisce il punto $(0, 1)$ (cerchio vuoto), che appartiene alla prima retta ma è lontano dalla seconda. L'eliminazione con pivoting parziale restituisce $(1, 1)$ (punto pieno), corretto in tutte le cifre.
:::

A1 ha presentato l'eliminazione come metodo in aritmetica esatta. In questo capitolo ci chiediamo che cosa succede in virgola mobile. Scriviamo l'eliminazione come fattorizzazione $PA = LU$, ne contiamo il costo e dimostriamo il teorema di Wilkinson che stima l'errore all'indietro in base alla crescita degli elementi. Poi usiamo la struttura di matrici speciali: definite positive, a banda, tridiagonali e sparse. L'ultima sezione risolve i problemi ai minimi quadrati e mostra perché è rischioso usare le equazioni normali.

I programmi sono in `examples/C1/linsys/` e ogni figura è disegnata da un programma in `figs/C1/` che ne verifica i numeri.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere l'eliminazione come $PA = LU$, risolvere con i fattori e contarne il costo;
- spiegare il pivoting parziale e completo e calcolare il fattore di crescita;
- dimostrare le stime dell'errore all'indietro per le risoluzioni triangolari e per l'eliminazione e trasformarle in stime dell'errore in avanti con il numero di condizionamento;
- migliorare una soluzione calcolata con il raffinamento iterativo e dire quando l'errore diminuisce davvero;
- risolvere sistemi definiti positivi, a banda e tridiagonali con il metodo giusto e sapere quando non serve pivoting;
- memorizzare una matrice sparsa, prevederne il riempimento dal suo grafo e riordinarla;
- risolvere problemi ai minimi quadrati con la fattorizzazione QR di Householder e spiegare perché le equazioni normali perdono accuratezza.

## Prerequisiti

Da A1 servono l'[[gaussian-elimination|eliminazione di Gauss]], la [[back-substitution|sostituzione all'indietro]] (@alg:back-substitution), la [[lu-factorization|fattorizzazione LU]] (@thm:lu), il [[partial-pivoting|pivoting parziale]], la [[cholesky-factorization|fattorizzazione di Cholesky]] (@thm:cholesky), le [[positive-definite|matrici definite positive]], i [[householder-reflection|riflessioni di Householder]] (@alg:householder-qr), le [[normal-equations|equazioni normali]] (@thm:normal-equations) e il [[condition-number|numero di condizionamento]] (@def:condition-number). Da A2 servono il teorema di perturbazione per i sistemi lineari (@thm:man-perturbation) e il fattore di crescita (@prop:nla-growth). Dal Capitolo 1 serve il modello standard (@def:flp-standard-model), l'[[unit-roundoff|unità di arrotondamento]] $u$ e la costante $\gamma_n = nu/(1 - nu)$, e l'idea di [[backward-error|errore all'indietro]].
