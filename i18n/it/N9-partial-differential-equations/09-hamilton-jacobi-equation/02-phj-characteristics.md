---
title: Caratteristiche che trasportano la pendenza
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/02-phj-characteristics.md
source_hash: "e5a25307"
translator: agent
reviewed_by: ""
---

Ora consideriamo un'equazione del primo ordine nella sua forma più generale,
$$ F(\nabla u, u, x) = 0 , $$ {#eq:phj-general}
dove $F(p, z, x)$ è una funzione reale di classe $C^2$ su un aperto $W \subseteq \mathbb{R}^n \times \mathbb{R} \times \mathbb{R}^n$. Per una soluzione $u$ si intende sempre che $(\nabla u(x), u(x), x) \in W$. Per l'equazione iconale con una velocità $c$ di classe $C^2$ possiamo prendere $F = \frac12 \big( |p|^2 - c(x)^{-2} \big)$.

Per un'equazione quasilineare i coefficienti danno una direzione. Qui una direzione non è visibile a prima vista, quindi deriviamo l'equazione. Sia $u$ di classe $C^2$. La derivata dell'@eq:phj-general rispetto a $x_i$ è
$$ \sum_{j=1}^n F_{p_j} u_{x_j x_i} + F_z u_{x_i} + F_{x_i} = 0 . $$ {#eq:phj-differentiated}
Questa equazione è lineare nelle derivate seconde ed è un'equazione di trasporto per $u_{x_i}$ con direzione $D_pF$. Quindi seguiamo questa direzione.

::: proposition prop:phj-characteristics (Il sistema delle caratteristiche) {lean="none: needs the symmetry of the second derivatives along a curve with the chain rule for F(Du, u, x), a long computation not done here"}
Sia $u$ una soluzione di classe $C^2$ dell'@eq:phj-general su un aperto $N \subseteq \mathbb{R}^n$, e sia $x(s)$ una soluzione in $N$ di $x' = D_pF(\nabla u(x), u(x), x)$. Allora $z(s) = u(x(s))$ e $p(s) = \nabla u(x(s))$ soddisfano, insieme a $x(s)$,
$$ x' = D_pF , \qquad z' = p \cdot D_pF , \qquad p' = -D_xF - pF_z , $$ {#eq:phj-system}
dove le derivate di $F$ sono valutate in $(p(s), z(s), x(s))$.
:::

::: proof
La prima equazione vale per ipotesi. La regola della catena dà $z' = \nabla u \cdot x' = p \cdot D_pF$ e $p_i' = \sum_j u_{x_i x_j} x_j' = \sum_j u_{x_i x_j} F_{p_j}$. Per la simmetria delle derivate seconde e per l'@eq:phj-differentiated la somma è uguale a $-F_{x_i} - F_z p_i$.
:::

Il sistema dell'@eq:phj-system ha $2n + 1$ equazioni per $2n + 1$ funzioni, e $u$ non compare. Quindi possiamo risolverlo prima di conoscere $u$. La funzione $F$ è costante lungo ogni soluzione, perché
$$ \frac{d}{ds} F(p, z, x) = D_pF \cdot (-D_xF - pF_z) + F_z \, p \cdot D_pF + D_xF \cdot D_pF = 0 . $$ {#eq:phj-constant}

::: definition def:phj-strip (Striscia caratteristica)
Una soluzione $(x(s), z(s), p(s))$ dell'@eq:phj-system con $F(p(s), z(s), x(s)) = 0$ è una **striscia caratteristica** dell'@eq:phj-general.
:::

::: lean def:phj-strip
:::

Il punto $(x(s), z(s))$ percorre una curva in $\mathbb{R}^{n+1}$, e $p(s)$ è la pendenza di un pezzetto di piano per questo punto. L'equazione $z' = p \cdot x'$ dice che la curva è tangente a questi piani. Così i pezzetti si uniscono in una striscia stretta di una superficie, come nella @fig:phj-strip.

::: figure fig:phj-strip {fig=n9-phj-strip width=0.8}
Strisce caratteristiche di $u_x u_y = u$ con $u(0, y) = y^2$. La curva spessa è la curva iniziale $z = y^2$ sull'asse $y$ per $\frac12 \le y \le \frac32$. Da quattro suoi punti parte una caratteristica, $x = 2\eta(e^s - 1)$, $y = \frac{\eta}{2}(e^s + 1)$, $z = \eta^2 e^{2s}$, con $\eta = 0.6, 0.9, 1.2, 1.5$ e $0 \le s \le 0.45$. Ogni pezzetto di piano ha pendenza $p(s)$. L'asse $z$ è disegnato con fattore $0.4$.
:::

## Dati su una superficie

Come nella @sec:pfo-quasilinear i dati sono assegnati su una superficie $x = \gamma(y)$, $y \in V \subseteq \mathbb{R}^{n-1}$, con $u(\gamma(y)) = g(y)$. Per avviare il sistema serve anche la pendenza $q(y) = \nabla u(\gamma(y))$. I dati la vincolano: la derivata di $u(\gamma(y)) = g(y)$ rispetto a $y_j$ e l'equazione danno
$$ q(y) \cdot \frac{\partial \gamma}{\partial y_j}(y) = \frac{\partial g}{\partial y_j}(y) \quad (1 \le j \le n - 1) , \qquad F(q(y), g(y), \gamma(y)) = 0 . $$ {#eq:phj-admissible}
Queste $n$ equazioni per le $n$ componenti di $q(y)$ possono non avere soluzioni, o averne più di una. Se $|\nabla u| = 1$ e $u = 0$ su una retta ce ne sono due, i due versori normali: il fronte può avanzare verso entrambi i lati. Quindi la pendenza in un punto $y_0$ fa parte dei dati.

::: theorem thm:phj-local (Esistenza e unicità locali) {lean="none: Mathlib has no method of characteristics for a fully nonlinear first-order equation"}
Sia $n \ge 2$, sia $F$ di classe $C^2$ su $W$, e siano $\gamma \colon V \to \mathbb{R}^n$ e $g \colon V \to \mathbb{R}$ di classe $C^2$ sull'aperto $V \subseteq \mathbb{R}^{n-1}$. Sia $y_0 \in V$, e $p_0 \in \mathbb{R}^n$ soddisfi l'@eq:phj-admissible in $y_0$ al posto di $q(y_0)$, con $(p_0, g(y_0), \gamma(y_0)) \in W$. Supponi che la matrice $n \times n$ con colonne
$$ \frac{\partial \gamma}{\partial y_1}(y_0) , \; \dots , \; \frac{\partial \gamma}{\partial y_{n-1}}(y_0) , \; D_pF\big( p_0, g(y_0), \gamma(y_0) \big) $$ {#eq:phj-noncharacteristic}
sia invertibile. Allora esistono degli aperti $V_0 \subseteq V$ con $y_0 \in V_0$ e $N \subseteq \mathbb{R}^n$ con $\gamma(V_0) \subseteq N$ tali che una e una sola funzione di classe $C^2$, $u \colon N \to \mathbb{R}$, soddisfa l'@eq:phj-general in $N$, $u(\gamma(y)) = g(y)$ per $y \in V_0$, e $\nabla u(\gamma(y_0)) = p_0$.
:::

::: proof
Il punto nuovo rispetto al @thm:pfo-local è il Passo 3.

Passo 1: le pendenze vicino a $y_0$. Sia $G(q, y) \in \mathbb{R}^n$ con componenti $q \cdot \gamma_{y_j}(y) - g_{y_j}(y)$ per $j < n$ e $F(q, g(y), \gamma(y))$. È di classe $C^1$, perché $\gamma$ e $g$ sono di classe $C^2$, e $G(p_0, y_0) = 0$. La derivata di $G$ rispetto a $q$ in $(p_0, y_0)$ è la trasposta della matrice dell'@eq:phj-noncharacteristic, quindi è invertibile. Per il @thm:implicit-function esiste una funzione $q$ di classe $C^1$ su una palla aperta $V_1 \ni y_0$ con $G(q(y), y) = 0$ e $q(y_0) = p_0$. Prendi $V_1$ così piccola che la matrice dell'@eq:phj-noncharacteristic, formata in $y$ con $q(y)$, sia invertibile per ogni $y \in V_1$.

Passo 2: la funzione $u$ e un campo $p$. Per $y \in V_1$ sia $(X, Z, P)(y, s)$ la soluzione dell'@eq:phj-system con valore $(\gamma(y), g(y), q(y))$ in $s = 0$. Il secondo membro del sistema è di classe $C^1$, poiché $F$ è di classe $C^2$. Per il @cor:dep-ck, $X, Z, P$ sono di classe $C^1$ in $(y, s)$ vicino a $V_1 \times \{0\}$. La derivata di $X$ in $(y_0, 0)$ è la matrice dell'@eq:phj-noncharacteristic. Per il @thm:inverse-function esistono una palla aperta $V_0 \subseteq V_1$ intorno a $y_0$ e un $\varepsilon > 0$ tali che $X$ applica $B = V_0 \times (-\varepsilon, \varepsilon)$ in modo biunivoco su un aperto $N$. La derivata è invertibile in ogni punto di $B$, e l'inversa è di classe $C^1$. Sia $u = Z \circ X^{-1}$ e $p = P \circ X^{-1}$ su $N$. Entrambe sono di classe $C^1$, e $F(P, Z, X) = 0$ su $B$ per l'@eq:phj-constant.

Passo 3: $p = \nabla u$. Il sistema contiene $Z_s = P \cdot X_s$. Affermiamo che anche $r_j = Z_{y_j} - P \cdot X_{y_j}$ è $0$ su $B$ per $j < n$. In $s = 0$ questa è la prima parte dell'@eq:phj-admissible. Le derivate $X_s$ e $Z_s$ sono funzioni di classe $C^1$ di $(y, s)$, per il sistema. Quindi $X_{y_j}(y, s) = \gamma_{y_j}(y) + \int_0^s (X_s)_{y_j} \, d\sigma$ (@lem:li-differentiate-under), e $X_{y_j}$ ha derivata $(X_s)_{y_j}$ rispetto a $s$. Lo stesso vale per $Z$. Perciò $\partial_s r_j = (P \cdot X_s)_{y_j} - P_s \cdot X_{y_j} - P \cdot (X_s)_{y_j} = P_{y_j} \cdot X_s - P_s \cdot X_{y_j}$. Sostituisci $X_s = D_pF$ e $P_s = -D_xF - PF_z$, e poi la derivata di $F(P, Z, X) = 0$ rispetto a $y_j$:
$$ \partial_s r_j = P_{y_j} \cdot D_pF + D_xF \cdot X_{y_j} + F_z P \cdot X_{y_j} = -F_z Z_{y_j} + F_z P \cdot X_{y_j} = -F_z r_j . $$
Questa è un'equazione differenziale lineare in $s$ con dato iniziale $0$, quindi $r_j = 0$.

Ora deriva $u(X(y, s)) = Z(y, s)$. Per ciascuno degli $n$ parametri ottieni $\nabla u(X) \cdot \partial X = \partial Z = P \cdot \partial X$. Gli $n$ vettori $\partial X$ formano una base di $\mathbb{R}^n$, quindi $\nabla u(X) = P$, cioè $\nabla u = p$ su $N$.

Passo 4: $u$ è una soluzione. Poiché $p$ è di classe $C^1$, $u$ è di classe $C^2$. In $x = X(y, s)$ vale $F(\nabla u, u, x) = F(P, Z, X) = 0$. Inoltre $u(\gamma(y)) = Z(y, 0) = g(y)$ e $\nabla u(\gamma(y_0)) = q(y_0) = p_0$.

Passo 5: unicità. Sia $v$ un'altra soluzione di classe $C^2$ su $N$ con queste proprietà. Le sue pendenze $\tilde q(y) = \nabla v(\gamma(y))$ soddisfano $G(\tilde q(y), y) = 0$, e $\tilde q(y_0) = p_0$. L'insieme degli $y \in V_0$ con $\tilde q(y) = q(y)$ è chiuso in $V_0$ e non vuoto. È anche aperto: vicino a un suo punto $y_1$ il teorema della funzione implicita in $(q(y_1), y_1)$ dice che $G(\cdot, y) = 0$ ha un'unica soluzione vicino a $q(y_1)$. Poiché la palla $V_0$ è connessa, $\tilde q = q$. Ora sia $x(s)$ la soluzione di $x' = D_pF(\nabla v(x), v(x), x)$ con $x(0) = \gamma(y)$. Per la @prop:phj-characteristics la terna $(x, v(x), \nabla v(x))$ risolve l'@eq:phj-system, con dato iniziale $(\gamma(y), g(y), q(y))$. Per l'unicità (@lem:exu-uniqueness) coincide con $(X, Z, P)(y, s)$ finché esiste. Esiste per $|s| < \varepsilon$, poiché $x(s)$ resta in un compatto di $N$ su ogni intervallo più piccolo, come nel Passo 4 della dimostrazione del @thm:pfo-local. Quindi $v(X(y, s)) = Z(y, s) = u(X(y, s))$ su $B$, e $v = u$.
:::

::: example ex:phj-product (Un prodotto di due derivate)
Considera $u_x u_y = u$ nel piano, con $u(0, y) = y^2$. Qui $F = p_1p_2 - z$, e il sistema è
$$ x' = p_2 , \quad y' = p_1 , \quad z' = 2p_1p_2 , \quad p_1' = p_1 , \quad p_2' = p_2 . $$
Nel punto $(0, \eta)$ i dati danno $p_2 = 2\eta$, e l'equazione dà $p_1p_2 = \eta^2$, quindi $p_1 = \frac{\eta}{2}$ per $\eta \ne 0$. La matrice dell'@eq:phj-noncharacteristic ha colonne $(0, 1)$ e $(p_2, p_1)$ e determinante $-2\eta \ne 0$. La soluzione del sistema è
$$ x = 2\eta (e^s - 1) , \qquad y = \tfrac{\eta}{2} (e^s + 1) , \qquad z = \eta^2 e^{2s} . $$
Poiché $\frac x2 + 2y = 2\eta e^s$, ottieni $u = z = \frac{1}{16} (x + 4y)^2$. Verifica: $u_x u_y = \frac{x + 4y}{8} \cdot \frac{x + 4y}{2} = u$.
:::

Per un'equazione quasilineare $F = a(x, z) \cdot p - c(x, z)$. Le prime due equazioni dell'@eq:phj-system diventano allora $x' = a$ e $z' = c$, senza $p$, e siamo di nuovo alla @def:pfo-characteristic-system. Lì bastavano dati di classe $C^1$. Qui la pendenza è parte del dato iniziale e deve essere di classe $C^1$ in $y$, quindi i dati devono essere di classe $C^2$.

::: check chk:phj-characteristics
1. Scrivi il sistema dell'@eq:phj-system per $u_{x_1} + (u_{x_2})^2 = 0$.
2. Quali pendenze $q$ dà l'@eq:phj-admissible per $u_x^2 + u_y^2 = 4$ con $u(x, 0) = x$? Con $u(x, 0) = 3x$?
:::
