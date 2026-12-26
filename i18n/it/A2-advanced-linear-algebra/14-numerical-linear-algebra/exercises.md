---
title: Esercizi
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/exercises.md
source_hash: "3618513e"
translator: agent
reviewed_by: ""
---

::: exercise exr:nla-epsilon {level=1}
1. Il formato `float32` conserva 24 cifre binarie e `bfloat16` ne conserva 8. Trova $\varepsilon_{\mathrm{mach}}$ e $u$ per ciascuno, e il numero di cifre decimali corrette che promettono.
2. In `float64`, quanto vale $\operatorname{fl}(1 + u)$? Usa la regola dell'@rem:num-ieee per un caso di parità.
3. Il numero $\varepsilon_{\mathrm{mach}}$ è il più piccolo $x > 0$ tale che $\operatorname{fl}(1 + x) > 1$?
:::

::: exercise exr:nla-hessenberg-3 {level=1}
Sia $A = \begin{bmatrix} 1 & 2 & 1 \\ 3 & 1 & 1 \\ 4 & 0 & 2 \end{bmatrix}$. Trova la riflessione $P$ nelle coordinate 2 e 3 che manda $(3, 4)$ in $(-5, 0)$, e calcola $H = Q^{\mathsf T} A Q$ con $Q = \operatorname{diag}(1, P)$. Verifica che $H$ è di Hessenberg superiore e ha la traccia di $A$.
:::

::: exercise exr:nla-wilkinson-matrix {level=1}
Esegui a mano l'eliminazione con pivoting parziale su $W_4$ della @prop:nla-growth. Scrivi la matrice dopo ogni passo e trova $U$ e $\rho_4$.
:::

::: exercise exr:nla-krylov-dim {level=1}
Sia $A = \operatorname{diag}(1, 2, 3)$ e $b = (1, 1, 0)$. Trova $\mathcal{K}_k(A, b)$ per $k = 1, 2, 3$. Spiega perché la dimensione si ferma a 2 e perché il metodo del gradiente coniugato su $Ax = b$ termina dopo due passi.
:::

::: exercise exr:nla-qr-by-hand {level=2}
Sia $H = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$, con autovalori $3$ e $-1$.

1. Esegui un passo QR con $s = 0$. Come cambia l'elemento $(2, 1)$?
2. Dimostra che lo shift di Rayleigh $s = h_{22} = 1$ dà $H' = H$, quindi il passo non fa nulla.
3. Esegui un passo con lo shift $s = 3$, un autovalore. Quanto valgono $h'_{21}$ e $h'_{22}$?
:::

::: exercise exr:nla-cg-two-steps {level=2}
Esegui a mano il gradiente coniugato su $Ax = b$ con $A = \begin{bmatrix} 4 & 1 \\ 1 & 3 \end{bmatrix}$ e $b = (1, 2)$. Verifica che $r_1 \perp r_0$, $p_1^{\mathsf T} A p_0 = 0$ e $x_2 = A^{-1} b$.
:::

::: exercise exr:nla-outer-product {level=2}
In `float64` sia $\varepsilon = 2^{-52}$ e $x = y = (1, 1 + \varepsilon)$. Calcola $\operatorname{fl}(x y^{\mathsf T})$ elemento per elemento e mostra che ha rango 2. Spiega perché il prodotto esterno viene calcolato con un piccolo errore relativo in ogni elemento ma non è stabile all'indietro.
:::

::: exercise exr:nla-ritz-bounds {level=2}
Sia $A$ simmetrica e $\theta^{(k)}_{\max}$ il più grande autovalore di $T_k$ dopo $k$ passi di Lanczos in aritmetica esatta. Dimostra che $\theta^{(k)}_{\max} \le \theta^{(k + 1)}_{\max} \le \lambda_{\max}(A)$.
:::

::: exercise exr:nla-qr-power {level=2}
Sia $H_0 = A$, $H_{k - 1} = Q_k R_k$ e $H_k = R_k Q_k$. Dimostra per induzione che $H_k = \bar{Q}_k^{\mathsf T} A \bar{Q}_k$ e $A^k = \bar{Q}_k \bar{R}_k$, dove $\bar{Q}_k = Q_1 \cdots Q_k$ e $\bar{R}_k = R_k \cdots R_1$.
:::

::: exercise exr:nla-rsvd-exact {level=2 compute=true}
Con `Test` in `examples/A2/rsvd`, costruisci una matrice $300 \times 200$ di rango 5 con valori singolari $1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \frac{1}{16}$. Esegui `RangeFinder` con $\ell = 4, 5, 8$ e stampa `Error`. Spiega i tre numeri.
:::

::: exercise exr:nla-tridiagonal {level=3}
Sia $A$ reale simmetrica. Dimostra che la sua forma di Hessenberg è simmetrica e tridiagonale, e che un passo QR la mantiene simmetrica e tridiagonale. Concludi che un passo costa $O(n)$ operazioni.
:::

::: exercise exr:nla-shift-exact {level=3}
Sia $H$ una matrice di Hessenberg superiore non ridotta e $s$ un autovalore di $H$. Dimostra che nel passo QR del @thm:nla-qr-step con questo shift, $h'_{n, n - 1} = 0$ e $h'_{nn} = s$.
:::

::: exercise exr:nla-lanczos-from-arnoldi {level=3}
Ricava l'@eq:nla-lanczos dal metodo di Arnoldi per una matrice simmetrica $A$, e mostra che $\alpha_j = q_j^{\mathsf T} A q_j$ e $\beta_j = \lVert A q_j - \alpha_j q_j - \beta_{j - 1} q_{j - 1} \rVert_2$.
:::

::: exercise exr:nla-cg-chebyshev {level=3}
Sia $T_k$ il polinomio di Chebyshev con $T_k(\cos t) = \cos kt$. Usa $p(\lambda) = T_k\bigl((\lambda_{\max} + \lambda_{\min} - 2\lambda)/(\lambda_{\max} - \lambda_{\min})\bigr) / T_k\bigl((\kappa + 1)/(\kappa - 1)\bigr)$ per dimostrare la seconda disuguaglianza dell'@eq:nla-cg-bound.
:::

::: exercise exr:nla-francis {level=4 source=francis1962}
Una matrice reale con una coppia di autovalori complessi richiede shift complessi $s$ e $\bar{s}$. Dimostra che due passi QR con questi shift danno una matrice reale, e che la prima colonna di $(H - sI)(H - \bar{s}I)$ ha solo tre elementi non nulli. Poi leggi come Francis esegue il passo doppio in aritmetica reale facendo scendere una piccola sporgenza lungo la matrice di Hessenberg.
:::

::: exercise exr:nla-wilkinson-analysis {level=4 source=wilkinson1961}
Dimostra che i fattori calcolati dell'eliminazione soddisfano $\hat{L} \hat{U} = A + \Delta A$ con $\lvert \Delta A \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert$, usando l'@eq:nla-model e il @lem:nla-gamma. Poi confronta la tua dimostrazione con l'analisi di Wilkinson, che ha dato al fattore di crescita il suo ruolo.
:::

## Parliamone

- Spiega a un amico la differenza tra errore in avanti ed errore all'indietro, con la @fig:nla-backward-error e una bilancia pesapersone che sbaglia di 100 grammi.
- La @fig:nla-growth-factor mostra che il caso peggiore del pivoting parziale è raro in pratica. Discuti se una libreria dovrebbe fidarsi di un metodo il cui caso peggiore è così sfavorevole.
- Piccolo progetto: esegui `Eigenvalues` di `examples/A2/qralg` su matrici di ordine da 10 a 200, conta i passi e traccia il grafico dei passi per autovalore.
