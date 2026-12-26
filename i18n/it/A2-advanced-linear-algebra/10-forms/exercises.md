---
title: Esercizi
source: content/A2-advanced-linear-algebra/10-forms/exercises.md
source_hash: "a659f328"
translator: agent
reviewed_by: ""
---

::: exercise exr:form-matrix-change {level=1}
Sia $B(x, y) = x_1y_1 + 3x_1y_2 + x_2y_1 + 2x_2y_2$ su $\mathbb{R}^2$. Trova la matrice $A$ di $B$ nella base canonica e nella base $w_1 = (1, 1)$, $w_2 = (1, -1)$. La forma $B$ è non degenere? Scrivi $B$ come somma di una forma simmetrica e una forma alternante.
:::

::: exercise exr:form-diagonalize {level=1}
Usa l'eliminazione simmetrica per trovare una base ortogonale e la matrice diagonale di ciascuna forma quadratica su $\mathbb{Q}^3$. Trova la segnatura di ciascuna come forma reale.

1. $Q(x) = x_1^2 + 2x_1x_2 + 2x_2^2 + 4x_2x_3 + 5x_3^2$
2. $Q(x) = x_1x_2 + x_2x_3 + x_1x_3$
:::

::: exercise exr:form-classify {level=1}
Di' il nome di ciascuna curva o superficie.

1. $x^2 - 4xy + 4y^2 = 1$ in $\mathbb{R}^2$
2. $x^2 + 4xy + y^2 = 1$ in $\mathbb{R}^2$
3. $x^2 + 2xy + y^2 + z^2 = 1$ in $\mathbb{R}^3$
4. $xy + yz + zx = 1$ in $\mathbb{R}^3$
:::

::: exercise exr:form-mixed-hessian {level=1}
Classifica il punto critico nell'origine di $f(x, y) = x^2 + 3xy + y^2$ e di $g(x, y) = x^2 - xy + y^2$. Entrambi hanno coefficienti positivi di $x^2$ e $y^2$. Perché questo non basta per decidere?
:::

::: exercise exr:form-hermitian-2 {level=1}
Trova le segnature delle forme hermitiane su $\mathbb{C}^2$ con matrici $\begin{pmatrix} 2 & 1 + i \\ 1 - i & 1 \end{pmatrix}$ e $\begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}$. Quale di queste è degenere?
:::

::: exercise exr:form-perp-dim {level=2 lean=true}
Sia $B$ una forma simmetrica o alternante non degenere su uno spazio $V$ di dimensione finita, e sia $W$ un sottospazio. Dimostra che $\dim W + \dim W^\perp = \dim V$ e che $(W^\perp)^\perp = W$. Dimostra che $V = W \oplus W^\perp$ esattamente quando $B$ ristretta a $W$ è non degenere.
:::

::: lean exr:form-perp-dim
:::

::: exercise exr:form-quadratic-polynomial {level=2}
Dimostra che un'applicazione $Q : F^n \to F$ è una forma quadratica nel senso della @def:form-quadratic-field esattamente quando $Q(x) = \sum_{i \le j} c_{ij}x_ix_j$ per opportuni numeri $c_{ij}$ in $F$. La tua dimostrazione deve funzionare anche in caratteristica 2. Esprimi i $c_{ij}$ in termini di $Q$ e $B_Q$.
:::

::: exercise exr:form-two-squares {level=2}
Sia $p$ un primo dispari. Mostra che l'insieme dei quadrati $a^2$ in $\mathbb{F}_p$ ha $(p + 1)/2$ elementi. Deduci che per ogni $c$ in $\mathbb{F}_p$ esistono $a$ e $b$ con $a^2 + b^2 = c$. Vale lo stesso in $\mathbb{F}_2$?
:::

::: exercise exr:form-jacobi-minors {level=2}
Sia $A$ una matrice reale simmetrica $n \times n$ i cui minori principali di guida $D_1, \dots, D_n$ sono tutti non nulli, e poni $D_0 = 1$. Mostra che l'@alg:form-inertia non richiede correzioni e che i suoi pivot sono $d_k = D_k/D_{k-1}$. Deduci che $n_-$ è il numero di cambi di segno in $D_0, D_1, \dots, D_n$. Usa questo per trovare la segnatura di $\begin{pmatrix} 2 & 1 & 0 \\ 1 & -1 & 1 \\ 0 & 1 & 3 \end{pmatrix}$.
:::

::: exercise exr:form-parabola {level=2}
Considera la conica $x^2 - 2xy + y^2 - 2x - 2y = 0$. Mostra che non ha centro, cioè che $Ax_0 = -b$ non ha soluzione. Poi usa le coordinate $u = (x - y)/\sqrt2$ e $v = (x + y)/\sqrt2$ per mostrare che è una parabola. Più in generale, mostra che una conica con matrice $A$ di segnatura $(1, 0)$ e senza centro è una parabola.
:::

::: exercise exr:form-symplectic-4 {level=2 compute=true}
Sia $B$ la forma alternante su $F^4$ con matrice $A = \begin{pmatrix} 0 & 1 & 0 & 1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \\ -1 & 0 & -1 & 0 \end{pmatrix}$. Trova una base simplettica mediante l'@alg:form-symplectic-basis per $F = \mathbb{Q}$ e per $F = \mathbb{F}_2$, e verifica entrambi con `SymplecticBasis`. Calcola il Pfaffiano e spiega perché il rango è 4 su $\mathbb{Q}$ ma 2 su $\mathbb{F}_2$.
:::

::: exercise exr:form-count-conic {level=2 compute=true}
Scrivi un programma che conti le soluzioni di $x^2 + y^2 = 1$ e di $x^2 + y^2 = 0$ in $\mathbb{F}_p^2$ per i primi dispari $p < 100$. Confronta il primo conteggio con $p - (-1)^{(p-1)/2}$ e spiega il secondo conteggio con le rette isotrope della @fig:form-finite-conic.
:::

::: exercise exr:form-signature-stable {level=3}
Sia $A$ una matrice reale simmetrica $n \times n$ con $\det A \neq 0$. Dimostra che esiste un $\varepsilon > 0$ tale che ogni matrice reale simmetrica $A'$ con $\lVert A' - A \rVert < \varepsilon$ ha la stessa segnatura di $A$. Mostra con un esempio che ciò non vale quando $\det A = 0$.
:::

::: exercise exr:form-odd-skew {level=3 lean=true}
Sia $F$ un campo con $1 + 1 \neq 0$, e sia $A$ una matrice $n \times n$ su $F$ con $A^{\mathsf T} = -A$ e $n$ dispari. Dimostra che $\det A = 0$ senza usare il @thm:form-symplectic-basis. Mostra che l'enunciato non vale su $\mathbb{F}_2$, e spiega perché il @thm:form-symplectic-basis dà comunque $\det A = 0$ lì per le matrici $A$ alternanti.
:::

::: lean exr:form-odd-skew
:::

::: exercise exr:form-trace-signature {level=3}
Sulle matrici reali $n \times n$, poni $B(X, Y) = \operatorname{tr}(XY)$. Mostra che $B$ è simmetrica e non degenere, e che la sua segnatura è $(n(n + 1)/2, n(n - 1)/2)$. Confronta con la forma $\operatorname{tr}(X^{\mathsf T}Y)$.
:::

::: exercise exr:form-hermitian-real-part {level=3}
Sia $H$ una forma hermitiana di segnatura $(n_+, n_-)$ su uno spazio complesso $V$ di dimensione $n$, e siano $S = \operatorname{Re}H$ e $\omega = \operatorname{Im}H$ le forme su $V$ come spazio reale. Dimostra che $S$ ha segnatura $(2n_+, 2n_-)$, che $\omega$ è alternante, e che $\omega$ è non degenere esattamente quando lo è $H$.
:::

::: exercise exr:form-witt-cancellation {level=4 source=witt1937}
Sia $F$ un campo con $1 + 1 \neq 0$. Per una forma quadratica non degenere $Q$ su $V$ e un vettore $v$ con $Q(v) \neq 0$, la riflessione è $s_v(x) = x - \frac{2B(v, x)}{Q(v)}v$. Mostra che $s_v$ lascia invariata $Q$. Poi dimostra il teorema di cancellazione di Witt: se $Q_1 \perp Q$ è equivalente a $Q_2 \perp Q$, e le tre forme $Q_1$, $Q_2$ e $Q$ sono non degeneri, allora $Q_1$ è equivalente a $Q_2$. Qui $\perp$ è la somma di forme su una somma diretta di spazi, con le due parti ortogonali.
:::

::: exercise exr:form-finite-field {level=4 source=serre1973}
Sia $q$ dispari e sia $F$ il campo con $q$ elementi. Dimostra che due forme quadratiche non degeneri su $F^n$ sono equivalenti esattamente quando i loro determinanti differiscono per un fattore quadrato non nullo. Quindi per ogni $n \ge 1$ esistono esattamente due classi.
:::
