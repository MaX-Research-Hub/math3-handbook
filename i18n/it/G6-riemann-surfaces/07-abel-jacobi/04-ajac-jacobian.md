---
title: La jacobiana
source: content/G6-riemann-surfaces/07-abel-jacobi/04-ajac-jacobian.md
source_hash: "b598b2c9"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che i vettori dei periodi formano un reticolo, e manda la superficie nel quoziente di $\mathbb{C}^g$ per questo reticolo.

## Il reticolo dei periodi

Sia $X$ una superficie di Riemann compatta di genere $g$ e $\omega_1, \dots, \omega_g$ una base di $\Omega(X)$. Per una classe $c \in H_1(X, \mathbb{Z})$ sia $\Pi(c) = \big( \int_c \omega_1, \dots, \int_c \omega_g \big) \in \mathbb{C}^g$. L'insieme $\Lambda = \{ \Pi(c) : c \in H_1(X, \mathbb{Z}) \}$ è un sottogruppo di $\mathbb{C}^g$. Un *reticolo* in $\mathbb{C}^g$ è un sottogruppo $\mathbb{Z} v_1 + \dots + \mathbb{Z} v_{2g}$, dove $v_1, \dots, v_{2g}$ sono linearmente indipendenti su $\mathbb{R}$.

::: theorem thm:ajac-lattice (Il reticolo dei periodi) {lean="none: the proof uses the period matrix and the bilinear relations of Riemann, which Mathlib does not have"}
L'insieme $\Lambda$ è un reticolo in $\mathbb{C}^g$ e $\Pi \colon H_1(X, \mathbb{Z}) \to \Lambda$ è un isomorfismo. Se $\omega_1, \dots, \omega_g$ è la base normalizzata di una base canonica di omologia con matrice dei periodi $Z$, allora $\Lambda = \mathbb{Z}^g + Z \mathbb{Z}^g$.
:::

::: proof
Sia $c_1, \dots, c_{2g}$ una base di $H_1(X, \mathbb{Z})$. I vettori $\Pi(c_i)$ generano $\Lambda$. Supponi che $\sum_i r_i \Pi(c_i) = 0$ con $r_i \in \mathbb{R}$. Allora $\sum_i r_i \int_{c_i} \omega = 0$ per ogni $\omega \in \Omega(X)$. Gli $r_i$ sono reali, quindi la stessa relazione vale per $\bar\omega$ e quindi per ogni somma $\alpha + \bar\beta$ con $\alpha, \beta \in \Omega(X)$. Per la parte 3 del @thm:hodg-dimension esiste una somma di questo tipo con $\int_{c_i} (\alpha + \bar\beta) = r_i$ per ogni $i$. Allora $\sum_i r_i^2 = 0$ e tutti gli $r_i$ sono $0$.

Nella base normalizzata $\Pi(a_k) = (\delta_{k1}, \dots, \delta_{kg})$ è un versore e $\Pi(b_k) = (Z_{k1}, \dots, Z_{kg})$ è la riga $k$ di $Z$. Per la @prop:ajac-symmetric è anche la colonna $k$.
:::

## La jacobiana e l'applicazione nella jacobiana

::: definition def:ajac-jacobian (Jacobiana) {lean="none: the definition uses the lattice of the periods of holomorphic differentials, which Mathlib does not have"}
La **jacobiana di una superficie di Riemann compatta** $X$ è il gruppo quoziente $\operatorname{Jac} X = \mathbb{C}^g / \Lambda$. Si chiama anche varietà jacobiana di $X$.
:::

Come gruppo di Lie reale, $\operatorname{Jac} X \cong \mathbb{R}^{2g}/\mathbb{Z}^{2g}$ è compatto e connesso. Le palle piccole di $\mathbb{C}^g$ vanno in $\operatorname{Jac} X$ in modo iniettivo, e le applicazioni inverse sono carte. Le loro funzioni di transizione sono traslazioni per elementi di $\Lambda$. Quindi $\operatorname{Jac} X$ è una varietà complessa di dimensione $g$ e le operazioni di gruppo sono olomorfe. L'applicazione quoziente $\mathbb{C}^g \to \operatorname{Jac} X$ è un rivestimento. Un'altra base di $\Omega(X)$ trasforma $\mathbb{C}^g$ mediante un'applicazione lineare invertibile che manda il reticolo vecchio in quello nuovo, quindi le jacobiane delle due basi sono isomorfe come gruppi di Lie complessi. Per $g = 0$ la jacobiana è un punto.

::: definition def:ajac-abel-jacobi (Applicazione di Abel-Jacobi) {lean="none: the definition integrates holomorphic differentials along paths on the surface, and Mathlib has no differential forms on a manifold"}
Sia $p_0 \in X$. L'**applicazione di Abel-Jacobi di una superficie di Riemann** $X$ con punto base $p_0$ è
$$ A \colon X \to \operatorname{Jac} X , \qquad A(p) = \Big( \int_{p_0}^p \omega_1 , \dots , \int_{p_0}^p \omega_g \Big) \bmod \Lambda , $$ {#eq:ajac-abel-jacobi}
dove tutti i $g$ integrali usano lo stesso cammino. Per un divisore $D = \sum_p n_p \, p$ su $X$ poni $A(D) = \sum_p n_p A(p)$.
:::

Il valore $A(p)$ non dipende dal cammino, poiché due cammini da $p_0$ a $p$ differiscono per un cammino chiuso, il cui vettore appartiene a $\Lambda$. L'applicazione $D \mapsto A(D)$ è un omomorfismo $\operatorname{Div}(X) \to \operatorname{Jac} X$. Se si sostituisce $p_0$ con $p_1$, allora $A(p)$ cambia della costante $-A(p_1)$ e $A(D)$ di $- \deg(D) \, A(p_1)$. Quindi sui divisori di grado $0$ l'applicazione $A$ non dipende dal punto base.

Se $D$ ha grado $0$, si può scrivere $D = \sum_k (p_k - q_k)$ con punti che si possono ripetere, e si possono scegliere cammini $\gamma_k$ da $q_k$ a $p_k$. Allora
$$ A(D) = \sum_k \Pi(\gamma_k) \bmod \Lambda , \qquad \Pi(\gamma) = \Big( \int_\gamma \omega_1, \dots, \int_\gamma \omega_g \Big) . $$ {#eq:ajac-chain}

In una carta $z$ su un disco vicino a $p$ sia $\omega_j = h_j(z) \, dz$ e sia $H_j$ una primitiva di $h_j$. Lì $A$ è l'applicazione $z \mapsto (H_1(z), \dots, H_g(z))$ a meno di una costante, modulo $\Lambda$. Quindi $A$ è olomorfa e la sua derivata in $p$ è il vettore
$$ \big( h_1(p), \dots, h_g(p) \big) . $$ {#eq:ajac-derivative}
Se $g \geq 1$, qualche differenziale olomorfo non è $0$ in $p$ (@prop:rroc-canonical), quindi questo vettore non è $0$. Un'applicazione olomorfa da una superficie di Riemann a una varietà complessa è un'*immersione* se la sua derivata non è mai $0$. Quindi per $g \geq 1$ l'applicazione di Abel-Jacobi è un'immersione.

::: proposition prop:ajac-torus-period (Il toro) {lean="none: the statement uses a canonical homology basis and the Abel-Jacobi map, which Mathlib does not have"}
Sia $\operatorname{Im} \tau > 0$, sia $X = \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ e siano $a$ e $b$ le classi dei cammini $t \mapsto [t]$ e $t \mapsto [t\tau]$, $0 \leq t \leq 1$. Allora $a, b$ è una base canonica di omologia, $dz$ è la base normalizzata di $\Omega(X)$ e $Z = (\tau)$. La jacobiana di $X$ è $X$ e $A(p) = p - p_0$.
:::

::: proof
Scrivi $z = s + t \tau$ con $s, t \in \mathbb{R}$. Le forme $ds$ e $dt$ sono chiuse su $X$ e $\int_X ds \wedge dt = 1$, poiché $\operatorname{Im} \tau > 0$. Per $\eta_a = - dt$ e $\eta_b = ds$ si ha $\int_X \eta_a \wedge ds = 1 = \int_a ds$ e $\int_X \eta_a \wedge dt = 0 = \int_a dt$, e nello stesso modo $\int_X \eta_b \wedge \theta = \int_b \theta$ per $\theta = ds, dt$. Ogni forma chiusa è una combinazione di $ds$, $dt$ e una forma esatta, quindi queste sono le forme dell'@eq:ajac-dual-form. Quindi $a \cdot b = \int_a \eta_b = \int_a ds = 1$. Per la parte 2 della @prop:ajac-intersection, $a, b$ è una base, ed è canonica. Inoltre $\int_a dz = 1$ e $\int_b dz = \tau$. Il reticolo dei periodi è $\mathbb{Z} + \tau\mathbb{Z}$ e l'ultima affermazione è l'@eq:ajac-torus-map.
:::

La @fig:ajac-lattice mostra il reticolo in genere $1$ e, in $\mathbb{C}^2$, il reticolo di un prodotto di due tori. Qui non studiamo quali reticoli in $\mathbb{C}^g$ sono reticoli dei periodi di superfici.

::: figure fig:ajac-lattice {fig=g6-ajac-lattice width=0.95}
Reticoli dei periodi. (a) Il reticolo $\mathbb{Z} + \tau\mathbb{Z}$ di un toro in $\mathbb{C}$. (b) Per la matrice diagonale $Z$ con elementi $\tau_1, \tau_2$ un punto del reticolo $\mathbb{Z}^2 + Z\mathbb{Z}^2$ in $\mathbb{C}^2$ è una coppia di punti (colorati), uno di $\mathbb{Z} + \tau_1\mathbb{Z}$ e uno di $\mathbb{Z} + \tau_2\mathbb{Z}$.
:::

::: example ex:ajac-two-torsion (Punti di ordine 2)
Sia $X$ la superficie $y^2 = x^5 - 1$, con punto base $p_0 = \infty$, e sia $\sigma(x, y) = (x, -y)$. Poiché $\sigma^* \omega_j = - \omega_j$ e $\sigma(\infty) = \infty$, si ha $A(\sigma(p)) = - A(p)$. Un punto di ramificazione $w_k = (\zeta^k, 0)$ è fisso per $\sigma$, quindi $2 A(w_k) = 0$ in $\operatorname{Jac} X$. Per l'@ex:ajac-half-periods, $A(w_1) - A(w_0)$ è la classe di metà del vettore $\Pi(\pm c_1)$ del reticolo. Poiché $c_1$ è un elemento di una base di $H_1(X, \mathbb{Z})$, la metà del suo vettore non appartiene a $\Lambda$ e $A(w_1) \neq A(w_0)$.
:::

::: check chk:ajac-jacobian
1. Dove nella dimostrazione del @thm:ajac-lattice si usa che i coefficienti $r_i$ sono reali?
2. Sia $X$ di genere $g \geq 1$. Quanti punti $x \in \operatorname{Jac} X$ soddisfano $2x = 0$?
3. Sia $D = p + q$ su una superficie di genere $1$. Come cambia $A(D)$ se il punto base passa da $p_0$ a $p_1$?
:::
