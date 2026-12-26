---
title: La forma di Jordan
source: content/A2-advanced-linear-algebra/06-jordan-form/index.md
source_hash: "d14a221d"
translator: agent
reviewed_by: ""
---

Due matrici simili hanno lo stesso polinomio caratteristico e lo stesso polinomio minimo. Il viceversa è falso. Prendiamo le due matrici nilpotenti $4 \times 4$
$$ N_1 = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}, \qquad N_2 = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}. $$
Entrambe hanno $\chi = x^4$ e $m = x^2$. Ma $N_1$ ha rango $2$ e $N_2$ ha rango $1$, e matrici simili hanno lo stesso rango. Quindi $N_1$ e $N_2$ non sono simili. Una matrice nilpotente $4 \times 4$ ha una di cinque forme, una per ogni modo di scrivere $4$ come somma di interi positivi (@fig:jor-opening). I ranghi delle potenze di una matrice nilpotente ne determinano la forma.

::: figure fig:jor-opening {fig=a2-jor-opening width=1.0}
Le cinque matrici di Jordan nilpotenti $4 \times 4$, una per ogni partizione di $4$. Sopra ogni matrice c'è il suo diagramma a punti: una colonna di punti per ogni blocco, alta quanto il blocco. Le matrici $N_1$ e $N_2$ del testo sono la terza e la quarta.
:::

In questo capitolo dimostriamo che lo stesso vale per ogni operatore il cui polinomio caratteristico si spezza, quindi per ogni matrice complessa. In una buona base, la matrice di $T$ è a blocchi diagonali, e ogni blocco ha un autovalore $\lambda$ sulla diagonale e uni subito sopra. Questa è la forma di Jordan. Due matrici sono simili esattamente quando hanno la stessa forma di Jordan, e i ranghi delle potenze di $A - \lambda I$ determinano la forma senza cercare una base. La dimostrazione scompone $V$ negli autospazi generalizzati di $T$, mediante la scomposizione primaria del Capitolo 5. Su ciascuno di essi, $T - \lambda I$ è nilpotente, e il lavoro principale riguarda la struttura di un operatore nilpotente.

La forma di Jordan consente anche di calcolare. Una potenza o l'esponenziale di un blocco di Jordan ha una formula esplicita, quindi la forma di Jordan fornisce ogni soluzione di $x' = Ax$ e il criterio generale di stabilità. Non si calcola bene in virgola mobile: una piccola variazione di una matrice può cambiarne la forma di Jordan. La Sezione 6.6 mostra di quanto.

## Obiettivi

Dopo questo capitolo saprai:

- trovare gli autospazi generalizzati di un operatore e scomporre $V$ in essi;
- trovare una base a catene per un operatore nilpotente e disegnare il suo diagramma a punti dai ranghi delle sue potenze;
- dimostrare che ogni operatore il cui polinomio caratteristico si spezza ha una forma di Jordan, e che la forma è unica a meno dell'ordine dei blocchi;
- stabilire se due matrici sono simili dai ranghi delle potenze di $A - \lambda I$;
- spiegare perché la forma di Jordan si calcola esattamente e non in virgola mobile;
- calcolare le potenze e l'esponenziale di una matrice a partire dalla sua forma di Jordan, e decidere la stabilità di $x' = A x$ per ogni $A$;
- scrivere la forma di Jordan reale di una matrice reale.

## Prerequisiti

Da A1 usiamo gli [[eigenvalue|autovalori]], gli [[eigenspace|autospazi]], le molteplicità [[algebraic-multiplicity|algebrica]] e [[geometric-multiplicity|geometrica]], il [[rank-of-matrix|rango]] di una matrice, le [[similar-matrices|matrici simili]], l'[[matrix-exponential|esponenziale di una matrice]] e i sistemi $x' = Ax$ [[stable|stabili]]. Da D1 usiamo le partizioni di un intero e la partizione coniugata, ma la Sezione 6.5 richiama ciò che serve. Dal Capitolo 4 usiamo gli [[invariant-subspace|sottospazi invarianti]] e le somme dirette. Dal Capitolo 5 usiamo il [[minimal-polynomial|polinomio minimo]], gli [[nilpotent-operator|operatori nilpotenti]], la scomposizione primaria e la [[jordan-chevalley-decomposition|scomposizione di Jordan-Chevalley]].
