---
title: Esercizi
source: content/C8-classical-mechanics/03-variational-principles/exercises.md
source_hash: "e71d4420"
translator: agent
reviewed_by: ""
---

::: exercise exr:varp-lines {level=1}
La lunghezza di un grafico $y(x)$, $a \le x \le b$, è $\int_a^b \sqrt{1 + y'^2} \, dx$. Scrivi la sua equazione di Euleroo-Lagrange e dimostra che le soluzioni $C^2$ sono le funzioni $y = mx + c$.
:::

::: exercise exr:varp-oscillator-equation {level=1}
Scrivi l'equazione di Euleroo-Lagrange di $L = \frac12 v^2 - \frac12 x^2$ e il suo primo integrale @eq:varp-beltrami. Per quali $T > 0$ esiste una curva stazionaria con $x(0) = 0$ e $x(T) = 1$, e quante ce ne sono?
:::

::: exercise exr:varp-beltrami {level=1}
Dimostra la @prop:varp-beltrami. Prima dimostra l'identità @eq:varp-beltrami-identity.
:::

::: exercise exr:varp-total-derivative {level=1}
Sia $F(q, t)$ di classe $C^2$ su $\mathbb{R}^n \times \mathbb{R}$, e sia $\tilde{L} = L + \sum_i \frac{\partial F}{\partial q^i} v^i + \frac{\partial F}{\partial t}$. Dimostra che $L$ e $\tilde{L}$ hanno le stesse curve stazionarie. Non calcolare l'equazione di Euleroo-Lagrange.
:::

::: exercise exr:varp-catenary {level=2}
Ricava @eq:varp-catenary dall'equazione di Euleroo-Lagrange di $L = y\sqrt{1 + y'^2}$ con $y > 0$. Dimostra che ogni soluzione è un arco di catenaria $y = c\cosh((x - x_0)/c)$ con $c > 0$.
:::

::: exercise exr:varp-half-circles {level=2}
Trova tutte le curve stazionarie $y(x) > 0$ di $\int \sqrt{1 + y'^2}\,/y \, dx$. Dimostra che sono archi di circonferenza con centro sull'asse $x$.
:::

::: exercise exr:varp-fundamental {level=2}
Dimostra il @lem:varp-fundamental. Parti da $f^i(t_0) \ne 0$ per qualche $i$ e qualche $t_0$ con $a < t_0 < b$, e usa la funzione a gobba dell'@eq:pou-bump-rn.
:::

::: exercise exr:varp-great-circles {level=2}
Una curva sulla sfera unitaria è data dalla longitudine $\varphi(\theta)$ come funzione della colatitudine $\theta \in (0, \pi)$. La sua lunghezza è $\int \sqrt{1 + \sin^2\theta \, \varphi'^2} \, d\theta$. Dimostra che le curve stazionarie stanno su piani passanti per il centro.
:::

::: exercise exr:varp-tautochrone {level=2 source=huygens1673}
Una perlina parte da ferma dal punto di parametro $\theta_0 \in [0, \pi)$ della cicloide $x = r(\theta - \sin\theta)$, $y = r(1 - \cos\theta)$. Dimostra che raggiunge il punto più basso $\theta = \pi$ dopo il tempo $\pi\sqrt{r/g}$, per ogni $\theta_0$. Sostituisci $w = \cos(\theta/2)$.
:::

::: exercise exr:varp-snell {level=2}
Dimostra la @prop:varp-snell. Dimostra che il tempo $T(x)$ è strettamente convesso, e considera i segni di $T'(0)$ e $T'(d)$.
:::

::: exercise exr:varp-short-minimum {level=3}
Dimostra la @prop:varp-short-minimum. Per $k \ge 1$ sia $b_k = \frac2T\int_0^T h\sin\frac{k\pi t}{T} \, dt$.

1. Esprimi i coefficienti dei coseni di $h'$ in termini dei $b_k$, e usa la disuguaglianza di Bessel (@prop:cip-bessel) per $h'$.
2. Dimostra che $\int_0^T h^2 \, dt = \frac T2\sum_k b_k^2$ con il @cor:sw-trigonometric. Estendi $h$ a una funzione dispari di periodo $2T$.
3. Confronta le due somme, e tratta i tre casi.
:::

::: exercise exr:varp-hamilton-principle {level=3}
Dimostra il @thm:varp-hamilton-principle. Spezza $[a, b]$ in $a = t_0 < t_1 < \dots < t_k = b$ in modo che $\gamma$ mandi ogni $[t_{i-1}, t_i]$ in un dominio di carta. Dimostra che i termini di frontiera in $t_1, \dots, t_{k-1}$ si cancellano, benché le carte siano diverse.
:::

::: exercise exr:varp-jacobi-metric {level=3}
Dimostra il @thm:varp-jacobi-metric. Per una variazione $\gamma_s$ poni $A = \sqrt{2(E - U(\gamma_s))}$ e $B = \lvert\gamma_s'\rvert_g$. Confronta $\partial_s(AB)$ con $\partial_s\big(\frac12(A^2 + B^2)\big)$ in $s = 0$.
:::

::: exercise exr:varp-isoperimetric-circle {level=3}
Sia $(x, y)$ una curva chiusa regolare $C^2$ di lunghezza $\ell$ nel piano che inizia e finisce in $P$. La sua area orientata è $A = \oint y \, dx$, positiva per una curva semplice percorsa in senso orario (@prop:area-line-integral).

1. Supponi la curva stazionaria per $A$ tra le curve chiuse per $P$ di lunghezza $\ell$. Dimostra con la @prop:varp-isoperimetric che è una circonferenza, percorsa una o più volte.
2. Dimostra che $\ell^2 \ge 4\pi A$, con uguaglianza esattamente per una circonferenza percorsa una volta in senso orario. Spezza la curva in due metà di lunghezza $\ell/2$, e usa la @prop:varp-semicircle per ognuna.
:::

::: exercise exr:varp-bernoulli {level=4 source=bernoulli1696}
Johann Bernoulli pose il problema della brachistocrona nel 1696. Nel 1697 pubblicò la sua soluzione mediante la rifrazione della luce [@bernoulli1697], e la costruzione di Newton apparve senza nome [@newton1697].

1. Un mezzo ha strati orizzontali sottili, e nello strato alla profondità $y$ la luce ha velocità $\sqrt{2gy}$. Dimostra che lungo un raggio $\sin\alpha/\sqrt y$ è lo stesso in tutti gli strati, dove $\alpha$ è l'angolo con la verticale. Per un raggio liscio $y(x)$ nel limite di strati sottili, concludi $y(1 + y'^2) = 2r$ con una costante $r$.
2. Sostituisci $y = r(1 - \cos\theta)$, e trova che il raggio dall'origine è una cicloide.
3. Newton disegna un arco di qualsiasi cicloide da $A$ sulla linea orizzontale per $A$. La retta $AB$ incontra questo arco in $Q$. Poi riscala l'arco da $A$ con il fattore $AB/AQ$. Dimostra che questo dà la brachistocrona fino a $B$.
4. Quale parte della @prop:varp-brachistochrone l'argomento ottico non dimostra?
:::

::: exercise exr:varp-euler {level=4 source=euler1744b}
Nella seconda appendice del suo libro Euleroo prende un corpo nel piano la cui velocità $v$ dipende solo dalla posizione, e rende minimo $\int v \, ds$ [@euler1744b, Additamentum II]. Una massa unitaria si muove in un campo centrale con $v(r) = \sqrt{2(E - U(r))} > 0$.

1. Scrivi l'integrale per un'orbita $r(\theta)$. Dimostra con la @prop:varp-beltrami che $v\,r^2/\sqrt{r^2 + r'^2}$ è costante sulle curve stazionarie.
2. Sia $P$ la distanza dal centro alla tangente dell'orbita. Dimostra che $vP$ è costante. Questo è il risultato di Euleroo per una forza centrale. Confrontalo con la legge delle aree.
3. Per $U = -1/r$ e un'orbita sulla quale $r' = 0$ solo in punti isolati, trova le orbite della parte 1 con $u = 1/r$.
4. Euleroo dice che il principio non vale in un mezzo che oppone resistenza. Quale ipotesi non è soddisfatta? Usa la resistenza $-kv$ lungo il percorso.
:::

::: exercise exr:varp-compute {level=2 compute=true}
Prendi il pendolo $q'' = -\sin q$ con $q(0) = 0$ e $q(2) = 1$.

1. Trova un punto stazionario dell'azione discreta con `DiscretePath` per $n = 20$ e $n = 200$. Dai $q(1)$ e la velocità iniziale $v_h = (q_1 - q_0)/h + \frac h2\sin q_0$.
2. Trova la velocità iniziale del moto con il metodo del tiro (@prop:bvp-shooting) con `Shoot`, e confronta.
3. Dimostra che il moto è l'unica curva con azione minima tra questi estremi.
:::

::: exercise exr:varp-lean-stationary {level=2 lean=true}
Dimostra in Lean che un minimo di un funzionale è stazionario. Qui `S` è una funzione su uno spazio vettoriale reale di curve, e `h` è una direzione. Mathlib ha `IsLocalMin.hasDerivAt_eq_zero`.

```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E]
    (S : E → ℝ) (q h : E) (d : ℝ)
    (hmin : IsLocalMin (fun s : ℝ => S (q + s • h)) 0)
    (hd : HasDerivAt (fun s : ℝ => S (q + s • h)) d 0) :
    d = 0 := by
  sorry
```
:::
