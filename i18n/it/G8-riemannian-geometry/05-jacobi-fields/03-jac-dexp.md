---
title: La derivata dell'applicazione esponenziale
source: content/G8-riemannian-geometry/05-jacobi-fields/03-jac-dexp.md
source_hash: "2866cb4b"
translator: agent
reviewed_by: ""
---

Se tutte le geodetiche di una famiglia partono da $p$, allora $J$ si annulla lì, e gli altri estremi sono valori di $\exp_p$ (@fig:jac-dexp).

::: proposition prop:jac-dexp (Derivata dell'applicazione esponenziale)
Sia $v \in \mathcal{E}_p$, $w \in T_pM$ e $\gamma(t) = \exp_p(tv)$ per $0 \le t \le 1$. Il campo di Jacobi lungo $\gamma$ con $J(0) = 0$ e $J'(0) = w$ è
$$ J(t) = d(\exp_p)_{tv}(tw) . $$ {#eq:jac-dexp}
In particolare $d(\exp_p)_v(w) = J(1)$.
:::

::: proof
Sia $f(s, t) = \exp_p(t(v + sw))$. L'insieme $\mathcal{E}_p$ è aperto e contiene il segmento compatto $\{tv : 0 \le t \le 1\}$. Quindi $f$ è definita e liscia su $(-\delta, \delta) \times [0, 1]$ per un opportuno $\delta > 0$. Per $s$ fissato, la curva $t \mapsto f(s, t)$ è una geodetica. Per la parte 1 del @thm:jac-equation, $J(t) = \partial_s f(0, t)$ è un campo di Jacobi, e per la regola di derivazione composta è il secondo membro dell'@eq:jac-dexp. Vale $f(s, 0) = p$, quindi $J(0) = 0$. La curva $s \mapsto \partial_t f(s, 0) = v + sw$ resta nello spazio vettoriale $T_pM$, quindi $J'(0) = D_t \partial_s f = D_s \partial_t f = w$ in $(0, 0)$.
:::

Il lemma di Gauss è la componente tangenziale di questo enunciato. Per l'@eq:jac-tangential si ha $\langle J, \gamma' \rangle = \alpha + \beta t$, con $\alpha = 0$ e $\beta = \langle w, v \rangle$. Per $t = 1$ ottieni l'@eq:rgeo-gauss.

::: figure fig:jac-dexp {fig=g8-jac-dexp width=1.0}
(a) Un quadrato di lato $0.3$ nel piano tangente alla sfera unitaria, con il centro alla distanza $2$ da $0$. (b) La sua immagine con $\exp_p$. I lati lungo le semirette conservano la lunghezza. I lati trasversali vengono moltiplicati per circa $\frac{\sin 2}{2} = 0.455$.
:::

## Curvature costante

::: proposition prop:jac-constant (Curvatura costante)
Sia $M$ a curvatura costante $k$, e sia $\gamma$ una geodetica di velocità unitaria con $\gamma(0) = p$. Sia $w \perp \gamma'(0)$ e sia $E$ il campo parallelo lungo $\gamma$ con $E(0) = w$.

1. Il campo di Jacobi con $J(0) = 0$ e $J'(0) = w$ è $J(t) = \mathrm{sn}_k(t) E(t)$.
2. Sia $\exp_p$ un diffeomorfismo di $B_\rho(0)$ sulla sua immagine. Nelle coordinate $(r, \xi)$ con $q = \exp_p(r\xi)$, $0 < r < \rho$ e $|\xi| = 1$, la metrica è $dr^2 + \mathrm{sn}_k(r)^2 ds^2$, dove $ds^2$ è la metrica della sfera unitaria di $T_pM$.
:::

::: proof
1. Il trasporto parallelo mantiene $E \perp \gamma'$, quindi $R_\gamma E = kE$. Allora $J'' + R_\gamma J = (\mathrm{sn}_k'' + k \, \mathrm{sn}_k) E = 0$, con $J(0) = 0$ e $J'(0) = \mathrm{sn}_k'(0) E(0) = w$.

2. Sia $\Phi(r, \xi) = \exp_p(r\xi)$. Allora $d\Phi(\partial_r) = \gamma'(r)$ per la geodetica $\gamma$ con $\gamma'(0) = \xi$. Un vettore $w$ tangente alla sfera unitaria in $\xi$ è ortogonale a $\xi$, e $d\Phi(w) = d(\exp_p)_{r\xi}(rw) = J(r) = \mathrm{sn}_k(r) E(r)$. Quindi $\langle d\Phi(w), \gamma' \rangle = 0$, e $\langle d\Phi(w), d\Phi(w') \rangle = \mathrm{sn}_k(r)^2 \langle w, w' \rangle$, perché il trasporto è un'isometria.
:::

Quindi intorno a ogni punto, una metrica a curvatura costante $k$ è la metrica modello della Sezione 1.3.

Per una metrica qualsiasi, sia $J_w$ il campo di Jacobi con $J_w(0) = 0$ e $J_w'(0) = w$. Lo stesso calcolo dà la metrica in coordinate polari,
$$ \langle d\Phi(w), d\Phi(w') \rangle = \langle J_w(r), J_{w'}(r) \rangle , \qquad |d\Phi(\partial_r)| = 1 , \quad d\Phi(\partial_r) \perp d\Phi(w) . $$ {#eq:jac-polar}
Per $n = 2$ e un versore $w$ si ha $J_w = fE$, dove $E$ è un campo parallelo di modulo $1$ e $f'' + Kf = 0$. Questo è il @thm:geo-jacobi-polar.

::: example ex:jac-ellipse (Un disco che diventa un segmento)
Sia $M = S^2 \times \mathbb{R}$ e sia $\gamma$ una circonferenza massima nel fattore $S^2$. Il campo parallelo $E_1$ tangente a $S^2$ e ortogonale a $\gamma'$ soddisfa $R_\gamma E_1 = E_1$, e $E_2 = \partial_z$ soddisfa $R_\gamma E_2 = 0$. Il campo con $J'(0) = aE_1 + bE_2$ è $a \sin t \, E_1 + b t \, E_2$. Quindi $d(\exp_p)$ manda un piccolo disco ortogonale alla semiretta alla distanza $t$ in un'ellisse, con gli assi moltiplicati per $\frac{\sin t}{t}$ e $1$. Per $t = \pi$ l'ellisse è un segmento.
:::

::: check chk:jac-dexp
1. Di quale fattore $\exp_p$ su $\mathbb{H}^2$ dilata un vettore corto in $v$ con $|v| = 2$, se è ortogonale a $v$? E se è parallelo a $v$?
2. Quale campo di Jacobi descrive $d(\exp_p)_v(v)$?
3. Su una varietà a curvatura costante $k > 0$, quanto può essere grande al massimo $\rho$ nella @prop:jac-constant?
:::
