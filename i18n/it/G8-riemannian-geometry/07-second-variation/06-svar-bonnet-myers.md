---
title: Il teorema di Bonnet-Myers
source: content/G8-riemannian-geometry/07-second-variation/06-svar-bonnet-myers.md
source_hash: "a75eae19"
translator: agent
reviewed_by: ""
---

## Il diametro

Il *diametro* di una varietà $M$ connessa è $\operatorname{diam} M = \sup_{p, q} d(p, q)$.

::: theorem thm:svar-bonnet-myers (Bonnet-Myers)
Sia $M$ una varietà riemanniana completa, connessa, di dimensione $n \ge 2$, e sia $k > 0$ un numero tale che
$$ \operatorname{Ric}(v, v) \ge (n - 1) k \, |v|^2 \qquad \text{per ogni } v \in TM . $$ {#eq:svar-ric-bound}
Allora $M$ è compatta e $\operatorname{diam} M \le \dfrac{\pi}{\sqrt{k}}$.
:::

Questo è il **teorema di Bonnet-Myers**.

::: proof
*Piano: spingi una geodetica minima in $n - 1$ direzioni ortogonali. La somma delle seconde variazioni contiene la curvatura di Ricci.*

Siano $p, q \in M$ con $L = d(p, q) > 0$. Per il @thm:hori-hopf-rinow esiste una geodetica $\gamma \colon [0, L] \to M$ di velocità unitaria da $p$ a $q$ che è una curva minima. Siano $E_2, \dots, E_n$ campi paralleli lungo $\gamma$ che formano una base ortonormale di $\gamma'(t)^\perp$ per ogni $t$. I campi $V_i(t) = \sin\frac{\pi t}{L} E_i(t)$ sono nulli a tutti e due gli estremi (@fig:svar-field). Per l'@eq:rcur-averages si ha $\sum_i K(E_i, \gamma') = \operatorname{Ric}(\gamma', \gamma')$. Quindi
$$ \begin{aligned} \sum_{i=2}^{n} I(V_i, V_i) &= \int_0^L \Big( (n - 1) \frac{\pi^2}{L^2} \cos^2\frac{\pi t}{L} - \operatorname{Ric}(\gamma', \gamma') \sin^2\frac{\pi t}{L} \Big) dt \\ &\le (n - 1) \frac{L}{2} \Big( \frac{\pi^2}{L^2} - k \Big) . \end{aligned} $$ {#eq:svar-myers-sum}
Poiché $\gamma$ è minima, ogni $I(V_i, V_i) \ge 0$ per il @cor:svar-minimum. Quindi $\frac{\pi^2}{L^2} \ge k$, cioè $L \le \frac{\pi}{\sqrt{k}}$. Questo vale per ogni $p$ e $q$. Quindi $M$ è limitata e, per il @thm:hori-hopf-rinow, è compatta.
:::

::: figure fig:svar-field {fig=g8-svar-field width=0.95}
Il campo $V = \sin\frac{\pi t}{L} E(t)$ lungo una geodetica di lunghezza $L$, per un campo unitario parallelo $E$. La linea tratteggiata è la curva $\exp(sV)$ per un $s$ piccolo.
:::

La limitazione deve essere data da un unico numero positivo valido per tutta $M$: la condizione $\operatorname{Ric} > 0$ non basta (@sec:svar-sharp). La dimostrazione usa la limitazione solo lungo le geodetiche minime (@exr:svar-myers-ricci).

## Il gruppo fondamentale

::: corollary cor:svar-finite-group (Gruppo fondamentale finito)
Nelle ipotesi del @thm:svar-bonnet-myers il gruppo fondamentale $\pi_1(M)$ è finito.
:::

::: proof
Sia $\pi \colon \tilde{M} \to M$ il rivestimento universale (@thm:covr-universal), dotato della metrica che rende $\pi$ un'isometria locale (@prop:rmet-covering-metric). Per il @cor:hori-covering-complete $\tilde{M}$ è completa. Un'isometria locale conserva $\operatorname{Ric}$, quindi $\tilde{M}$ soddisfa l'@eq:svar-ric-bound. Per il teorema $\tilde{M}$ è compatta. La fibra di $\pi$ sopra un punto è chiusa e discreta in $\tilde{M}$, quindi è finita. Per il @thm:covr-deck-group $\pi_1(M)$ è isomorfo al gruppo delle trasformazioni di rivestimento, e una trasformazione di questo tipo è determinata dall'immagine di un punto della fibra. Quindi $\pi_1(M)$ è finito.
:::

::: corollary cor:svar-betti (Il primo numero di Betti)
Sia $M$ una varietà riemanniana compatta, connessa, di dimensione $n \ge 2$, con $\operatorname{Ric}(v, v) > 0$ per ogni $v \ne 0$. Allora $\pi_1(M)$ è finito e $b_1(M) = 0$.
:::

::: proof
I versori di $TM$ formano un insieme compatto. Quindi lì $\operatorname{Ric}$ ha un minimo positivo, che chiamiamo $(n - 1)k$. Per il @cor:svar-finite-group $\pi_1(M)$ è finito. Un omomorfismo da un gruppo finito a $\mathbb{R}$ è $0$. Quindi $H^1(M; \mathbb{R}) \cong \operatorname{Hom}(\pi_1(M), \mathbb{R}) = 0$ per la @prop:coh-h1-hom, e per il @thm:drc-de-rham questo gruppo è il primo gruppo di coomologia di de Rham.
:::

::: example ex:svar-no-metric (Varietà senza una metrica di curvatura di Ricci positiva)
I gruppi $\pi_1(S^1 \times S^{n-1})$, $n \ge 2$, e $\pi_1(T^n) = \mathbb{Z}^n$ sono infiniti (@prop:fgrp-product). Quindi queste varietà compatte non hanno una metrica con $\operatorname{Ric} > 0$. Lo stesso vale per $S^1 \times N$ con $N$ qualsiasi compatta e connessa. Per una superficie $\operatorname{Ric} = Kg$. Quindi una superficie compatta e connessa con $K > 0$ ha gruppo fondamentale finito e, dall'elenco delle superfici (@thm:cw-rado, che G5 enuncia senza dimostrazione, @thm:cw-classification e @prop:cw-surface-groups), è $S^2$ oppure $\mathbb{R}P^2$.
:::

Il Capitolo 12 dimostra $b_1(M) = 0$ con le forme differenziali, e tratta anche il caso $\operatorname{Ric} \ge 0$.

::: check chk:svar-bonnet-myers
1. Una varietà completa e connessa di dimensione $4$ ha $\operatorname{Ric} \ge 12$ sui versori. Limita il suo diametro.
2. Perché serve $n \ge 2$?
3. $S^2 \times \mathbb{R}$ ha $\operatorname{Ric} \ge 0$ e non è compatta. Quale ipotesi non è soddisfatta?
:::
