---
title: Polinomi di operatori
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/index.md
source_hash: "d262a65f"
translator: agent
reviewed_by: ""
---

Sia $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$. Le matrici reali $2 \times 2$ formano uno spazio di dimensione $4$, e $I$, $A$, $A^2$, $A^3$ sono quattro punti di questo spazio. Non sono indipendenti. Un breve calcolo dà
$$ A^2 = \begin{bmatrix} 7 & 10 \\ 15 & 22 \end{bmatrix} = 5A + 2I, \qquad A^3 = \begin{bmatrix} 37 & 54 \\ 81 & 118 \end{bmatrix} = 27A + 10I. $$
Quindi $A^2$ e $A^3$ stanno nel piano generato da $I$ e $A$ (@fig:minp-opening), e così pure ogni potenza di $A$. Il polinomio $m(x) = x^2 - 5x - 2$ annulla $A$: $m(A) = A^2 - 5A - 2I = 0$. Le sue radici $\tfrac{1}{2}(5 \pm \sqrt{33})$ sono gli autovalori di $A$. Da $A(A - 5I) = 2I$ si ricava l'inversa $A^{-1} = \tfrac{1}{2}(A - 5I)$, senza riduzione per righe.

::: figure fig:minp-opening {fig=a2-minp-opening width=0.8}
Le coordinate di $I$, $A$, $A^2$ e $A^3$ nel piano che $I$ e $A$ generano all'interno dello spazio quadridimensionale delle matrici $2 \times 2$. Le potenze $A^2 = 5A + 2I$ e $A^3 = 27A + 10I$ non lasciano questo piano.
:::

Ogni matrice quadrata si comporta così. Le potenze di un operatore $T$ su uno spazio di dimensione $n$ vivono in uno spazio di dimensione $n^2$, quindi qualche polinomio annulla $T$. Il polinomio di minimo grado che annulla $T$ è il suo polinomio minimo. Contiene gli autovalori di $T$, stabilisce se $T$ è diagonalizzabile e i suoi fattori scompongono $V$ in sottospazi invarianti. Questo capitolo dimostra prima l'aritmetica dei polinomi su un campo qualsiasi: la divisione con resto, l'algoritmo di Euclide e la scomposizione unica. Poi applica questa aritmetica agli operatori e dimostra il teorema di Cayley-Hamilton: il polinomio caratteristico annulla l'operatore.

## Obiettivi

Dopo questo capitolo saprai:

- dividere polinomi su un campo qualsiasi, calcolare il loro MCD con l'algoritmo di Euclide e trovare i polinomi di Bézout;
- stabilire se un polinomio di basso grado è irriducibile su $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ o $\mathbb{F}_p$;
- calcolare $p(A)$ e usare il fatto che i polinomi in $T$ commutano tra loro;
- trovare il polinomio minimo di una matrice a mano e con la successione di Krylov;
- dimostrare e usare il teorema di Cayley-Hamilton, per le inverse e per potenze elevate di una matrice;
- scomporre uno spazio in sottospazi invarianti mediante i fattori del polinomio minimo, con proiezioni che sono polinomi in $T$;
- stabilire dal polinomio minimo se un operatore è diagonalizzabile;
- scrivere un operatore come somma di un operatore diagonalizzabile e di un operatore nilpotente che commutano.

## Prerequisiti

Dai volumi scolastici usiamo i polinomi, il loro grado, la divisione tra polinomi e il MCD di due polinomi, sui numeri reali. La Sezione 5.1 dimostra di nuovo questi fatti su un campo qualsiasi. Da F1 usiamo [[euclidean-algorithm|l'algoritmo di Euclide]] e [[bezout-identity|l'identità di Bézout]] per gli interi, poiché le dimostrazioni per i polinomi hanno la stessa forma. Da A1 usiamo il [[determinant|determinante]] e l'[[adjugate|aggiunta]], gli [[eigenvalue|autovalori]] e gli [[eigenvector|autovettori]] di una matrice, il [[characteristic-polynomial|polinomio caratteristico]], le matrici [[diagonalizable|diagonalizzabili]] e l'[[matrix-exponential|esponenziale di una matrice]]. Dal Capitolo 4 usiamo le [[direct-sum-family|somme dirette]] di molti sottospazi, gli [[projection-operator|operatori di proiezione]], gli [[invariant-subspace|sottospazi invarianti]] e la forma triangolare di un operatore il cui polinomio caratteristico si spezza.
