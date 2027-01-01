---
title: Metodi iterativi per i sistemi lineari
source: content/C1-numerical-analysis/08-iterative-methods/index.md
source_hash: "1c5cf882"
translator: agent
reviewed_by: ""
---

Metti una piastra riscaldata su una griglia di $64 \times 64$ punti e chiedi la temperatura in ogni punto. Le equazioni formano un sistema lineare di ordine 4096 con al massimo cinque elementi non nulli in ogni riga. La @fig:itm-opening mostra quattro modi per risolverlo che non fattorizzano mai la matrice. Ognuno si limita a moltiplicare per la matrice o a passare in rassegna la griglia. Dopo 300 passate i metodi di Jacobi e di Gauss-Seidel non hanno guadagnato neppure una cifra. Il sovrarilassamento successivo (SOR) guadagna 11 cifre, e il gradiente coniugato raggiunge 8 cifre in circa 120 passi. Tutti e quattro i metodi hanno all'incirca lo stesso costo per passo. Si differenziano nel modo in cui l'errore cala da un passo all'altro, e questo capitolo spiega perché.

::: figure fig:itm-opening {fig=c1-itm-opening width=0.9}
Il residuo relativo $\lVert b - A x_k \rVert_2 / \lVert b \rVert_2$ di quattro metodi sul problema modello con $64 \times 64$ incognite e $f = 1$, in funzione del passo $k$. I metodi di Jacobi (grigio) e di Gauss-Seidel (in nero, sottile) si sono appena mossi dopo 300 passi. Il SOR con il parametro migliore cala costantemente. Il gradiente coniugato (in colore) prima sale un po' sopra 1 e poi cala più in fretta.
:::

Il Capitolo 7 ha risolto $Ax = b$ per eliminazione. Per le grandi matrici sparse che derivano da equazioni differenziali in due e tre dimensioni, l'eliminazione riempie gli zeri e i fattori non entrano più in memoria. Un metodo iterativo costruisce una successione $x_0, x_1, \dots$ che converge a $x$, e si ferma quando il residuo è piccolo.

I programmi sono in `examples/C1/iterative/`, e i programmi delle figure in `figs/C1/`.

## Obiettivi

Dopo questo capitolo potrai:

- costruire il laplaciano discreto in una e due dimensioni, determinarne gli autovalori e gli autovettori e stimarne il numero di condizionamento;
- scrivere un metodo iterativo come uno splitting e stabilirne la convergenza e la velocità dal raggio spettrale della matrice d'iterazione;
- eseguire i metodi di Jacobi, Gauss-Seidel e SOR, dimostrare quando convergono e scegliere il parametro di rilassamento per il problema modello;
- spiegare la discesa più ripida e il gradiente coniugato come metodi che minimizzano una forma quadratica, e limitare i loro errori con il numero di condizionamento;
- precondizionare il gradiente coniugato con il precondizionatore di Jacobi o con la fattorizzazione di Cholesky incompleta, e contare il lavoro di ciascun metodo sul problema modello.

## Prerequisiti

Dal Capitolo 6 ti serve la differenza seconda centrale e il suo errore (@prop:qdr-central-error). Dal Capitolo 7 ti servono le matrici a banda (@def:dls-band), le matrici strettamente diagonalmente dominanti (@def:dls-diagonally-dominant) e il [[fill-in|riempimento]] (@def:dls-fill-in). Dal Capitolo 4 ti servono i polinomi di Chebyshev (@def:bap-chebyshev-t) e la loro dimensione fuori da $[-1, 1]$ (@eq:bap-chebyshev-outside). Da A2 ti servono il [[spectral-radius|raggio spettrale]] e la formula di Gelfand (@thm:man-gelfand), e il [[conjugate-gradient|metodo del gradiente coniugato]] con la sua proprietà di ottimo (@thm:nla-cg-optimal). Da A1 ti servono le [[positive-definite|matrici definite positive]] e il [[condition-number|numero di condizionamento]]. Da N2 ti serve la [[gradient-descent|discesa del gradiente]].
