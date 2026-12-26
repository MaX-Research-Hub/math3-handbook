---
title: Il raggio spettrale
source: content/A2-advanced-linear-algebra/13-matrix-analysis/02-man-spectral-radius.md
source_hash: "b0ca2eba"
translator: agent
reviewed_by: ""
---

Per una matrice diagonalizzabile $A = V \Lambda V^{-1}$ le potenze sono $A^k = V \Lambda^k V^{-1}$, e l'autovalore di modulo massimo decide come crescono. Questa sezione mostra che lo stesso numero decide la crescita di $A^k$ per ogni matrice, nel limite $k \to \infty$, e lo usa per sommare la serie $I + A + A^2 + \cdots$. Lavoriamo con matrici complesse, e una matrice reale è una matrice complessa a coefficienti reali.

::: definition def:man-spectral-radius (Raggio spettrale)
Il **raggio spettrale** di una matrice complessa $A$ di dimensione $n \times n$ è
$$ \rho(A) = \max \{ |\lambda| : \lambda \text{ è un autovalore di } A \} . $$
:::

::: lean def:man-spectral-radius
:::

La rotazione $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ha autovalori $\pm i$ e $\rho = 1$. La matrice $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ha $\rho = 0$, ma non è la matrice nulla, quindi $\rho$ non è una norma. È un limite inferiore per ogni norma operatore.

::: proposition prop:man-rho-norm (Il raggio spettrale e le norme)
Sia $\lVert \cdot \rVert$ una norma su $\mathbb{C}^n$. Per ogni matrice $n \times n$ $A$ si ha $\rho(A) \le \lVert A \rVert$ nella norma operatore.
:::

::: proof
Sia $Ax = \lambda x$ con $x \ne 0$. Allora $|\lambda| \, \lVert x \rVert = \lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$, quindi $|\lambda| \le \lVert A \rVert$.
:::

::: lean prop:man-rho-norm
:::

La disuguaglianza può essere poco precisa, come per la matrice $\begin{bmatrix} 0 & 100 \\ 0 & 0 \end{bmatrix}$. Ma per ogni matrice esiste una norma che ci si avvicina.

::: lemma lem:man-norm-near-rho (Una norma vicina al raggio spettrale) {lean="none: the proof needs the Schur triangular form and a scaling by a diagonal matrix, and it is long"}
Sia $A$ una matrice complessa $n \times n$ e sia $\varepsilon > 0$. Esiste una norma su $\mathbb{C}^n$ la cui norma operatore soddisfa $\lVert A \rVert \le \rho(A) + \varepsilon$.
:::

::: proof
Per il @thm:spec-schur, $A = U T U^*$ con $U$ unitaria e $T$ triangolare superiore, e gli elementi diagonali di $T$ sono gli autovalori di $A$. Per $t > 0$ sia $D = \operatorname{diag}(1, t, \dots, t^{n-1})$. L'elemento $(i, j)$ di $D^{-1} T D$ è $t^{j-i} t_{ij}$. Quindi $D^{-1} T D$ ha la diagonale di $T$, e i suoi elementi sopra la diagonale tendono a 0 per $t \to 0$. Scegliamo $t$ abbastanza piccolo perché in ogni riga la somma dei loro moduli sia minore di $\varepsilon$. Allora $\lVert D^{-1} T D \rVert_\infty \le \rho(A) + \varepsilon$ per l'@eq:man-norm-formulas. Poniamo $S = U D$ e $\lVert x \rVert = \lVert S^{-1} x \rVert_\infty$, che è una norma. Poiché $S^{-1} A S = D^{-1} T D$,
$$ \lVert A x \rVert = \lVert D^{-1} T D \, S^{-1} x \rVert_\infty \le (\rho(A) + \varepsilon) \lVert x \rVert . $$
:::

## Formula di Gelfand

::: theorem thm:man-gelfand (Formula di Gelfand)
Sia $A$ una matrice complessa $n \times n$ e sia $\lVert \cdot \rVert$ una norma sulle matrici $n \times n$. Allora
$$ \rho(A) = \lim_{k \to \infty} \lVert A^k \rVert^{1/k} . $$ {#eq:man-gelfand}
Inoltre $A^k \to 0$ per $k \to \infty$ se e solo se $\rho(A) < 1$.
:::

::: proof
Sia $\varepsilon > 0$ e sia $\lVert \cdot \rVert_N$ la norma operatore del @lem:man-norm-near-rho. Due norme su matrici sono equivalenti, quindi $c \lVert B \rVert_N \le \lVert B \rVert \le C \lVert B \rVert_N$ per ogni $B$, con costanti $c, C > 0$. Gli autovalori di $A^k$ sono i $\lambda^k$, come si vede dalla forma triangolare $T^k$, quindi $\rho(A^k) = \rho(A)^k$. Per la @prop:man-rho-norm e la @prop:man-operator-norm-rules,
$$ c \, \rho(A)^k \le c \lVert A^k \rVert_N \le \lVert A^k \rVert \le C \lVert A \rVert_N^k \le C (\rho(A) + \varepsilon)^k . $$
Prendiamo la radice $k$-esima. Poiché $c^{1/k} \to 1$ e $C^{1/k} \to 1$, per $k$ grande si ottiene $\rho(A) - \varepsilon \le \lVert A^k \rVert^{1/k} \le \rho(A) + 2\varepsilon$. Questo dimostra l'@eq:man-gelfand.

Se $\rho(A) < 1$, scegliamo $\varepsilon$ con $\rho(A) + \varepsilon < 1$. Allora $\lVert A^k \rVert_N \le (\rho(A) + \varepsilon)^k \to 0$. Se $\rho(A) \ge 1$, sia $Ax = \lambda x$ con $|\lambda| \ge 1$ e $x \ne 0$. Allora $A^k x = \lambda^k x$ non tende a 0, quindi nemmeno $A^k$.
:::

::: lean thm:man-gelfand
:::

Il raggio spettrale dice che cosa succede alla fine, non all'inizio. La @fig:man-gelfand mostra una matrice triangolare con $\rho(A) = 0.9$ le cui potenze prima crescono fino a più di cinque volte $\lVert A \rVert_2$ e poi decrescono. Una crescita di questo tipo richiede una matrice che non sia normale. Per una matrice normale $\lVert A^k \rVert_2 = \rho(A)^k$ per ogni $k$, per l'@exr:man-normal-powers.

::: figure fig:man-gelfand {fig=a2-man-gelfand width=0.95}
Le potenze di $A = \begin{bmatrix} 0.9 & 2 \\ 0 & 0.8 \end{bmatrix}$, con $\rho(A) = 0.9$ e $\lVert A \rVert_2 = 2.31$. (a) $\lVert A^k \rVert_2$ cresce fino a 5.42 per $k = 6$ e poi decresce come $0.9^k$ (linea tratteggiata). (b) $\lVert A^k \rVert_2^{1/k}$ tende a $\rho(A)$ dall'alto, e lentamente: vale 1.04 per $k = 20$ e 0.934 per $k = 80$.
:::

## La serie di Neumann

Per un numero $a$ con $|a| < 1$ la serie geometrica dà $1/(1 - a) = 1 + a + a^2 + \cdots$. Lo stesso vale per le matrici.

::: proposition prop:man-neumann (Serie di Neumann)
Sia $\rho(A) < 1$. Allora $I - A$ è invertibile e
$$ (I - A)^{-1} = \sum_{k=0}^{\infty} A^k , $$ {#eq:man-neumann}
dove la serie converge elemento per elemento. Se $\lVert A \rVert < 1$ in una norma operatore, allora $\lVert (I - A)^{-1} \rVert \le 1 / (1 - \lVert A \rVert)$.
:::

::: proof
Sia $S_m = I + A + \dots + A^{m-1}$. Allora $(I - A) S_m = I - A^m$. Scegliamo $\varepsilon$ e $\lVert \cdot \rVert_N$ come nella dimostrazione del @thm:man-gelfand, con $q = \rho(A) + \varepsilon < 1$. Ogni elemento di una matrice $B$ ha modulo al massimo $C' \lVert B \rVert_N$ per una costante $C'$, quindi ogni elemento di $A^k$ ha modulo al massimo $C' q^k$. Per confronto con la serie geometrica, $S_m$ converge elemento per elemento a una matrice $S$. Poiché $A^m \to 0$, il limite di $(I - A) S_m = I - A^m$ è $(I - A) S = I$. Per la disuguaglianza, $\lVert S_m \rVert \le \sum_{k < m} \lVert A \rVert^k \le 1 / (1 - \lVert A \rVert)$, e la norma del limite soddisfa la stessa disuguaglianza.
:::

::: lean prop:man-neumann
:::

La serie spiega quando un'iterazione converge. Per risolvere $x = Bx + c$, un metodo parte da un qualsiasi $x_0$ e calcola $x_{k+1} = B x_k + c$. L'errore $e_k = x_k - x$ soddisfa $e_{k+1} = B e_k$, quindi $e_k = B^k e_0$. Per il @thm:man-gelfand il metodo converge da ogni punto di partenza se e solo se $\rho(B) < 1$, e allora $x = (I - B)^{-1} c = \sum_k B^k c$. L'@exr:man-iteration applica questo al metodo di Jacobi.

::: check chk:man-spectral-radius
1. Trova $\rho(A)$ per $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e per $\begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}$.
2. Vale $A^k \to 0$ per $A = \begin{bmatrix} 0.5 & 100 \\ 0 & 0.5 \end{bmatrix}$? Quanto vale $\lVert A \rVert_\infty$?
3. Somma la serie $\sum_k A^k$ per $A = \begin{bmatrix} 0 & 0.5 \\ 0.5 & 0 \end{bmatrix}$.
:::
