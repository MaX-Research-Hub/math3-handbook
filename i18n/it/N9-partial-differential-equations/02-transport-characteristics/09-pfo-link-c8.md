---
title: "Collegamento: Volume nello spazio delle fasi"
source: content/N9-partial-differential-equations/02-transport-characteristics/09-pfo-link-c8.md
source_hash: "f8972deb"
translator: agent
reviewed_by: ""
---

## Volume nello spazio delle fasi {#sec:pfo-c8-link link=C8}

Questa sezione facoltativa collega il capitolo a C8, *Meccanica classica*. Il resto del libro non dipende da essa.

Sia $H(q, p)$ una funzione di classe $C^3$ su $\mathbb{R}^n \times \mathbb{R}^n$, l'energia di un sistema meccanico con posizioni $q$ e momenti $p$. Le equazioni di Hamilton sono
$$ q_i' = \frac{\partial H}{\partial p_i} , \qquad p_i' = -\frac{\partial H}{\partial q_i} \qquad (1 \le i \le n) . $$
Sono le equazioni del flusso del campo $b = (H_p, -H_q)$ nello spazio $\mathbb{R}^{2n}$ di tutte le coppie $(q, p)$, detto spazio delle fasi. Il campo $b$ è di classe $C^2$ e per la simmetria delle derivate seconde (@thm:schwarz)
$$ \operatorname{div} b = \sum_{i=1}^n \Big( \frac{\partial^2 H}{\partial q_i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q_i} \Big) = 0 . $$
Supponi che tutte le soluzioni esistano per ogni istante. Allora $J_t = 1$ per l'@eq:pfo-jacobian, e la @prop:pfo-continuity con $\rho_0 = 1$ dice che il flusso conserva il volume di ogni insieme misurabile dello spazio delle fasi. Questo è il teorema di Liouville della meccanica.

Ora prendi molte copie del sistema, con stati iniziali distribuiti con una densità $\rho_0(q, p)$ di classe $C^1$. La densità all'istante $t$ risolve
$$ \rho_t + H_p \cdot \nabla_q \rho - H_q \cdot \nabla_p \rho = 0 , $$ {#eq:pfo-liouville}
che è sia l'equazione di continuità sia l'equazione di trasporto, poiché $\operatorname{div} b = 0$. Così la densità è costante lungo ogni traiettoria: un osservatore che si muove con una copia vede sempre la stessa densità delle altre.

Per l'oscillatore $H = \frac12 (p^2 + q^2)$ il flusso è la rotazione del piano, e gli insiemi conservano la loro forma. Per il pendolo, $H = \frac12 p^2 - \cos q$, la velocità angolare dipende dall'energia, come nella rotazione con taglio dell'@ex:pfo-shear. Un piccolo disco di stati iniziali viene stirato in una spirale lunga e sottile, con la stessa area a ogni istante. C8 studia questi sistemi. Il suo capitolo sulla meccanica hamiltoniana dimostra il teorema di Liouville e ne trae le conseguenze.
