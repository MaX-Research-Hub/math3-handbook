---
title: Sottospazi, quozienti e duali
source: content/N7-functional-analysis/06-lp-duals-reflexivity/06-refl-properties.md
source_hash: "528b0d6e"
translator: agent
reviewed_by: ""
---

Da spazi riflessivi già noti se ne ottengono di nuovi. Questa sezione mostra che la riflessività si trasmette ai sottospazi chiusi, agli spazi isomorfi, ai duali e ai quozienti. Nella direzione opposta, uno spazio che contiene una copia di $c_0$ o di $\ell^1$ non è riflessivo.

::: theorem thm:refl-subspace (Sottospazi chiusi)
Sia $X$ uno spazio riflessivo e sia $M$ un sottospazio chiuso di $X$. Allora $M$ è riflessivo.
:::

::: lean thm:refl-subspace
:::

L'@exr:refl-subspace dimostra il teorema usando il @thm:hahn-norming.

## Spazi isomorfi

::: proposition prop:refl-isomorphic (Spazi isomorfi)
Sia $X$ uno spazio riflessivo e sia $T \colon X \to Y$ un isomorfismo di spazi normati (@def:bsp-isomorphism). Allora $Y$ è riflessivo.
:::

::: proof
Siano $J_X$ e $J_Y$ le immersioni canoniche e sia $\Psi \in Y^{**}$. Per $f \in X^*$ il funzionale $f \circ T^{-1}$ è limitato su $Y$. Dunque $\Phi(f) = \Psi(f \circ T^{-1})$ definisce un $\Phi \in X^{**}$, e $\Phi = J_X x$ per un $x \in X$. Per $g \in Y^*$ si ottiene
$$ \Psi(g) = \Psi \big( (g \circ T) \circ T^{-1} \big) = \Phi(g \circ T) = g(T x) . $$
Quindi $\Psi = J_Y (T x)$.
:::

::: lean prop:refl-isomorphic
:::

La riflessività non dipende quindi dalla scelta di una norma equivalente. Gli spazi $c_0$ e $\ell^1$ non sono isomorfi a nessuno spazio riflessivo, e nessuna norma equivalente li rende riflessivi. L'@exr:refl-strict-not-enough dà a $c_0$ una norma equivalente strettamente convessa. Lo spazio resta non riflessivo, quindi nel teorema di Milman-Pettis serve proprio la convessità uniforme.

Con il @thm:refl-subspace, uno spazio di Banach che contiene un sottospazio chiuso isomorfo a $c_0$ o a $\ell^1$ non è riflessivo. Per esempio, sia $v_k$ la funzione continua su $[0, 1]$ che vale $1$ nel punto medio di $[\frac1{k+1}, \frac1k]$, vale $0$ fuori da questo intervallo ed è lineare nelle sue due metà. L'applicazione $x \mapsto \sum_k x_k v_k$ conserva la norma da $c_0$ a $C[0, 1]$, poiché i supporti delle $v_k$ si incontrano solo agli estremi, dove ciascuna $v_k$ vale $0$. Dunque $C[0, 1]$ contiene una copia isometrica di $c_0$, e questo dimostra di nuovo che $C[0, 1]$ non è riflessivo.

## Funzioni con derivata in $L^p$

I due risultati precedenti danno spazi riflessivi che non sono spazi $L^p$. Nell'esempio seguente, l'@eq:refl-sobolev-iso controlla insieme la norma di una funzione e quella della sua derivata.

::: example ex:refl-sobolev (Funzioni con derivata in $L^p$)
Sia $1 \le p < \infty$ e sia $W^{1,p}$ lo spazio delle funzioni assolutamente continue $f$ su $[0, 1]$ con $f' \in L^p[0, 1]$, munito della norma $\lVert f \rVert_p + \lVert f' \rVert_p$. Mostriamo che $W^{1,p}$ è riflessivo per $1 < p < \infty$ e non lo è per $p = 1$.

Sia $T f$ la funzione su $[0, 2]$ che coincide con $f$ su $[0, 1]$ e con $f'(t - 1)$ su $(1, 2]$. Allora $\lVert T f \rVert_p^p = \lVert f \rVert_p^p + \lVert f' \rVert_p^p$. Poiché $a + b \le 2^{1 - 1/p} (a^p + b^p)^{1/p}$ per $a, b \ge 0$,
$$ 2^{1/p - 1} \big( \lVert f \rVert_p + \lVert f' \rVert_p \big) \le \lVert T f \rVert_p \le \lVert f \rVert_p + \lVert f' \rVert_p . $$ {#eq:refl-sobolev-iso}
Dunque $T$ è un isomorfismo di $W^{1,p}$ sulla sua immagine in $L^p[0, 2]$.

L'immagine è chiusa. Sia $T f_n \to h$ in $L^p[0, 2]$ e sia $g(t) = h(t + 1)$ per $t \in [0, 1]$. Allora $f_n \to h$ e $f_n' \to g$ in $L^p[0, 1]$, e quindi in $L^1[0, 1]$, per la disuguaglianza di Hölder. Per il @thm:ldiff-ftc, $f_n(x) = f_n(0) + \int_0^x f_n'$. Integra rispetto a $x \in [0, 1]$: i numeri $f_n(0)$ convergono a un certo $c$. Dunque $f_n$ converge uniformemente a $f(x) = c + \int_0^x g$, che è assolutamente continua con $f' = g$. Perciò $h = T f$ quasi ovunque.

Per $1 < p < \infty$ lo spazio $L^p[0, 2]$ è riflessivo (@prop:refl-ellp). Per il @thm:refl-subspace l'immagine di $T$ è riflessiva, e per la @prop:refl-isomorphic lo è anche $W^{1,p}$.

Per $p = 1$ sia $(V g)(x) = \int_0^x g$. Allora $V$ manda $L^1[0, 1]$ in $W^{1,1}$, con $(V g)' = g$ e $\lVert V g \rVert_1 \le \lVert g \rVert_1$. Dunque $\lVert g \rVert_1 \le \lVert V g \rVert \le 2 \lVert g \rVert_1$, e l'immagine di $V$ è completa, quindi chiusa. Se $W^{1,1}$ fosse riflessivo, questa immagine sarebbe riflessiva e anche $L^1[0, 1]$ lo sarebbe, in contraddizione con il @thm:refl-not-reflexive.
:::

## Duali

::: theorem thm:refl-dual-reflexive (Uno spazio e il suo duale)
Sia $X$ uno spazio di Banach. Allora $X$ è riflessivo esattamente quando $X^*$ è riflessivo.
:::

::: proof
Sia $X$ riflessivo e sia $\xi \in X^{***}$. Allora $f = \xi \circ J$ è un funzionale limitato su $X$. Ogni $\Phi \in X^{**}$ è $J x$ per un $x$, quindi
$$ \xi(\Phi) = \xi(J x) = f(x) = (J x)(f) = \Phi(f) . $$
Dunque $\xi$ è l'immagine di $f$ tramite l'immersione canonica di $X^*$, e $X^*$ è riflessivo.

Viceversa, sia $X^*$ riflessivo e supponi $J(X) \ne X^{**}$. Il sottospazio $J(X)$ è chiuso, poiché $X$ è completo. Per la @prop:hahn-distance esiste $\xi \in X^{***}$ con $\xi = 0$ su $J(X)$ e $\xi \ne 0$. Poiché $X^*$ è riflessivo, $\xi(\Phi) = \Phi(f)$ per un $f \in X^*$ e per ogni $\Phi \in X^{**}$. Per ogni $x \in X$, $0 = \xi(J x) = f(x)$. Dunque $f = 0$ e $\xi = 0$, una contraddizione.
:::

::: lean thm:refl-dual-reflexive
:::

Il duale di $\ell^1$ è $\ell^\infty$, e $\ell^1$ non è riflessivo. Per il teorema e la @prop:refl-isomorphic, $\ell^\infty$ non è riflessivo. Allo stesso modo $L^\infty[0, 1]$, che è isometrico a $L^1[0, 1]^*$ per il @thm:refl-l1-dual, non è riflessivo. Questo completa l'elenco degli spazi dell'introduzione. Per $\ell^\infty$ esiste una seconda dimostrazione: contiene $c_0$ come sottospazio chiuso.

## Quozienti

::: corollary cor:refl-quotient (Quozienti)
Sia $X$ uno spazio riflessivo e sia $M$ un sottospazio chiuso. Allora $X/M$ è riflessivo.
:::

::: proof
Sia $\pi \colon X \to X/M$ l'applicazione quoziente. Per $g \in (X/M)^*$ il funzionale $g \circ \pi$ appartiene all'annullatore $M^0$, e $\lVert g \circ \pi \rVert \le \lVert g \rVert$, poiché $\lVert \pi x \rVert \le \lVert x \rVert$. Se $\lVert \pi x \rVert < 1$, allora $\lVert x - m \rVert < 1$ per un $m \in M$, e $|g(\pi x)| = |(g \circ \pi)(x - m)| \le \lVert g \circ \pi \rVert$. Dunque $\lVert g \rVert = \lVert g \circ \pi \rVert$. Ogni $f \in M^0$ è $g \circ \pi$ con $g(\pi x) = f(x)$, e $g$ è limitato dalla stessa stima. Quindi $g \mapsto g \circ \pi$ è un isomorfismo isometrico di $(X/M)^*$ su $M^0$.

L'annullatore $M^0$ è un sottospazio chiuso di $X^*$. Il duale $X^*$ è riflessivo per il @thm:refl-dual-reflexive, quindi $M^0$ è riflessivo per il @thm:refl-subspace. Per la @prop:refl-isomorphic, $(X/M)^*$ è riflessivo. Lo spazio $X/M$ è completo (@thm:bsp-quotient-banach), quindi $X/M$ è riflessivo per il @thm:refl-dual-reflexive.
:::

::: lean cor:refl-quotient
:::

::: check chk:refl-properties
1. Lo spazio $c$ delle successioni convergenti è riflessivo? Usa un sottospazio chiuso.
2. Sia $X = \ell^2 \times \ell^1$ con la norma $\lVert x \rVert_2 + \lVert y \rVert_1$. $X$ è riflessivo?
3. Sia $X$ riflessivo e sia $T \colon X \to Y$ un'applicazione lineare limitata suriettiva su uno spazio di Banach $Y$. Dimostra che $Y$ è riflessivo. Usa il teorema dell'inverso limitato (@thm:omap-bounded-inverse).
:::
