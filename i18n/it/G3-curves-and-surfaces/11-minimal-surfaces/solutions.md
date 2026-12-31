---
title: Soluzioni
source: content/G3-curves-and-surfaces/11-minimal-surfaces/solutions.md
source_hash: "552af31f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:msf-variation
1. Qui $\mathbf{x}^t(u, v) = (u, v, t)$, un piano parallelo. Ogni $\mathbf{x}^t$ ha lo stesso elemento d'area $1$, quindi $A(t)$ è costante e $A'(0) = 0$, come deve essere con $H = 0$.
2. Nella carta $(r\cos u, r\sin u, v)$ con $N = (\cos u, \sin u, 0)$ otteniamo $E = r^2$, $F = 0$, $G = 1$, $e = -r$ e $f = g = 0$. Quindi $H = -r/(2r^2) = -1/(2r)$. Allora $A'(0) = \iint \sqrt{EG - F^2} \, du \, dv / r > 0$, quindi per $t < 0$ l'area diminuisce: il cilindro si rimpicciolisce.
3. Per $h = x^2 - y^2$ il primo membro dell'@eq:msf-minimal-equation è $2(1 + 4y^2) - 2(1 + 4x^2) = 8(y^2 - x^2)$. Vale $0$ nell'origine e $-8$ in $(1, 0)$, quindi il grafico non è minimo.
:::

::: answer chk:msf-examples
1. Il cilindro è la superficie di rotazione di $\rho = 1$, e $\rho\rho'' - 1 - \rho'^2 = -1 \ne 0$. Per il @lem:msf-revolution-mean, $H = -\frac12$.
2. Per $z = 0$ il raggio è $a$, quindi $a = 2$. Per $z = 1$ serve $a\cosh(1/a) = 2$. Dividiamo per $2$: il numero $a/2$ è il parametro di un catenoide che passa per due anelli di raggio $1$ alle quote $\pm\frac12$. Per la @sec:msf-plateau, $a/2 = 0.848338$ oppure $0.235095$, quindi $a \approx 1.6967$ oppure $a \approx 0.4702$.
3. La somma è $\log(\cos y/\cos x) + \log(\cos x/\cos y) = 0$.
:::

::: answer chk:msf-isothermal
1. La carta ha $E = G = \lambda^2 = 4/(1 + r^2)^2$ per l'@eq:rsf-stereo-metric. Un calcolo dà $\Delta\mathbf{x} = -8\mathbf{x}/(1 + r^2)^2 = -2\lambda^2 \mathbf{x}$. La normale $\mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ è la normale interna $-\mathbf{x}$, per la quale $H = 1$. Quindi $2\lambda^2 H N = -2\lambda^2\mathbf{x}$, come dice l'@eq:msf-laplace.
2. Allora $p = q = 0$, $W = 1$, $F_1 = x$ e $F_2 = y$ a meno di costanti, quindi $\boldsymbol{\psi}(x, y) = (2x, 2y)$. La nuova carta ha $E = G = \frac14$, e il risultato concorda con $W^2/(2W + 2)$.
3. Sulla sfera unitaria $\Delta\ell = 4\lambda^2 + 2\langle \mathbf{x}, \Delta\mathbf{x} \rangle = 4\lambda^2 - 4\lambda^2 = 0$, poiché $\Delta\mathbf{x} \ne \mathbf{0}$. Quindi $\ell$ è costante e non c'è contraddizione.
:::

::: answer chk:msf-weierstrass
1. Qui $\phi = (1, i, 0)$ e $\Phi = (z, iz, 0)$, quindi $\mathbf{x}(u, v) = (u, -v, 0)$. Questo è il piano $z = 0$.
2. La superficie coniugata viene dai dati $(2i, 0)$, con $\Phi = (iz, -z, 0)$ e $\mathbf{x}^*(u, v) = (-v, -u, 0)$. È lo stesso piano con un'altra carta.
3. La somma è $1^2 + i^2 + 0^2 = 0$. La carta $(u, -v, 0)$ della domanda 1 ha questi $\phi_k$.
:::

::: answer chk:msf-gauss-map
1. Per $z = 0$ l'@eq:msf-curvature con $f = 1$, $g = z$ dà $K = -16$.
2. L'elicoide $(v\cos u, v\sin u, cu)$ va in sé con il moto elicoidale che ruota di $2\pi$ attorno all'asse e trasla di $2\pi c$ lungo l'asse. Questo moto non cambia la normale, quindi i punti $(u, v)$ e $(u + 2\pi, v)$ hanno la stessa normale.
3. Serve $4\pi R^2/(1 + R^2) = 2\pi$, cioè $R = 1$.
:::

::: answer chk:msf-plateau
1. La regione piana interna alla circonferenza. Due circonferenze non formano un'unica curva chiusa, e le superfici che le uniscono, i catenoidi, sono di tipo anello, non di tipo disco.
2. Il catenoide largo per $c = 0.6$ ha $a = 0.745071$ e area $6.99964$, che è maggiore dell'area $2\pi \approx 6.28319$ dei due dischi. Quindi i dischi hanno area minore.
3. Allora $p = q = 0$ e $d^2 h_{xy} = 0$, quindi $A = C = 1$, e l'@eq:msf-relax dà $\frac14(h_{i+1,j} + h_{i-1,j} + h_{i,j+1} + h_{i,j-1})$.
:::

## Esercizi

::: solution exr:msf-helicoid
1. Abbiamo $\mathbf{x}_u = (-v\sin u, v\cos u, c)$ e $\mathbf{x}_v = (\cos u, \sin u, 0)$, quindi $E = v^2 + c^2$, $F = 0$ e $G = 1$.
2. Il prodotto vettoriale è $\mathbf{x}_u \times \mathbf{x}_v = (-c\sin u, c\cos u, -v)$, di lunghezza $\sqrt{v^2 + c^2}$. Con $\mathbf{x}_{uu} = (-v\cos u, -v\sin u, 0)$, $\mathbf{x}_{uv} = (-\sin u, \cos u, 0)$ e $\mathbf{x}_{vv} = \mathbf{0}$ otteniamo $e = \langle \mathbf{x}_{uu}, N \rangle = 0$, $f = c/\sqrt{v^2 + c^2}$ e $g = 0$.
3. Allora $H = (eG - 2fF + gE)/(2(EG - F^2)) = 0$ e $K = (eg - f^2)/(EG - F^2) = -c^2/(v^2 + c^2)^2$. Il valore $\lvert K \rvert$ è massimo sull'asse $v = 0$, dove vale $1/c^2$.
:::

::: solution exr:msf-catenoid-isothermal
1. Abbiamo
$$ \begin{gathered} \mathbf{x}_u = (-a\cosh(z/a)\sin u, a\cosh(z/a)\cos u, 0) , \\ \mathbf{x}_z = (\sinh(z/a)\cos u, \sinh(z/a)\sin u, 1) . \end{gathered} $$
Quindi $E = a^2\cosh^2(z/a)$, $F = 0$ e $G = 1 + \sinh^2(z/a) = \cosh^2(z/a)$. Allora $E = G$ esattamente quando $a = 1$.
2. Con $z = av$ la carta è $a(\cosh v\cos u, \cosh v\sin u, v)$, la carta $\mathbf{c}$ dell'@exr:msf-catenoid-harmonic moltiplicata per $a$. Quindi $E = G = a^2\cosh^2 v$ e $F = 0$.
3. La carta $\mathbf{x}(u, \zeta(v))$ ha $E = \rho(\zeta)^2$, $F = 0$ e $G = (1 + \rho'(\zeta)^2)\zeta'^2$. È isoterma quando $\zeta' = \rho(\zeta)/\sqrt{1 + \rho'(\zeta)^2}$.
:::

::: solution exr:msf-scherk-graph
1. Il coseno è pari, quindi $h(-x, y) = h(x, -y) = h(x, y)$, e $h(y, x) = \log(\cos x/\cos y) = -h(x, y)$.
2. Sulle diagonali $\lvert y \rvert = \lvert x \rvert$, quindi $\cos y = \cos x$ e $h = 0$. Il grafico contiene le due rette $y = \pm x$, $z = 0$ sopra $Q$. Nell'origine $h_x = \tan 0 = 0$ e $h_y = 0$, quindi il piano tangente è $z = 0$.
3. Al centro dei lati $x = \pm\pi/2$, $\cos x \to 0$ e $\cos y \to 1$, quindi $h \to +\infty$. Al centro dei lati $y = \pm\pi/2$, $h \to -\infty$. Lungo una diagonale $h = 0$, quindi il limite in un vertice lungo una diagonale è $0$.
:::

::: solution exr:msf-catenoid-harmonic
1. Per $\cosh v\cos u$ le derivate seconde sono $-\cosh v\cos u$ rispetto a $u$ e $\cosh v\cos u$ rispetto a $v$, con somma $0$. Lo stesso vale per $\cosh v\sin u$, e $v$ è armonica.
2. Abbiamo $\Delta\mathbf{x} = (-\cos u, -\sin u, 0)$ e $\lambda = 1$. Con $N = (\cos u, \sin u, 0)$, $H = -\frac12$ per il @lem:msf-revolution-mean, e $2\lambda^2 H N = -N = \Delta\mathbf{x}$.
3. Se $\mathbf{x}$ è minima, la sua terza coordinata $\zeta(v)$ è armonica, quindi $\zeta'' = 0$ e $\zeta = bv + b_0$. Se $b = 0$, la superficie sta in un piano $z = b_0$. Se $b \ne 0$, la condizione dell'@exr:msf-catenoid-isothermal dice che $\rho/\sqrt{1 + \rho'^2} = \zeta' = b$ è costante lungo il meridiano. Per l'@exr:msf-catenoid-proof il meridiano è una catenaria.
:::

::: solution exr:msf-catenoid-data
1. Con $\sin w = \sin u\cosh v + i\cos u\sinh v$ e $\cos w = \cos u\cosh v - i\sin u\sinh v$, la formula per $\phi^{\mathbf c}$ nella @sec:msf-weierstrass è $(-\sin w, \cos w, -i)$.
2. Dall'@eq:msf-weierstrass, $\phi_1 - i\phi_2 = \frac12 f(1 - g^2) + \frac12 f(1 + g^2) = f$ e $\phi_3/f = g$. Viceversa, supponiamo che $\phi$ soddisfi l'@eq:msf-isotropic e poniamo $f = \phi_1 - i\phi_2$, $g = \phi_3/f$. Allora $(\phi_1 - i\phi_2)(\phi_1 + i\phi_2) = \phi_1^2 + \phi_2^2 = -\phi_3^2$, quindi $\phi_1 + i\phi_2 = -fg^2$. Sommando e sottraendo otteniamo $\phi_1 = \frac12 f(1 - g^2)$ e $\phi_2 = \frac{i}{2} f(1 + g^2)$.
3. Qui $f = -\sin w - i\cos w = -i(\cos w - i\sin w) = -ie^{-iw}$ e $g = -i/f = e^{iw} = e^{-v}e^{iu}$. Allora l'@eq:msf-normal dà $(2e^{-v}\cos u, 2e^{-v}\sin u, e^{-2v} - 1)/(1 + e^{-2v}) = (\cos u, \sin u, -\sinh v)/\cosh v$. Questo vettore ha lunghezza $1$ ed è perpendicolare a $\mathbf{c}_u$ e a $\mathbf{c}_v = (\sinh v\cos u, \sinh v\sin u, 1)$.
4. Abbiamo $\lvert f \rvert = e^v$, $\lvert g \rvert = \lvert g' \rvert = e^{-v}$, quindi $4\lvert g' \rvert / (\lvert f \rvert (1 + \lvert g \rvert^2)^2) = 4e^{-2v}/(1 + e^{-2v})^2 = 1/\cosh^2 v$ e $K = -1/\cosh^4 v$. La curvatura totale è $\int_0^{2\pi} \int_{-\infty}^{\infty} -\cosh^{-4} v \cdot \cosh^2 v \, dv \, du = -2\pi \big[ \tanh v \big]_{-\infty}^{\infty} = -4\pi$.
:::

::: solution exr:msf-critical-distance
1. Abbiamo $\tau'(t) = (\cosh t - t\sinh t)/\cosh^2 t$, che ha il segno di $1 - t\tanh t$. La funzione $t\tanh t$ cresce da $0$ a $\infty$ su $[0, \infty)$, quindi $\tau' > 0$ prima di $t^*$ e $\tau' < 0$ dopo. Vale anche $\tau(0) = 0$, e $\tau(t) \to 0$ per $t \to \infty$.
2. Un catenoide $a\cosh(z/a)$ che passa per gli anelli soddisfa $a\cosh(c/a) = 1$, cioè $\tau(c/a) = c$. Per la parte 1 questa equazione ha due soluzioni $t$ per $0 < c < c^* = \tau(t^*)$, una per $c = c^*$ e nessuna per $c > c^*$.
3. Riduciamo in scala di $1/R$. Ora gli anelli hanno raggio $1$ e semidistanza $\ell/(2R)$, quindi un catenoide esiste solo se $\ell/(2R) \le c^*$.
4. Da $a^*\cosh(c^*/a^*) = 1$ e $c^*/a^* = t^*$ otteniamo $a^* = 1/\cosh t^* = c^*/t^* \approx 0.5524$. Questo è il raggio del collo in $z = 0$.
:::

::: solution exr:msf-graph-equation
1. Con $r = h_{xx}$, $s = h_{xy}$, $t = h_{yy}$ vale $W_x = (pr + qs)/W$, quindi $\partial_x(p/W) = (rW^2 - p^2 r - pqs)/W^3 = ((1 + q^2)r - pqs)/W^3$. Nello stesso modo $\partial_y(q/W) = ((1 + p^2)t - pqs)/W^3$. La somma è $M/W^3$.
2. Deriviamo sotto il segno di integrale: $J'(0) = \iint_D (p\psi_x + q\psi_y)/W \, dx \, dy$. Poiché $\psi = 0$ vicino al bordo, il teorema della divergenza sposta le derivate su $p/W$ e $q/W$ e dà l'enunciato.
3. Se $M = 0$, allora $J'(0) = 0$ per ogni $\psi$. Se $M(x_0, y_0) \ne 0$, prendiamo $\psi \ge 0$ con supporto piccolo vicino a $(x_0, y_0)$ e $\psi(x_0, y_0) > 0$. Allora $J'(0) \ne 0$. L'esercizio usa variazioni verticali $(x, y, h + s\psi)$, non normali.
:::

::: solution exr:msf-catenoid-proof
1. Con $w = \sqrt{1 + \rho'^2}$, $(\rho/w)' = \rho'/w - \rho\rho'\rho''/w^3 = \rho'(w^2 - \rho\rho'')/w^3 = 0$.
2. La costante è $a = \rho/w > 0$. Allora $\rho^2 = a^2(1 + \rho'^2)$, quindi $\rho'^2 = (\rho^2 - a^2)/a^2$.
3. L'equazione dà $\rho'' = (1 + \rho'^2)/\rho > 0$, quindi $\rho'$ cresce strettamente e vale $0$ al più in un punto $z_0$. Per la parte 2, $\rho = a$ esattamente dove $\rho' = 0$. Su un intervallo dove $\rho' > 0$, $dz = a \, d\rho/\sqrt{\rho^2 - a^2}$, quindi $z - b = a\operatorname{arcosh}(\rho/a)$ e $\rho = a\cosh((z - b)/a)$. Dove $\rho' < 0$ lo stesso calcolo dà $\rho = a\cosh((z - b')/a)$ con $z < b'$. Se esiste $z_0$, tutte e due le formule danno $\rho = a$ in $z_0$, quindi $b = b' = z_0$.
4. Sul catenoide $r = a\cosh(z/a)$ la curvatura è $K = -1/(a^2\cosh^4(z/a)) = -a^2/r^4$. Vicino a un punto in cui il pezzo di piano incontra il pezzo di catenoide, $r$ resta limitata, quindi $K \le -\delta < 0$ dalla parte del catenoide, mentre $K = 0$ dalla parte del piano. Questo contraddice la continuità di $K$.
:::

::: solution exr:msf-no-compact-proof
1. La funzione $\lVert \mathbf{p} \rVert^2$ ha un massimo su $S$ in $\mathbf{p}_0$, quindi il suo differenziale $2\langle \mathbf{p}_0, \cdot \rangle$ è $0$ su $T_{\mathbf{p}_0}S$.
2. La funzione $\lVert \alpha(s) \rVert^2$ ha un massimo in $s = 0$, quindi la sua derivata seconda $2\lVert \alpha'(0) \rVert^2 + 2\langle \alpha''(0), \mathbf{p}_0 \rangle = 2 + 2\langle \alpha''(0), \mathbf{p}_0 \rangle$ è al più $0$.
3. La curvatura normale nella direzione $\alpha'(0)$ è $\langle \alpha''(0), N \rangle = -\langle \alpha''(0), \mathbf{p}_0 \rangle/R \ge 1/R$. Quindi $k_1, k_2 \ge 1/R$ e $K = k_1 k_2 \ge 1/R^2$.
4. Una superficie minima ha $K \le 0$ per la @prop:msf-nonpositive, quindi $S$ non è minima.
:::

::: solution exr:msf-gauss-map-proof
1. Scriviamo $g' = \alpha + i\beta$. Per l'@eq:msf-polynomial la matrice delle derivate parziali di $(\operatorname{Re} g, \operatorname{Im} g)$ è $\begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix}$, che è $\lvert g' \rvert$ volte una rotazione.
2. Per l'@eq:rsf-stereo-metric, $\boldsymbol{\sigma}$ moltiplica le lunghezze per $2/(1 + \lvert w \rvert^2)$ e conserva gli angoli. La composizione $N \circ \mathbf{x} = \boldsymbol{\sigma} \circ g$ le moltiplica per $\nu = 2\lvert g' \rvert/(1 + \lvert g \rvert^2)$. La carta $\mathbf{x}$ ha $E = G = \lambda^2$ e $F = 0$, quindi moltiplica le lunghezze per $\lambda$.
3. Per $\mathbf{a} = a_1\mathbf{x}_u + a_2\mathbf{x}_v$ vale $dN(\mathbf{a}) = a_1(N \circ \mathbf{x})_u + a_2(N \circ \mathbf{x})_v$. Quindi $\langle dN(\mathbf{a}), dN(\mathbf{b}) \rangle = \nu^2 (a_1 b_1 + a_2 b_2) = (\nu/\lambda)^2 \langle \mathbf{a}, \mathbf{b} \rangle$. Un'applicazione lineare che moltiplica i prodotti scalari per $\mu^2$ ha determinante $\pm\mu^2$. La curvatura gaussiana è $\det dN$, e la parte 4 mostra che il segno è $-$, quindi $K = -(\nu/\lambda)^2$. Questo dà l'@eq:msf-gauss-conformal e l'@eq:msf-curvature.
4. Un calcolo dà $\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v = -\frac{4}{(1 + r^2)^2} \boldsymbol{\sigma}$. L'applicazione $g$ conserva l'orientazione del piano, poiché il suo determinante è $\alpha^2 + \beta^2 > 0$. Quindi $(N \circ \mathbf{x})_u \times (N \circ \mathbf{x})_v$ è un multiplo negativo di $\boldsymbol{\sigma}(g) = N$, mentre $\mathbf{x}_u \times \mathbf{x}_v = \lambda^2 N$.
:::

::: solution exr:msf-associate-isometry
1. Abbiamo $\partial_u \phi = \mathbf{x}_{uu} - i\mathbf{x}_{uv}$, quindi $\langle \partial_u \phi, N \rangle = e - if$. Poiché $\mathbf{x}_{uu} + \mathbf{x}_{vv} = \mathbf{0}$ per il @thm:msf-harmonic, vale $g = \langle \mathbf{x}_{vv}, N \rangle = -e$.
2. La carta $\mathbf{x}_t$ soddisfa $\phi_t = e^{it}\phi$ e ha la stessa normale $N$ per la @prop:msf-associate-family. Quindi $e_t - if_t = \langle \partial_u \phi_t, N \rangle = e^{it}(e - if)$. Per $t = \pi/2$ otteniamo $i(e - if) = f + ie$, quindi $e_{\pi/2} = f$ e $f_{\pi/2} = -e$.
3. Poiché $E = G$, la direzione che forma un angolo $\theta$ con $\mathbf{x}_u$ ha curvatura normale $(e\cos 2\theta + f\sin 2\theta)/\lambda^2$. È estrema dove $-e\sin 2\theta + f\cos 2\theta = 0$. Sulla superficie coniugata la curvatura normale è $(f\cos 2\theta - e\sin 2\theta)/\lambda^2$, che vale $0$ per la stessa $\theta$. Quindi le direzioni principali di $\mathbf{x}$ sono direzioni asintotiche della superficie coniugata. La coniugata della superficie coniugata è $-\mathbf{x}$, e otteniamo il viceversa.
4. I meridiani $u = \text{cost}$ e i paralleli $v = \text{cost}$ sono le linee di curvatura del catenoide. Sull'elicoide $\mathbf{h}$ le curve $u = \text{cost}$ sono le generatrici e le curve $v = \text{cost}$ sono eliche. Tutte e due sono curve asintotiche, poiché $e = g = 0$ per $\mathbf{h}$.
:::

::: solution exr:msf-lagrange-source
1. Una forma $P\,dx + Q\,dy$ è chiusa quando $\partial_y P = \partial_x Q$. Per $P = q/W$ e $Q = -p/W$ questo diventa $\partial_y(q/W) = -\partial_x(p/W)$, la forma a divergenza. Lagrange trova la condizione critica con il metodo delle variazioni e la enuncia come condizione perché un'espressione di questo tipo sia un differenziale esatto.
2. Con $r^2 = x^2 + y^2$ vale $h_x = -y/r^2$, $h_y = x/r^2$, $h_{xx} = 2xy/r^4$, $h_{yy} = -2xy/r^4$ e $h_{xy} = (y^2 - x^2)/r^4$. Il primo membro dell'@eq:msf-minimal-equation è $\frac{2xy}{r^4}\big( (1 + \frac{x^2}{r^4}) - (1 + \frac{y^2}{r^4}) \big) + \frac{2xy}{r^4} \cdot \frac{y^2 - x^2}{r^4} = 0$. Il grafico è una parte dell'elicoide $(v\cos u, v\sin u, u)$ con $v > 0$ e $\lvert u \rvert < \pi/2$.
3. Un'estensione continua sarebbe una scelta continua dell'angolo polare su $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$, che non esiste: l'angolo cresce di $2\pi$ lungo una circonferenza centrata nell'origine. L'elicoide non è un grafico sull'intero piano, quindi non c'è contraddizione con il @thm:msf-bernstein.
:::

::: solution exr:msf-meusnier-source
1. Per $\rho = a\cosh(z/a)$ la curvatura del meridiano è $\lvert \rho'' \rvert/(1 + \rho'^2)^{3/2} = 1/(a\cosh^2(z/a))$, quindi il raggio di curvatura è $a\cosh^2(z/a)$. La normale incontra l'asse dopo la lunghezza $\rho\sqrt{1 + \rho'^2} = a\cosh^2(z/a)$.
2. Il parallelo è una circonferenza di raggio $\rho$, e il suo piano forma con la normale alla superficie un angolo che ha per coseno $1/\sqrt{1 + \rho'^2}$. Per il teorema di Meusnier la curvatura normale nella sua direzione è in valore assoluto $1/(\rho\sqrt{1 + \rho'^2})$, l'inverso della lunghezza della parte 1. Il meridiano si incurva allontanandosi dall'asse e il parallelo si incurva verso l'asse, quindi le due curvature principali hanno segni opposti e lo stesso valore assoluto.
3. Per $h = F(r)$, $\nabla h = F'(r) \, (x, y)/r$, e $\operatorname{div}(\nabla h/W) = \frac1r \big( rF'/\sqrt{1 + F'^2} \big)'$. Per l'@exr:msf-graph-equation il grafico è minimo se e solo se $rF'/\sqrt{1 + F'^2} = a$ è costante. Allora $F'^2(r^2 - a^2) = a^2$, quindi $F' = a/\sqrt{r^2 - a^2}$ e $F = a\operatorname{arcosh}(r/a)$ a meno di una costante. Questa è la metà superiore del catenoide $r = a\cosh(z/a)$.
:::

::: solution exr:msf-douglas-source
1. Abbiamo $\sqrt{EG - F^2} \le \sqrt{EG} \le \frac12(E + G)$, con uguaglianza nel primo passo esattamente quando $F = 0$ e nel secondo esattamente quando $E = G$. Poi integriamo.
2. Se $m$ è conforme con fattore $\mu$, allora $\mathbf{x} \circ m$ ha $E + G$ uguale a $\mu^2$ volte il valore di $E + G$ di $\mathbf{x}$ in $m$, e $\mu^2$ è il determinante jacobiano di $m$. Il cambio di variabili dà $D(\mathbf{x} \circ m) = D(\mathbf{x})$. L'area non cambia con nessun diffeomorfismo per lo stesso cambio di variabili.
3. I diffeomorfismi conformi del disco formano un gruppo con tre parametri reali, che non è compatto. Una successione $\mathbf{x} \circ m_k$ può avere sempre la stessa energia e tendere comunque a un'applicazione costante dentro il disco. Fissare le immagini di tre punti elimina questa libertà. Se $\mathbf{x}_0$ minimizza $D$ e $\mathbf{y}$ è un'altra applicazione ammessa, riparametrizziamo $\mathbf{y}$ in modo che sia isoterma. Allora $A(\mathbf{x}_0) \le D(\mathbf{x}_0) \le D(\mathbf{y}) = A(\mathbf{y})$. Applicando questo a una riparametrizzazione isoterma di $\mathbf{x}_0$ otteniamo $D(\mathbf{x}_0) = A(\mathbf{x}_0)$, quindi $\mathbf{x}_0$ è isoterma per la parte 1.
:::

::: solution exr:msf-costa-source
1. Il piano ha $\gamma = 0$ e un'estremità con $I = 1$, e la formula dà $2\pi(2 - 2) = 0$. Il catenoide ha due estremità con $I = 1$, e la formula dà $2\pi(2 - 4) = -4\pi$, come nell'@exr:msf-catenoid-data. La superficie di Enneper ha un'estremità con $I = 3$, e la formula dà $2\pi(2 - 4) = -4\pi$, come nella @prop:msf-enneper-total.
2. Con tutti gli $I_j = 1$ la formula dà $2\pi(2 - 2\gamma - 2r) = -4\pi(\gamma + r - 1)$. Per il teorema di Osserman nella @sec:msf-gauss-map la curvatura totale è $-4\pi m$ per il grado $m$ dell'applicazione di Gauss, quindi $m = \gamma + r - 1$.
3. La superficie di Costa ha $\gamma = 1$ e $r = 3$, quindi la sua curvatura totale è $-12\pi$, e la sua applicazione di Gauss ha grado $3$.
:::

::: solution exr:msf-relax-compute
1. Sul bordo le due funzioni coincidono. Il primo membro dell'@eq:msf-minimal-equation per $x^2 - y^2$ è $8(y^2 - x^2)$, che non è $0$ fuori dalle diagonali.
2. Il programma fa $734$, $2209$ e $4799$ passate per $n = 16$, $32$ e $64$. La differenza massima è $0.1424$, $0.1432$ e $0.1433$ con quattro cifre, nei punti della griglia più vicini a $(\pm 0.78, 0)$ e $(0, \pm 0.78)$. Intorno a $(\pm 0.78, 0)$ la lamina sta più in basso di $x^2 - y^2$, con il valore $0.467$ per $n = 64$ contro $0.610$.
3. Il telaio non cambia con $(x, y) \mapsto (-x, y)$ e con $(x, y) \mapsto (x, -y)$, e cambia segno con $(x, y) \mapsto (y, x)$. L'equazione non cambia con queste applicazioni e con $h \mapsto -h$. Quindi $-h(y, x)$ risolve lo stesso problema. Il problema ha una sola soluzione, e qui non lo dimostriamo, quindi $h(y, x) = -h(x, y)$ e $h(0, 0) = 0$. Il programma dà $\lvert h(0, 0) \rvert < 10^{-5}$.
4. Le differenze variano di $8 \cdot 10^{-4}$ da $n = 16$ a $32$ e di $10^{-4}$ da $32$ a $64$. Convergono a circa $0.143$, e le variazioni decrescono almeno come $d^2$, come per la superficie di Scherk nella @sec:msf-plateau.
:::

::: solution exr:msf-lean
La prima parte si riduce a $\cosh^2 = 1 + \sinh^2$ dopo che `field_simp` semplifica $a$. La seconda parte è la regola della catena per $t \mapsto t/a$ e $\cosh$.

```lean
example (a z : ℝ) (ha : a ≠ 0) :
    a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = 1 + Real.sinh (z / a) ^ 2 ∧
    deriv (fun t => a * Real.cosh (t / a)) z = Real.sinh (z / a) := by
  refine ⟨?_, ?_⟩
  · have h := Real.cosh_sq_sub_sinh_sq (z / a)
    rw [show a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = Real.cosh (z / a) ^ 2 by field_simp]
    linarith
  · have h1 : HasDerivAt (fun t : ℝ => t / a) (1 / a) z := (hasDerivAt_id z).div_const a
    have h2 := h1.cosh.const_mul a
    rw [h2.deriv]
    field_simp
```

La dimostrazione usa l'import `Mathlib.Analysis.SpecialFunctions.Trigonometric.DerivHyp`. Per enunciare il @thm:msf-harmonic servirebbe una superficie parametrizzata in $\mathbb{R}^3$, la sua normale unitaria e la sua curvatura media, oltre alla condizione $E = G$, $F = 0$. Mathlib ha `InnerProductSpace.HarmonicOnNhd` per funzioni su uno spazio con prodotto scalare, che copre le coordinate armoniche, ma non ha la curvatura media di una superficie.
:::
