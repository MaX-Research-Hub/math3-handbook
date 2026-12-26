---
title: Esercizi
source: content/A2-advanced-linear-algebra/13-matrix-analysis/exercises.md
source_hash: "5168d0b5"
translator: agent
reviewed_by: ""
---

::: exercise exr:man-norms-compute {level=1}
Sia $x = (1, -2, 2)$ e $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$.

1. Calcola $\lVert x \rVert_1$, $\lVert x \rVert_2$ e $\lVert x \rVert_\infty$ e verifica l'@eq:man-norm-compare.
2. Calcola $\lVert A \rVert_1$, $\lVert A \rVert_2$, $\lVert A \rVert_\infty$ e $\lVert A \rVert_F$.
3. Calcola $\rho(A)$ e confrontalo con le quattro norme.
:::

::: exercise exr:man-gershgorin-compute {level=1}
Sia $A = \begin{bmatrix} 4 & 2 & 0 \\ 0.1 & 1 & 0.1 \\ 0 & 0.2 & 0.5 \end{bmatrix}$.

1. Disegna i dischi per riga e i dischi per colonna. Quanti autovalori contiene ciascun disco per riga?
2. Spiega perché ogni disco che contiene un autovalore ne contiene uno reale.
3. Calcola i dischi di $S^{-1} A S$ con $S = \operatorname{diag}(10, 1, 1)$. Che cosa si può dire sull'autovalore massimo?
:::

::: exercise exr:man-cond-compute {level=1}
Sia $A = \begin{bmatrix} 7 & 10 \\ 5 & 7 \end{bmatrix}$.

1. Calcola $A^{-1}$ e $\kappa_\infty(A)$.
2. Risolvi $Ax = b$ con $b = (1, 0.7)$ e con $b = (1.01, 0.69)$.
3. Confronta la variazione relativa della soluzione nella norma del massimo con la maggiorazione $\kappa_\infty(A) \lVert e \rVert_\infty / \lVert b \rVert_\infty$.
:::

::: exercise exr:man-interlacing-check {level=1}
Sia $A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$.

1. Calcola gli autovalori di $A$, della sua sottomatrice principale $2 \times 2$ e della sua sottomatrice principale $1 \times 1$.
2. Verifica le disuguaglianze del @cor:man-interlacing.
3. Elimina invece la seconda riga e la seconda colonna. Verifica di nuovo le disuguaglianze.
:::

::: exercise exr:man-irreducible-check {level=1}
Disegna i grafi di queste tre matrici. Quali sono irriducibili e quali primitive? Per quella primitiva trova il più piccolo $m$ tale che $A^m > 0$ e limita la sua radice di Perron mediante il @cor:man-collatz-wielandt.
$$ \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix} $$
:::

::: exercise exr:man-two-state-rate {level=1}
Sia $P = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$ con $0 < a, b \le 1$.

1. Calcola gli autovalori di $P$ e lo stato stazionario $q$.
2. Dimostra che $P^k x - q = (1 - a - b)^k (x - q)$ per ogni vettore di probabilità $x$.
3. Per quali valori di $a$ e $b$ la matrice $P$ è primitiva? Che cosa succede per $a = b = 1$?
:::

::: exercise exr:man-one-norm {level=2}
Dimostra che $\lVert A \rVert_1$ è la massima somma di colonna dei valori $|a_{ij}|$. Poi mostra che $\lVert A^* \rVert_1 = \lVert A \rVert_\infty$.
:::

::: exercise exr:man-frobenius {level=2}
Sia $A$ una matrice $m \times n$ di rango $r$.

1. Dimostra $\lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt{r} \, \lVert A \rVert_2$ usando i valori singolari.
2. Dimostra $\lVert AB \rVert_F \le \lVert A \rVert_2 \lVert B \rVert_F$.
3. Mostra che $\lVert \cdot \rVert_F$ non è una norma operatore per $n \ge 2$.
:::

::: exercise exr:man-normal-powers {level=2}
Sia $A$ una matrice normale.

1. Dimostra $\lVert A \rVert_2 = \rho(A)$ e poi $\lVert A^k \rVert_2 = \rho(A)^k$ per ogni $k \ge 1$.
2. Calcola $\lVert A^k \rVert_2$ per $A = \begin{bmatrix} 0.9 & 2 \\ 0 & 0.8 \end{bmatrix}$ con $k = 1$ e $k = 2$, e spiega perché questa $A$ non soddisfa la parte 1.
:::

::: exercise exr:man-iteration {level=2}
Sia $A = D + R$, con $D$ la diagonale di $A$. Il metodo di Jacobi risolve $Ax = b$ mediante $x_{k+1} = D^{-1}(b - R x_k)$.

1. Mostra che il metodo ha la forma $x_{k+1} = B x_k + c$ della @sec:man-spectral-radius con $B = -D^{-1} R$.
2. Se $A$ è a diagonale strettamente dominante, mostra che $\lVert B \rVert_\infty < 1$, quindi il metodo converge da qualsiasi punto di partenza.
3. Esegui tre passi partendo da $x_0 = 0$ per $A = \begin{bmatrix} 4 & 1 \\ 1 & 3 \end{bmatrix}$ e $b = (5, 4)$.
:::

::: exercise exr:man-diag-dominant {level=2}
Sia $A$ hermitiana e a diagonale strettamente dominante, con $a_{ii} > 0$ per ogni $i$. Usa il @thm:man-gershgorin per dimostrare che $A$ è definita positiva. Vale il viceversa?
:::

::: exercise exr:man-row-sums {level=2}
Sia $A \ge 0$ irriducibile.

1. Se tutte le somme di riga di $A$ valgono $c$, mostra che la radice di Perron è $c$ e trova il vettore di Perron.
2. Usa la parte 1 per $A^{\mathsf T}$ al fine di calcolare $\rho(P)$ per una matrice stocastica irriducibile $P$.
3. Calcola la radice di Perron di $\begin{bmatrix} 1 & 2 & 1 \\ 3 & 0 & 1 \\ 0 & 2 & 2 \end{bmatrix}$ senza il polinomio caratteristico.
:::

::: exercise exr:man-steady-exists {level=2}
Sia $P$ una matrice stocastica irriducibile.

1. Usa il @thm:man-perron-frobenius per dimostrare che $P$ ha esattamente uno stato stazionario e che è positivo.
2. Calcola lo stato stazionario della passeggiata uniforme su un ciclo di 4 stati e mostra che $P^k e_1$ non converge.
:::

::: exercise exr:man-hilbert-digits {level=2 compute=true}
Usa `Cond1Estimate` e `Hilbert` di `examples/A2/cond`.

1. Stima $\kappa_1(H_n)$ per $n = 4$, $8$ e $12$.
2. Risolvi $H_n y = H_n (1, \dots, 1)$ con `Factor` e `Solve` e trova l'errore massimo $|y_i - 1|$.
3. Confronta l'errore con $\kappa_1(H_n) u$, dove $u \approx 1.1 \times 10^{-16}$. Quante cifre corrette ha $y$?
:::

::: exercise exr:man-weyl-general {level=3}
Siano $A$ e $B$ matrici hermitiane $n \times n$. Dimostra che $\lambda_{i + j - 1}(A + B) \le \lambda_i(A) + \lambda_j(B)$ quando $i + j - 1 \le n$. Mostra che il @cor:man-weyl è il caso $j = 1$.
:::

::: exercise exr:man-jordan-split {level=3}
Sia $A = J_n(0) + \varepsilon E$, dove $E$ ha l'elemento $1$ in posizione $(n, 1)$ e $0$ altrove, come nella @prop:jor-perturbation.

1. Trova una $V$ tale che $A = V \Lambda V^{-1}$ e mostra che $\kappa_2(V)$ cresce come $|\varepsilon|^{-(n-1)/n}$ per $\varepsilon \to 0$.
2. Applica la @prop:man-bauer-fike ad $A$ e alla perturbazione $-\varepsilon E$, che dà $J_n(0)$. Confronta la maggiorazione con la variazione effettiva degli autovalori.
:::

::: exercise exr:man-periodic {level=3}
Sia $A \ge 0$ irriducibile con radice di Perron $r$, e sia $\lambda = r e^{i\theta}$ un autovalore. Dimostra che $e^{i\theta} \mu$ è un autovalore ogni volta che $\mu$ lo è, con la stessa molteplicità. Concludi che gli autovalori di modulo $r$ sono $r$ volte le radici dell'unità di un opportuno ordine $h$.
:::

::: exercise exr:man-huang {level=4 source=huang2019}
Nel 2019 H. Huang dimostrò la congettura della sensibilità, in informatica teorica, mediante l'interlacciamento. Sia $A_1 = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ e $A_n = \begin{bmatrix} A_{n-1} & I \\ I & -A_{n-1} \end{bmatrix}$.

1. Mostra che $A_n^2 = nI$ e che $A_n$ ha gli autovalori $\sqrt{n}$ e $-\sqrt{n}$, ciascuno con molteplicità $2^{n-1}$.
2. Mostra che gli elementi non nulli di $A_n$, che valgono $\pm 1$, si trovano sugli archi del grafo del cubo su $\{0, 1\}^n$.
3. Usa il @cor:man-interlacing per dimostrare che ogni sottomatrice principale di ordine $2^{n-1} + 1$ ha $\lambda_1 \ge \sqrt{n}$.
4. Concludi che ogni insieme di $2^{n-1} + 1$ vertici del cubo contiene un vertice con almeno $\sqrt{n}$ vicini nell'insieme.
:::

::: exercise exr:man-hoffman-wielandt {level=4 source=hoffman1953}
A. Hoffman e H. Wielandt dimostrarono che per matrici normali $A$ e $B$ con autovalori $\lambda_i$ e $\mu_i$ esiste un ordinamento dei $\mu_i$ tale che
$$ \sum_i |\lambda_i - \mu_{\pi(i)}|^2 \le \lVert A - B \rVert_F^2 . $$
Leggi la loro dimostrazione, che usa matrici bistocastiche. Poi mostra che per matrici hermitiane $A$ e $B$ l'ordinamento di entrambe le liste dal più grande al più piccolo è una scelta valida, e confronta il risultato con il @cor:man-weyl.
:::

## Parliamone

- Spiega a un amico perché un residuo piccolo non significa un errore piccolo, usando la @fig:man-error-bound e i numeri dell'@exr:man-cond-compute.
- Il @thm:man-gelfand afferma che $\rho(A) < 1$ implica $A^k \to 0$, ma la @fig:man-gelfand mostra prima una crescita. Discuti cosa comunica ciascuno di questi fatti a un ingegnere che esegue 20 passi di un'iterazione.
- Il vettore di Perron della matrice dei collegamenti ordina, in un motore di ricerca, le pagine. Discuti perché il motore aggiunge una piccola matrice positiva alla matrice dei collegamenti prima di calcolare il vettore.
- Piccolo progetto: disegna su carta i dischi di Gershgorin di una matrice $3 \times 3$, poi sposta un elemento passo dopo passo con `examples/A2/gershgorin` e osserva due dischi fondersi in un unico gruppo.
