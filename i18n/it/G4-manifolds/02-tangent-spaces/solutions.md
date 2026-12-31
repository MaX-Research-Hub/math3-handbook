---
title: Soluzioni
source: content/G4-manifolds/02-tangent-spaces/solutions.md
source_hash: "3832ba18"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tgt-smooth-maps
1. Qui $\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$, quindi $h \circ \varphi_S^{-1}(\mathbf{u}) = (1 - s)/(1 + s)$. Il suo gradiente è $-4\mathbf{u}/(1 + s)^2$, che si annulla solo in $\mathbf{u} = \mathbf{0}$, il polo nord. La carta $\varphi_N$ dà il polo sud come secondo punto con questa proprietà.
2. Sì. Il rappresentante locale è $s \mapsto \psi\big( 2\psi^{-1}(s) \big) = (2s^{1/3})^3 = 8s$, che è liscio.
3. Per la @def:smf-real-projective-space, $\mathbb{R}P^2$ ha la topologia dello spazio delle orbite $S^2/\{ \pm 1 \}$. L'applicazione $S^2 \to \mathbb{R}P^2$ è la proiezione sulle orbite, che è continua per definizione della topologia quoziente.
:::

::: answer chk:tgt-velocities
1. Il gradiente di $x^2 + y^2$ in $(0, 1)$ è $(0, 2)$, quindi lo spazio tangente è il suo nucleo, la retta dei vettori $(a, 0)$. La curva $t \mapsto (\sin 3t, \cos 3t)$ ha velocità $(3, 0)$ in $t = 0$.
2. Il gradiente di $xy$ è $(y, x, 0)$, che è $\mathbf{0}$ in $\mathbf{p}$, quindi $D_{\mathbf{v}} f(\mathbf{p}) = 0$. Il gradiente di $xyz$ è $(yz, xz, xy)$, anch'esso $\mathbf{0}$ in $\mathbf{p}$, quindi la risposta è di nuovo $0$.
3. La curva è $\cos t \, \mathbf{p} + \sin t \, \mathbf{v}$, quindi la sua derivata seconda è $-\cos t \, \mathbf{p} - \sin t \, \mathbf{v}$. In $t = 0$ essa vale $-\mathbf{p}$, che punta al centro della sfera.
:::

::: answer chk:tgt-derivations
1. Solo il primo. Il secondo manda la costante $1$ in $1$, in contrasto con la @prop:tgt-constants. Per il terzo, prendi $f = x$ e $g = y$: allora $\partial_1 \partial_2 (xy)(\mathbf{0}) = 1$, mentre $f(\mathbf{0}) v(g) + g(\mathbf{0}) v(f) = 0$.
2. Per il @thm:tgt-basis, $v = 2 \, \partial/\partial x|_{\mathbf{0}} - \partial/\partial y|_{\mathbf{0}}$. Le derivate parziali di $e^x \cos y$ in $\mathbf{0}$ sono $1$ e $0$. Quindi $v(e^x \cos y) = 2$.
3. Scrivi $h = x - 1$ e $k = y - 1$. La formula della dimostrazione dà $g_1 = \int_0^1 2(1 + th)(1 + tk) \, dt = 2 + h + k + 2hk/3$ e $g_2 = \int_0^1 (1 + th)^2 \, dt = 1 + h + h^2/3$. La fattorizzazione $x^2 y - 1 = (x - 1)(x + 1)y + (y - 1)$ dà una seconda risposta, $g_1 = (x + 1)y$ e $g_2 = 1$. Tutte e due le coppie hanno $g_1(\mathbf{a}) = 2$ e $g_2(\mathbf{a}) = 1$.
:::

::: answer chk:tgt-differential
1. La matrice jacobiana di $F$ è $\begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$, che in $(1, 1)$ diventa $\begin{pmatrix} 2 & -2 \\ 2 & 2 \end{pmatrix}$. La sua prima colonna dà $dF_{(1, 1)}(\partial/\partial x) = 2 \, \partial/\partial x + 2 \, \partial/\partial y$ in $F(1, 1) = (0, 2)$.
2. Per l'@eq:tgt-change-basis con $r = \sqrt{x^2 + y^2}$ e $\theta$ l'angolo, si ha $\partial r/\partial x = \cos\theta$ e $\partial\theta/\partial x = -\sin\theta/r$. Quindi $\partial/\partial x = \cos\theta \, \partial/\partial r - (\sin\theta/r) \, \partial/\partial\theta$.
3. La curva è $\gamma(t) = (2t, 0, t^2 - 1)/(t^2 + 1)$, con $\gamma(0) = (0, 0, -1)$, il polo sud. La sua derivata in $0$ è $(2, 0, 0)$.
:::

::: answer chk:tgt-tangent-bundle
1. Sia $\tau(x, y) = (r, \theta)$ l'applicazione di transizione dalla carta cartesiana alla carta polare. In $(x, y) = (2, 0)$, $D\tau = \begin{pmatrix} x/r & y/r \\ -y/r^2 & x/r^2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1/2 \end{pmatrix}$. Quindi l'@eq:tgt-bundle-transition manda $(2, 0, v^1, v^2)$ in $(2, 0, v^1, v^2/2)$.
2. Sì. In una carta di $M$ e nella sua carta naturale di $TM$, la sezione nulla ha rappresentante locale $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$, che è liscia.
3. $TM$ ha dimensione $2n$, quindi $T(TM)$ ha dimensione $4n$.
:::

::: answer chk:tgt-inverse
1. Il determinante jacobiano è $e^{2x} > 0$, quindi $F$ è un diffeomorfismo locale in ogni punto di $\mathbb{R}^2$ per il @thm:tgt-inverse-function. Non è iniettivo, poiché $F(x, y + 2\pi) = F(x, y)$. Quindi non è un diffeomorfismo sulla sua immagine $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$.
2. In una carta angolare sul dominio e una carta angolare adatta sul codominio, l'applicazione è $\theta \mapsto 2\theta$, con derivata $2 \ne 0$. Quindi è un diffeomorfismo locale. Ogni punto $e^{i\alpha}$ ha le due controimmagini $e^{i\alpha/2}$ e $-e^{i\alpha/2}$.
3. Un omeomorfismo non deve necessariamente avere una derivata in nessun punto, quindi la regola della catena non dice niente. L'enunciato per gli omeomorfismi è l'invarianza della dimensione di Brouwer [@brouwer1911b], e la sua dimostrazione richiede la topologia algebrica.
:::

::: answer chk:tgt-cotangent
1. $df = 2xy \, dx + x^2 \, dy$, quindi $df_{(1, 2)} = 4 \, dx + dy$. Su $\mathbf{v} = (1, -1)$ dà $4 - 1 = 3$.
2. Da $x = r\cos\theta$ e dall'@eq:tgt-covector-change, $dx = \cos\theta \, dr - r\sin\theta \, d\theta$.
3. $SO(3)$ ha dimensione $3$, quindi $T^*_pSO(3)$ ha dimensione $3$. $T^*S^2$ ha dimensione $4$, quindi ognuno dei suoi spazi cotangenti ha dimensione $4$.
:::

::: answer chk:tgt-link-g3
1. Il punto $(1, 0, 0)$ ha $u = v = 0$. Le derivate parziali sono $\mathbf{x}_u = (-\sin u\cos v, \cos u\cos v, 0) = (0, 1, 0)$ e $\mathbf{x}_v = (-\cos u\sin v, -\sin u\sin v, \cos v) = (0, 0, 1)$. Queste sono $d\iota(\partial/\partial u)$ e $d\iota(\partial/\partial v)$.
2. La rotazione è l'applicazione lineare $(x, y, z) \mapsto (-y, x, z)$, quindi il suo differenziale in $\mathbf{p}$ è la stessa applicazione lineare sul piano $\mathbf{p}^\perp$, il piano $yz$. Manda questo piano sul piano $xz$, il piano tangente in $(0, 1, 0)$, con $\mathbf{e}_2 \mapsto -\mathbf{e}_1$ e $\mathbf{e}_3 \mapsto \mathbf{e}_3$.
:::

## Esercizi

::: solution exr:tgt-height-south
Nella carta $\varphi_S$, $\hat{h}(\mathbf{u}) = (1 - s)/(1 + s)$ con $s = \lVert \mathbf{u} \rVert^2$. Quindi
$$ \frac{\partial \hat{h}}{\partial u^i} = \frac{-2u^i (1 + s) - 2u^i (1 - s)}{(1 + s)^2} = -\frac{4u^i}{(1 + s)^2} . $$
Per l'@eq:tgt-differential-coordinates, la matrice di $dh_p$ è la riga $-4(u^1, u^2)/(1 + s)^2$. Si annulla solo in $\mathbf{u} = \mathbf{0}$, il polo nord. Sull'asse $u^1$, $\lvert dh_p(\partial/\partial u^1|_p) \rvert = 4\lvert u \rvert/(1 + u^2)^2$. La derivata di $u/(1 + u^2)^2$ è $(1 - 3u^2)/(1 + u^2)^3$, quindi il valore massimo si ha per $u = \pm 1/\sqrt{3}$. Il valore è $3\sqrt{3}/4$, nei punti $(\pm\sqrt{3}/2, 0, 1/2)$ di latitudine $\pi/6$.
:::

::: solution exr:tgt-spherical
I vettori coordinati sono le colonne della matrice jacobiana di $(\rho, \theta, \phi) \mapsto (x, y, z)$, per l'@eq:tgt-change-basis:
$$ \frac{\partial}{\partial\rho} = \cos\phi\cos\theta \, \frac{\partial}{\partial x} + \cos\phi\sin\theta \, \frac{\partial}{\partial y} + \sin\phi \, \frac{\partial}{\partial z} , \qquad \frac{\partial}{\partial\theta} = -\rho\cos\phi\sin\theta \, \frac{\partial}{\partial x} + \rho\cos\phi\cos\theta \, \frac{\partial}{\partial y} , $$
$$ \frac{\partial}{\partial\phi} = -\rho\sin\phi\cos\theta \, \frac{\partial}{\partial x} - \rho\sin\phi\sin\theta \, \frac{\partial}{\partial y} + \rho\cos\phi \, \frac{\partial}{\partial z} . $$
Considerando le componenti come vettori di $\mathbb{R}^3$, i prodotti scalari danno $-\rho\cos^2\phi \sin\theta\cos\theta + \rho\cos^2\phi\sin\theta\cos\theta = 0$, poi $-\rho\sin\phi\cos\phi(\cos^2\theta + \sin^2\theta) + \rho\sin\phi\cos\phi = 0$, e $\rho^2\cos\phi\sin\phi(\sin\theta\cos\theta - \sin\theta\cos\theta) = 0$. I quadrati delle lunghezze sono $1$, $\rho^2\cos^2\phi$ e $\rho^2$.
:::

::: solution exr:tgt-powers
Per $k = 1$ la formula dice $v(f) = v(f)$. Se vale per $k - 1$, allora l'@eq:tgt-leibniz dà
$$ v(f^k) = v(f \cdot f^{k-1}) = f(p) \, (k - 1) f(p)^{k-2} v(f) + f(p)^{k-1} v(f) = k f(p)^{k-1} v(f) . $$
Se $f(p) \ne 0$, allora $f \ne 0$ su un insieme aperto $U \ni p$ e $1/f$ è liscia su $U$. Per la @prop:tgt-local e la @prop:tgt-open-subset, $v$ agisce sulle funzioni lisce su $U$. Da $f \cdot (1/f) = 1$ su $U$ e dalla @prop:tgt-constants, $0 = f(p) \, v(1/f) + v(f)/f(p)$. Quindi $v(1/f) = -v(f)/f(p)^2$.
:::

::: solution exr:tgt-equator
Sull'equatore $z = 0$, quindi $\varphi_N(\gamma(t)) = (\cos t, \sin t)/(1 - 0) = (\cos t, \sin t)$. La sua derivata dà
$$ \gamma'(t) = -\sin t \, \frac{\partial}{\partial u^1}\Big|_{\gamma(t)} + \cos t \, \frac{\partial}{\partial u^2}\Big|_{\gamma(t)} . $$
La carta inversa è $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$. In un punto con $s = 1$ le sue derivate parziali danno la matrice con righe $(1 - (u^1)^2, \, -u^1 u^2)$, $(-u^1 u^2, \, 1 - (u^2)^2)$ e $(u^1, u^2)$. Quindi $d\iota(\mathbf{w}) = \big( \mathbf{w} - (\mathbf{u} \cdot \mathbf{w})\mathbf{u}, \, \mathbf{u} \cdot \mathbf{w} \big)$. Con $\mathbf{u} = (\cos t, \sin t)$ e $\mathbf{w} = (-\sin t, \cos t)$, si ha $\mathbf{u} \cdot \mathbf{w} = 0$, e $d\iota\big( \gamma'(t) \big) = (-\sin t, \cos t, 0)$. Questa è la derivata di $\iota \circ \gamma$, come afferma la @prop:tgt-level-set.
:::

::: solution exr:tgt-antipodal
L'applicazione $a$ manda $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$ in $(-2\mathbf{u}, 1 - s)/(s + 1)$. Questo punto ha $1 + z = 2/(1 + s)$ e $\varphi_S(x, y, z) = (x, y)/(1 + z)$. Quindi $\varphi_S \circ a \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$. La matrice di $da_p$ in queste carte è $-I$, con determinante $1$. L'applicazione $a$ è la restrizione dell'applicazione lineare $-I$ di $\mathbb{R}^3$. Quindi $da_{\mathbf{p}}$ è $\mathbf{v} \mapsto -\mathbf{v}$, da $\mathbf{p}^\perp$ su $(-\mathbf{p})^\perp = \mathbf{p}^\perp$. Il Capitolo 9 mostra che $a$ inverte l'orientamento di $S^2$; il determinante $1$ qui deriva dalle due carte, che hanno orientamenti opposti.
:::

::: solution exr:tgt-odd-powers
Sia $F = \psi_l^{-1} \circ \psi_k \colon \mathbb{R}_k \to \mathbb{R}_l$, l'applicazione $t \mapsto (t^k)^{1/l}$ con la radice reale dispari. Il suo rappresentante locale nelle carte $\psi_k$ e $\psi_l$ è $\psi_l \circ F \circ \psi_k^{-1} = \mathrm{id}$, e anche quello di $F^{-1}$ è l'identità. Quindi $F$ è un diffeomorfismo. L'applicazione identità $\mathbb{R}_k \to \mathbb{R}_l$ ha rappresentante locale $s \mapsto (s^{1/k})^l = s^{l/k}$. Se $k$ divide $l$, questa è la potenza $s^m$ con $m = l/k$, che è liscia. Se $l$ divide $k$ e $l < k$, è $s^{1/m}$ con l'intero dispari $m = k/l > 1$, che non ha derivata in $0$. Quindi nel secondo caso l'identità è liscia solo quando $k = l$.
:::

::: solution exr:tgt-rp1
Su $(-\pi/2, \pi/2)$ la carta angolare è l'inversa di $\theta \mapsto (\cos\theta, \sin\theta)$, sui punti con $x > 0$. Allora $\pi(\cos\theta, \sin\theta) = [\cos\theta : \sin\theta]$ ha la coordinata affine $\sin\theta/\cos\theta = \tan\theta$. La sua derivata è $\sec^2\theta \ge 1$, quindi $\pi$ è un diffeomorfismo locale in ogni punto con $x > 0$. Su $(\pi/2, 3\pi/2)$ il rappresentante è di nuovo $\tan$, per i punti con $x < 0$. In $(0, \pm 1)$ si usa la carta angolare su $(0, \pi)$ oppure su $(\pi, 2\pi)$ e la carta $[x : y] \mapsto x/y$. Il rappresentante è $\cot$, con derivata $-\csc^2\theta \ne 0$. Per l'@exr:smf-rp1, l'applicazione $Q$ del Capitolo 1 manda $[\cos\theta : \sin\theta]$ in $(\cos 2\theta, \sin 2\theta)$. Quindi $Q \circ \pi$ è l'applicazione $z \mapsto z^2$ di $S^1$ in notazione complessa.
:::

::: solution exr:tgt-circle-bundle
1. Per $\mathbf{p} = (\cos\theta, \sin\theta)$, un vettore $\mathbf{v}$ è ortogonale a $\mathbf{p}$ esattamente quando $\mathbf{v} = t(-\sin\theta, \cos\theta)$, e allora $t = -p^2 v^1 + p^1 v^2$. Quindi $\chi$ è una biiezione su $\theta(W) \times \mathbb{R}$, con inversa $(\theta, t) \mapsto \big( (\cos\theta, \sin\theta), \, t(-\sin\theta, \cos\theta) \big)$. Questa inversa è liscia a valori in $\mathbb{R}^4$. Una funzione angolo è liscia sul cono aperto sopra $W$ in $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$, quindi $\chi$ è la restrizione di un'applicazione liscia su un insieme aperto di $\mathbb{R}^4$. Quindi ogni $\chi$ è un omeomorfismo, le carte coprono $E$, e $E$ è di Hausdorff e a base numerabile come sottoinsieme di $\mathbb{R}^4$. Per il @lem:smf-ambient-charts due qualsiasi di queste carte sono compatibili in modo liscio.
2. Nella carta naturale della carta angolare, un punto di $TS^1$ è $(\theta, a)$, il vettore $a \, \partial/\partial\theta$. La sua immagine con la prima applicazione è $\big( \mathbf{p}, a(-\sin\theta, \cos\theta) \big)$, la cui carta $\chi$ dà $(\theta, a)$. Quindi il rappresentante locale è l'identità, e l'applicazione è un diffeomorfismo. La seconda applicazione ha rappresentante locale $(\theta, t) \mapsto (\theta, t)$ nella carta angolare e in $\chi$, quindi è anch'essa un diffeomorfismo.
:::

::: solution exr:tgt-column-e1
Per $\mathbf{w}$ piccolo, $c^{-1}(\mathbf{w}) = I - 2\hat{\mathbf{w}} + O(\lVert \mathbf{w} \rVert^2)$, come nell'@ex:tgt-column-differential. Poiché $\hat{\mathbf{w}}\mathbf{e}_1 = \mathbf{w} \times \mathbf{e}_1 = (0, w^3, -w^2)$, il rappresentante locale è
$$ \mathbf{w} \mapsto (y, z) = (-2w^3, \, 2w^2) + O(\lVert \mathbf{w} \rVert^2) . $$
Quindi la matrice di $dG_I$ è $\begin{pmatrix} 0 & 0 & -2 \\ 0 & 2 & 0 \end{pmatrix}$. Ha rango $2$ e il suo nucleo è generato da $\partial/\partial w^1|_I$. Queste sono le velocità in $I$ delle rotazioni attorno all'asse $x$, che fissano $\mathbf{e}_1$.
:::

::: solution exr:tgt-integral
$L(f) = f(1) - f(0)$ per il teorema fondamentale del calcolo, quindi $L$ è lineare. Supponi che $L$ sia una derivazione in $p$. Con $f = g = x$, l'@eq:tgt-leibniz dà $L(x^2) = 1 = 2p \cdot L(x) = 2p$, quindi $p = 1/2$. Con $f = x$ e $g = x^2$ essa dà $L(x^3) = 1 = p \cdot L(x^2) + p^2 L(x) = 1/2 + 1/4$, una contraddizione.

Ora sia $v$ una derivazione in $p$ e in $q$, con $p \ne q$. Per ogni $f$, la regola di Leibniz con $g = f$ dà $2f(p) v(f) = v(f^2) = 2f(q) v(f)$. Quindi $v(f) = 0$ quando $f(p) \ne f(q)$. In particolare $v(x) = 0$. Se $f(p) = f(q)$, allora $f + x$ assume valori diversi in $p$ e in $q$, quindi $v(f) = v(f + x) - v(x) = 0$.
:::

::: solution exr:tgt-dtheta
In $\mathbf{p} = (\cos\theta, \sin\theta)$, $\omega_{\mathbf{p}}(\mathbf{v}) = -p^2 v^1 + p^1 v^2$ è una forma lineare su $\mathbb{R}^2$. L'applicazione $\omega_{\mathbf{p}} \circ d\iota_p$ è una forma lineare su $T_pS^1$, il covettore dell'enunciato. Per l'@ex:tgt-circle-bundle, $d\iota(\partial_\theta|_p) = (-\sin\theta, \cos\theta)$, quindi $\omega_p(\partial_\theta|_p) = \sin^2\theta + \cos^2\theta = 1$. Per una carta angolare $\theta$, si ha anche $d\theta_p(\partial_\theta|_p) = 1$, e $T^*_pS^1$ ha dimensione $1$. Quindi $\omega_p = d\theta_p$ per ogni carta angolare in $p$. Nella carta naturale di una carta angolare, l'applicazione $S^1 \times \mathbb{R} \to T^*S^1$, $(p, t) \mapsto (p, t\omega_p)$, ha rappresentante $(\theta, t) \mapsto (\theta, t)$. Quindi è un diffeomorfismo. Il campo di covettori $\omega$ è definito su tutto $S^1$, ma nessuna funzione $\theta$ lo è, e il Capitolo 10 precisa questo fatto.
:::

::: solution exr:tgt-hadamard-star
1. Per $\mathbf{x} \in U$ il segmento $\mathbf{a} + t(\mathbf{x} - \mathbf{a})$, $0 \le t \le 1$, sta in $U$. Sia
$$ g_i(\mathbf{x}) = \int_0^1 \frac{\partial f}{\partial x^i}\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt . $$
La funzione integranda è liscia in $(t, \mathbf{x})$, quindi $g_i$ è liscia per il @lem:tech-differentiate-under, e $g_i(\mathbf{a}) = \partial f/\partial x^i(\mathbf{a})$. Per il teorema fondamentale del calcolo e la regola della catena, $f(\mathbf{x}) - f(\mathbf{a}) = \int_0^1 \frac{d}{dt} f\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt = \sum_i (x^i - a^i) g_i(\mathbf{x})$.
2. Per $n = 1$ e $x \ne a$, $g(x) = (f(x) - f(a))/(x - a)$ è determinato, e $g(a)$ è determinato dalla continuità. Per $f(x, y) = xy$, sia $(g_1, g_2) = (y, 0)$ sia $(g_1, g_2) = (0, x)$ funzionano. L'integrale della parte 1 fornisce una terza coppia, $(y/2, x/2)$.
3. Se $x\lvert x \rvert = x g(x)$, allora $g(x) = \lvert x \rvert$ per $x \ne 0$, e la continuità dà $g(0) = 0$. Quindi $g = \lvert x \rvert$, che non ha derivata in $0$. La funzione $f$ è di classe $C^1$ ma non di classe $C^2$, quindi il lemma non si applica.
:::

::: solution exr:tgt-curve-classes
1. Sia $\psi$ una seconda carta in $p$ e sia $\tau = \psi \circ \varphi^{-1}$ vicino a $\varphi(p)$. Per la regola della catena in $\mathbb{R}^n$, $(\psi \circ \gamma)'(0) = D\tau\big( \varphi(p) \big) (\varphi \circ \gamma)'(0)$, e lo stesso vale per $\sigma$. Quindi derivate uguali in $\varphi$ danno derivate uguali in $\psi$.
2. Per la @prop:tgt-velocity-derivation, le componenti di $\gamma'(0)$ nella base $\partial/\partial x^i|_p$ sono le componenti di $(\varphi \circ \gamma)'(0)$. Quindi curve equivalenti hanno la stessa velocità, e l'applicazione è ben definita. È iniettiva per lo stesso motivo. Per $v = \sum_i v^i \, \partial/\partial x^i|_p$, la curva $\gamma(t) = \varphi^{-1}\big( \varphi(p) + t\mathbf{v} \big)$, per $\lvert t \rvert$ sufficientemente piccolo, ha velocità $v$. Quindi l'applicazione è suriettiva.
3. Nella carta $\varphi$, la somma è la classe della curva $t \mapsto \varphi^{-1}\big( \varphi(\gamma(t)) + \varphi(\sigma(t)) - \varphi(p) \big)$, per $\lvert t \rvert$ sufficientemente piccolo. La sua derivata nella carta è la somma delle due derivate.
:::

::: solution exr:tgt-product
Siano $(U, \varphi)$ e $(V, \psi)$ carte in $p$ e $q$. Allora $\varphi \times \psi$ è una carta in $(p, q)$ con coordinate $(x^1, \dots, x^m, y^1, \dots, y^n)$. In queste carte, $\pi_1$ e $\pi_2$ hanno per rappresentanti $(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{x}$ e $(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{y}$. Le loro matrici jacobiane sono $(I_m \ 0)$ e $(0 \ I_n)$. Quindi l'applicazione dell'enunciato ha matrice identità $I_{m+n}$ nelle basi dei vettori coordinati, ed è un isomorfismo.

Per il toro, $T_{(p, q)}(S^1 \times S^1) \cong T_pS^1 \oplus T_qS^1$, con la base $\partial_\theta|_p$, $\partial_\phi|_q$ dei due angoli. Lo stesso calcolo con le carte mostra che $T(M \times N) \to TM \times TN$, $v \mapsto (d\pi_1(v), d\pi_2(v))$, ha rappresentante $(\mathbf{x}, \mathbf{y}, \mathbf{v}, \mathbf{w}) \mapsto (\mathbf{x}, \mathbf{v}, \mathbf{y}, \mathbf{w})$ nelle carte naturali. Quindi è un diffeomorfismo. Con l'@ex:tgt-circle-bundle, $T(S^1 \times S^1) \cong (S^1 \times \mathbb{R}) \times (S^1 \times \mathbb{R}) \cong S^1 \times S^1 \times \mathbb{R}^2$.
:::

::: solution exr:tgt-boundary-diffeo
Sia $p \in \operatorname{Int} M$, con una carta $\varphi$ che manda un intorno di $p$ in $\{ x^m > 0 \}$. Supponi che $F(p) \in \partial N$, con una carta $\psi$ tale che $\psi(F(p)) \in \partial\mathbb{H}^n$. Sia $\tau = \psi \circ F \circ \varphi^{-1}$ vicino a $\varphi(p)$ e sia $\sigma = \varphi \circ F^{-1} \circ \psi^{-1}$ vicino a $\psi(F(p))$. Tutte e due sono lisce e $\sigma$ si estende a un'applicazione liscia $\tilde{\sigma}$ su un insieme aperto di $\mathbb{R}^n$. Da $\tilde{\sigma} \circ \tau = \mathrm{id}$ e $\tau \circ \sigma = \mathrm{id}$, la regola della catena dà $D\tilde{\sigma} \, D\tau = I_m$ e $D\tau \, D\tilde{\sigma} = I_n$ nei due punti. Quindi $m = n$ e $D\tau(\varphi(p))$ è invertibile. La dimostrazione della parte 2 del @thm:tgt-invariance si applica ora alla lettera. L'applicazione $\tau$ manda un intorno di $\varphi(p)$ su un insieme aperto di $\mathbb{R}^n$ che contiene un punto di $\partial\mathbb{H}^n$, ma i suoi valori appartengono a $\mathbb{H}^n$.

Quindi $F(\operatorname{Int} M) \subseteq \operatorname{Int} N$, e lo stesso ragionamento per $F^{-1}$ dà $F^{-1}(\operatorname{Int} N) \subseteq \operatorname{Int} M$. Quindi $F(\operatorname{Int} M) = \operatorname{Int} N$. Per il @thm:tgt-invariance, $\partial M$ e $\partial N$ sono i complementari, quindi $F(\partial M) = \partial N$. Per l'@ex:smf-closed-ball il bordo di $\bar B^n$ è $S^{n-1}$, quindi ogni diffeomorfismo di $\bar B^n$ manda $S^{n-1}$ su se stesso.
:::

::: solution exr:tgt-sphere-bundle
1. Per la @prop:tgt-level-set, $d\iota_p$ è iniettiva, con immagine $\mathbf{p}^\perp$. Quindi $\Phi$ manda la fibra $T_pS^2$ iniettivamente sull'insieme delle coppie $(\mathbf{p}, \mathbf{v}) \in E$, e $\Phi$ è una biiezione.
2. La carta naturale di $\varphi_N$, trasportata in $E$, ha inversa $(\mathbf{u}, \mathbf{w}) \mapsto \big( \varphi_N^{-1}(\mathbf{u}), \, D\varphi_N^{-1}(\mathbf{u}) \mathbf{w} \big)$, che è liscia in $\mathbb{R}^6$. La carta $\varphi_N$ è la restrizione di $\Phi_N(x, y, z) = (x, y)/(1 - z)$, liscia per $z < 1$. Da $\Phi_N \circ \varphi_N^{-1} = \mathrm{id}$ segue $\mathbf{w} = D\Phi_N(\mathbf{p}) \mathbf{v}$. Quindi la carta trasportata è la restrizione di $(\mathbf{p}, \mathbf{v}) \mapsto \big( \Phi_N(\mathbf{p}), D\Phi_N(\mathbf{p})\mathbf{v} \big)$, liscia su $\{ z < 1 \} \times \mathbb{R}^3$. La carta di $\varphi_S$ è la stessa con $z$ sostituito da $-z$.
3. L'applicazione di transizione è $\tau(\mathbf{u}) = \mathbf{u}/s$ con $s = \lVert \mathbf{u} \rVert^2$, per l'@eq:smf-inversion. Le sue derivate parziali sono $\partial(u^i/s)/\partial u^j = \delta_{ij}/s - 2u^i u^j/s^2$. Quindi l'@eq:tgt-bundle-transition dà
$$ (\mathbf{u}, \mathbf{v}) \mapsto \Big( \frac{\mathbf{u}}{s}, \ \frac{1}{s}\Big( \mathbf{v} - \frac{2(\mathbf{u} \cdot \mathbf{v})}{s} \mathbf{u} \Big) \Big) , \qquad \mathbf{u} \ne \mathbf{0} . $$
La parte vettoriale è la riflessa di $\mathbf{v}$ rispetto alla retta ortogonale a $\mathbf{u}$, riscalata di $1/s$.
:::

::: solution exr:tgt-milnor
Milnor prende i fibrati su $S^4$ con fibra $S^3$ e gruppo $SO(4)$, che sono classificati da coppie di interi $(h, j)$. Per $h + j = 1$ lo spazio totale $M_k$, con $k = h - j$, ammette una funzione liscia con esattamente due punti critici, tutti e due non degeneri. Per un teorema di Reeb, $M_k$ è allora omeomorfo a $S^7$. Ogni varietà liscia chiusa $M$ di dimensione $7$ di questo tipo è il bordo di una varietà liscia di dimensione $8$, $W$. L'invariante è $\lambda(M) \equiv 2p_1^2[W] - \sigma(W) \pmod 7$, dove $p_1$ è la prima classe di Pontryagin e $\sigma$ la segnatura. Il teorema della segnatura di Hirzebruch mostra che $\lambda$ non dipende da $W$, e $\lambda(S^7) = 0$. Per $M_k$ ottieni $\lambda(M_k) \equiv k^2 - 1 \pmod 7$. Quindi $M_3$, per esempio, è omeomorfo a $S^7$ ma non diffeomorfo a $S^7$.
:::

::: solution exr:tgt-kervaire
Kervaire costruisce una varietà chiusa di dimensione $10$. Incolla (plumbing) due copie del fibrato disco del fibrato tangente di $S^5$, ottenendo una varietà liscia il cui bordo è una $9$-sfera di omotopia. Poi la chiude con un cono sul bordo. Il risultato ha una triangolazione combinatoria, ma nessuna struttura liscia, e non è nemmeno omotopicamente equivalente a una varietà liscia. L'invariante è $\Phi(M) \in \mathbb{Z}/2$, definito per ogni varietà chiusa $4$-connessa di dimensione $10$ a partire da una forma quadratica su $H^5(M; \mathbb{Z}/2)$. La sua varietà ha $\Phi = 1$. Il passaggio che richiede la liscezza è la dimostrazione che $\Phi(M) = 0$ per ogni varietà di questo tipo che sia liscia. Usa il fibrato tangente di $M$ e le sue classi caratteristiche, e una varietà topologica non deve necessariamente ammettere un fibrato tangente in questo senso.
:::

::: solution exr:tgt-compute
1. Con $c = 2/(s - 1)$ e $\partial s/\partial u^j = 2u^j$,
$$ \frac{\partial}{\partial u^j} \frac{2u^i}{s - 1} = \frac{2\delta_{ij}}{s - 1} - \frac{4u^i u^j}{(s - 1)^2} , $$
che è la matrice enunciata. Poiché $\det(I - a\mathbf{u}\mathbf{u}^{\mathsf T}) = 1 - as$ per una matrice $2 \times 2$, il determinante è $\frac{4}{(s - 1)^2}\big( 1 - \frac{2s}{s - 1} \big) = -\frac{4(s + 1)}{(s - 1)^3}$, che è l'@eq:tgt-double-cover-det.
2. Il test `TestQuotient` confronta i due in $1000$ punti casuali di $[-3, 3]^2$, con tolleranza relativa $10^{-5}$ per gli elementi e $10^{-4}$ per il determinante. In $\mathbf{u} = (2, 0)$ si ha $s = 4$ e il determinante è $-20/27 \approx -0.740741$. In $\mathbf{u} = (0.5, 0)$ si ha $s = 1/4$ ed è $320/27 \approx 11.851852$. I segni opposti vengono dai due emisferi: $s > 1$ è quello superiore e $s < 1$ quello inferiore.
3. In $\mathbf{u} = (2, 0)$ la matrice è $\frac{2}{3}\begin{pmatrix} 1 - 8/3 & 0 \\ 0 & 1 \end{pmatrix}$, quindi $d\pi(\partial/\partial u^1)$ è $-10/9$ volte il primo vettore coordinato della carta $\varphi_3$. Il test lo verifica con `Pushforward`. L'applicazione commuta con la riflessione $u^2 \mapsto -u^2$, che fissa il punto $(2, 0)$ e il vettore $\mathbf{e}_1$. Quindi l'immagine di $\mathbf{e}_1$ è fissata anch'essa dalla riflessione e la sua seconda componente è $0$.
:::

::: solution exr:tgt-lean
Il lemma `mfderiv_id` di Mathlib afferma che il differenziale dell'identità in ogni punto è l'identità.

```lean
open Manifold in
example : mfderiv 𝓘(ℝ, ℝ) 𝓘(ℝ, ℝ) (id : ℝ → ℝ) 0 = ContinuousLinearMap.id ℝ ℝ :=
  mfderiv_id
```

È il caso $F = \mathrm{id}$ del @thm:tgt-chain-rule. Lo spazio tangente di $\mathbb{R}$ in $0$ è $\mathbb{R}$ stesso in Mathlib, quindi i due membri hanno lo stesso tipo.
:::
