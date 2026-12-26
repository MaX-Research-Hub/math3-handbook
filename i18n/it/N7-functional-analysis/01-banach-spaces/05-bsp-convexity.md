---
title: La forma della palla unitaria
source: content/N7-functional-analysis/01-banach-spaces/05-bsp-convexity.md
source_hash: "c189bdd3"
translator: agent
reviewed_by: ""
---

Prendi $x = (1, 0)$ e $y = (0, 1)$ nel piano. Con la norma $\lVert \cdot \rVert_1$ entrambi sono vettori unitari, e anche il loro punto medio $m = (\frac12, \frac12)$ lo è. Con la norma $\lVert \cdot \rVert_2$ il punto medio ha norma $\frac12 \sqrt2 \approx 0.707$, ben dentro la palla. La @fig:bsp-convexity mostra i due casi. Un pezzo piatto della sfera unitaria lascia i punti medi sulla sfera, e questa sezione mostra che rovina anche l'unicità dei punti più vicini.

::: figure fig:bsp-convexity {fig=n7-bsp-convexity width=0.7}
Le sfere unitarie di $\lVert \cdot \rVert_1$ e $\lVert \cdot \rVert_2$ nel piano, con $x = (1, 0)$, $y = (0, 1)$ e il loro punto medio $m = \frac12 (x + y)$. In $\ell^1$ il segmento da $x$ a $y$ sta sulla sfera. In $\ell^2$ il punto medio sta dentro la palla.
:::

::: definition def:bsp-uniformly-convex (Spazi strettamente e uniformemente convessi)
Sia $X$ uno spazio normato.

1. $X$ è uno **spazio strettamente convesso** se $\lVert x \rVert = \lVert y \rVert = 1$ e $x \ne y$ implicano $\lVert \frac12 (x + y) \rVert < 1$.
2. $X$ è **uniformemente convesso** se per ogni $\varepsilon \in (0, 2]$ esiste $\delta > 0$ tale che $\lVert x \rVert \le 1$, $\lVert y \rVert \le 1$ e $\lVert x - y \rVert \ge \varepsilon$ implicano $\lVert \frac12 (x + y) \rVert \le 1 - \delta$.
:::

::: lean def:bsp-uniformly-convex
:::

Uno spazio uniformemente convesso è strettamente convesso: per vettori unitari $x \ne y$, prendi $\varepsilon = \lVert x - y \rVert$.

::: proposition prop:bsp-not-strictly-convex (Sfere unitarie piatte)
Gli spazi $\ell^1$, $\ell^\infty$, $c_0$, $C[0, 1]$ e $L^1[0, 1]$ non sono strettamente convessi.
:::

::: proof
In ogni spazio diamo vettori unitari $x \ne y$ con $\lVert \frac12 (x + y) \rVert = 1$. In $\ell^1$, prendi $e_1$ e $e_2$. In $\ell^\infty$ e $c_0$, prendi $e_1 + e_2$ e $e_1 - e_2$, con punto medio $e_1$. In $C[0, 1]$, prendi la costante $1$ e la funzione $t \mapsto t$, con punto medio $t \mapsto \frac12 (1 + t)$, il cui valore massimo è $1$ in $t = 1$. In $L^1[0, 1]$, prendi $2 \cdot \mathbf{1}_{[0, 1/2]}$ e $2 \cdot \mathbf{1}_{[1/2, 1]}$, con punto medio $1$.
:::

::: lean prop:bsp-not-strictly-convex
:::

::: example ex:bsp-l2-uniformly-convex (Spazi di Hilbert)
La norma di $L^2(\mu)$ soddisfa la legge del parallelogramma $\lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2$. Per $\lVert x \rVert, \lVert y \rVert \le 1$ e $\lVert x - y \rVert \ge \varepsilon$ se ne ricava
$$ \Big\lVert \frac{x + y}{2} \Big\rVert^2 \le 1 - \frac{\varepsilon^2}{4} , \qquad \delta = 1 - \sqrt{1 - \varepsilon^2/4} . $$
Quindi $L^2(\mu)$, e con esso $\ell^2$, è uniformemente convesso. Lo stesso vale in ogni spazio con un prodotto scalare (Capitolo 2).
:::

## Disuguaglianze di Clarkson

Per $p \ne 2$ la legge del parallelogramma non vale, ma Clarkson trovò due disuguaglianze che ne prendono il posto.

::: proposition prop:bsp-clarkson (Clarkson)
Per $1 < p < \infty$ e per ogni misura $\mu$, lo spazio $L^p(\mu)$ è uniformemente convesso. In particolare $\ell^p$ è uniformemente convesso.
:::

::: proof
Siano $\lVert f \rVert_p, \lVert g \rVert_p \le 1$ e $\lVert f - g \rVert_p \ge \varepsilon$. Per $p \ge 2$, la parte 2 dell'@exr:lsp-clarkson dà
$$ \Big\lVert \frac{f + g}{2} \Big\rVert_p^p + \Big\lVert \frac{f - g}{2} \Big\rVert_p^p \le \frac12 \big( \lVert f \rVert_p^p + \lVert g \rVert_p^p \big) \le 1 . $$
Quindi $\lVert \frac12 (f + g) \rVert_p^p \le 1 - (\varepsilon/2)^p$, e va bene $\delta = 1 - (1 - (\varepsilon/2)^p)^{1/p}$. Per $1 < p < 2$ enunciamo la seconda disuguaglianza di Clarkson senza dimostrazione [@clarkson1936]. Con $q = p/(p - 1)$ si scrive
$$ \Big\lVert \frac{f + g}{2} \Big\rVert_p^q + \Big\lVert \frac{f - g}{2} \Big\rVert_p^q \le \Big( \frac12 \lVert f \rVert_p^p + \frac12 \lVert g \rVert_p^p \Big)^{q - 1} , $$
e gli stessi passaggi danno $\delta = 1 - (1 - (\varepsilon/2)^q)^{1/q}$.
:::

::: lean prop:bsp-clarkson
:::

::: example ex:bsp-delta-numbers (Il numero $\delta$ per $\varepsilon = 1$)
Prendi $\varepsilon = 1$. In $L^2(\mu)$, l'@ex:bsp-l2-uniformly-convex dà $\delta = 1 - \sqrt3/2 \approx 0.134$. In $L^4(\mu)$ la dimostrazione qui sopra dà $\delta = 1 - (15/16)^{1/4} \approx 0.0160$, che è più piccolo ma sempre positivo. I vettori unitari $e_1$ e $e_2$ di $\ell^4$ hanno $\lVert e_1 - e_2 \rVert_4 = 2^{1/4} \ge 1$ e $\lVert \frac12 (e_1 + e_2) \rVert_4 = 2^{-3/4} \approx 0.595$, ben sotto $1 - \delta$. In $\ell^1$ nessun $\delta > 0$ va bene. I vettori unitari $x = e_1$ e $y = \frac12 (e_1 + e_2)$ hanno $\lVert x - y \rVert_1 = 1$, e il loro punto medio $(\frac34, \frac14, 0, \ldots)$ ha norma $1$.
:::

## Punti più vicini

::: theorem thm:bsp-nearest-point (Punti più vicini)
Sia $X$ uno spazio di Banach uniformemente convesso, sia $C$ un sottoinsieme non vuoto, chiuso e convesso, e sia $x \in X$. Esiste uno e un solo $c \in C$ con $\lVert x - c \rVert = \inf_{z \in C} \lVert x - z \rVert$.
:::

::: proof
Sostituisci $C$ con $C - x$; allora $x = 0$. Sia $d = \inf_{z \in C} \lVert z \rVert$. Se $d = 0$, allora $0$ è limite di punti di $C$, quindi $0 \in C$, e $0$ è l'unico punto di norma $0$. Sia $d > 0$, e prendi $c_n \in C$ con $\lVert c_n \rVert \to d$.

1. La successione $(c_n)$ è una successione di Cauchy. Sia $0 < \varepsilon \le 2$, e sia $\delta$ il numero che corrisponde a $\varepsilon/(d + 1)$ nella @def:bsp-uniformly-convex. Prendi $N$ tale che $\lVert c_n \rVert < \min(d + 1, d/(1 - \delta))$ per $n \ge N$. Siano $m, n \ge N$ e $r = \max(\lVert c_m \rVert, \lVert c_n \rVert)$. Supponi $\lVert c_m - c_n \rVert \ge \varepsilon$. Allora $c_m/r$ e $c_n/r$ stanno nella palla unitaria a distanza almeno $\varepsilon/r \ge \varepsilon/(d + 1)$. Quindi $\lVert \frac12 (c_m + c_n) \rVert \le r (1 - \delta) < d$. Ma $\frac12 (c_m + c_n) \in C$, poiché $C$ è convesso, e la sua norma è almeno $d$. Quindi $\lVert c_m - c_n \rVert < \varepsilon$.
2. $X$ è completo e $C$ è chiuso, quindi $c_n \to c \in C$, e $\lVert c \rVert = d$.
3. Se anche $c' \in C$ avesse $\lVert c' \rVert = d$ e $c' \ne c$, allora la convessità stretta applicata a $c/d$ e $c'/d$ darebbe $\lVert \frac12 (c + c') \rVert < d$, con $\frac12 (c + c') \in C$. È impossibile, quindi $c$ è unico.
:::

::: lean thm:bsp-nearest-point
:::

Per uno spazio di Hilbert $X$ è la parte 1 del @thm:lsp-projection. Senza convessità uniforme il teorema non vale. Nel piano con $\lVert \cdot \rVert_1$, ogni punto $(t, t)$ con $0 \le t \le 1$ dista $1$ da $(1, 0)$, e nessun punto della retta per $(1, 1)$ gli è più vicino (@exr:bsp-l1-nearest). In $c_0$ può mancare anche l'esistenza.

::: example ex:bsp-no-nearest (Nessun punto più vicino in $c_0$)
In $c_0$ sia $\varphi(x) = \sum_{k \ge 1} 2^{-k} x_k$ e $C = \{ x \in c_0 : \varphi(x) = 1 \}$. Poiché $|\varphi(x)| \le \lVert x \rVert_\infty$, $\varphi$ è limitato e $C$ è chiuso e convesso. Ogni $x \in C$ soddisfa $\lVert x \rVert_\infty > 1$. Infatti $1 = \varphi(x) \le \sum_k 2^{-k} |x_k| \le \lVert x \rVert_\infty$, e l'uguaglianza nel secondo passaggio richiede $|x_k| = \lVert x \rVert_\infty$ per ogni $k$. Non può succedere, poiché $x \ne 0$ e $x_k \to 0$. Tuttavia il punto $x^{(n)}$ con i primi $n$ termini uguali a $t_n = 1/(1 - 2^{-n})$ e i restanti uguali a $0$ appartiene a $C$, e $\lVert x^{(n)} \rVert_\infty = t_n \to 1$. Quindi la distanza da $0$ a $C$ è $1$, e nessun punto di $C$ la realizza.
:::

::: check chk:bsp-convexity
1. Per $x = (1, 0)$ e $y = (0, 1)$ nel piano, calcola $\lVert \frac34 x + \frac14 y \rVert_4$, e confrontalo con $\lVert \frac34 x + \frac14 y \rVert_1$.
2. Trova $\delta$ per $\varepsilon = \frac12$ in $\ell^2$ e in $\ell^4$.
3. Quale passaggio della dimostrazione del @thm:bsp-nearest-point usa che $C$ è convesso?
:::
