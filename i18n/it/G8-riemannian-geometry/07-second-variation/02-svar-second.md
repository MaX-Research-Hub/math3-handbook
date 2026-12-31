---
title: La variazione seconda
source: content/G8-riemannian-geometry/07-second-variation/02-svar-second.md
source_hash: "a6fbc0ca"
translator: agent
reviewed_by: ""
---

## La formula

Sia $\gamma \colon [a, b] \to M$ una geodetica di velocità $\ell > 0$ e sia $f$ una variazione di $\gamma$ come nel @thm:rgeo-first-variation: $f(0, t) = \gamma(t)$, e $f$ è continua e liscia sugli intervalli tra un numero finito di istanti. Poni $c_s = f(s, \cdot)$. Sia $V(t) = \partial_s f(0, t)$ il campo di variazione e sia $Z(t) = D_s \partial_s f(0, t)$ l'accelerazione della curva $s \mapsto f(s, t)$ in $s = 0$. Tutti e due sono continui, poiché in un istante interno tra due intervalli questa curva è la stessa per tutti e due. Un apice su un campo lungo $\gamma$ indica $D_t$, e $R_\gamma X = R(X, \gamma')\gamma'$. Un *campo liscio a tratti* lungo $\gamma$ è continuo e liscio sulle parti di una suddivisione di $[a, b]$.

::: definition def:svar-index-form (Forma indice)
Per campi lisci a tratti $V, W$ lungo $\gamma$ poni
$$ I(V, W) = \int_a^b \big( \langle V', W' \rangle - \langle R_\gamma V, W \rangle \big) \, dt . $$ {#eq:svar-index-form}
Questa è la **forma indice di una geodetica**. Per l'@eq:jac-symmetric è simmetrica e bilineare. Sia $\mathcal{V}$ lo spazio dei campi lisci a tratti $V$ lungo $\gamma$ con $V \perp \gamma'$ e $V(a) = 0$, $V(b) = 0$.
:::

Per un campo unitario $E \perp \gamma'$ si ha $\langle R_\gamma E, E \rangle = \ell^2 K(E, \gamma')$. Quindi una curvatura positiva rende $I$ più piccola.

::: theorem thm:svar-second-variation (Variazione seconda di energia e lunghezza)
Sia $V^\perp$ la parte di $V$ ortogonale a $\gamma'$. La **variazione seconda di energia** è
$$ \frac{d^2}{ds^2} E(c_s) \Big|_{s=0} = I(V, V) + \langle Z, \gamma' \rangle \Big|_a^b , $$ {#eq:svar-energy}
e per la lunghezza
$$ \frac{d^2}{ds^2} L(c_s) \Big|_{s=0} = \frac{1}{\ell} \Big( I(V^\perp, V^\perp) + \langle Z, \gamma' \rangle \Big|_a^b \Big) . $$ {#eq:svar-length}
Inoltre
$$ I(V, V) = I(V^\perp, V^\perp) + \frac{1}{\ell^2} \int_a^b \langle V', \gamma' \rangle^2 \, dt . $$ {#eq:svar-tangential}
Se $f$ fissa gli estremi, i termini con $Z$ sono $0$.
:::

::: proof
*Idea: deriva due volte $|\partial_t f|^2$ e scambia $D_s$ e $D_t$ con la curvatura.*

*Energia.* Su un intervallo siano $S = \partial_s f$ e $T = \partial_t f$. Per l'@eq:lcc-symmetry $D_s T = D_t S$, e per l'@eq:jac-commute $D_s D_t S = D_t D_s S + R(S, T) S$. Quindi
$$ \tfrac12 \partial_s^2 |T|^2 = |D_s T|^2 + \langle D_s D_s T, T \rangle = |D_t S|^2 + \langle D_t D_s S, T \rangle + \langle R(S, T) S, T \rangle . $$ {#eq:svar-energy-density}
In $s = 0$ si ha $\langle R(V, \gamma') V, \gamma' \rangle = -\langle R_\gamma V, V \rangle$ per le simmetrie di $R$. Poiché $D_t \gamma' = 0$, il termine centrale è $\langle Z, \gamma' \rangle'$. Integra sugli intervalli. La velocità $\gamma'$ e $Z$ sono continue, quindi i termini negli istanti interni si cancellano, e ottieni l'@eq:svar-energy.

*Lunghezza.* Vicino a $s = 0$ la velocità $\lambda = |T|$ è positiva, quindi è liscia su ogni intervallo chiuso. Da $\lambda^2 = |T|^2$ si ricava $\lambda \, \partial_s \lambda = \langle D_t S, T \rangle$ e $(\partial_s \lambda)^2 + \lambda \, \partial_s^2 \lambda = \frac12 \partial_s^2 |T|^2$. In $s = 0$ si ha $\lambda = \ell$, quindi la prima equazione dà $\partial_s \lambda = \frac{1}{\ell} \langle V', \gamma' \rangle$, e con l'@eq:svar-energy-density la seconda dà
$$ \ell \, \partial_s^2 \lambda = |V'|^2 - \frac{1}{\ell^2} \langle V', \gamma' \rangle^2 - \langle R_\gamma V, V \rangle + \langle Z, \gamma' \rangle' . $$ {#eq:svar-speed-two}
Scrivi $V = V^\perp + \varphi \gamma'$. Allora $V' = (V^\perp)' + \varphi' \gamma'$ e $(V^\perp)' \perp \gamma'$. Quindi $\langle V', \gamma' \rangle = \ell^2 \varphi'$ e
$$ |V'|^2 = |(V^\perp)'|^2 + \frac{1}{\ell^2} \langle V', \gamma' \rangle^2 . $$ {#eq:svar-split}
Inoltre $R_\gamma \gamma' = 0$ e $R_\gamma V^\perp$ è ortogonale a $\gamma'$, quindi $\langle R_\gamma V, V \rangle = \langle R_\gamma V^\perp, V^\perp \rangle$. L'integrale dell'@eq:svar-speed-two dà l'@eq:svar-length, e l'integrale dell'@eq:svar-split dà l'@eq:svar-tangential.

*Estremi fissi.* Allora $s \mapsto f(s, a)$ e $s \mapsto f(s, b)$ sono costanti, quindi $Z(a) = 0$ e $Z(b) = 0$.
:::

La parte tangenziale di $V$ cambia solo il parametro, quindi la lunghezza non la sente. Per l'energia aggiunge un termine che non è mai negativo (@eq:svar-tangential). Per la spinta su $S^2$ della @sec:svar-opening l'@eq:svar-length dà $\frac{L}{2}(\frac{\pi^2}{L^2} - 1)$. La metà di questo è il coefficiente nell'@eq:svar-sphere-length.

::: corollary cor:svar-minimum (Curve più corte vicino a una geodetica)
Sia $V$ un campo liscio a tratti lungo la geodetica $\gamma$ con $V(a) = 0$, $V(b) = 0$ e $I(V, V) < 0$. Allora per ogni $s \ne 0$ sufficientemente piccolo la curva $c_s(t) = \exp(sV(t))$ è più corta di $\gamma$, con gli stessi estremi. In particolare $I(V, V) \ge 0$ per tutti questi $V$ se $\gamma$ è una curva minima tra i suoi estremi.
:::

::: proof
L'applicazione $f(s, t) = \exp(sV(t))$ è una variazione di $\gamma$ con estremi fissi e campo $V$, come nella dimostrazione del @cor:rgeo-critical. La funzione $e(s) = E(c_s)$ soddisfa $e'(0) = 0$ perché $\gamma$ è una geodetica, e $e''(0) = I(V, V) < 0$. Quindi $e(s) < e(0)$ per $s \ne 0$ sufficientemente piccolo. La disuguaglianza di Cauchy-Schwarz dà $L(c_s)^2 \le 2(b - a) E(c_s) < 2(b - a) E(\gamma) = L(\gamma)^2$.
:::

## Estremi su sottovarietà

Siano $A$ e $B$ sottovarietà regolari con $\gamma(a) \in A$ e $\gamma(b) \in B$, e sia $\gamma$ ortogonale a tutte e due. Sia $f(s, a) \in A$ e $f(s, b) \in B$ per ogni $s$. L'accelerazione in $M$ della curva $\alpha(s) = f(s, a)$ è la sua accelerazione in $A$, che è ortogonale a $\gamma'(a)$, più $\mathrm{II}_A(\alpha', \alpha')$. Lo stesso vale in $b$. Quindi i termini agli estremi sono
$$ \langle Z, \gamma' \rangle \Big|_a^b = \langle \mathrm{II}_B(V, V), \gamma' \rangle(b) - \langle \mathrm{II}_A(V, V), \gamma' \rangle(a) . $$ {#eq:svar-ends}
Se $A$ e $B$ sono totalmente geodetiche, questi termini sono $0$.

Sia $V$ liscio sulle parti della suddivisione $a = t_0 < t_1 < \dots < t_k = b$ e sia $\Delta V'(t_i) = V'(t_i^+) - V'(t_i^-)$ il salto in un istante interno. Su ogni parte $\langle V', W' \rangle = \langle V', W \rangle' - \langle V'', W \rangle$, quindi
$$ I(V, W) = \langle V', W \rangle \Big|_a^b - \sum_{i=1}^{k-1} \langle \Delta V'(t_i), W(t_i) \rangle - \int_a^b \langle V'' + R_\gamma V, W \rangle \, dt . $$ {#eq:svar-parts}
Prendi $A$ solo all'inizio e $W(b) = 0$. Per un campo di Jacobi $V \perp \gamma'$ con $V(a) \in T_{\gamma(a)}A$, la forma bilineare dell'@eq:svar-length, moltiplicata per $\ell$ e con il suo termine agli estremi, è
$$ I(V, W) - \langle \mathrm{II}_A(V, W), \gamma' \rangle(a) = -\langle V'(a) + S_{\gamma'} V(a), W(a) \rangle . $$ {#eq:svar-focal-term}
Il campo $V$ è *critico* se questa quantità è $0$ per ogni $W(a) \in T_{\gamma(a)}A$, cioè se $V'(a) + S_{\gamma'} V(a) \perp T_{\gamma(a)}A$. Questa è la condizione della @def:jac-focal: i campi critici sono i campi di Jacobi rispetto ad $A$ ortogonali a $\gamma'$.

::: example ex:svar-circle (La distanza da una circonferenza)
In $\mathbb{R}^2$ sia $A$ una circonferenza di raggio $\rho$ e $\gamma$ parta da $A$, corra dritta verso il centro e termini dopo la lunghezza $b$ in un punto $q$. Il campo $V(t) = (1 - \frac{t}{b}) E$ con un versore costante $E \perp \gamma'$ è tangente ad $A$ in $t = 0$. Lì $\mathrm{II}_A(E, E)$ punta verso il centro e ha lunghezza $\frac{1}{\rho}$. Quindi la seconda derivata della lunghezza è $\frac{1}{b} - \frac{1}{\rho}$, che è negativa per $b > \rho$. Oltre il centro il segmento non è minimo, nemmeno tra le curve vicine dalla circonferenza a $q$. Il centro è il punto focale (@ex:jac-centres).
:::

## Il nucleo

Il *nucleo* di $I$ su $\mathcal{V}$ è lo spazio di tutti i $V \in \mathcal{V}$ tali che $I(V, W) = 0$ per ogni $W \in \mathcal{V}$.

::: lemma lem:svar-null (Nucleo della forma indice)
Il nucleo di $I$ su $\mathcal{V}$ è costituito dai campi di Jacobi $J$ lungo $\gamma$ con $J(a) = 0$ e $J(b) = 0$. La sua dimensione è la molteplicità di $\gamma(b)$ come punto coniugato di $\gamma(a)$ lungo $\gamma$, oppure $0$ se non è coniugato.
:::

::: proof
Un campo di Jacobi $J$ che è $0$ a tutti e due gli estremi è ortogonale a $\gamma'$ (@exr:jac-two-zeros), quindi $J \in \mathcal{V}$, e l'@eq:svar-parts dà $I(J, W) = 0$ per $W \in \mathcal{V}$.

Viceversa, $V$ stia nel nucleo e sia liscio sulle parti di una suddivisione. Sia $\chi \ge 0$ una funzione liscia su $[a, b]$ che vale $0$ esattamente negli istanti $t_0, \dots, t_k$. Il campo $W = \chi (V'' + R_\gamma V)$ sta in $\mathcal{V}$, e l'@eq:svar-parts dà $\int \chi |V'' + R_\gamma V|^2 \, dt = 0$. Quindi $V$ è un campo di Jacobi su ogni parte. Ora prendi $W \in \mathcal{V}$ con $W(t_i) = \Delta V'(t_i)$ per $0 < i < k$. Allora $\sum_i |\Delta V'(t_i)|^2 = 0$. Quindi $V'$ non ha salti e, per l'unicità dell'equazione lineare, le parti appartengono a un unico campo di Jacobi. L'ultima affermazione è la @def:jac-conjugate.
:::

::: check chk:svar-second
1. In $\mathbb{R}^n$ sia $\gamma$ un segmento di lunghezza $L$ con velocità unitaria e sia $V = \sin\frac{\pi t}{L} E$. Calcola la variazione seconda della lunghezza.
2. Sia $V = \varphi \gamma'$ con $\varphi(a) = \varphi(b) = 0$. Quali sono le seconde variazioni di $E$ e di $L$?
3. Su $S^2$ la geodetica $\gamma$ parte ortogonalmente da una circonferenza massima $A$ e termina in un punto dopo la lunghezza $b$. Usa $V = \cos\frac{\pi t}{2b} E$. Per quali $b$ la geodetica $\gamma$ non è il modo più breve da $A$ al suo estremo?
:::
