---
title: Moduli su F[x] e forma canonica razionale
source: content/A2-advanced-linear-algebra/07-rational-form/index.md
source_hash: "67c2b12e"
translator: agent
reviewed_by: ""
---

La forma di Jordan del Capitolo 6 richiede le radici del polinomio caratteristico. Su $\mathbb{Q}$ o $\mathbb{R}$ le radici potrebbero non esistere, e su $\mathbb{C}$ non possiamo calcolarle esattamente. Consideriamo le due matrici reali $4 \times 4$
$$ A = \begin{bmatrix} 0 & -1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & -1 \\ 0 & 0 & 1 & 0 \end{bmatrix}, \qquad B = \begin{bmatrix} 0 & 0 & 0 & -1 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & -2 \\ 0 & 0 & 1 & 0 \end{bmatrix}. $$
Entrambe hanno $\chi = (x^2 + 1)^2$ e nessun autovalore reale. Ma $A^2 = -I$, quindi $m_A = x^2 + 1$, mentre $m_B = (x^2 + 1)^2$. Quindi $A$ e $B$ non sono simili. Ognuna è a blocchi diagonali con matrici compagne sulla diagonale, e il polinomio di ogni blocco divide quello del successivo (@fig:rcf-opening).

::: figure fig:rcf-opening {fig=a2-rcf-opening width=1.0}
Le forme canoniche razionali di $A$ e $B$. Alla destra di ogni blocco c'è il polinomio la cui matrice compagna è quel blocco. Per $A$ i due blocchi hanno il polinomio $x^2 + 1$, e il primo divide il secondo. Per $B$ c'è un solo blocco, per $(x^2 + 1)^2 = x^4 + 2x^2 + 1$.
:::

Questo capitolo dimostra che ogni matrice quadrata su un campo $F$ è simile a una sola matrice di questa forma: $C(d_1) \oplus \dots \oplus C(d_s)$, con $d_1 \mid d_2 \mid \dots \mid d_s$ monici. Questa è la forma canonica razionale. I polinomi $d_i$ sono i fattori invarianti di $A$. Si ottengono dalla matrice $xI - A$ con operazioni per righe e per colonne su $F[x]$, senza radici e senza ricerca di una base. Quindi il criterio di similitudine funziona su ogni campo, e su $\mathbb{Q}$ in modo esatto.

Lo strumento è un cambio di prospettiva. Un operatore $T$ su $V$ permette a ogni polinomio di agire su $V$, quindi $V$ diventa un modulo sull'anello $F[x]$. I sottospazi invarianti diventano sottomoduli, e operatori simili danno moduli isomorfi. La struttura del modulo è la struttura di $T$. Alla fine, la fattorizzazione dei $d_i$ in polinomi irriducibili restituisce la forma di Jordan, per una seconda via.

## Obiettivi

Dopo questo capitolo saprai:

- vedere un operatore $T$ su $V$ come un modulo su $F[x]$ e tradurre da un linguaggio all'altro;
- trovare sottospazi ciclici e scrivere la matrice compagna di un polinomio monico;
- ridurre una matrice su $F[x]$ alla sua forma di Smith e ricavarla dai MCD dei minori;
- trovare i fattori invarianti e la forma canonica razionale di una matrice quadrata;
- decidere se due matrici sono simili su un campo qualsiasi, con aritmetica esatta;
- passare dai fattori invarianti ai divisori elementari e viceversa, e ricavarne la forma di Jordan;
- dimostrare che due matrici reali simili su $\mathbb{C}$ sono simili su $\mathbb{R}$.

## Prerequisiti

Da A1 usiamo le [[similar-matrices|matrici simili]], le [[row-operation|operazioni per righe]], le [[elementary-matrix|matrici elementari]] e i [[determinant|determinanti]]. Dal Capitolo 4 usiamo gli [[invariant-subspace|sottospazi invarianti]], le [[direct-sum-family|somme dirette]] e il più piccolo sottospazio invariante che contiene un vettore. Dal Capitolo 5 usiamo il [[minimal-polynomial|polinomio minimo]], il polinomio minimo $m_{T,v}$ di un vettore, il MCD e l'unicità della fattorizzazione dei polinomi, e il [[characteristic-polynomial|polinomio caratteristico]]. Dal Capitolo 6 usiamo la [[jordan-form|forma di Jordan]].
