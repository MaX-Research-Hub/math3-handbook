---
title: Volumi
source: content/G8-riemannian-geometry/05-jacobi-fields/06-jac-volume.md
source_hash: "500cab07"
translator: agent
reviewed_by: ""
---

Sia $n \ge 2$ e sia $\gamma \colon [0, b] \to M$ una geodetica di velocità unitaria da $p$. Le colonne della matrice $A$ dell'@eq:jac-matrix sono una base dei campi di Jacobi che si annullano in $p$ e sono ortogonali a $\gamma'$, e
$$ A'' + R_\gamma A = 0 , \qquad A(0) = 0 , \quad A'(0) = 1 , $$ {#eq:jac-matrix-equation}
dove $R_\gamma$ indica anche la sua matrice su $\gamma'^\perp$ nel riferimento $E_1, \dots, E_{n-1}$.

## Il significato del determinante

::: definition def:jac-density (Densità di volume)
La funzione $\theta(t) = \det A(t)$ è la **densità di volume in coordinate polari geodetiche** lungo $\gamma$. Per la geodetica con $\gamma'(0) = \xi$ scriviamo $\theta(t, \xi)$.
:::

Non dipende dal riferimento, poiché un altro riferimento trasforma $A$ in $BAB^{-1}$ con una matrice ortogonale costante $B$. Supponi che $\exp_p$ mandi in modo diffeomorfo $B_\rho(0)$ sulla sua immagine $B_\rho(p)$, e sia $\Phi(r, \xi) = \exp_p(r\xi)$ come nella @prop:jac-constant. Per l'@eq:jac-polar $d\Phi$ manda una base ortonormale $\partial_r, E_1(0), \dots, E_{n-1}(0)$ in $\gamma'(r), J_1(r), \dots, J_{n-1}(r)$. Questi generano un parallelepipedo di volume $|\det A(r)|$. Quindi per ogni funzione continua $F$ a supporto compatto in $B_\rho(p)$
$$ \int_{B_\rho(p)} F \, dV_g = \int_{S^{n-1}} \int_0^\rho F(\exp_p(r\xi)) \, \theta(r, \xi) \, dr \, d\xi . $$ {#eq:jac-polar-volume}
Qui $d\xi$ è la misura della sfera unitaria di $T_pM$, e $\theta > 0$ per $0 < r < \rho$ per la proposizione seguente.

::: example ex:jac-densities (Gli spazi modello di dimensione 3)
Per curvatura costante $k$ si ha $A = \mathrm{sn}_k(t) \cdot 1$, quindi $\theta = \mathrm{sn}_k(t)^{n-1}$. Per $n = 3$ questo dà $\sin^2 r$ su $S^3$, $r^2$ su $\mathbb{R}^3$ e $\sinh^2 r$ su $\mathbb{H}^3$. La palla di raggio $r$ in $S^3$ ha volume $4\pi \int_0^r \sin^2 s \, ds = 2\pi(r - \sin r \cos r)$, come nell'@ex:rcur-balls.
:::

## L'equazione radiale di curvatura

::: proposition prop:jac-radial (La matrice $A'A^{-1}$)
Supponi che non ci siano punti coniugati di $p$ su $\gamma$ per $0 < t < t_1$. Su questo intervallo $\det A > 0$ e la matrice $U = A' A^{-1}$ è simmetrica e soddisfa
$$ U' + U^2 + R_\gamma = 0 . $$ {#eq:jac-radial}
Per $t \to 0$ si ha $U = \frac{1}{t} \cdot 1 - \frac{t}{3} R_\gamma(0) + O(t^2)$.
:::

::: proof
Per $t > 0$ piccolo si ha $\det A(t) = t^{n-1}(1 + O(t)) > 0$. Non ha zero in $(0, t_1)$, quindi resta positiva. Moltiplica $A'^{\mathsf{T}} A = A^{\mathsf{T}} A'$ (@eq:jac-lagrange) a sinistra per $(A^{-1})^{\mathsf{T}}$ e a destra per $A^{-1}$. Il risultato è $U^{\mathsf{T}} = U$. La derivata di $A^{-1}$ è $-A^{-1} A' A^{-1}$, quindi
$$ U' = A'' A^{-1} - A' A^{-1} A' A^{-1} = -R_\gamma - U^2 . $$
Come nella @prop:jac-taylor, $A = t - \frac{t^3}{6} R_\gamma(0) + O(t^4)$ e $A' = 1 - \frac{t^2}{2} R_\gamma(0) + O(t^3)$. Quindi $U = \frac{1}{t} \big( 1 - \frac{t^2}{2} R_\gamma(0) \big) \big( 1 + \frac{t^2}{6} R_\gamma(0) \big) + O(t^2)$.
:::

Chiamiamo l'@eq:jac-radial l'**equazione radiale di curvatura**. La matrice $U$ è l'operatore di forma delle sfere attorno a $p$. Sia $X = \partial_r$ il campo unitario lungo le semirette di una palla normale. Un vettore $J(t)$ tangente alla sfera di raggio $t$ proviene da una famiglia $f(s, t)$ di semirette, e $\nabla_J X = D_s \partial_t f = J' = UJ$. Quindi $U = -S_X$ nella notazione della @def:rcur-second-form. In $\mathbb{R}^n$ è $\frac{1}{t}$, la curvatura della sfera di raggio $t$.

## Una disuguaglianza con la curvatura di Ricci

::: proposition prop:jac-volume-density (Concavità della densità)
Sia $n \ge 2$ e supponi che non ci siano punti coniugati di $p$ su $\gamma$ per $0 < t < t_1$. Su questo intervallo
$$ \big( \theta^{1/(n-1)} \big)'' \le -\frac{\operatorname{Ric}(\gamma', \gamma')}{n - 1} \, \theta^{1/(n-1)} . $$ {#eq:jac-density-inequality}
C'è uguaglianza in $t$ esattamente quando $U(t)$ è un multiplo dell'identità.
:::

::: proof
Per la @prop:jac-radial $\theta > 0$ e $U$ è simmetrica. La derivata di un determinante è $\theta' = \theta \operatorname{tr}(A'A^{-1}) = \theta \, h$ con $h = \operatorname{tr} U$. La traccia dell'@eq:jac-radial è
$$ h' = -\operatorname{tr} U^2 - \operatorname{Ric}(\gamma', \gamma') , $$ {#eq:jac-trace}
perché $\operatorname{tr} R_\gamma = \sum_a \langle R(E_a, \gamma')\gamma', E_a \rangle = \operatorname{Ric}(\gamma', \gamma')$. Siano $\mu_1, \dots, \mu_{n-1}$ gli autovalori della matrice simmetrica $U$. Per la disuguaglianza di Cauchy-Schwarz
$$ h^2 = \Big( \sum_a \mu_a \Big)^2 \le (n - 1) \sum_a \mu_a^2 = (n-1) \operatorname{tr} U^2 , $$
con uguaglianza esattamente quando tutti i $\mu_a$ sono uguali. Sia $\varphi = \theta^{1/(n-1)}$. Allora $\varphi' = \frac{h}{n-1} \varphi$ e
$$ \varphi'' = \frac{\varphi}{n-1} \Big( h' + \frac{h^2}{n-1} \Big) \le \frac{\varphi}{n-1} \big( h' + \operatorname{tr} U^2 \big) = -\frac{\operatorname{Ric}(\gamma', \gamma')}{n-1} \, \varphi . $$
:::

Negli spazi di curvatura costante $\varphi = \mathrm{sn}_k$ e c'è uguaglianza. Se $\operatorname{Ric} \ge 0$, allora $\varphi$ è concava fino al primo punto coniugato. Per $\mathbb{H}^n$ questo non vale, poiché $\sinh$ è convessa. Dopo il primo punto coniugato $\theta$ può essere negativa.

::: example ex:jac-product-density (Semirette in $S^2 \times \mathbb{R}$)
Sia $\gamma' = s \, e + c \, \partial_z$ con un versore $e$ tangente a $S^2$, $s > 0$ e $s^2 + c^2 = 1$. Sia $E_1 \perp e$ tangente a $S^2$ e $E_2 = c \, e - s \, \partial_z$. Per l'@eq:rcur-product $R_\gamma E_1 = s^2 E_1$ e $R_\gamma E_2 = 0$. Quindi i campi di Jacobi sono $\frac{\sin st}{s} E_1$ e $t E_2$, e
$$ \theta(t) = \frac{t \sin st}{s} , \qquad \operatorname{Ric}(\gamma', \gamma') = s^2 . $$ {#eq:jac-product-density}
Il primo punto coniugato è in $t = \frac{\pi}{s}$. Fino a questo punto $\varphi = \theta^{1/2}$ è concava e sta sotto la soluzione $\mathrm{sn}_{s^2/2}$ dell'equazione con uguaglianza, come nella soluzione dell'@exr:jac-hundred (@fig:jac-density).
:::

::: figure fig:jac-density {fig=g8-jac-density width=1.0}
La funzione $\theta^{1/2}$ lungo le semirette di $S^2 \times \mathbb{R}$, per (a) $s = 1$ e (b) $s = \frac{1}{2}$, fino al primo punto coniugato $\frac{\pi}{s}$. È concava. La curva tratteggiata è $\mathrm{sn}_{s^2/2}$, la soluzione con uguaglianza nell'@eq:jac-density-inequality.
:::

::: check chk:jac-volume
1. Calcola $U$ e $\theta$ su una sfera di raggio $a$ in dimensione $n$.
2. Supponi $\operatorname{Ric} \ge 0$. Dimostra che $\theta(t) \le t^{n-1}$ fino al primo punto coniugato.
3. Dove nella dimostrazione dell'@eq:jac-density-inequality si usa che $U$ è simmetrica?
:::
