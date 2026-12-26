---
title: Applicazioni lineari limitate
source: content/N3-real-analysis/07-normed-spaces/05-nsp-operators.md
source_hash: "948b32d2"
translator: agent
reviewed_by: ""
---

Le applicazioni che rispettano la struttura di uno spazio vettoriale sono le applicazioni lineari. Un'applicazione $T \colon V \to W$ tra spazi vettoriali è un'applicazione [lineare]{.idx} quando $T(x + y) = Tx + Ty$ e $T(cx) = c \, Tx$ per ogni $x, y \in V$ e $c \in \mathbb{R}$. Allora $T0 = 0$. Su $\mathbb{R}^n$ le applicazioni lineari sono le matrici. Sugli spazi di funzioni sono lineari l'integrale, la derivata e la valutazione in un punto. Per un'applicazione lineare tra spazi normati, la continuità assume una forma semplice.

::: definition def:nsp-bounded-operator (Applicazione lineare limitata)
Siano $V$ e $W$ spazi normati. Un'applicazione lineare $T \colon V \to W$ è un'**applicazione lineare limitata** quando esiste una costante $M$ tale che
$$ \lVert Tx \rVert \le M \lVert x \rVert \quad \text{per ogni } x \in V . $$
:::

::: lean def:nsp-bounded-operator
:::

La parola «limitata» si riferisce alla palla unitaria. Un'applicazione lineare limitata manda la palla unitaria nella palla di raggio $M$, ma non è una funzione limitata su $V$ a meno che $T = 0$, poiché $\lVert T(cx) \rVert = |c| \, \lVert Tx \rVert$.

::: definition def:nsp-operator-norm (Norma operatore)
Siano $V$ e $W$ spazi normati. Le applicazioni lineari limitate $V \to W$ formano lo **spazio delle applicazioni lineari limitate** $L(V, W)$, e $L(V) = L(V, V)$. La **norma operatore** di $T \in L(V, W)$ è
$$ \lVert T \rVert = \sup \{ \lVert Tx \rVert : x \in V, \ \lVert x \rVert \le 1 \} . $$
:::

::: lean def:nsp-operator-norm
:::

Per $x \ne 0$ il vettore $x/\lVert x \rVert$ ha norma $1$, quindi $\lVert Tx \rVert \le \lVert T \rVert \, \lVert x \rVert$. Ciascuna costante $M$ della @def:nsp-bounded-operator è almeno $\lVert T \rVert$. Perciò $\lVert T \rVert$ è la più piccola di queste costanti.

::: theorem thm:nsp-bounded-continuous (Limitata equivale a continua)
Siano $V$ e $W$ spazi normati.

1. Per un'applicazione lineare $T \colon V \to W$ le seguenti condizioni sono equivalenti: $T$ è continua in $0$; $T$ è continua; $T$ è un'applicazione lipschitziana; $T$ è limitata.
2. Lo spazio $L(V, W)$ è uno spazio vettoriale, la norma operatore è una norma su di esso, e $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$ per $T \in L(U, V)$ e $S \in L(V, W)$.
3. Se $W$ è uno spazio di Banach, allora anche $L(V, W)$ lo è.
:::

::: proof
Per il punto 1, un'applicazione limitata $T$ soddisfa $\lVert Tx - Ty \rVert = \lVert T(x - y) \rVert \le M \lVert x - y \rVert$, quindi è un'applicazione lipschitziana. Un'applicazione lipschitziana è continua, e un'applicazione continua è continua in $0$. Sia $T$ continua in $0$. Esiste un $\delta > 0$ tale che $\lVert Tz \rVert < 1$ per $\lVert z \rVert < \delta$. Per $x \ne 0$ il vettore $z = \delta x/(2 \lVert x \rVert)$ ha norma $\delta/2$, quindi
$$ \lVert Tx \rVert = \frac{2 \lVert x \rVert}{\delta} \lVert Tz \rVert \le \frac{2}{\delta} \lVert x \rVert , $$
e $T$ è limitata con $M = 2/\delta$.

Per il punto 2, somma e multiplo di un'applicazione lineare sono lineari, e $\lVert (S + T)x \rVert \le \lVert Sx \rVert + \lVert Tx \rVert$ e $\lVert (cT)x \rVert = |c| \, \lVert Tx \rVert$. Prendiamo l'estremo superiore per $\lVert x \rVert \le 1$. Otteniamo $\lVert S + T \rVert \le \lVert S \rVert + \lVert T \rVert$ e $\lVert cT \rVert = |c| \, \lVert T \rVert$. Se $\lVert T \rVert = 0$, allora $Tx = 0$ per ogni $x$. Infine $\lVert STx \rVert \le \lVert S \rVert \, \lVert Tx \rVert \le \lVert S \rVert \, \lVert T \rVert \, \lVert x \rVert$.

Per il punto 3, sia $(T_n)$ una successione di Cauchy in $L(V, W)$. Per ogni $x$, $\lVert T_n x - T_m x \rVert \le \lVert T_n - T_m \rVert \, \lVert x \rVert$, quindi $(T_n x)$ è una successione di Cauchy in $W$ con limite $Tx$. L'applicazione $T$ è lineare, poiché $T_n(x + y) = T_n x + T_n y$ e $T_n(cx) = c T_n x$, e le operazioni sono continue per la @prop:nsp-operations. Sia $\varepsilon > 0$ e prendiamo $N$ tale che $\lVert T_n - T_m \rVert < \varepsilon$ per $m, n \ge N$. Per $\lVert x \rVert \le 1$ e $m, n \ge N$ ciò dà $\lVert T_n x - T_m x \rVert < \varepsilon$. Per $m \to \infty$ si ottiene $\lVert T_n x - Tx \rVert \le \varepsilon$. Perciò $T_n - T$ è limitata, $T = T_n - (T_n - T)$ è limitata, e $\lVert T_n - T \rVert \le \varepsilon$ per $n \ge N$.
:::

::: lean thm:nsp-bounded-continuous
:::

La dimostrazione del punto 3 è la stessa della @prop:nsp-uniformly-cauchy: la convergenza in $L(V, W)$ è convergenza uniforme sulla palla unitaria di $V$.

::: example ex:nsp-operators (Applicazioni lineari limitate)
1. Una matrice $A = (a_{ij})$ con $m$ righe e $n$ colonne definisce un'applicazione lineare $\mathbb{R}^n \to \mathbb{R}^m$. Con la norma $\lVert \cdot \rVert_\infty$ da entrambe le parti, $|(Ax)_i| \le \sum_j |a_{ij}| \, \lVert x \rVert_\infty$. Perciò $\lVert A \rVert$ è al più la massima somma di riga $\max_i \sum_j |a_{ij}|$. Per una riga $i$ con la somma massima, il vettore con $x_j = \pm 1$, con il segno di $a_{ij}$, dà l'uguaglianza, quindi $\lVert A \rVert$ è la massima somma di riga.
2. Sia $K$ uno spazio metrico compatto e $a \in K$. La valutazione $f \mapsto f(a)$ è un'applicazione lineare $C(K) \to \mathbb{R}$ con $|f(a)| \le \lVert f \rVert_\infty$, e la funzione costante $1$ dà l'uguaglianza. Perciò la sua norma è $1$.
3. L'integrale $f \mapsto \int_a^b f$ è un'applicazione lineare $C[a, b] \to \mathbb{R}$ di norma $b - a$, per la @prop:nsp-integral-limit e la funzione costante $1$.
4. Lo scorrimento a sinistra $(x_1, x_2, x_3, \dots) \mapsto (x_2, x_3, \dots)$ è un'applicazione lineare di norma $1$ su $\ell^1$, $\ell^2$ e $\ell^\infty$. Lo scorrimento a destra $(x_1, x_2, \dots) \mapsto (0, x_1, x_2, \dots)$ conserva la norma di ogni successione.
:::

## Operatori integrali

Sia $k$ una funzione continua sul quadrato $[a, b]^2$. Per $f \in C[a, b]$ poniamo
$$ (Tf)(x) = \int_a^b k(x, y) f(y) \, dy . $$
Il quadrato è compatto per il @thm:cpt-heine-borel, quindi $k$ è uniformemente continua per il @thm:mcont-heine-cantor. Sia $\varepsilon > 0$ e prendiamo $\delta$ tale che $|k(x, y) - k(x', y)| < \varepsilon$ per $|x - x'| < \delta$. Allora $|Tf(x) - Tf(x')| \le (b - a) \varepsilon \lVert f \rVert_\infty$, quindi $Tf$ è continua. L'applicazione $T \colon C[a, b] \to C[a, b]$ è lineare, e
$$ |Tf(x)| \le \int_a^b |k(x, y)| \, |f(y)| \, dy \le \Big( \int_a^b |k(x, y)| \, dy \Big) \lVert f \rVert_\infty . $$
Perciò $T$ è un'applicazione lineare limitata con $\lVert T \rVert \le \max_x \int_a^b |k(x, y)| \, dy$. L'@exr:nsp-integral-operator-norm mostra che questa stima è la norma. Per $k(x, y) = xy$ su $[0, 1]^2$ la stima è $\max_x x/2 = \tfrac12$, e $f = 1$ dà $Tf(x) = x/2$ con norma $\tfrac12$.

## La derivata non è limitata

La derivata $D f = f'$ è un'applicazione lineare da $C^1[0, \pi]$ a $C[0, \pi]$. La sua limitatezza dipende dalla norma di $C^1[0, \pi]$. Con la norma del sup, le funzioni $f_n(x) = \sin(nx)$ hanno $\lVert f_n \rVert_\infty = 1$ e $\lVert D f_n \rVert_\infty = n$, come nella @fig:nsp-unbounded-derivative. Nessuna costante $M$ soddisfa $\lVert f' \rVert_\infty \le M \lVert f \rVert_\infty$ per ogni $f$, quindi $D$ non è limitata e, per il @thm:nsp-bounded-continuous, non è continua. Infatti $\sin(nx)/n \to 0$, mentre le derivate $\cos(nx)$ non tendono a $0$.

::: figure fig:nsp-unbounded-derivative {fig=n3-nsp-unbounded-derivative width=0.75}
Le funzioni $\sin 2x$ e $\sin 6x$ su $[0, \pi]$ hanno norma del sup $1$. Le loro derivate hanno norma del sup $2$ e $6$, le pendenze dei trattini tangenti in $0$. Un'onda veloce di piccola altezza è vicina a $0$ nella norma del sup, ma la sua derivata no.
:::

Con la norma $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$, la stessa applicazione soddisfa $\lVert Df \rVert_\infty \le \lVert f \rVert_{C^1}$, quindi è limitata, con norma $1$. La scelta della norma sul dominio decide la questione. La @sec:nsp-finite-dim mostra che la questione non si pone in dimensione finita: lì ogni applicazione lineare è limitata.

## Serie di operatori

Sia $V$ uno spazio di Banach. Lo spazio $L(V) = L(V, V)$ è uno spazio di Banach per il @thm:nsp-bounded-continuous, e ha un prodotto, la composizione $ST$. Per il punto 2 del teorema, $\lVert T^k \rVert \le \lVert T \rVert^k$. Perciò il @thm:nsp-absolute-series dà somme di serie di operatori. Per ogni $T \in L(V)$,
$$ \sum_{k = 0}^\infty \Big\lVert \frac{T^k}{k!} \Big\rVert \le \sum_{k = 0}^\infty \frac{\lVert T \rVert^k}{k!} = e^{\lVert T \rVert} , $$
quindi la serie $\sum_k T^k/k!$ converge in $L(V)$. La sua somma è l'esponenziale $e^T$ di $T$. Per una matrice quadrata $A$, l'applicazione $t \mapsto e^{tA} x_0$ risolve l'equazione differenziale lineare $x' = Ax$ con $x(0) = x_0$, e N4 sviluppa questo argomento.

Allo stesso modo, la serie geometrica $\sum_k T^k$ converge in $L(V)$ quando $\lVert T \rVert < 1$. Il Capitolo 8 mostra che la sua somma è l'inversa di $I - T$, dove $I$ è l'applicazione identità, e la usa per risolvere equazioni integrali della forma
$$ f(x) - \lambda \int_a^b k(x, y) f(y) \, dy = g(x) . $$

::: check chk:nsp-operators
1. Trova la norma della matrice con righe $(1, -2)$ e $(3, 1)$, come applicazione di $\mathbb{R}^2$ con $\lVert \cdot \rVert_\infty$.
2. L'applicazione $f \mapsto f'(0)$ è limitata su $C^1[0, 1]$ con la norma del sup? Con $\lVert \cdot \rVert_{C^1}$?
3. Sia $T$ l'operatore integrale con $k(x, y) = xy$ su $[0, 1]^2$. Trova $T^k 1$ per $k \ge 1$. Dimostra che $\sum_k T^k$ converge in $L(C[0, 1])$.
:::
