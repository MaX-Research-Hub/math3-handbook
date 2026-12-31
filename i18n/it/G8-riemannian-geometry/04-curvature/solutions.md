---
title: Soluzioni
source: content/G8-riemannian-geometry/04-curvature/solutions.md
source_hash: "3deb6d9b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rcur-opening
1. Ci sono $9$ derivate seconde e $8$ coefficienti $c$, e la differenza è $1$.
2. I coefficienti $c$ aggiungono $c^j_{ikl} + c^i_{jkl}$ a $\partial_k \partial_l g_{ij}(0)$. Quindi i tre termini variano di $c^2_{112} + c^1_{122}$, $-c^2_{112}$ e $-c^1_{122}$, con somma $0$.
:::

::: answer chk:rcur-tensor
1. $R_{1122} = 0$ e $R_{1123} = 0$, poiché la forma è alternante nei primi due indici. Le altre due sono $\mp K$ di un piano per un'area al quadrato.
2. $R$ è una forma simmetrica su $\Lambda^2$, che ha base $e_1 \wedge e_2$, $e_1 \wedge e_3$, $e_2 \wedge e_3$. Quindi $R_{1212}, R_{1313}, R_{2323}, R_{1213}, R_{1223}, R_{1323}$ bastano.
3. No. In un insieme aperto del piano il trasporto lungo ogni curva chiusa è l'identità. Attorno al vertice di un cono è una rotazione non identica.
:::

::: answer chk:rcur-sectional
1. Con $f = e^r$ si ha $K = -f''/f = -1$.
2. Tutti i valori da $0$ a $1/r^2$.
3. Prendi $\beta = 90^\circ - \alpha$. Allora $K = 2 \sin^2\alpha \cos^2\alpha = \frac{1}{2} \sin^2 2\alpha$, e questo vale $\frac{1}{4}$ per $\alpha = 22.5^\circ$.
:::

::: answer chk:rcur-ricci
1. $\operatorname{Ric}$ è la metrica di $S^2$ sul primo fattore e $0$ su $\mathbb{R}$, e $\operatorname{scal} = 2$. Non è di Einstein.
2. $\operatorname{Ric} = \frac{3}{r^2} g$, quindi $r = \sqrt{3}$.
3. Nel passaggio da $d\lambda = \frac{n}{2} d\lambda$ a $d\lambda = 0$.
:::

::: answer chk:rcur-small
1. È più lunga. Per l'@eq:rcur-circle la lunghezza è circa $0.2\pi (1 + \frac{0.01}{6})$, quindi la differenza è circa $0.00105$.
2. Il loro volume è $\omega_4 r^4 (1 + O(r^4))$. La prima correzione si annulla, benché la varietà non sia piatta.
3. $g_{ij} = \delta_{ij} - \frac{k}{3} \big( |x|^2 \delta_{ij} - x^i x^j \big) + O(|x|^3)$.
:::

::: answer chk:rcur-submanifolds
1. Sia $\nu = (x, y, 0)$ e sia $\partial_\theta$ il campo unitario lungo le circonferenze. Allora $\mathrm{II}(\partial_\theta, \partial_\theta) = -\nu$, e $\mathrm{II}(\partial_\theta, \partial_z) = \mathrm{II}(\partial_z, \partial_z) = 0$. Quindi $K = \langle -\nu, 0 \rangle - 0 = 0$.
2. Vale $1$, per l'@eq:rcur-gauss-sectional con $\mathrm{II} = 0$.
3. Per una base ortonormale vale $\mathrm{II}(e_2, e_2) = -\mathrm{II}(e_1, e_1)$. Quindi $K = -|\mathrm{II}(e_1, e_1)|^2 - |\mathrm{II}(e_1, e_2)|^2 \le 0$.
:::

::: answer chk:rcur-computing
1. Si ha $f'' = 0$, quindi $f(r) = ar + b$.
2. $\Delta u = 4$ e il piano ha $K = 0$. Quindi $K' = -4 e^{-2(x^2 + y^2)}$.
3. In una carta di questo tipo si ha $W = 0$. La metrica è di Einstein, quindi $R$ sarebbe un multiplo di $g \odot g$ e $K$ sarebbe costante. Invece $K$ assume i valori $0$ e $1$.
:::

::: answer chk:rcur-groups
1. Il piano generato da $X = (X_1, X_2)$ e $Y = (Y_1, Y_2)$ è piatto se $[X_1, Y_1] = 0$ e $[X_2, Y_2] = 0$. Nell'algebra di Lie di $SU(2)$ questo significa che $X_i$ e $Y_i$ sono proporzionali. Quindi i piani piatti sono quelli generati da un $(A, 0)$ e un $(0, B)$.
2. Su questi piani vale $K_M \le K_N \le 0$.
3. $\operatorname{Ric}(e_1, e_1) = \operatorname{Ric}(e_2, e_2) = 4 - 2\varepsilon^2$ e $\operatorname{Ric}(e_3, e_3) = 2\varepsilon^2$. Quindi per $\varepsilon < \sqrt{2}$.
:::

::: answer chk:rcur-gauss-bonnet
1. $\chi(\mathbb{R}P^2) = 1$, quindi l'integrale vale $2\pi$.
2. Quelle con $\chi < 0$. Questo esclude la sfera, $\mathbb{R}P^2$, il toro e la bottiglia di Klein.
3. Ci sono $4$ zeri di indice $1$ nei vertici, $6$ di indice $-1$ sugli spigoli e $4$ di indice $1$ nelle facce. La somma è $2$.
:::

## Esercizi

::: solution exr:rcur-sphere-line
Sia $w$ il versore lungo $\mathbb{R}$ e siano $u, v$ una base ortonormale del piano. Come nell'@eq:rcur-product, $K = |u_1 \wedge v_1|^2$, il quadrato dell'area della proiezione su $T S^2$. Questo vale $\langle \nu, w \rangle^2$. Tutti i valori da $0$ a $1$ si realizzano.
:::

::: solution exr:rcur-sphere-ricci
$K = 1/r^2$, quindi $\operatorname{Ric} = \frac{n-1}{r^2} g$ e $\operatorname{scal} = \frac{n(n-1)}{r^2}$. Si ha $\operatorname{Ric} = g$ per $r = \sqrt{n-1}$.
:::

::: solution exr:rcur-r-fourth
Con $f = r^2$ si ha $K = -f''/f = -2/r^2$. Non ha limite per $r \to 0$, quindi la metrica non si estende. Fallisce anche la condizione $f'(0) = 1$ della Sezione 1.3.
:::

::: solution exr:rcur-ball-scal
$\sin r \cos r = \frac{1}{2} \sin 2r = r - \frac{2}{3} r^3 + \frac{2}{15} r^5 - \frac{4}{315} r^7 + \dots$. Quindi il rapporto è $1 - \frac{1}{5} r^2 + \frac{2}{105} r^4 - \dots$. Per l'@eq:rcur-ball si ha $\frac{\operatorname{scal}}{6 \cdot 5} = \frac{1}{5}$, e quindi $\operatorname{scal} = 6$.
:::

::: solution exr:rcur-pair-symmetry
Scrivi $xyzw$ per $R(x, y, z, w)$. La proprietà 2 nelle quattro disposizioni cicliche di $x, y, z, w$ dà
$$ \begin{aligned} xyzw + yzxw + zxyw &= 0 , & \quad yzwx + zwyx + wyzx &= 0 , \\ zwxy + wxzy + xzwy &= 0 , & \quad wxyz + xywz + ywxz &= 0 . \end{aligned} $$
Somma tutte e quattro. Poiché la forma è alternante negli ultimi due argomenti, $xyzw + xywz = 0$, e allo stesso modo si cancellano i termini che iniziano con $yz$, $zw$ e $wx$. Resta $zxyw + xzwy + wyzx + ywxz = 0$. Per la proprietà 1 vale $xzwy = zxyw$ e $wyzx = ywxz = -ywzx$. Quindi $2 \, zxyw - 2 \, ywzx = 0$, che è la proprietà 3 per $z, x, y, w$.
:::

::: solution exr:rcur-einstein-three
Sia $\operatorname{Ric} = \lambda g$ e sia $K_{ij} = K(e_i, e_j)$ per una base ortonormale. Allora $K_{12} + K_{13} = K_{12} + K_{23} = K_{13} + K_{23} = \lambda$. Quindi $K_{12} = K_{13} = K_{23} = \frac{\lambda}{2}$. Ogni piano è generato dai primi due vettori di una base di questo tipo, quindi ha $K = \frac{\lambda}{2}$. Per definizione $\lambda$ è una costante.
:::

::: solution exr:rcur-product
1. Per l'@exr:lcc-product si ha $R(X, Y)Z = R_1(X_1, Y_1)Z_1 + R_2(X_2, Y_2) Z_2$. Quindi $\operatorname{Ric}(Y, Z) = \operatorname{Ric}_1(Y_1, Z_1) + \operatorname{Ric}_2(Y_2, Z_2)$ e $\operatorname{scal} = \operatorname{scal}_1 + \operatorname{scal}_2$.
2. Se e solo se $\operatorname{Ric}_1 = \lambda g_1$ e $\operatorname{Ric}_2 = \lambda g_2$ con la stessa costante $\lambda$.
3. La metrica prodotto no: per $X$ tangente a $M_1$ e $Y$ tangente a $M_2$ si ha $R(X, Y)Y = 0$, quindi $K(X, Y) = 0$.
:::

::: solution exr:rcur-torus-four
I campi $x_s = (-\sin s, \cos s, 0, 0)$ e $x_t = (0, 0, -\sin t, \cos t)$ sono ortonormali. Le derivate seconde $x_{ss} = -(\cos s, \sin s, 0, 0)$ e $x_{tt} = -(0, 0, \cos t, \sin t)$ sono normali al toro, e $x_{st} = 0$. Quindi $\mathrm{II}(x_s, x_s) = x_{ss}$, $\mathrm{II}(x_t, x_t) = x_{tt}$, $\mathrm{II}(x_s, x_t) = 0$ e $\vec{H} = -x$. Quindi $K = \langle x_{ss}, x_{tt} \rangle - 0 = 0$.
:::

::: solution exr:rcur-so-three
1. La metrica nell'identità è un prodotto scalare sull'algebra di Lie, uno spazio di dimensione $3$, che tutti gli $\operatorname{Ad}(h)$ conservano. Per il @thm:lgp-su2-so3 queste applicazioni sono tutte rotazioni rispetto al prodotto scalare dell'@ex:rmet-su2. L'azione è transitiva sulla sua sfera unitaria. Quindi la nuova norma è costante su questa sfera, e la metrica è un multiplo costante $c^2$ della metrica della sfera unitaria $S^3$. Ha $K = 1/c^2$.
2. Le tre matrici $E_i$ delle rotazioni attorno agli assi, con $E_i v = e_i \times v$, sono ortonormali, e $[E_1, E_2] = E_3$ insieme alle sue copie cicliche. Per $X, Y$ ortonormali il commutatore è il prodotto vettoriale, di lunghezza $1$. Quindi $K = \frac{1}{4}$. Quindi $SU(2)$ con la metrica del pullback è una sfera di raggio $2$ e ha volume $2\pi^2 \cdot 8$. Riveste due volte $SO(3)$, quindi il volume di $SO(3)$ è $8\pi^2$.
:::

::: solution exr:rcur-zero-weyl
Per curvatura costante $k$ si ha $R = \frac{k}{2} g \odot g$. Questa è $P \odot g$ con $P = \frac{k}{2} g$, quindi $W = 0$ per l'unicità della @prop:rcur-decomposition.

La metrica di $\mathbb{R}^n \setminus \{ 0 \}$ è $dr^2 + r^2 ds^2 = r^2 (dt^2 + ds^2)$ con $t = \log r$. Quindi la metrica $dt^2 + ds^2$ di $\mathbb{R} \times S^{n-1}$ è $e^{-2t}$ volte una metrica piatta, e $W = 0$ per la @prop:rcur-conformal. Il prodotto $S^1 \times S^{n-1}$ è localmente isometrico a $\mathbb{R} \times S^{n-1}$.

Per $S^2 \times \mathbb{H}^2$ siano $g_1$ e $g_2$ le metriche dei fattori, come forme sul prodotto. Allora $R = \frac{1}{2} g_1 \odot g_1 - \frac{1}{2} g_2 \odot g_2 = \frac{1}{2} (g_1 - g_2) \odot (g_1 + g_2)$. Quindi $R = P \odot g$ con $P = \frac{1}{2}(g_1 - g_2)$, e $W = 0$.

Per $S^2 \times S^2$ si ha $\operatorname{Ric} = g$, quindi $P$ è un multiplo di $g$. Se $W$ fosse $0$, allora $K$ sarebbe costante. Invece assume i valori $0$ e $1$.
:::

::: solution exr:rcur-motions
1. La traslazione a sinistra per $(z_0, \varphi_0)$ è $(z, \varphi) \mapsto (e^{i\varphi_0} z + z_0, \varphi + \varphi_0)$. Come numeri complessi $E_1 = e^{i\varphi}$ e $E_2 = i e^{i\varphi}$, e il differenziale li moltiplica per $e^{i\varphi_0}$. Quindi passano negli stessi campi nel punto immagine, e allo stesso modo per $E_3$. La metrica è $dx^2 + dy^2 + d\varphi^2$, poiché $E_1, E_2$ è una base ruotata. Questa è piatta.
2. Si ha $[E_1, E_2] = 0$, $[E_3, E_1] = E_2$ e $[E_2, E_3] = E_1$. Per $e_1 = E_1$, $e_2 = \frac{1}{c} E_2$, $e_3 = E_3$ questo diventa $[e_2, e_3] = \frac{1}{c} e_1$, $[e_3, e_1] = c \, e_2$, $[e_1, e_2] = 0$. Nella notazione dell'@exr:rcur-milnor si ha $\mu_1 = \frac{1}{2}(c - \frac{1}{c}) = -\mu_2$ e $\mu_3 = \frac{1}{2}(c + \frac{1}{c})$. Quindi la matrice di $\operatorname{Ric}$ è diagonale con elementi $-\frac{1}{2}(c^2 - c^{-2})$, $\frac{1}{2}(c^2 - c^{-2})$ e $-\frac{1}{2}(c - \frac{1}{c})^2$. La metrica è piatta solo per $c = 1$.
:::

::: solution exr:rcur-heisenberg
1. Sia $\theta^3 = dz - \frac{1}{2}(x \, dy - y \, dx)$. Con la traslazione a sinistra per $(a, b, c)$ la forma $dz$ diventa $dz + \frac{1}{2}(a \, dy - b \, dx)$ e $\frac{1}{2}(x \, dy - y \, dx)$ diventa $\frac{1}{2}((a + x) dy - (b + y) dx)$. Quindi $\theta^3$ non cambia, e nemmeno $dx$ e $dy$. Il riferimento duale di $dx, dy, \theta^3$ è $E_1 = \partial_x - \frac{y}{2} \partial_z$, $E_2 = \partial_y + \frac{x}{2} \partial_z$, $E_3 = \partial_z$. La sua unica parentesi non nulla è $[E_1, E_2] = \frac{1}{2} \partial_z + \frac{1}{2} \partial_z = E_3$.
2. Questo è il caso $\lambda_1 = \lambda_2 = 0$, $\lambda_3 = 1$ dell'@exr:rcur-milnor, con $\mu_1 = \mu_2 = \frac{1}{2}$ e $\mu_3 = -\frac{1}{2}$. Quindi $K(E_1, E_2) = -\frac{3}{4}$ e $K(E_1, E_3) = K(E_2, E_3) = \frac{1}{4}$. $\operatorname{Ric}$ è diagonale con $-\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}$. Tutti e due i segni compaiono.
3. In $(at, bt, 0)$ la velocità è $a \partial_x + b \partial_y = aE_1 + bE_2$, poiché i termini con $\partial_z$ si cancellano. Per la formula di Koszul $\nabla_{E_1} E_1 = \nabla_{E_2} E_2 = 0$ e $\nabla_{E_1} E_2 = \frac{1}{2} E_3 = -\nabla_{E_2} E_1$. Quindi la derivata di $aE_1 + bE_2$ lungo se stesso è $\frac{1}{2} ab E_3 - \frac{1}{2} ab E_3 = 0$.
:::

::: solution exr:rcur-flat-hypersurface
Sia $M \subseteq \mathbb{R}^{n+1}$ compatta e sia $p \in M$ un punto in cui $|x|$ è massimo. Allora $p \ne 0$, poiché $M$ ha più di un punto. Sia $v \in T_pM$ un versore e $\gamma$ una curva in $M$ con $\gamma(0) = p$, $\gamma'(0) = v$. La funzione $|\gamma|^2$ ha un massimo in $0$. Quindi $\langle p, v \rangle = 0$, e $0 \ge \frac{1}{2} (|\gamma|^2)''(0) = |v|^2 + \langle \gamma''(0), p \rangle$. La prima relazione dice che $\nu = -p/|p|$ è un versore normale. La seconda dice $\langle \mathrm{II}(v, v), \nu \rangle \ge \frac{1}{|p|}$, poiché $\langle \gamma''(0), \nu \rangle = \langle \mathrm{II}(v, v), \nu \rangle$. Quindi tutti gli autovalori $\kappa_i$ di $S_\nu$ in $p$ sono positivi. Per l'@eq:rcur-hypersurface $K(e_1, e_2) = \kappa_1 \kappa_2 > 0$, e $M$ non è piatta.
:::

::: solution exr:rcur-warped-einstein
1. La derivata di $f'^2 + kf^2$ è $2f'(f'' + kf) = 0$. Per l'@eq:rcur-warped-ricci si ha $\operatorname{Ric}(\partial_r, \partial_r) = (n-1)k$ e $\operatorname{Ric}(\partial_r, X) = 0$. Su $TN$ si ottiene
$$ \operatorname{Ric} = \big( (n-2)(f'^2 + kf^2) + kf^2 - (n-2) f'^2 \big) g_N = (n-1) k f^2 g_N . $$
Quindi $\operatorname{Ric} = (n-1) k \, g$.
2. Prendi $n = 5$, $k = 1$ e $f = \sin r$ per $0 < r < \pi$. La condizione è $\operatorname{Ric}_N = 3 g_N$. Il prodotto $N = S^2(\frac{1}{\sqrt{3}}) \times S^2(\frac{1}{\sqrt{3}})$ la soddisfa, perché ogni fattore ha $K = 3$. Allora $\operatorname{Ric} = 4g$. Un piano con una direzione da ogni fattore ha $K_N = 0$, quindi per l'@eq:rcur-warped ha $K = -\cot^2 r \ne 1$. Invece i piani contenenti $\partial_r$ hanno $K = 1$.
:::

::: solution exr:rcur-milnor
1. Le forme duali soddisfano $d\theta^1 = -\lambda_1 \theta^2 \wedge \theta^3$ e le copie cicliche. Si ha $\mu_1 + \mu_2 = \lambda_3$, e così via. Le forme $\omega^1_2 = -\mu_3 \theta^3$, $\omega^2_3 = -\mu_1 \theta^1$, $\omega^3_1 = -\mu_2 \theta^2$ soddisfano la prima equazione di struttura:
$$ -\omega^1_2 \wedge \theta^2 - \omega^1_3 \wedge \theta^3 = \mu_3 \, \theta^3 \wedge \theta^2 - \mu_2 \, \theta^2 \wedge \theta^3 = -\lambda_1 \, \theta^2 \wedge \theta^3 . $$
Poi $\Omega^1_2 = d\omega^1_2 + \omega^1_3 \wedge \omega^3_2 = \mu_3 \lambda_3 \, \theta^1 \wedge \theta^2 + \mu_2 \mu_1 \, \theta^2 \wedge \theta^1$. Quindi $K(e_1, e_2) = \mu_3(\mu_1 + \mu_2) - \mu_1 \mu_2$. Allo stesso modo $K(e_1, e_3) = \mu_2 (\mu_1 + \mu_3) - \mu_1 \mu_3$. La somma è $\operatorname{Ric}(e_1, e_1) = 2\mu_2 \mu_3$. Ogni $\Omega^i_j$ contiene solo $\theta^i \wedge \theta^j$, quindi $\operatorname{Ric}(e_i, e_j) = 0$ per $i \ne j$.
2. Il prodotto dei tre numeri è $8 (\mu_1 \mu_2 \mu_3)^2 \ge 0$. Se nessun $\mu_i$ è $0$, allora un numero pari di questi è negativo: $(+, +, +)$ oppure $(+, -, -)$. Se solo $\mu_3 = 0$, allora $2\mu_1 \mu_2 \ne 0$, e gli altri due si annullano. Se due $\mu_i$ sono $0$, allora tutti e tre i numeri si annullano.
3. La somma di due dei $\mu_i$ è uno dei $\lambda_k > 0$, quindi al più un $\mu_i$ è $\le 0$. Se sono tutti positivi, ottieni $(+, +, +)$, per esempio per $\lambda = (1, 1, 1)$. Se uno è negativo, ottieni $(+, -, -)$, per esempio per $\lambda = (1, 1, 3)$. Se uno è $0$, ottieni $(+, 0, 0)$, per esempio per $\lambda = (1, 1, 2)$. Gli altri due casi non si realizzano.
4. $\mu = (1, -1, 0)$, quindi $\lambda = (-1, 1, 0)$, dà $(-, 0, 0)$. $\mu = (1, 0, 0)$, quindi $\lambda = (0, 1, 1)$, dà $(0, 0, 0)$. A meno dell'ordine questa è la metrica piatta dell'@exr:rcur-motions. L'identità di Jacobi vale per tutti i $\lambda_i$, poiché $[[e_1, e_2], e_3] = \lambda_3 [e_3, e_3] = 0$ e le copie cicliche si annullano anch'esse.
:::

::: solution exr:rcur-chern
1. Sia $(f_1, f_2)$ un riferimento ortonormale positivo su $U \subseteq M$ e sia $\beta = \langle \nabla f_1, f_2 \rangle$. Ogni versore sopra $U$ è $e = \cos\psi \, f_1 + \sin\psi \, f_2$, quindi $\pi^{-1}(U)$ ha come coordinate quelle di $U$ e l'angolo $\psi$. Lungo una curva $D_t e = (\psi' + \beta(\pi \circ e)') Je$. Quindi $\alpha = d\psi + \pi^* \beta$. Questa è liscia, e $d\alpha = \pi^* d\beta = -\pi^*(K \, dA)$ come nella dimostrazione del @lem:rcur-index-sum. Su una fibra $\alpha = d\psi$, con integrale $2\pi$.
2. Prendi $U$ intorno a $p_j$ e sia $C_r$ la circonferenza positiva di raggio $r$ intorno a $p_j$ in una carta. Allora $X^* \alpha = d(\psi \circ X) + \beta$. L'integrale del primo termine è $2\pi$ volte l'indice di $X$ in $p_j$, per ogni $r$ piccolo. L'integrale di $\beta$ su $C_r$ tende a $0$.
3. Sia $M_r$ la varietà $M$ privata dei dischi aperti di raggio $r$. Poiché $\pi \circ X$ è l'identità, $d(X^* \alpha) = X^* d\alpha = -K \, dA$. Il teorema di Stokes dà $\int_{M_r} K \, dA = \sum_j \int_{C_r} X^* \alpha$, dove le circonferenze hanno l'orientamento dei dischi. Per $r \to 0$ il primo membro tende a $\int_M K \, dA$ e quello di destra a $2\pi \sum_j \operatorname{ind}_{p_j}(X)$. Se $X$ è un campo liscio con zeri isolati, applica questo a $X/|X|$.
:::

::: solution exr:rcur-schwarzschild
1. Il programma dà $\operatorname{scal} = 0$ entro $10^{-12}$. Per un versore i valori di $\operatorname{Ric}$ sono $-\frac{2}{r^3}$ nella direzione di $\partial_r$ e $\frac{1}{r^3}$ tangente alle sfere. L'ipotesi per ogni $m$ è $-\frac{2m}{r^3}$ e $\frac{m}{r^3}$.
2. Sia $\rho$ la lunghezza d'arco con $d\rho = (1 - \frac{2m}{r})^{-1/2} dr$, e sia $f(\rho) = r$. Allora $f' = (1 - \frac{2m}{r})^{1/2}$ e $f'' = \frac{m}{r^2}$, poiché $(f'^2)' = \frac{2m}{r^2} f'$. Per l'@eq:rcur-warped con $K_N = 1$ i piani contenenti $\partial_\rho$ hanno $K = -\frac{m}{r^3}$, e i piani tangenti alle sfere hanno $K = \frac{1 - f'^2}{f^2} = \frac{2m}{r^3}$. Le somme sono $-\frac{2m}{r^3}$ e $-\frac{m}{r^3} + \frac{2m}{r^3} = \frac{m}{r^3}$, e $\operatorname{scal} = 0$.
:::

::: solution exr:rcur-lean
La soluzione dell'@exr:rcur-pair-symmetry, per i vettori $y, z, x, w$, aggiunge quattro istanze della proprietà 2 e otto istanze della proprietà 1. La tattica `linarith` trova i coefficienti.

```lean
example {V : Type*} (R : V → V → V → V → ℝ)
    (h₁ : ∀ x y z w, R x y z w = -R y x z w) (h₂ : ∀ x y z w, R x y z w = -R x y w z)
    (h₃ : ∀ x y z w, R x y z w + R y z x w + R z x y w = 0) (x y z w : V) :
    R x y z w = R z w x y := by
  linarith [h₃ y z x w, h₃ z x w y, h₃ x w y z, h₃ w y z x, h₂ z x y w, h₂ x w y z,
    h₂ w y z x, h₂ y z x w, h₁ x y z w, h₂ y x z w, h₁ w z x y, h₂ z w x y]
```
:::
