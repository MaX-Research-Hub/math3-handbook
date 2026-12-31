---
title: Vincoli e moltiplicatori
source: content/C8-classical-mechanics/03-variational-principles/05-varp-constraints.md
source_hash: "4b36fe2d"
translator: agent
reviewed_by: ""
---

Una corda di lunghezza data è appoggiata a un muro. Quale forma racchiude con il muro l'area più grande? Qui un funzionale deve essere massimo mentre un altro conserva il suo valore. Per le funzioni su $\mathbb{R}^n$ il metodo è quello del moltiplicatore di Lagrange (@thm:lagrange-one-constraint). Funziona anche per i funzionali [@gelfandfomin1963, Capitolo 2].

## La regola dei moltiplicatori

Siano $S$ e $G$ i funzionali di due lagrangiane $L$ e $K$ di classe $C^2$ sullo stesso insieme $W$. Per una curva ammissibile $q$ di classe $C^2$, considera le variazioni $q_s$ con estremi fissi e con $G(q_s) = G(q)$ per ogni $s$. Diciamo che $q$ è stazionaria per $S$ sotto vincolo se $S(q_s)$ ha derivata $0$ in $s = 0$ per ognuna di queste variazioni.

::: proposition prop:varp-isoperimetric (La regola dei moltiplicatori)
Sia $q$ una curva ammissibile di classe $C^2$ che non è stazionaria per $G$. Allora $q$ è stazionaria per $S$ sotto vincolo se e solo se esiste un numero $\lambda$ tale che $q$ risolva l'equazione di Euleroo-Lagrange di $L - \lambda K$. Il numero $\lambda$ è unico.
:::

::: proof
Se $q$ risolve l'equazione, allora $\delta S(q)[h] = \lambda \, \delta G(q)[h]$ per ogni $h$ che si annulla agli estremi. Per una variazione con $G(q_s)$ costante, $\delta G(q)[h] = 0$. Quindi $\delta S(q)[h] = 0$.

Viceversa, $q$ non è stazionaria per $G$. Esiste quindi un campo di classe $C^1$ $h_1$ che si annulla agli estremi con $\delta G(q)[h_1] = 1$. Sia $h$ un altro campo di classe $C^1$ che si annulla agli estremi e poni
$$ \Phi(s, u) = G(q + sh + uh_1) - G(q) $$ {#eq:varp-two-parameters}
intorno a $(0, 0)$. Per il @lem:li-differentiate-under $\Phi$ è $C^1$. Si ha $\Phi(0, 0) = 0$ e $\partial_u\Phi(0, 0) = \delta G(q)[h_1] = 1$. Per il @thm:implicit-function-two-variables esiste una funzione di classe $C^1$ $u(s)$ con $u(0) = 0$, $\Phi(s, u(s)) = 0$ e $u'(0) = -\delta G(q)[h]$. La famiglia $q_s = q + sh + u(s)h_1$ è una variazione con estremi fissi e con $G(q_s) = G(q)$. Il suo campo è $h - \delta G(q)[h]\,h_1$. Per ipotesi
$$ 0 = \delta S(q)[h] - \delta G(q)[h] \, \delta S(q)[h_1] . $$
Con $\lambda = \delta S(q)[h_1]$ questo dice che $q$ è stazionaria per $S - \lambda G$, il funzionale di $L - \lambda K$. Ora usa il @thm:varp-euler-lagrange. Se anche $\lambda'$ funziona, allora $(\lambda' - \lambda) \, \delta G(q)[h_1] = 0$, quindi $\lambda' = \lambda$.
:::

::: lean prop:varp-isoperimetric
:::

::: pitfall pit:varp-abnormal (Una curva stazionaria per il vincolo)
Sia $G$ la lunghezza e sia il suo valore la distanza degli estremi. Solo il segmento rettilineo soddisfa il vincolo, a meno del suo parametro. Quindi il segmento è stazionario sotto vincolo per ogni $S$ che non dipende dal parametro. Ma può non risolvere l'equazione di $L - \lambda K$. Il segmento è stazionario per $G$ e la proposizione non si applica.
:::

## L'area massima sopra una retta

Una curva va da $(0, 0)$ a un punto dell'asse $x$ e ha lunghezza $\ell$. L'area tra la curva e l'asse è $\int y \, dx$, contata con un segno. Dove deve terminare la curva e quale forma deve avere?

::: proposition prop:varp-semicircle (Il semicerchio) {lean="none: the proof needs the arc length of a regular curve as a new parameter, which Mathlib does not have"}
Sia $(x, y) \colon [0, \pi] \to \mathbb{R}^2$ una curva regolare $C^1$ di lunghezza $\ell$ con $y(0) = y(\pi) = 0$. Allora
$$ \int_0^\pi y\,x' \, dt \le \frac{\ell^2}{2\pi} . $$ {#eq:varp-semicircle}
L'uguaglianza vale esattamente quando la curva è una semicirconferenza con gli estremi sull'asse, percorso in senso orario.
:::

::: proof
Nessuno dei due membri dipende dal parametro. Per il @thm:arc-length-parametrization possiamo prendere la velocità costante $c = \ell/\pi$. Allora $x'^2 = c^2 - y'^2$ e $2yx' \le y^2 + x'^2$. Quindi
$$ 2\int_0^\pi y\,x' \, dt \le \int_0^\pi (y^2 - y'^2) \, dt + \pi c^2 \le \pi c^2 = \frac{\ell^2}{\pi} , $$ {#eq:varp-semicircle-steps}
dove il secondo passo è la parte 2 della @prop:varp-short-minimum con $h = y$. L'uguaglianza richiede $y = R\sin t$ e $x' = y$. Allora $x = x(0) + R - R\cos t$ e $\lvert R \rvert = c$. Se $R > 0$, questa è la semicirconferenza sopra l'asse da sinistra a destra. Se $R < 0$, è la semicirconferenza sotto l'asse da destra a sinistra. In tutti e due i casi è percorsa in senso orario. Per tutti e due, nell'@eq:varp-semicircle-steps valgono i segni di uguaglianza.
:::

::: example ex:varp-semicircle-multiplier (Il moltiplicatore del semicerchio)
Siano fissi gli estremi $(0, 0)$ e $(d, 0)$, con $0 < d < \ell$. Per $L = y\,v_x$ e $K = \lvert v \rvert$ la lagrangiana $L - \lambda K$ dà le equazioni
$$ \frac{d}{dt}\Big( y - \lambda\frac{x'}{\lvert v \rvert} \Big) = 0 , \qquad -\lambda\frac{d}{dt}\frac{y'}{\lvert v \rvert} = x' . $$ {#eq:varp-dido}
Quindi $y - \lambda x'/\lvert v \rvert = y_0$ e $x + \lambda y'/\lvert v \rvert = x_0$ sono costanti, e $(x - x_0)^2 + (y - y_0)^2 = \lambda^2$. Ogni curva stazionaria è un arco di circonferenza e $\lvert\lambda\rvert$ è il suo raggio. Se l'estremo può anche muoversi lungo l'asse, $d = 2\ell/\pi$ dà la semicirconferenza, l'arco migliore secondo la @prop:varp-semicircle.
:::

Per $\ell = \pi$ il semicerchio ha area $\pi/2 = 1.570796$. Un rettangolo con altezza $\pi/4$ e base $\pi/2$ ha la stessa lunghezza di corda e area $\pi^2/8 = 1.233701$. L'@exr:varp-isoperimetric-circle passa dal muro alla curva chiusa, dove vince la circonferenza.

::: check chk:varp-constraints
1. Trova le curve stazionarie di $\int_0^1 y'^2 \, dx$ con $y(0) = y(1) = 0$ e $\int_0^1 y \, dx = 1$.
2. Nell'@ex:varp-semicircle-multiplier sia $\lambda$ il moltiplicatore per l'area massima $A(\ell)$, con estremi liberi sull'asse. Confronta $\lambda$ con $A'(\ell)$.
3. Perché la @prop:varp-isoperimetric richiede $\delta G(q) \ne 0$? Indica il passo della dimostrazione.
:::
