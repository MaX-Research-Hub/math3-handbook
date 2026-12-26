---
title: Insiemi aperti
source: content/N3-real-analysis/02-open-closed/01-mtop-open-sets.md
source_hash: "591b2819"
translator: agent
reviewed_by: ""
---

In questo capitolo $(X, d)$ è uno spazio metrico e le palle sono le palle aperte $B(x, r) = \{ y \in X : d(x, y) < r \}$ della @def:ms-ball.

::: definition def:mtop-open-set (Insieme aperto)
Un insieme $U \subseteq X$ è un **insieme aperto** di $X$ quando per ogni $x \in U$ esiste un raggio $r > 0$ tale che $B(x, r) \subseteq U$. Diciamo allora anche che $U$ è **aperto** in $X$.
:::

::: lean def:mtop-open-set
:::

Il raggio può dipendere dal punto. In $\mathbb{R}$ l'intervallo $(0, 1)$ è aperto: per $x \in (0, 1)$ funziona il raggio $r = \min(x, 1 - x)$. L'intervallo $[0, 1)$ non è aperto, poiché ogni palla $(-r, r)$ centrata in $0$ contiene numeri negativi. L'espressione «per ogni $x \in U$» rende aperto anche l'insieme vuoto, poiché non ha punti da verificare.

::: proposition prop:mtop-ball-open (Le palle aperte sono aperte)
Per ogni $x \in X$ e $r > 0$, la palla $B(x, r)$ è un insieme aperto.
:::

::: proof
Sia $y \in B(x, r)$ e poniamo $s = r - d(x, y)$, che è positivo. Per $z \in B(y, s)$ la disuguaglianza triangolare dà
$$ d(x, z) \le d(x, y) + d(y, z) < d(x, y) + s = r , $$
quindi $z \in B(x, r)$. Così $B(y, s) \subseteq B(x, r)$ (@fig:mtop-ball-is-open).
:::

::: lean prop:mtop-ball-open
:::

::: figure fig:mtop-ball-is-open {fig=n3-mtop-ball-is-open width=0.5}
La palla $B(y, s)$ con $s = r - d(x, y)$ è contenuta nella palla $B(x, r)$. Un punto $z$ della palla piccola dista da $x$ meno di $d(x, y) + s = r$.
:::

La dimostrazione usa solo la disuguaglianza triangolare, quindi vale in ogni spazio metrico. La figura riguarda il piano, ma la dimostrazione non ha bisogno della figura.

## Unioni e intersezioni

::: theorem thm:mtop-open-set-algebra (Unioni e intersezioni di insiemi aperti)
1. L'insieme vuoto e $X$ sono aperti.
2. L'unione di qualsiasi famiglia di insiemi aperti è aperta.
3. L'intersezione di un numero finito di insiemi aperti è aperta.
:::

::: proof
Per il punto 1, l'insieme vuoto non ha punti e ogni palla di $X$ è contenuta in $X$. Per il punto 2, sia $x$ un elemento dell'unione di una famiglia di insiemi aperti $U_i$. Allora $x \in U_i$ per qualche $i$, e una palla $B(x, r)$ è contenuta in $U_i$, quindi è contenuta nell'unione. Per il punto 3, sia $x$ un elemento di $U_1 \cap \dots \cap U_n$. Per ogni $k$ esiste un $r_k > 0$ tale che $B(x, r_k) \subseteq U_k$. Il raggio $r = \min(r_1, \dots, r_n)$ è positivo e $B(x, r)$ è contenuta in ogni $U_k$.
:::

::: lean thm:mtop-open-set-algebra
:::

La parola «finito» è importante, poiché il minimo di infiniti raggi può essere 0. In $\mathbb{R}$ gli intervalli aperti $(-1/n, 1/n)$ hanno intersezione $\{0\}$, che non è aperto. Per il punto 2 ogni unione di palle aperte è aperta. Viceversa, ogni insieme aperto $U$ è un'unione di palle: per ogni $x \in U$ scegliamo una palla $B(x, r_x) \subseteq U$, e $U$ è l'unione di queste palle.

::: example ex:mtop-open-sets (Insiemi aperti in diverse metriche)
1. In $\mathbb{R}^2$ con $d_2$, il semipiano $\{ x \in \mathbb{R}^2 : x_1 > 0 \}$ è aperto: la palla centrata in $x$ di raggio $x_1$ vi è contenuta. Lo stesso vale con $d_1$ e $d_\infty$, poiché anche le loro palle di raggio $x_1$ centrate in $x$ sono contenute nel semipiano.
2. Nella metrica discreta, $B(x, 1) = \{x\}$. Quindi ogni insieme con un punto è aperto, e ogni insieme è aperto come unione dei suoi punti.
3. Nella distanza $3$-adica su $\mathbb{Z}$, i multipli di $3$ formano la palla $B(0, 1)$ dell'@ex:ms-ball-gallery. Quindi formano un insieme aperto. Allo stesso modo ogni classe $a + 3^k\mathbb{Z}$ è aperta.
4. In $\ell^\infty$ sia $U$ l'insieme delle successioni con $|x_k| < 1$ per ogni $k$. Ciascuna condizione singola $|x_k| < 1$ definisce un insieme aperto, ma $U$ non è aperto. La successione $x$ con $x_k = 1 - 1/k$ appartiene a $U$. Per ogni $r > 0$ la successione $y = x + \tfrac{r}{2} (1, 1, 1, \dots)$ appartiene a $B(x, r)$, e $y_k > 1$ per ogni $k$ abbastanza grande, quindi $y \notin U$. L'insieme $U$ è l'intersezione di infiniti insiemi aperti.
:::

::: check chk:mtop-open-sets
1. Dimostra che l'insieme $\{ (x_1, x_2) : x_1 x_2 > 0 \}$ è aperto nel piano e che $\{ (x_1, x_2) : x_1 x_2 \ge 0 \}$ non lo è.
2. L'insieme $\mathbb{Q}$ dei numeri razionali è aperto in $\mathbb{R}$? È aperto in $\mathbb{R}$ con la metrica discreta?
3. In $\ell^\infty$, dimostra che l'insieme delle successioni con $\sup_k |x_k| < 1$ è aperto.
:::
