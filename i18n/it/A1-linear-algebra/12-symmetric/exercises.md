---
title: Esercizi
source: content/A1-linear-algebra/12-symmetric/exercises.md
source_hash: "23efa894"
translator: agent
reviewed_by: ""
---

::: exercise exr:sym-diagonalize-two {level=1}
Trova una decomposizione spettrale $A = Q\Lambda Q^{\mathsf T}$ di ciascuna matrice e verificala moltiplicando.

1. $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$
2. $\begin{bmatrix} 4 & -2 \\ -2 & 1 \end{bmatrix}$
:::

::: exercise exr:sym-diagonalize-three {level=1}
Trova gli autovalori e una base ortonormale di autovettori di $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix}$. Scrivi $A$ come somma spettrale, con l'@eq:spectral-sum.
:::

::: exercise exr:sym-classify-forms {level=1}
Stabilisci se ciascuna forma quadratica è definita positiva, semidefinita positiva, definita negativa o indefinita.

1. $2x^2 + 2xy + y^2$
2. $x^2 - 6xy + y^2$
3. $4x^2 + 4xy + y^2$
4. $-x^2 + 2xy - 3y^2$
:::

::: exercise exr:sym-real-condition {level=1}
Sia $A = \begin{bmatrix} 1 & a \\ b & 1 \end{bmatrix}$ con $a$ e $b$ reali.

1. Per quali valori di $a$ e $b$ gli autovalori di $A$ sono reali?
2. Per quali valori di $a$ e $b$ la matrice $A$ ha due autovettori ortogonali?
:::

::: exercise exr:sym-five-tests {level=2}
Sia $A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 2 \\ 1 & 2 & 3 \end{bmatrix}$. Dimostra che $A$ è definita positiva con i test 4 e 5 del @thm:positive-definite-tests. Poi trova una matrice $R$ tale che $A = R^{\mathsf T}R$, scrivi l'energia $\mathbf{x}^{\mathsf T}A\mathbf{x}$ come somma di tre quadrati e trova il prodotto e la somma degli autovalori senza calcolarli.
:::

::: exercise exr:sym-conic {level=2}
Trova gli assi principali e identifica ciascuna curva. Dai i semiassi dell'ellisse e gli asintoti dell'iperbole.

1. $3x^2 + 2xy + 3y^2 = 8$
2. $2x^2 - 4xy - y^2 = 6$
:::

::: exercise exr:sym-cholesky-hand {level=2}
1. Trova la fattorizzazione di Cholesky di $A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 8 & 10 \\ 3 & 10 & 22 \end{bmatrix}$ con l'@alg:cholesky.
2. Usala per risolvere $A\mathbf{x} = (4, 12, 25)$.
3. Esegui l'algoritmo su $\begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 2 \\ 1 & 2 & 3 \end{bmatrix}$ e spiega dove si interrompe. Trova un vettore con energia negativa per questa matrice.
:::

::: exercise exr:sym-spectral-powers {level=2}
Sia $A = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$, la matrice dell'@ex:sym-ellipse.

1. Scrivi $A = 6P_1 + P_2$ con le proiezioni $P_k = \mathbf{q}_k\mathbf{q}_k^{\mathsf T}$, come matrici $2 \times 2$.
2. Dai una formula per $A^m$ e trova $A^{-1}$ dalla somma spettrale.
3. Trova la matrice simmetrica $B$ con autovalori positivi tale che $B^2 = A$.
:::

::: exercise exr:sym-skew {level=2}
Sia $A$ una matrice reale antisimmetrica, $A^{\mathsf T} = -A$.

1. Dimostra che $\mathbf{x}^{\mathsf T}A\mathbf{x} = 0$ per ogni vettore reale $\mathbf{x}$.
2. Adatta la dimostrazione del @thm:symmetric-real-eigenvalues per mostrare che ogni autovalore di $A$ ha la forma $bi$ con $b$ reale.
3. Verifica il punto 2 su $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$.
:::

::: exercise exr:sym-rayleigh-bounds {level=2}
Sia $K$ la matrice dell'@ex:sym-second-difference. Calcola il quoziente di Rayleigh in $\mathbf{x} = (1, -1, 1)$ e in $\mathbf{x} = (1, 1.4, 1)$. Che cosa dicono i due numeri sugli autovalori di $K$? Confronta con gli autovalori esatti e spiega perché la seconda stima è così precisa.
:::

::: exercise exr:sym-hessian {level=2}
Quando le derivate prime di $f$ sono nulle nell'origine, vicino all'origine vale $f(\mathbf{x}) \approx f(\mathbf{0}) + \tfrac12 \mathbf{x}^{\mathsf T}H\mathbf{x}$, dove $H$ è la matrice simmetrica delle derivate seconde nell'origine. Le derivate prime di ciascuna funzione qui sotto sono nulle in $(0, 0)$. Usa $H$ per stabilire se $(0, 0)$ è un minimo locale, un massimo locale o un punto di sella.

1. $f(x, y) = x^2 + 3xy + y^2$
2. $g(x, y) = x^2 + xy + y^2 + x^4$
3. $h(x, y) = -x^2 + xy - y^2$
:::

::: exercise exr:sym-jacobi-rotation {level=2}
Sia $A = \begin{bmatrix} 4 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$.

1. Trova $\tau$, $t$, $c$ e $s$ nell'@eq:jacobi-angle per la rotazione che annulla l'elemento $(1, 2)$.
2. Calcola $J^{\mathsf T}AJ$ con tre decimali e verifica che $\operatorname{off}(A)^2$ sia passato da 4 a 2.
3. L'elemento $(1, 3)$ era nullo prima della rotazione. Quanto vale dopo, e perché è cambiato?
:::

::: exercise exr:sym-cholesky-tridiagonal {level=2 compute=true}
Sia $K_n$ la matrice alle differenze seconde $n \times n$, con 2 sulla diagonale e $-1$ accanto ad essa.

1. Dimostra che il suo fattore di Cholesky ha solo due diagonali non nulle, con $l_{kk} = \sqrt{(k + 1)/k}$ e $l_{k+1,k} = -\sqrt{k/(k + 1)}$. Usa l'@eq:pivot-minors e $\det K_k = k + 1$.
2. Scrivi un test Go per il pacchetto `chol` che fattorizzi $K_{100}$ e verifichi questi elementi e gli zeri.
:::

::: exercise exr:sym-ata {level=3 lean=true}
Sia $A$ una matrice reale $m \times n$.

1. Dimostra che $A^{\mathsf T}A$ è semidefinita positiva.
2. Dimostra che $A^{\mathsf T}A$ è definita positiva se e solo se le colonne di $A$ sono linearmente indipendenti.
3. Quando $AA^{\mathsf T}$ è definita positiva? Possono $A^{\mathsf T}A$ e $AA^{\mathsf T}$ essere entrambe definite positive quando $m \neq n$?
:::

::: exercise exr:sym-sum-pd {level=3 lean=true}
Siano $A$ e $B$ matrici definite positive $n \times n$.

1. Dimostra che $A + B$ è definita positiva.
2. Dimostra che $A^{-1}$ è definita positiva.
3. Sia $C$ una matrice $n \times k$. Dimostra che $C^{\mathsf T}AC$ è definita positiva se e solo se le colonne di $C$ sono linearmente indipendenti.
4. $AB$ è definita positiva? Prova con $A = \begin{bmatrix} 1 & 0 \\ 0 & 4 \end{bmatrix}$ e $B = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$.
:::

::: exercise exr:sym-square-root {level=3}
Sia $A$ semidefinita positiva. Dimostra che esiste esattamente una matrice semidefinita positiva $B$ tale che $B^2 = A$.
:::

::: exercise exr:sym-courant-fischer {level=4 source=hornjohnson2013}
Sia $A$ simmetrica con autovalori $\lambda_1 \ge \dots \ge \lambda_n$ e autovettori ortonormali $\mathbf{q}_1, \dots, \mathbf{q}_n$. Dimostra il principio del minimax di Courant e Fischer:
$$ \lambda_k = \max_{\dim V = k} \; \min_{\mathbf{x} \in V, \, \mathbf{x} \neq \mathbf{0}} R(\mathbf{x}) , $$
dove $V$ varia tra i sottospazi di $\mathbb{R}^n$ di dimensione $k$. Per $k = 1$ si ottiene il @thm:rayleigh. Usalo per dimostrare che gli autovalori di $A + E$ differiscono da quelli di $A$ al più di quanto vale il massimo $|\lambda|$ di $E$, quando $E$ è simmetrica.
:::

::: exercise exr:sym-sylvester-semidefinite {level=4 source=hornjohnson2013}
Un [minore principale]{.idx} di $A$ è il determinante della sottomatrice con righe e colonne $i_1 < \dots < i_k$, per qualsiasi scelta degli indici.

1. Dimostra che una matrice semidefinita positiva ha tutti i suoi minori principali maggiori o uguali a 0.
2. Trova una matrice simmetrica $3 \times 3$ che non è semidefinita positiva ma i cui minori principali di guida sono tutti maggiori o uguali a 0.
3. Dimostra la inversa del punto 1. Usa il fatto che $\det(tI + A) = t^n + E_1t^{n-1} + \dots + E_n$, dove $E_k$ è la somma dei minori principali di ordine $k$.
:::

## Parliamone

- Spiega a un compagno perché una matrice simmetrica può passare da un lato all'altro di un prodotto scalare, e come questa sola regola dia entrambi i punti del @thm:symmetric-real-eigenvalues. Poi prova a trovare una matrice che non è simmetrica ma ha comunque autovettori ortogonali.
- Con un amico, disegnate le curve $ax^2 + 2xy + cy^2 = 1$ per diversi punti $(a, c)$ della @fig:conic-classification: uno sceglie il punto e l'altro indovina la curva prima di calcolarla.
- Discuti quale dei cinque test del @thm:positive-definite-tests useresti per una matrice $2 \times 2$, per una matrice $10 \times 10$ a mano e per una matrice di ordine 1000 al computer.
- Un piccolo progetto: misura il tempo della funzione Go `Cholesky` e dell'eliminazione del Capitolo 3 sulle stesse matrici definite positive di ordine 200, 400 e 800. Confronta il rapporto tra i tempi con il rapporto tra i numeri di operazioni.
