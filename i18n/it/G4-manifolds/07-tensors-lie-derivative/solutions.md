---
title: Soluzioni
source: content/G4-manifolds/07-tensors-lie-derivative/solutions.md
source_hash: "e5f03c6d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tlie-covectors
1. $F^*(x \, dy) = (s + t) \, d(st) = (s + t)(t \, ds + s \, dt)$. Quindi le componenti sono $(s + t)t$ e $(s + t)s$.
2. $\int_c x \, dy = \int_0^{2\pi} \cos t \cdot \cos t \, dt = \pi$. Un differenziale $df$ ha integrale $0$ lungo ogni curva chiusa, per la regola 2. Quindi $x \, dy$ lì non è un differenziale.
3. Sì. $\partial(2xy)/\partial y = 2x = \partial(x^2)/\partial x$, quindi vale l'@eq:tlie-closed, e infatti $\omega = d(x^2 y)$.
:::

::: answer chk:tlie-tensor-bundles
1. $\dim T^3(V^*) = 2^3 = 8$. I tensori simmetrici di ordine $2$ su $\mathbb{R}^3$ hanno dimensione $3 \cdot 4/2 = 6$.
2. No: $(dx \otimes dy)(\partial_x, \partial_y) = 1$ e $(dx \otimes dy)(\partial_y, \partial_x) = 0$. Per l'@eq:tlie-symmetric-product, $dx \otimes dy = dx \, dy + \frac12 (dx \otimes dy - dy \otimes dx)$.
3. $c^* dx = -\sin s \, ds$ e $c^* dy = \cos s \, ds$. Quindi $c^*(dx^2 + dy^2) = (\sin^2 s + \cos^2 s) \, ds^2 = ds^2$ e $c^*(x \, dx + y \, dy) = (-\cos s \sin s + \sin s \cos s) \, ds = 0$.
:::

::: answer chk:tlie-metrics
1. Il primo è $(du + dv)^2$ e $g(\partial_u - \partial_v, \partial_u - \partial_v) = 0$. Quindi non è definito positivo e non è una metrica. Il secondo ha matrice $\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}$, con determinante $3/4 > 0$ e primo elemento $1 > 0$. È una metrica.
2. $\psi(x, y) = (x, y, x^2 + y^2)$ ha $\psi_x = (1, 0, 2x)$ e $\psi_y = (0, 1, 2y)$. Quindi $g = (1 + 4x^2) \, dx^2 + 8xy \, dx \, dy + (1 + 4y^2) \, dy^2$.
3. La lunghezza è $\int_0^1 2/(1 + t^2) \, dt = 2\arctan 1 = \pi/2$. La curva $\varphi_N^{-1}(t, 0) = (2t/(1 + t^2), 0, (t^2 - 1)/(t^2 + 1))$ percorre un meridiano dal polo sud all'equatore, un quarto di una circonferenza massima.
:::

::: answer chk:tlie-gradient
1. $(\partial_x)^\flat = 4 \, dx$ e $(dx)^\sharp = \frac14 \partial_x$. La matrice inversa è $\operatorname{diag}(\frac14, 1)$, quindi $\operatorname{grad}(x + y) = \frac14 \partial_x + \partial_y$.
2. $\operatorname{grad} h = \mathbf{e}_3 - 0.8 \, p = (-0.48, 0, 0.36)$. Il suo prodotto scalare con $p$ è $-0.288 + 0.288 = 0$, quindi è tangente.
3. $df = -\sin v \, dv$ e $g^{vv} = 1/b^2$, quindi $\operatorname{grad} f = -(\sin v/b^2) \, \partial_v$.
:::

::: answer chk:tlie-lie-derivative
1. $\theta_t^* f = (e^t x)^2 = e^{2t} x^2$, con derivata $2x^2$ in $t = 0$. Inoltre $Xf = x \cdot 2x = 2x^2$.
2. $\theta_t^* dx = d(x) = dx$ e $\theta_t^* dy = d(y + tx) = dy + t \, dx$. Quindi $\mathcal{L}_X dx = 0$ e $\mathcal{L}_X dy = dx$.
3. Il flusso è $\theta_t(\mathbf{x}) = e^t \mathbf{x}$. Allora $\theta_t^*(dx^2 + dy^2) = e^{2t}(dx^2 + dy^2)$ e $\mathcal{L}_S(dx^2 + dy^2) = 2(dx^2 + dy^2)$.
:::

::: answer chk:tlie-formulas
1. $Xx = -y$ e $Xy = x$. Per la regola del prodotto e la @prop:tlie-lie-d, $\mathcal{L}_X(x \, dy) = (Xx) \, dy + x \, d(Xy) = -y \, dy + x \, dx$.
2. $\mathcal{L}_X(df) = d(Xf) = d0 = 0$. Il viceversa è falso: per $X = \partial_x$ e $f = x$, $\mathcal{L}_X dx = d(1) = 0$ ma $Xf = 1$. In generale $\mathcal{L}_X df = 0$ dice che $Xf$ è localmente costante.
3. Qui $X^1 = x$ e $X^2 = 0$, e $\bar{g}$ ha componenti costanti. L'@eq:tlie-lie-2-tensor dà $(\mathcal{L}_X \bar{g})_{ij} = \partial_i X^j + \partial_j X^i$, quindi $\mathcal{L}_X \bar{g} = 2 \, dx^2$. Questo non è $0$, quindi il flusso $(x, y) \mapsto (e^t x, y)$ non è composto di isometrie, per il @thm:tlie-invariance. Dilata la direzione $x$.
:::

::: answer chk:tlie-killing
1. $\partial_x$ e $-y \, \partial_x + x \, \partial_y$ sono campi di Killing: le loro matrici $DX$ sono $0$ e $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, tutte e due antisimmetriche. Per $x \, \partial_x$, $\mathcal{L}_X \bar{g} = 2 \, dx^2$. Per $y \, \partial_x + x \, \partial_y$ la matrice $DX$ è simmetrica e $\mathcal{L}_X \bar{g} = 2(dx \otimes dy + dy \otimes dx)$.
2. Per il @thm:tlie-killing-sphere un campo di Killing è $V_{\mathbf{a}}$, e $V_{\mathbf{a}}(\mathbf{e}_3) = \mathbf{a} \times \mathbf{e}_3 = \mathbf{0}$ esattamente quando $\mathbf{a}$ è un multiplo di $\mathbf{e}_3$. Quindi sono i campi $c \, L_z$.
3. $4 \cdot 5/2 = 10$: $6$ rotazioni e $4$ traslazioni, per la @prop:tlie-killing-plane.
:::

## Esercizi

::: solution exr:tlie-dtheta-components
Con $dx = \cos t \, dr - r\sin t \, dt$ e $dy = \sin t \, dr + r\cos t \, dt$,
$$ x \, dy - y \, dx = r\cos t \, (\sin t \, dr + r\cos t \, dt) - r\sin t \, (\cos t \, dr - r\sin t \, dt) = r^2 \, dt . $$
Quindi le componenti sono $0$ e $r^2$. Per il campo di rotazione, $\eta(X) = x \cdot x - y \cdot (-y) = x^2 + y^2$. Per il campo di dilatazione, $\eta(S) = x \cdot y - y \cdot x = 0$. Il test @eq:tlie-closed non è soddisfatto, poiché $\partial(-y)/\partial y = -1$ e $\partial x/\partial x = 1$. Quindi $\eta$ non è un differenziale su nessun insieme aperto. Osserva che $\eta/(x^2 + y^2)$ è la forma angolare $\omega$.
:::

::: solution exr:tlie-equator-length
La curva $c$ ha velocità $|c'| = 1$ e $D = 2$, quindi la sua lunghezza è $\int_0^{2\pi} 2 \cdot 1/2 \, dt = 2\pi$. I punti con $u^2 + v^2 = 1$ hanno $z = 1 - 2/D = 0$, quindi $c$ percorre una volta l'equatore. Per $c_\rho$, la velocità è $\rho$ e $D = 1 + \rho^2$, quindi la lunghezza è $4\pi\rho/(1 + \rho^2)$. La sua derivata rispetto a $\rho$ è $4\pi(1 - \rho^2)/(1 + \rho^2)^2$, quindi la lunghezza massima $2\pi$ si ottiene per $\rho = 1$, sull'equatore.
:::

::: solution exr:tlie-lie-function
Il flusso è $\theta_t(x, y) = (e^t x, e^{2t} y)$. Allora $\theta_t^* f = (e^t x)^2 e^{2t} y = e^{4t} x^2 y$, con derivata $4x^2 y$ in $t = 0$. Inoltre $Xf = x \cdot 2xy + 2y \cdot x^2 = 4x^2 y$. Inoltre $\theta_t^* dx = e^t \, dx$ e $\theta_t^* dy = e^{2t} \, dy$. Quindi $\theta_t^*(dx \otimes dy) = e^{3t} \, dx \otimes dy$ e $\mathcal{L}_X(dx \otimes dy) = 3 \, dx \otimes dy$.
:::

::: solution exr:tlie-polar-metric
1. La matrice è $\operatorname{diag}(1, r^2)$. Quindi $(\partial_r)^\flat = dr$, $(\partial_t)^\flat = r^2 \, dt$, $(dr)^\sharp = \partial_r$ e $(dt)^\sharp = r^{-2} \, \partial_t$.
2. $df = f_r \, dr + f_t \, dt$, e la matrice inversa è $\operatorname{diag}(1, r^{-2})$. Quindi $\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$.
3. $\operatorname{grad} t = r^{-2} \, \partial_t$. In coordinate cartesiane $\partial_t = -y \, \partial_x + x \, \partial_y$, quindi $\operatorname{grad} t = (-y \, \partial_x + x \, \partial_y)/(x^2 + y^2)$. Questo è il gradiente euclideo dell'angolo. La sua lunghezza è $1/r$.
:::

::: solution exr:tlie-round-stereo
1. Sia $\sigma(x, y, z) = (x, y, -z)$. È ortogonale, quindi è un'isometria della metrica rotonda per l'@ex:tlie-sphere-isometries. Inoltre $\varphi_N(\sigma(x, y, z)) = (x, y)/(1 + z) = \varphi_S(x, y, z)$. Quindi $\varphi_S^{-1} = \sigma \circ \varphi_N^{-1}$ e $(\varphi_S^{-1})^* g = (\varphi_N^{-1})^* \sigma^* g = (\varphi_N^{-1})^* g$. Questa è l'@eq:tlie-round-metric nelle coordinate $\mathbf{w}$.
2. Sia $\mathbf{w} = \mathbf{u}/|\mathbf{u}|^2$. La sua matrice delle derivate parziali è $J = |\mathbf{u}|^{-2} (I - 2\mathbf{u}\mathbf{u}^{\mathsf T}/|\mathbf{u}|^2)$. La matrice tra parentesi è una riflessione, quindi $J^{\mathsf T} J = |\mathbf{u}|^{-4} I$. La metrica in $\mathbf{w}$ ha matrice $4(1 + |\mathbf{w}|^2)^{-2} I$, e $1 + |\mathbf{w}|^2 = (1 + |\mathbf{u}|^2)/|\mathbf{u}|^2$. Quindi l'@eq:tlie-change-of-components dà
$$ J^{\mathsf T} \, \frac{4 |\mathbf{u}|^4}{(1 + |\mathbf{u}|^2)^2} \, J = \frac{4}{(1 + |\mathbf{u}|^2)^2} \, I , $$
la matrice della metrica rotonda nella carta nord. Le due carte danno la stessa metrica sull'intersezione, come deve essere.
:::

::: solution exr:tlie-torus-metric
1. $\mathbf{x}_u = (-(a + b\cos v)\sin u, (a + b\cos v)\cos u, 0)$ e $\mathbf{x}_v = (-b\sin v\cos u, -b\sin v\sin u, b\cos v)$. Quindi $g_{uu} = (a + b\cos v)^2$, $g_{uv} = 0$ e $g_{vv} = b^2$, per l'@eq:tlie-induced-components.
2. $\sqrt{\det(g_{ij})} = b(a + b\cos v)$, e $\int_0^{2\pi}\int_0^{2\pi} b(a + b\cos v) \, du \, dv = 2\pi \cdot b \cdot 2\pi a = 4\pi^2 ab$.
3. La circonferenza $v = v_0$ ha velocità $a + b\cos v_0$ in $u$, quindi la lunghezza è $2\pi(a + b\cos v_0)$. Questa è $2\pi(a + b)$ all'esterno e $2\pi(a - b)$ all'interno. Le circonferenze $u = \text{const}$ hanno velocità $b$ e lunghezza $2\pi b$.
:::

::: solution exr:tlie-angle-closed
1. Il campo $T = -y \, \partial_x + x \, \partial_y$ è tangente a $S^1$ e soddisfa $(\iota^*\omega)(T) = 1$. Ogni spazio tangente di $S^1$ ha dimensione $1$, quindi $\eta = h \, \iota^*\omega$ con $h = \eta(T)$. Questa $h$ è liscia.
2. Poni $\tilde{h}(t) = h(c(t))$, una funzione liscia di periodo $2\pi$. Poiché $(\iota^*\omega)(c'(t)) = 1$, si ha $\int_c \eta = \int_0^{2\pi} \tilde{h}(t) \, dt$. Sia $F(t) = \int_0^t (\tilde{h}(s) - k) \, ds$. Allora $F(2\pi) = 0$ per la scelta di $k$, quindi $F$ ha periodo $2\pi$. Così $f(c(t)) = F(t)$ definisce una funzione su $S^1$, liscia perché $t$ è una coordinata su ogni arco più corto della circonferenza. Su $c$, $\frac{d}{dt} f(c(t)) = \tilde{h}(t) - k$, che è $(\eta - k \, \iota^*\omega)(c'(t))$. Quindi $df = \eta - k \, \iota^*\omega$.
3. Se $\eta = df$, allora $\int_c \eta = f(c(2\pi)) - f(c(0)) = 0$. Viceversa, se l'integrale è $0$, allora $k = 0$ e $\eta = df$ per la parte 2.
:::

::: solution exr:tlie-bracket-translation
1. Il differenziale di $\theta_{-t}$ è l'identità, quindi $(\theta_t^* Y)(\mathbf{x}) = Y(\mathbf{x} + t\mathbf{e}_1)$. La derivata in $t = 0$ è $\partial Y/\partial x$. Inoltre $DX = 0$, quindi $[X, Y] = DY \cdot \mathbf{e}_1 = \partial Y/\partial x$.
2. Il flusso è la rotazione $R_t$ di angolo $t$. Allora $(\theta_t^* Y)(\mathbf{x}) = R_{-t} \mathbf{e}_1 = (\cos t, -\sin t)$, quindi $\theta_t^* Y = \cos t \, \partial_x - \sin t \, \partial_y$ in ogni punto. La derivata in $t = 0$ è $-\partial_y$. Per la formula, $[X, Y] = DY \cdot X - DX \cdot Y = -DX \, \mathbf{e}_1 = -(0, 1)$, quindi anche $[X, Y] = -\partial_y$.
:::

::: solution exr:tlie-sphere-gradient
Nella carta, $h = 1 - 2/D$ con $D = 1 + u^2 + v^2$. Quindi $dh = (4u/D^2) \, du + (4v/D^2) \, dv$. La matrice inversa della metrica rotonda è $(D^2/4) I$, per cui @eq:tlie-gradient-coordinates dà $\operatorname{grad} h = u \, \partial_u + v \, \partial_v$. Al polo sud, $u = v = 0$, e il gradiente è $0$. Questo è coerente con l'@eq:tlie-gradient-height, poiché $\mathbf{e}_3 - (-1)(-\mathbf{e}_3) = \mathbf{0}$.
:::

::: solution exr:tlie-metric-exists
1. Per il @thm:pou-whitney esiste un embedding $F \colon M \to \mathbb{R}^{2n+1}$. Un embedding è un'immersione, quindi $F^*\bar{g}$ è una metrica riemanniana, per la @prop:tlie-induced-metric.
2. $s g_1 + t g_2$ è un campo tensoriale simmetrico liscio di ordine $2$. Per $v \ne 0$, $s g_1(v, v) + t g_2(v, v) > 0$, perché i due termini sono $\ge 0$ e almeno uno è $> 0$.
3. Sì: una somma di due valori $\ge 0$ è $\ge 0$. No: $dx^2 - dy^2$ e $dy^2 - dx^2$ su $\mathbb{R}^2$ sono non degeneri, e la loro somma è $0$. È per questo che le partizioni dell'unità del @thm:tlie-metric-exists funzionano per le metriche, e non danno metriche di altre segnature.
:::

::: solution exr:tlie-sphere-distance
1. Sia $\alpha = \arccos(\mathbf{p} \cdot \mathbf{q})$. Se $\mathbf{q} \ne \pm\mathbf{p}$, sia $\mathbf{e}$ il versore nella direzione di $\mathbf{q} - (\mathbf{p} \cdot \mathbf{q})\mathbf{p}$. La curva $\gamma(s) = \cos s \, \mathbf{p} + \sin s \, \mathbf{e}$, $0 \le s \le \alpha$, ha velocità $1$ e termina in $\mathbf{q}$. Se $\mathbf{q} = -\mathbf{p}$, prendi una semicirconferenza massima. Se $\mathbf{q} = \mathbf{p}$, non c'è nulla da dimostrare.
2. $F(\mathbf{x}) = \arccos(\mathbf{p} \cdot \mathbf{x})$ ha $\nabla F = -\mathbf{p}/\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$ dove $|\mathbf{p} \cdot \mathbf{x}| < 1$. Per la @prop:tlie-gradient-height, $\operatorname{grad} f$ è la proiezione, $-(\mathbf{p} - (\mathbf{p} \cdot \mathbf{x})\mathbf{x})/\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$. Per $|\mathbf{x}| = 1$ il numeratore ha lunghezza $\sqrt{1 - (\mathbf{p} \cdot \mathbf{x})^2}$, quindi la lunghezza è $1$.
3. La funzione $f$ è continua su $S^2$, con $f(\mathbf{p}) = 0$ e $f(-\mathbf{p}) = \pi$. Sia $s$ l'ultimo istante tale che $\gamma(s) = \mathbf{p}$. Sia $r$ il primo istante dopo $s$ tale che $\gamma(r) = -\mathbf{p}$, oppure $r = b$ se questo istante non esiste. Su $(s, r)$ la curva evita $\pm\mathbf{p}$, e $|(f \circ \gamma)'| = |\langle \operatorname{grad} f, \gamma' \rangle_g| \le \lvert \gamma' \rvert_g$. Integra su $[s + \varepsilon, r - \varepsilon]$ e fai tendere $\varepsilon \to 0$: $f(\gamma(r)) \le L_g(\gamma)$. Se $\gamma(r) = -\mathbf{p}$, allora $f(\gamma(r)) = \pi \ge f(\mathbf{q})$. Altrimenti $\gamma(r) = \mathbf{q}$. In tutti e due i casi $L_g(\gamma) \ge \arccos(\mathbf{p} \cdot \mathbf{q})$.
:::

::: solution exr:tlie-killing-stereo
1. Le righe di $DX$ sono le derivate di $X^1 = uv$ e $X^2 = \frac12(1 - u^2 + v^2)$, che sono $(v, u)$ e $(-u, v)$. Inoltre $\partial_u \lambda = -16u/D^3$ e $\partial_v \lambda = -16v/D^3$. Quindi $X\lambda = -16(u^2 v + \frac12 v(1 - u^2 + v^2))/D^3 = -8v(1 + u^2 + v^2)/D^3 = -8v/D^2$.
2. Con $g_{ij} = \lambda \delta_{ij}$, il primo termine dell'@eq:tlie-killing-equation è $(X\lambda)\delta_{ij}$. Gli altri due sono $\lambda \, \partial_i X^j$ e $\lambda \, \partial_j X^i$.
3. $DX + DX^{\mathsf T} = 2v \, I$. Quindi il primo membro è $(-8v/D^2 + (4/D^2) \cdot 2v) \, \delta_{ij} = 0$.
:::

::: solution exr:tlie-tori-not-isometric
1. La parametrizzazione con gli angoli manda un quadrato aperto piccolo di $\mathbb{R}^2$ su un insieme aperto del toro piatto, e il pullback della metrica è $du^2 + dv^2$. Quindi è un'isometria da un insieme aperto del piano, con la metrica euclidea.
2. Supponi che $F$ sia un'isometria dal toro piatto sul toro di rotazione. Sia $q$ un punto della circonferenza esterna e $p = F^{-1}(q)$. Per la parte 1, un intorno $U$ di $p$ è isometrico a un insieme aperto del piano. Allora $F(U)$ è un intorno di $q$, e $F$ manda $U$ isometricamente su di esso, quindi anche $F(U)$ è isometrico a un insieme aperto del piano. Il piano ha $K = 0$. Per il @thm:egr-theorema-egregium, un'isometria locale conserva $K$, quindi $K(q) = 0$. Ma $K(q) = 1/(b(a + b)) > 0$.
3. Sulle circonferenze $v = \pm\pi/2$, $K = \cos v/(b(a + b\cos v)) = 0$. Quindi il valore di $K$ in un punto lì non dà alcuna contraddizione. Va bene qualsiasi punto con $\cos v \ne 0$.
:::

::: solution exr:tlie-killing-bracket
1. Per una funzione, $\mathcal{L}_{[X, Y]} f = X(Yf) - Y(Xf)$, che è la definizione della parentesi. Per un campo di covettori $A$, applica due volte l'@eq:tlie-lie-formula:
$$ (\mathcal{L}_X \mathcal{L}_Y A)(Z) = X(Y(A(Z))) - X(A([Y, Z])) - Y(A([X, Z])) + A([Y, [X, Z]]) . $$
Scambia $X$ e $Y$ e sottrai. I termini centrali si cancellano e ciò che resta è $[X, Y](A(Z)) - A([X, [Y, Z]] - [Y, [X, Z]])$. Per l'identità di Jacobi, $[X, [Y, Z]] - [Y, [X, Z]] = [[X, Y], Z]$. Quindi la differenza è $(\mathcal{L}_{[X, Y]} A)(Z)$, ancora per l'@eq:tlie-lie-formula. Con $k$ argomenti lo stesso calcolo funziona, un argomento alla volta.
2. Se $\mathcal{L}_X g = 0$ e $\mathcal{L}_Y g = 0$, allora $\mathcal{L}_{[X, Y]} g = \mathcal{L}_X 0 - \mathcal{L}_Y 0 = 0$.
3. Per l'@exr:tlie-bracket-translation, $[-y \, \partial_x + x \, \partial_y, \partial_x] = -\partial_y$, che è un campo di Killing.
:::

::: solution exr:tlie-riemann
Riemann costruisce una varietà «$n$ volte estesa» facendo muovere una varietà di $n - 1$ dimensioni, in modo che un punto sia determinato da $n$ numeri. Per l'elemento di linea richiede che $ds$ sia omogeneo di primo grado nei $dx$ e invariante quando tutti i $dx$ cambiano segno. L'espressione più semplice di questo tipo è la radice quadrata di una forma quadratica $\sum g_{ij} \, dx^i \, dx^j$ definita positiva in ogni punto, una metrica riemanniana. Cita come caso successivo la radice quarta di una forma di quarto grado, e lo lascia da parte. La forma ha $n(n + 1)/2$ funzioni, e un cambio di coordinate può fissarne $n$. Restano quindi $n(n - 1)/2$ numeri in ogni punto. Riemann mostra che questi numeri sono le curvature nel punto in $n(n - 1)/2$ direzioni di superficie. La curvatura in una direzione di superficie è la curvatura gaussiana della superficie di geodetiche che partono in quella direzione.
:::

::: solution exr:tlie-killing
Killing scrive l'elemento di linea come forma quadratica nei differenziali e cerca le trasformazioni infinitesime $\delta x_i = \xi_i \, \delta t$ che lo lasciano invariante. La condizione è un sistema di $n(n + 1)/2$ equazioni lineari del primo ordine nelle $\xi_i$, una per ogni coppia $(i, j)$. È l'@eq:tlie-killing-equation, ora chiamata equazione di Killing.

Per la maggiorazione, poni $Y_j = \sum_l g_{jl} X^l$. Per la regola del prodotto, l'@eq:tlie-killing-equation diventa $\partial_i Y_j + \partial_j Y_i = 2\sum_l \Gamma^l_{ij} Y_l$, dove le $\Gamma^l_{ij}$ sono funzioni costruite da $g$ e dalle sue derivate prime. Poni $T_{ijk} = \partial_i \partial_j Y_k$, quindi $T_{ijk} = T_{jik}$. La derivata $\partial_i$ dell'equazione relativa a $(j, k)$ dà $T_{ijk} + T_{ikj} = R_{ijk}$, dove $R_{ijk}$ è lineare in $Y$ e $DY$. Come nella @prop:tlie-killing-plane, $2T_{ijk} = R_{ijk} + R_{jki} - R_{kij}$. Quindi le derivate seconde sono lineari in $(Y, DY)$.

Lungo una curva liscia $c$ nella carta, $z(s) = (Y(c(s)), DY(c(s)))$ risolve un sistema lineare $z' = M(s) z$. Se $z(0) = 0$, allora $z = 0$ per unicità delle soluzioni. Ogni punto di una palla della carta attorno a $p$ è raggiunto da un segmento, quindi $X = 0$ sulla palla. Quindi l'insieme dei punti vicino ai quali $X = 0$ è aperto. È chiuso: in un punto limite $q$ si ha $X(q) = 0$ e $DX(q) = 0$ per continuità, e il ragionamento vale in $q$. Poiché $M$ è connessa, $X = 0$ su $M$.

Quindi l'applicazione lineare $X \mapsto (Y(p), DY(p))$ è iniettiva sui campi di Killing. L'equazione dice che la parte simmetrica di $DY(p)$ è determinata da $Y(p)$. Quindi l'immagine sta in uno spazio di dimensione $n + n(n - 1)/2 = n(n + 1)/2$.
:::

::: solution exr:tlie-compute
1. Il test `TestEllipseOnSphere` fornisce la lunghezza $6.3544750680$ con `Length` usando $4096$ passi. Il poligono dell'immagine con $200000$ lati ha lunghezza $6.3544750676$. I valori coincidono a $4 \times 10^{-10}$, come devono: la lunghezza di una curva su $S^2$ non dipende dalla carta.
2. Su $[0, 1]$, la regola di Simpson con $n = 4$, $8$, $16$ e $32$ ha gli errori $-9.822 \times 10^{-5}$, $-6.917 \times 10^{-6}$, $-4.316 \times 10^{-7}$ e $-2.696 \times 10^{-8}$. Ogni raddoppio divide l'errore per circa $16$, quindi il metodo ha ordine $4$. Il poligono con $100$, $200$ e $400$ lati ha gli errori $-1.843 \times 10^{-3}$, $-4.609 \times 10^{-4}$ e $-1.152 \times 10^{-4}$, che diminuiscono del fattore $4$. Una corda è più corta del suo arco di un termine dell'ordine del cubo della sua lunghezza, quindi l'errore è $O(n^{-2})$. Su tutto il periodo, la regola di Simpson converge molto più in fretta dell'ordine $4$, poiché la funzione integranda è liscia e periodica. Ecco perché il test usa l'intervallo $[0, 1]$.
3. Per $L_x$ l'elemento massimo sulla griglia è $2.8 \times 10^{-10}$ con la formula e $1.9 \times 10^{-8}$ con il flusso. Si tratta di errori di arrotondamento ed $L_x$ è un campo di Killing. Per il campo di dilatazione, tutti e due i metodi danno l'elemento massimo $8.000$, nell'origine. Questo è il valore di $8(1 - u^2 - v^2)/D^3$ in $0$, e il campo di dilatazione non è un campo di Killing.
:::

::: solution exr:tlie-lean
Definisci il nuovo prodotto scalare come $2 \cdot g$ e verifica i cinque campi della struttura.

```lean
example {B : Type*} [TopologicalSpace B] {F : Type*} [NormedAddCommGroup F] [NormedSpace ℝ F]
    {E : B → Type*} [TopologicalSpace (Bundle.TotalSpace F E)]
    [∀ b, TopologicalSpace (E b)] [∀ b, AddCommGroup (E b)] [∀ b, Module ℝ (E b)]
    [∀ b, IsTopologicalAddGroup (E b)] [∀ b, ContinuousConstSMul ℝ (E b)]
    [FiberBundle F E] [VectorBundle ℝ F E] (g : Bundle.RiemannianMetric E) :
    ∃ g' : Bundle.RiemannianMetric E, ∀ b (v w : E b), g'.inner b v w = 2 * g.inner b v w := by
  refine ⟨{ inner := fun b => (2 : ℝ) • g.inner b
            symm := fun b v w => by simp [g.symm b v w]
            pos := fun b v hv => by
              have := g.pos b v hv
              simp only [smul_apply, smul_eq_mul]
              positivity
            continuousAt := fun b => by
              simpa [smul_apply, smul_eq_mul] using
                (g.continuousAt b).const_mul (2 : ℝ)
            isVonNBounded := fun b => by
              refine (g.isVonNBounded b).subset ?_
              intro v hv
              simp only [Set.mem_ofPred_eq, smul_apply, smul_eq_mul] at hv ⊢
              by_contra h
              push Not at h
              linarith }, ?_⟩
  intro b v w
  simp
```

I campi `symm` e `pos` sono la simmetria e la positività della metrica. `continuousAt` richiede che $v \mapsto 2g(v, v)$ sia continua in $0$. `isVonNBounded` richiede che la palla unitaria del nuovo prodotto scalare sia limitata nella topologia della fibra. Quella palla è contenuta nella palla unitaria di $g$, poiché $2g(v, v) < 1$ implica $g(v, v) < 1$.
:::
