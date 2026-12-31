---
title: "La formula di Weitzenböck"
source: content/G8-riemannian-geometry/12-bochner-method/03-boch-weitzenbock.md
source_hash: "f6aeaeba"
translator: agent
reviewed_by: ""
---

Una forma con $\Delta_H\omega = 0$ è chiusa e cochiusa. Vogliamo di più: che sia parallela. Per questo confrontiamo $\Delta_H$ con un operatore il cui nucleo è formato dalle forme parallele.

## Il laplaciano grezzo

Sia $T$ un campo tensoriale, per esempio un campo vettoriale o una forma. La sua derivata covariante seconda è
$$ \nabla^2_{X,Y} T = \nabla_X \nabla_Y T - \nabla_{\nabla_X Y} T . $$ {#eq:boch-second}
Il valore in $p$ dipende solo da $X_p$ e $Y_p$. In un riferimento parallelo in $p$ si ha $\nabla^2_{e_i,e_j}T = \nabla_{e_i}\nabla_{e_j}T$ in $p$. Poiché $\nabla_X Y - \nabla_Y X = [X, Y]$,
$$ \nabla^2_{X,Y} T - \nabla^2_{Y,X} T = R(X, Y) T . $$ {#eq:boch-commute}

::: definition def:boch-rough (Laplaciano grezzo)
Il **laplaciano grezzo** è $\nabla^*\nabla T = -\sum_i \nabla^2_{e_i,e_i} T$, per ogni riferimento ortonormale.
:::

Sulle funzioni $\nabla^*\nabla f = -\Delta f$. Quindi tutti gli operatori coincidono a meno del segno (@fig:boch-signs).

::: figure fig:boch-signs {fig=g8-boch-signs width=0.8}
La funzione $f(\theta) = \cos\theta + \frac14 \cos 2\theta$ sulla circonferenza unitaria, con $\Delta f = f''$ e $\Delta_H f = \nabla^*\nabla f = -f''$. Nel massimo $\theta = 0$ si ha $\Delta f = -2$ e $\Delta_H f = 2$.
:::

::: proposition prop:boch-rough (Il quadrato della lunghezza)
Per ogni campo tensoriale $T$, con $|\nabla T|^2 = \sum_i |\nabla_{e_i} T|^2$,
$$ \tfrac12 \Delta |T|^2 = |\nabla T|^2 - \langle \nabla^*\nabla T, T \rangle . $$ {#eq:boch-rough}
Se $M$ è compatta, allora $(\nabla^*\nabla T, T) = \int_M |\nabla T|^2 \, dV_g$. Quindi $\nabla^*\nabla T = 0$ esattamente quando $T$ è parallela.
:::

::: proof
In un riferimento parallelo in $p$ si ha $\frac12 \Delta|T|^2 = \sum_i e_i \langle \nabla_{e_i} T, T \rangle = \sum_i \langle \nabla_{e_i}\nabla_{e_i} T, T \rangle + \sum_i |\nabla_{e_i} T|^2$ in $p$. L'integrale del primo membro dell'@eq:boch-rough è $0$ su una varietà $M$ compatta.
:::

## La formula per le 1-forme

Per una $1$-forma $\omega$ sia $\operatorname{Ric}(\omega)$ la $1$-forma $Y \mapsto \operatorname{Ric}(\omega^\sharp, Y)$. Allo stesso modo, per un campo $X$ sia $\operatorname{Ric}(X)$ il campo con $\langle \operatorname{Ric}(X), Y \rangle = \operatorname{Ric}(X, Y)$.

::: theorem thm:boch-weitzenbock (Formula di Weitzenböck)
Per ogni $1$-forma $\omega$
$$ \Delta_H \omega = \nabla^*\nabla \omega + \operatorname{Ric}(\omega) . $$ {#eq:boch-weitzenbock}
:::

Questa è la **formula di Weitzenböck**.

::: proof
Scegli un riferimento parallelo in $p$. Calcoliamo in $p$ e scriviamo $\nabla^2_{ij} = \nabla^2_{e_i,e_j}$. Poiché $\delta\omega = -\sum_i (\nabla_{e_i}\omega)(e_i)$,
$$ (d\delta\omega)(e_j) = -\sum_i (\nabla^2_{ji} \omega)(e_i) . $$
Per il @lem:boch-d si ha $d\omega(X, Y) = (\nabla_X\omega)(Y) - (\nabla_Y\omega)(X)$. Quindi
$$ (\delta d\omega)(e_j) = -\sum_i (\nabla_{e_i} d\omega)(e_i, e_j) = -\sum_i (\nabla^2_{ii}\omega)(e_j) + \sum_i (\nabla^2_{ij}\omega)(e_i) . $$
La prima somma a destra è $(\nabla^*\nabla\omega)(e_j)$. Per l'@eq:boch-commute gli altri termini danno $\sum_i (R(e_i, e_j)\omega)(e_i)$. Per l'@eq:boch-nabla-form $(R(X, Y)\omega)(Z) = -\omega(R(X, Y)Z)$. Con le simmetrie della @prop:rcur-symmetries si ottiene
$$ -\sum_i \langle R(e_i, e_j) e_i, \omega^\sharp \rangle = \sum_i \langle R(e_i, e_j) \omega^\sharp, e_i \rangle = \operatorname{Ric}(e_j, \omega^\sharp) . $$ {#eq:boch-ricci-term}
:::

Per verificare il segno, prendi $dz$ su $S^2$. Si ha $\operatorname{Hess} z = -z g$, poiché la restrizione di una funzione lineare a $S^2$ ha derivata seconda $-z$ lungo ogni circonferenza massima. Quindi $\nabla_X dz = -z \langle X, \cdot \rangle$, e $\nabla^*\nabla dz = \sum_i e_i(z) \, e^i = dz$. Per l'@ex:lcc-sphere-curvature $K = 1$, quindi $\operatorname{Ric}(dz) = dz$. La somma è $2 \, dz$, come nell'@eq:boch-dz.

I due membri dell'@eq:boch-weitzenbock sono di natura diversa. Il primo membro è $0$ per le forme armoniche, che la topologia dà. A destra, $\nabla^*\nabla$ non è mai negativo, e l'ultimo termine è la curvatura.

## La formula di Bochner

::: corollary cor:boch-formula (Formula di Bochner)
Per ogni $1$-forma $\omega$
$$ \tfrac12 \Delta|\omega|^2 = |\nabla\omega|^2 - \langle \Delta_H\omega, \omega \rangle + \operatorname{Ric}(\omega^\sharp, \omega^\sharp) . $$ {#eq:boch-formula}
:::

Questa è la **formula di Bochner**. Segue dall'@eq:boch-rough e l'@eq:boch-weitzenbock.

::: corollary cor:boch-functions (La formula per le funzioni)
Per ogni funzione $f$, con $\nabla f = \operatorname{grad} f$,
$$ \tfrac12 \Delta|\nabla f|^2 = |\operatorname{Hess} f|^2 + \langle \nabla f, \nabla \Delta f \rangle + \operatorname{Ric}(\nabla f, \nabla f) . $$ {#eq:boch-functions}
:::

::: proof
Poni $\omega = df$ nell'@eq:boch-formula. Allora $\omega^\sharp = \nabla f$, $\nabla df = \operatorname{Hess} f$, e $\Delta_H \, df = d\Delta_H f = -d\Delta f$.
:::

In $\mathbb{R}^n$ questa è la regola del prodotto e $\partial_i\partial_j = \partial_j\partial_i$. Su $M$ lo scambio di due derivate costa il termine di Ricci (@exr:boch-normal).

::: check chk:boch-weitzenbock
1. Verifica l'@eq:boch-functions per $f = \frac12 |x|^2$ in $\mathbb{R}^n$.
2. Che cosa dice l'@eq:boch-weitzenbock su una superficie iperbolica, $K = -1$?
3. Una $1$-forma armonica $\omega$ ha lunghezza costante su una varietà con $\operatorname{Ric} \ge 0$. Dimostra che è parallela.
:::
