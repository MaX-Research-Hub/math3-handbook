---
title: La variazione prima
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/05-rgeo-first-variation.md
source_hash: "7c5010a4"
translator: agent
reviewed_by: ""
---

Una curva più breve non può diventare più corta quando la si sposta un po'. Questa condizione è un'equazione: la derivata della lunghezza è zero. Dà di nuovo l'equazione delle geodetiche e vale per curve i cui estremi possono muoversi.

Per una curva liscia a tratti $c \colon [a, b] \to M$ usiamo la lunghezza e l'energia
$$ L(c) = \int_a^b |c'| \, dt , \qquad E(c) = \frac12 \int_a^b |c'|^2 \, dt . $$ {#eq:rgeo-energy}
La disuguaglianza di Cauchy-Schwarz dà $L(c)^2 \le 2(b - a) E(c)$, con uguaglianza esattamente per velocità costante. L'energia non ha radice, quindi è più facile da derivare.

Una variazione di $c$ è un'applicazione continua $f \colon (-\delta, \delta) \times [a, b] \to M$ con $f(0, t) = c(t)$ liscia sui tratti $a = t_0 < t_1 < \dots < t_k = b$ tra un numero finito di istanti. Poni $c_s = f(s, \cdot)$. Il campo di variazione è $V(t) = \partial_s f(0, t)$. È continuo lungo $c$. Sia $\Delta_i = c'(t_i^+) - c'(t_i^-)$ il salto della velocità in $t_i$, per $0 < i < k$.

::: theorem thm:rgeo-first-variation (Variazione prima dell'energia e della lunghezza)
La **variazione prima dell'energia** è
$$ \frac{d}{ds} E(c_s) \Big|_{s = 0} = \langle V, c' \rangle \Big|_a^b - \sum_{i=1}^{k-1} \langle V(t_i), \Delta_i \rangle - \int_a^b \langle V, D_t c' \rangle \, dt . $$ {#eq:rgeo-first-variation}
Se $c$ ha velocità costante $\ell > 0$, allora $\frac{d}{ds} L(c_s)|_{s=0}$ è il secondo membro diviso per $\ell$.
:::

::: proof
Su ogni tratto usiamo l'@eq:lcc-symmetry:
$$ \partial_s \, \tfrac12 |\partial_t f|^2 = \langle D_s \partial_t f, \partial_t f \rangle = \langle D_t \partial_s f, \partial_t f \rangle = \partial_t \langle \partial_s f, \partial_t f \rangle - \langle \partial_s f, D_t \partial_t f \rangle . $$
Poni $s = 0$ e integra su $[t_{i-1}, t_i]$. Il primo termine dà $\langle V, c' \rangle$ ai due estremi del tratto. Nella somma su $i$, l'istante $t_i$ contribuisce con $\langle V(t_i), c'(t_i^-) - c'(t_i^+) \rangle$. Questo dimostra l'@eq:rgeo-first-variation. Per la lunghezza, $\partial_s |\partial_t f| = \langle D_s \partial_t f, \partial_t f \rangle / |\partial_t f|$ vicino a $s = 0$, e a $s = 0$ il denominatore è $\ell$.
:::

::: corollary cor:rgeo-critical (Le curve critiche sono geodetiche)
Una curva liscia a tratti $c \colon [a, b] \to M$ è una geodetica esattamente quando $\frac{d}{ds} E(c_s)|_{s=0} = 0$ per ogni variazione con estremi fissi $c_s(a) = c(a)$ e $c_s(b) = c(b)$.
:::

::: proof
Se $c$ è una geodetica e gli estremi sono fissi, tutti i termini dell'@eq:rgeo-first-variation sono $0$. Per il viceversa, ogni campo liscio a tratti $V$ lungo $c$ con $V(a) = 0$ e $V(b) = 0$ è il campo della variazione $f(s, t) = \exp(sV(t))$. È definita per $|s|$ piccolo, perché $[a, b]$ è compatta e $\mathcal{E}$ è aperto.

Prendi $V = \chi D_t c'$, dove $\chi \ge 0$ è liscia, $\chi = 0$ in tutti i $t_i$ e $\chi > 0$ altrove. Allora $\int \chi |D_t c'|^2 dt = 0$, quindi $c$ è una geodetica su ogni tratto. Ora prendi un campo $V$ con $V(t_i) = \Delta_i$. Allora $\sum_i |\Delta_i|^2 = 0$. Quindi la velocità non ha salti e, per l'unicità del @thm:rgeo-geodesic-flow, i tratti sono parti di un'unica geodetica.
:::

Una curva critica non è per forza la più breve. Su $S^2$ un arco di circonferenza massima di lunghezza $\frac{3\pi}{2}$ è critico. Se sia minima tra le curve vicine lo dice la variazione seconda, nel Capitolo 7.

::: corollary cor:rgeo-perpendicular (Curve più brevi tra sottovarietà)
Siano $A, B \subseteq M$ sottovarietà regolari e sia $c \colon [a, b] \to M$ una curva di velocità costante $\ell > 0$ con $c(a) \in A$ e $c(b) \in B$. Supponi che nessuna curva liscia a tratti da $A$ a $B$ sia più breve. Allora $c$ è una geodetica ed è ortogonale ad $A$ in $c(a)$ e a $B$ in $c(b)$.
:::

::: proof
La curva è la più breve tra i suoi estremi, quindi è una geodetica per il @cor:rgeo-shortest-is-geodesic. Sia $u \in T_{c(a)}A$ e sia $\alpha$ una curva in $A$ con $\alpha(0) = c(a)$ e $\alpha'(0) = u$. In una carta attorno a $c(a)$ poni
$$ f(s, t) = c(t) + \chi(t) (\alpha(s) - \alpha(0)) , $$
dove $\chi$ è liscia, $\chi(a) = 1$ e $\chi = 0$ fuori da un intervallo breve in cui $c$ sta nella carta. Per gli altri $t$ sia $f(s, t) = c(t)$. Questa variazione parte da $A$ e arriva in $c(b)$, e $V(a) = u$. Quindi $L(c_s)$ ha un minimo in $s = 0$ e la variazione prima dà $0 = -\langle u, c'(a) \rangle/\ell$. L'altro estremo è analogo.
:::

::: example ex:rgeo-nearest-line (Il punto più vicino su una retta)
Quale punto della retta $x = 0$ del semipiano è il più vicino a $p = (1, 1)$? Le geodetiche che incontrano la retta ad angolo retto sono le semicirconferenze di centro $0$. Quella per $p$ incontra la retta in $q = (0, \sqrt2)$. Per l'@eq:rmet-half-space-distance, la distanza da $p$ a $(0, y)$ è
$$ \operatorname{arcosh}\Big(1 + \frac{1 + (1 - y)^2}{2y}\Big) = \operatorname{arcosh} \frac{2 + y^2}{2y} . $$
La frazione ha il suo minimo $\sqrt2$ in $y = \sqrt2$. Quindi $q$ è il punto più vicino, alla distanza $\operatorname{arcosh} \sqrt2 = 0.8814$.
:::

::: check chk:rgeo-first-variation
1. Perché @thm:rgeo-first-variation richiede $\ell > 0$ per la lunghezza?
2. Sia $c$ una curva chiusa e siano tutte le $c_s$ chiuse. Quali curve chiuse sono critiche per $E$?
3. Calcola $L$ ed $E$ per $c(t) = (t^2, 0)$, $0 \le t \le 1$, in $\mathbb{R}^2$, e confronta $L^2$ con $2E$.
:::
