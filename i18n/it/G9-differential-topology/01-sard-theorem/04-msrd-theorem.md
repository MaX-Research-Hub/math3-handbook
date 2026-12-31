---
title: Il teorema
source: content/G9-differential-topology/01-sard-theorem/04-msrd-theorem.md
source_hash: "1ced40a2"
translator: agent
reviewed_by: ""
---

::: theorem thm:msrd-morse-sard (Teorema di Morse-Sard) {lean="none: Mathlib has the theorem for equal dimensions only (MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero)"}
Siano $M$ e $N$ varietà lisce di dimensioni $m$ ed $n$. Sia $f \colon M \to N$ un'applicazione di classe $C^k$ con $k \geq \max(m - n + 1, 1)$ intero. Allora l'insieme dei valori critici di $f$ ha misura nulla in $N$.
:::

Questo è il **teorema di Morse-Sard**. A. P. Morse lo dimostrò per le funzioni e Sard per il caso generale in $n$ dimensioni [@morse1939; @sard1942]. Per dimensioni piccole il teorema richiede queste classi.

| $m$ | $n = 1$ | $n = 2$ | $n = 3$ |
| --- | --- | --- | --- |
| $1$ | $C^1$ | $C^1$ | $C^1$ |
| $2$ | $C^2$ | $C^1$ | $C^1$ |
| $3$ | $C^3$ | $C^2$ | $C^1$ |
| $4$ | $C^4$ | $C^3$ | $C^2$ |

Il rango di $df_p$ in un punto critico può essere qualsiasi numero $r < n$ con $r \leq m$. Cominciamo dal caso $r = 0$ e riduciamo gli altri ranghi a questo.

## Punti di rango zero

::: proposition prop:msrd-rank-zero (Punti in cui il differenziale è nullo) {lean="none: Mathlib has no theorem of Morse and Sard for different dimensions"}
Siano $m \geq n \geq 1$ e $k \geq m - n + 1$. Sia $U \subseteq \mathbb{R}^m$ un insieme aperto, $f \colon U \to \mathbb{R}^n$ di classe $C^k$, e sia $A$ l'insieme dei punti $p \in U$ con $Df(p) = 0$. Allora $f(A)$ ha misura nulla.
:::

::: proof
Le derivate parziali $\partial_j f^i$ sono di classe $C^{k-1}$ e si annullano su $A$. Applica il @lem:msrd-flat a $A$ e al numero $k - 1 \geq 0$. L'insieme numerabile $A_0$ ha immagine numerabile. Sia $A_i$ un altro pezzo con il suo embedding $C^1$ $\psi \colon B \to U$ di una palla di dimensione $d \leq m$. Sia $\varepsilon > 0$. Per il numero finito di funzioni $\partial_j f^i$ esiste un $\delta > 0$ come nell'@eq:msrd-flat. Siano $x, y \in B$ con $\psi(y) \in A_i$ e $|x - y| < \delta$. Integra lungo il segmento da $y$ a $x$ come nell'@eq:msrd-flat-integral, per ogni componente di $f$. Si ottiene
$$ |f(\psi(x)) - f(\psi(y))| \leq c \, \varepsilon |x - y|^k , $$ {#eq:msrd-rank-zero}
con una costante $c$ che dipende solo da $m$, $n$ e $\psi$. Quindi l'applicazione $f \circ \psi$ sull'insieme limitato $E = \psi^{-1}(A_i) \subseteq \mathbb{R}^d$ soddisfa l'ipotesi del @lem:msrd-cubes con esponente $k$. Vale
$$ kn - m \geq (m - n + 1)n - m = (m - n)(n - 1) \geq 0 . $$ {#eq:msrd-order}
Quindi $kn \geq m \geq d$, e $f(A_i) = (f \circ \psi)(E)$ ha misura nulla. I pezzi sono numerabili.
:::

Per $n = 1$ l'insieme $A$ contiene tutti i punti critici, e il teorema è dimostrato per le funzioni.

## Punti di rango superiore

::: proof
Dimostrazione del @thm:msrd-morse-sard. In un punto di rango $r$ scegli $r$ componenti di $f$ come coordinate e fissale. Su ogni fetta il rango è allora $0$, e si applica la @prop:msrd-rank-zero.

Se $M$ è vuoto oppure $n = 0$, non ci sono punti critici. Se $m < n$, allora $f(M)$ ha misura nulla, come abbiamo visto nella @sec:msrd-small-sets. Quindi supponi $m \geq n \geq 1$. Una quantità numerabile di carte di $M$ le cui immagini con $f$ stanno in carte di $N$ ricopre $M$. Possiamo quindi supporre che $M = U$ sia aperto in $\mathbb{R}^m$ e $N = \mathbb{R}^n$.

Per $0 \leq r < n$ sia $S_r$ l'insieme dei punti di $U$ in cui $Df$ ha rango esattamente $r$. I punti critici sono l'unione di questi insiemi. L'insieme $f(S_0)$ ha misura nulla per la @prop:msrd-rank-zero. Sia $1 \leq r < n$ e $p \in S_r$. Dopo permutazioni delle coordinate in $\mathbb{R}^m$ e in $\mathbb{R}^n$, la matrice $(\partial_j f^i(p))$ con $1 \leq i, j \leq r$ è invertibile. L'applicazione
$$ \eta(x) = \bigl( f^1(x), \dots, f^r(x), x^{r+1}, \dots, x^m \bigr) $$
è di classe $C^k$ e ha derivata invertibile in $p$. Quindi manda un intorno $V$ di $p$ biiettivamente su un aperto $V'$, e la sua inversa è di classe $C^k$ (@thm:inverse-function, @rem:inv-ck). Scrivi un punto di $V'$ come $(u, v)$ con $u \in \mathbb{R}^r$ e $v \in \mathbb{R}^{m-r}$. Allora
$$ f \circ \eta^{-1}(u, v) = \bigl( u, g(u, v) \bigr) , \qquad D(f \circ \eta^{-1}) = \begin{pmatrix} 1 & 0 \\ \ast & D_v g \end{pmatrix} , $$ {#eq:msrd-normal-form}
dove $g \colon V' \to \mathbb{R}^{n-r}$ è di classe $C^k$. Il rango di questa matrice è $r$ più il rango di $D_v g$. Quindi l'insieme $T = \eta(S_r \cap V)$ è dato dall'equazione $D_v g = 0$. È chiuso in $V'$.

Quindi $T$ è un'unione numerabile di compatti, e lo è anche $f(S_r \cap V) = (f \circ \eta^{-1})(T)$. Fissa $u \in \mathbb{R}^r$. La fetta di $f(S_r \cap V)$ in $u$ è l'insieme dei valori $g(u, v)$ con $(u, v) \in T$. Questi sono valori dell'applicazione $g(u, \cdot)$ in punti dove la sua derivata è $0$. Questa applicazione va da un aperto di $\mathbb{R}^{m-r}$ a $\mathbb{R}^{n-r}$, e
$$ k \geq m - n + 1 = (m - r) - (n - r) + 1 , \qquad m - r \geq n - r \geq 1 . $$
Per la @prop:msrd-rank-zero la fetta ha misura nulla. Per il @lem:msrd-slices l'insieme $f(S_r \cap V)$ ha misura nulla. Una quantità numerabile di intorni $V$ ricopre $S_r$, quindi $f(S_r)$ ha misura nulla.
:::

::: example ex:msrd-cusp (Una cuspide nel piano)
Sia $f(x, y) = (x, \, y^3 - 3xy)$. Ha la forma @eq:msrd-normal-form con $u = x$ e $g(x, y) = y^3 - 3xy$. La derivata $\partial_y g = 3y^2 - 3x$ è $0$ sulla parabola $x = y^2$. Quindi i punti critici formano una curva liscia, e i valori critici sono i punti
$$ f(y^2, y) = (y^2, \, -2y^3) . $$
Questi formano una curva con una cuspide nell'origine (@fig:msrd-cusp). Un punto $(a, b)$ ha tante controimmagini quante sono le radici reali dell'equazione $y^3 - 3ay = b$: tre se $b^2 < 4a^3$, e una se $b^2 > 4a^3$. Per $b^2 = 4a^3$ ce ne sono due, ma solo una nell'origine.
:::

::: figure fig:msrd-cusp {fig=g9-msrd-cusp width=0.95}
L'applicazione $(x, y) \mapsto (x, y^3 - 3xy)$. (a) La parabola dei punti critici nel piano degli $(x, y)$. (b) I valori critici. Un punto interno alla cuspide ha tre controimmagini, e un punto esterno ne ha una. I numeri contano le controimmagini.
:::

Per $n \geq 1$ il teorema garantisce molti valori regolari, ma un valore regolare può non avere controimmagini.

::: check chk:msrd-theorem
1. Quante derivate richiede il teorema per il determinante $\mathbb{R}^{3 \times 3} \to \mathbb{R}$, e per un'applicazione da $\mathbb{R}^9$ a $\mathbb{R}^8$?
2. In quale passaggio della dimostrazione si usa che $T$ è un'unione numerabile di compatti?
3. Calcola il rango di $df$ per l'applicazione dell'@ex:msrd-cusp nell'origine. Qual è il rango negli altri punti critici?
4. Sia $f \colon \mathbb{R}^3 \to \mathbb{R}^2$ di classe $C^2$. Quale esponente $k - 1$ entra nel @lem:msrd-flat per i punti di rango $0$, e quanto vale $kn - m$?
:::
