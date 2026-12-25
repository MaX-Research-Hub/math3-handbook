---
title: Matrici simmetriche e teorema spettrale
source: content/A1-linear-algebra/12-symmetric/index.md
source_hash: "2e6e3ff9"
translator: agent
reviewed_by: ""
---

Prendiamo la matrice $S = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ e applichiamola a ogni punto della circonferenza goniometrica. L'immagine è un'ellisse, come mostra la @fig:symmetric-opening. Il suo asse maggiore è diretto come $(1, 1)$ e quello minore come $(-1, 1)$, e queste due direzioni formano un angolo retto. Un vettore lungo l'asse maggiore viene moltiplicato per quattro, e un vettore lungo l'asse minore viene moltiplicato per due. Ogni altro vettore gira oltre a dilatarsi: $\mathbf{x} = (1, 0)$ va in $(3, 1)$, che non sta sulla retta di $\mathbf{x}$.

::: figure fig:symmetric-opening {fig=a1-symmetric-opening width=0.95}
Una matrice simmetrica dilata il piano lungo due direzioni perpendicolari. (a) La circonferenza goniometrica con gli autovettori unitari $\mathbf{q}_1 = (1, 1)/\sqrt2$ e $\mathbf{q}_2 = (-1, 1)/\sqrt2$ di $S = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$, e il vettore $\mathbf{x} = (1, 0)$. (b) L'immagine della circonferenza è un'ellisse con i semiassi $4\mathbf{q}_1$ e $2\mathbf{q}_2$. Il vettore $S\mathbf{x} = (3, 1)$ non sta sulla retta di $\mathbf{x}$. La circonferenza grigia è la circonferenza goniometrica nella scala di (b).
:::

Le due direzioni sono autovettori di $S$, e i fattori di dilatazione 4 e 2 sono i suoi autovalori. Il Capitolo 8 ha mostrato che molte matrici hanno autovettori non perpendicolari, e alcune matrici reali non hanno affatto autovalori reali. Con una matrice simmetrica questi problemi non ci sono. I suoi autovalori sono reali, e ha un insieme completo di autovettori perpendicolari. Questo è il teorema spettrale, il risultato principale del capitolo. Dice che nella base ortonormale giusta una matrice simmetrica è una matrice diagonale.

Il teorema ha molti usi, e questo capitolo ne sviluppa quattro. Trasforma un'espressione quadratica come $5x^2 + 4xy + 2y^2$ in una somma di quadrati, e così riconosce la curva $5x^2 + 4xy + 2y^2 = 6$. Dà cinque test per le matrici la cui energia $\mathbf{x}^{\mathsf T}A\mathbf{x}$ è sempre positiva, le matrici dei problemi di minimo in fisica, statistica e ottimizzazione. Per queste matrici l'eliminazione diventa la fattorizzazione di Cholesky $A = LL^{\mathsf T}$, che costa la metà di $LU$. Infine il quoziente di Rayleigh trova l'autovalore massimo e quello minimo come massimo e minimo, e il metodo di Jacobi calcola tutti gli autovalori con una sequenza di rotazioni.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che una matrice simmetrica reale ha autovalori reali e che i suoi autovettori relativi ad autovalori diversi sono perpendicolari;
- diagonalizzare una matrice simmetrica con una matrice ortogonale, $A = Q\Lambda Q^{\mathsf T}$, anche quando un autovalore si ripete;
- scrivere una matrice simmetrica come somma di proiezioni di rango uno, una per ogni autovalore;
- trovare gli assi principali di una forma quadratica e riconoscere la curva $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$ nel piano;
- decidere se una matrice simmetrica è definita positiva con cinque test equivalenti, e dire quale test usare in ogni caso;
- calcolare la fattorizzazione di Cholesky a mano e in Go, e usarla per risolvere un sistema;
- stimare gli autovalori con il quoziente di Rayleigh, e applicare il metodo di Jacobi.

## Prerequisiti

Ti servono le [[symmetric-matrix|matrici simmetriche]] e la [[transpose|trasposta]] del Capitolo 3, in particolare la regola $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$ dell'@eq:transpose-dot, e la [[lu-factorization|fattorizzazione LU]] e i [[pivot|pivot]] dell'eliminazione. Dal Capitolo 7 ti serve il [[determinant|determinante]] e la sua regola del prodotto. Dal Capitolo 8 ti servono gli autovalori, gli autovettori e il polinomio caratteristico, e dal Capitolo 10 le basi ortonormali, le matrici ortogonali e il processo di Gram-Schmidt. La @sec:real-eigenvalues usa i numeri complessi $a + bi$ e i loro coniugati $a - bi$, e richiama quello che le serve. Dal volume compagno sulle dimostrazioni il capitolo prende le dimostrazioni per induzione.
