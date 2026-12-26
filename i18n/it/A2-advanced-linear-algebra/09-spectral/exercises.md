---
title: Esercizi
source: content/A2-advanced-linear-algebra/09-spectral/exercises.md
source_hash: "3e56256b"
translator: agent
reviewed_by: ""
---

::: exercise exr:spec-normal-check {level=1}
Quali di queste matrici sono normali? Quali sono autoaggiunte e quali unitarie?

1. $\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$
2. $\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$
3. $\begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$
4. $\begin{pmatrix} 2 & 1 + i \\ 1 - i & 3 \end{pmatrix}$
:::

::: exercise exr:spec-schur-2 {level=1}
Sia $A = \begin{pmatrix} 1 & 2 \\ -2 & 5 \end{pmatrix}$. Trova una matrice unitaria $Q$ e una matrice triangolare superiore $T$ tali che $A = QTQ^*$. Poi verifica l'@eq:spec-schur-norm e spiega perché $A$ non è normale.
:::

::: exercise exr:spec-diagonalize {level=1}
Sia $A = \begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$. Trova una matrice unitaria $U$ e una diagonale $D$ tali che $A = UDU^*$. Scrivi $A$ nella forma dell'@eq:spec-decomposition e scrivi le due proiezioni ortogonali.
:::

::: exercise exr:spec-sqrt-2 {level=1}
Trova la radice quadrata positiva di $P = \begin{pmatrix} 10 & 6 \\ 6 & 10 \end{pmatrix}$. Quante radici quadrate autoaggiunte ha $P$?
:::

::: exercise exr:spec-polar-2 {level=1}
Trova la decomposizione polare $T = UP$ di $T = \begin{pmatrix} 0 & -2 \\ 1 & 0 \end{pmatrix}$ e descrivi $U$ e $P$ a parole. Trova i valori singolari di $T$.
:::

::: exercise exr:spec-normal-parts {level=2}
Sia $T = A + iB$ con $A$ e $B$ autoaggiunte.

1. Dimostra che $T^*T - TT^* = 2i(AB - BA)$.
2. Concludi che $T$ è normale esattamente quando $AB = BA$.
3. Sia $T$ normale. Dimostra che gli autovalori di $T$ sono i numeri $a_k + ib_k$, dove $a_k$ e $b_k$ sono gli autovalori di $A$ e $B$ relativi a un autovettore comune.
:::

::: exercise exr:spec-circulant {level=2 compute=true}
Sia $C = c_0I + c_1S + \dots + c_{N-1}S^{N-1}$ una circolante di ordine $N$, con $(Sx)_j = x_{j+1}$ e indici presi modulo $N$.

1. Dimostra che ogni vettore di Fourier $f_k(j) = \omega^{jk}/\sqrt N$ è un autovettore di $S$ con autovalore $\omega^k$.
2. Concludi che $Cf_k = \hat c_kf_k$ con $\hat c_k = \sum_j c_j\omega^{jk}$.
3. Per $N = 4$ e $c = (1, 2, 0, 0)$, trova i quattro autovalori. Verificali con un programma che calcola $U^*CU$ per la matrice di Fourier $U$.
:::

::: exercise exr:spec-positive-tests {level=2}
Siano $P$ e $Q$ operatori positivi.

1. Dimostra che $P + Q$ è positivo.
2. Dimostra che se $\langle v, Pv \rangle = 0$, allora $Pv = 0$. Suggerimento: usa $\sqrt P$.
3. Dimostra che se $PQ = QP$, allora $PQ$ è positivo.
4. Dimostra che $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ non è autoaggiunta. Quindi la parte 3 richiede $PQ = QP$.
:::

::: exercise exr:spec-rotation-axis {level=2}
Sia $Q$ una matrice ortogonale reale $3 \times 3$ con $\det Q = 1$.

1. Usa il @cor:spec-real-normal-form per mostrare che $Q$ ha autovalore 1. Quindi $Q$ è una rotazione di un angolo $\theta$ attorno a un asse.
2. Dimostra che $\operatorname{tr} Q = 1 + 2\cos\theta$.
3. Per $Q = \frac13\begin{pmatrix} 2 & -1 & 2 \\ 2 & 2 & -1 \\ -1 & 2 & 2 \end{pmatrix}$, trova l'asse e l'angolo.
:::

::: exercise exr:spec-skew {level=2}
Un operatore $T$ è antiautoaggiunto quando $T^* = -T$.

1. Dimostra che $T$ è normale e che i suoi autovalori stanno sull'asse immaginario.
2. Sia $T$ una matrice antisimmetrica reale $n \times n$ con $n$ dispari. Usa il @cor:spec-real-normal-form per mostrare che $\det T = 0$.
3. Dimostra che $I - T$ è invertibile e che $(I + T)(I - T)^{-1}$ è unitaria.
:::

::: exercise exr:spec-newton-2 {level=2 compute=true}
Sia $T = \begin{pmatrix} 0 & -2 \\ 1 & 0 \end{pmatrix}$, come nell'@exr:spec-polar-2.

1. Calcola a mano $X_1$ e $X_2$ dell'iterazione di Newton (@eq:spec-newton).
2. Dimostra che $X_k = \begin{pmatrix} 0 & -s_k \\ 1 & 0 \end{pmatrix}$ con $s_0 = 2$ e $s_{k+1} = \frac12(s_k + 1/s_k)$.
3. Esegui `polar.Decompose` su $T$ con tolleranza $10^{-12}$. Quante iterazioni servono?
:::

::: exercise exr:spec-normal-poly {level=3 lean=true}
Sia $T$ un operatore normale su uno spazio con prodotto scalare complesso di dimensione finita.

1. Dimostra che $p(T)$ è normale per ogni polinomio $p$ a coefficienti complessi.
2. Dimostra che $T^* = q(T)$ per un opportuno polinomio $q$. Suggerimento: usa l'@eq:spec-decomposition e un polinomio tale che $q(\lambda_j) = \overline{\lambda_j}$ per ogni autovalore.
3. Concludi che ogni operatore che commuta con $T$ commuta anche con $T^*$.
:::

::: lean exr:spec-normal-poly
:::

::: exercise exr:spec-schur-inequality {level=3 lean=true}
Sia $A$ una matrice complessa $n \times n$ con autovalori $\lambda_1, \dots, \lambda_n$, contati con la loro molteplicità. Dimostra la disuguaglianza di Schur
$$ |\lambda_1|^2 + \dots + |\lambda_n|^2 \le \lVert A \rVert_F^2 , $$
e mostra che l'uguaglianza vale esattamente quando $A$ è normale.
:::

::: exercise exr:spec-polar-unique {level=3}
1. Sia $T = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$. Trova due matrici unitarie diverse $U$ tali che $T = U\sqrt{T^*T}$.
2. Dimostra che ogni operatore ammette anche una decomposizione polare sinistra $T = P'U'$ con $P' = \sqrt{TT^*}$ e $U'$ unitaria.
3. Sia $T$ invertibile con $T = UP$. Dimostra che $T$ è normale esattamente quando $UP = PU$.
:::

::: exercise exr:spec-go-normal {level=3 compute=true}
La funzione `normal.Diagonalize` usa $H = A + cB$ con $c = 0.618\dots$.

1. Sia $T = \operatorname{diag}(1 + i, 2)$. Per quali valori di $c$ la matrice $H$ ha un autovalore ripetuto?
2. Sia $Q$ una matrice unitaria non diagonale e poni $T' = QTQ^*$. Cambia la costante in quel valore di $c$, esegui `Diagonalize` su $T'$ e mostra che il risultato può essere sbagliato. Spiega l'errore.
3. Spiega perché ogni valore fisso di $c$ fallisce per qualche matrice normale, e perché con una matrice normale casuale il metodo non fallisce quasi mai.
:::

::: exercise exr:spec-numerical-range-normal {level=4 source=toeplitz1918}
Sia $T$ un operatore su $\mathbb{C}^2$ con autovalori $\lambda_1$ e $\lambda_2$. Per l'@exr:cip-numerical-range, $W(T)$ è un'ellisse piena con fuochi $\lambda_1$ e $\lambda_2$ e semiasse minore $|c|$, dove $c$ è l'elemento sopra la diagonale in una forma di Schur di $T$.

1. Usa l'@eq:spec-schur-norm per mostrare che $|c|^2 = \lVert T \rVert_F^2 - |\lambda_1|^2 - |\lambda_2|^2$.
2. Concludi che $W(T)$ è il segmento da $\lambda_1$ a $\lambda_2$ esattamente quando $T$ è normale.
3. Trova $W(T)$ per $T = \begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$.
:::

::: exercise exr:spec-newton-converges {level=4 source=higham1986}
Sia $T$ invertibile con decomposizione polare $T = UP$, e siano $X_k$ le matrici dell'@eq:spec-newton.

1. Dimostra che $s_{k+1} - 1 = (s_k - 1)^2/(2s_k)$ per la regola $s_{k+1} = \frac12(s_k + 1/s_k)$, e che $s_k \ge 1$ per $k \ge 1$.
2. Usa la SVD per mostrare che $\lVert X_{k+1} - U \rVert_2 \le \frac12\lVert X_k^{-1} \rVert_2\lVert X_k - U \rVert_2^2$.
3. Spiega perché l'errore non diminuisce rapidamente all'inizio quando $\sigma_n$ è piccolo, e perché il passo riscalato $X_{k+1} = \frac12(\mu_kX_k + \mu_k^{-1}X_k^{-*})$ con $\mu_k = (\sigma_1\sigma_n)^{-1/2}$ aiuta.
:::
