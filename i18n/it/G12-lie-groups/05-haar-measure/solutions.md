---
title: Risposte e soluzioni
source: content/G12-lie-groups/05-haar-measure/solutions.md
source_hash: "ef843769"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lhaa-opening
1. Sì. Per l'@eq:lhaa-angle la probabilità è $1 - (\frac{\pi}{2} - 1)/\pi = \frac12 + \frac1\pi \approx 0.818$.
2. I punti la cui parte reale ha valore assoluto almeno $\cos 5^\circ$, perché $q$ e $-q$ danno la stessa rotazione.
3. Sì. L'applicazione $q \mapsto qp$ è lineare su $\mathbb{R}^4$ e conserva anche la lunghezza, quindi conserva $\sigma$.
:::

::: answer chk:lhaa-existence
1. Nello scambio dei due integrali, e dove mostriamo che $D$ è una funzione di Borel. Ogni volta il @thm:fub-tonelli richiede misure σ-finite.
2. La forma $a^{-1}da \wedge a^{-1}db$. Tutti e due i fattori sono invarianti a sinistra.
3. Per $h \in H$ e un insieme di Borel $A \subseteq H$ si ha $hA \subseteq H$ e $\mu_G(hA) = \mu_G(A)$. I sottoinsiemi compatti di $H$ hanno misura finita, e $\mu_G(H) > 0$ perché $H$ è aperto e non vuoto.
:::

::: answer chk:lhaa-modular
1. $3$, $6$ e $\frac32$.
2. Per la @prop:lhaa-modular e l'@eq:gliea-ad-exp si ha $\Delta_G(\exp X) = e^{-\operatorname{tr}\operatorname{ad} X}$. Se $\Delta_G = 1$, tutte queste tracce sono $0$. Se sono $0$, allora $\Delta_G = 1$ in tutti i $\exp X$, e questi elementi generano $G$.
3. Per $n \ge 2$ l'algebra $\mathfrak{sl}(n, \mathbb{R})$ è semisemplice, e per $n = 1$ il gruppo ha un solo elemento. Per $GL(n, \mathbb{R})$ l'applicazione $\operatorname{Ad}(g)$ è $X \mapsto gXg^{-1}$ sulle matrici $n \times n$. Il suo determinante è $(\det g)^n(\det g)^{-n} = 1$.
:::

::: answer chk:lhaa-formulas
1. Quelli con $\beta$ vicino a $0$ o a $\pi$. Lasciano $\mathbf{e}_3$ quasi fisso o quasi invertito.
2. $j(X) = |(1 - e^{-x})/x|$ con valore $1$ in $x = 0$. La misura di Haar a destra ha densità $j(-X) = |(e^x - 1)/x|$.
3. L'applicazione $\exp$ non è iniettiva in quel punto. La rotazione attorno a $\mathbf{n}$ di angolo $\theta > \pi$ è la rotazione attorno a $-\mathbf{n}$ di angolo $2\pi - \theta$. La formula conterrebbe quasi tutte le rotazioni due volte e darebbe massa totale $16\pi^2$.
:::

::: answer chk:lhaa-quotients
1. $\mu_G$ è la misura di Lebesgue e $\mu_H$ è il numero degli elementi. Quindi $\lambda$ è la misura di Lebesgue sul quadrato $[0, 1)^2$ e la formula dice che $\int_{\mathbb{R}^2} f \, dx = \int_{[0,1)^2} \sum_{k \in \mathbb{Z}^2} f(x + k) \, dx$.
2. $G/H$ è un gruppo di Lie per il @cor:gsub-quotient-group. Un elemento $g$ vi agisce come moltiplicazione a sinistra per $gH$. Quindi la misura di Haar a sinistra di $G/H$ è $G$-invariante e il @thm:lhaa-quotient-measure dà $\Delta_G = \Delta_H$ su $H$.
3. No. Se i due punti hanno angoli $s$ e $t$, allora $|p| = r|\cos\frac{s - t}{2}|$. Questa non è uniforme su $[0, r]$. Per esempio, $|p| \le r/2$ ha probabilità $\frac13$ e non $\frac12$.
:::

::: answer chk:lhaa-averaging
1. L'integrale è finito perché la funzione integranda è continua su un insieme compatto di misura finita. La misura è invariante a destra perché $G$ è unimodulare.
2. La media commuta con tutte le rotazioni, quindi è $cI$ per l'@ex:lhaa-trace. Ha la traccia di $B$. Quindi è $\frac13(\operatorname{tr} B)I$.
3. No. Il centro è $0$, quindi $\kappa$ sarebbe definita negativa per il @thm:lhaa-compact-algebra. Ma per $v_2$ con $[v_1, v_2] = v_2$ si ha $(\operatorname{ad} v_2)^2 = 0$, quindi $\kappa(v_2, v_2) = 0$.
:::

::: answer chk:lhaa-random
1. È $0$. Moltiplica a destra per $\operatorname{diag}(-1, 1, \dots, 1)$. Questo cambia il segno di $g_{11}$ ma non quello di $g_{12}$.
2. Il passo «Invariante», per $n \ge 2$. La densità è costante su un cubo e $0$ all'esterno, e l'applicazione $M \mapsto AM$ non conserva il cubo.
3. Per $i \ne j$ la media di $g_{ii}g_{jj}$ è $0$, per un cambio di segno della $i$-esima riga. Quindi la media è $n \cdot \frac1n = 1$.
:::

::: answer chk:lhaa-computing
1. Per $n$ dispari, perché il determinante è $(-1)^{n-1}$ con probabilità $1$.
2. $2 + 3 + \dots + n = \frac{n(n + 1)}{2} - 1$ numeri contro $n^2$.
3. Quelli con $|x| > 1$, e $x = 0$. Gli altri punti sono uniformi nella palla, quindi la loro direzione è uniforme su $S^3$.
:::

## Esercizi

::: solution exr:lhaa-real-complex
La moltiplicazione per $c$ ha determinante $c$ su $\mathbb{R}$ e $|c|^2$ su $\mathbb{C} = \mathbb{R}^2$. Quindi $\frac{dx}{|x|}$ e $\frac{dx \, dy}{x^2 + y^2}$ sono misure di Haar per il @thm:cvar-change-of-variables.
:::

::: solution exr:lhaa-other-coordinates
Come nell'@ex:lhaa-axb le misure $da \, db/a^2$ e $da \, db/|a|$ sono misure di Haar sinistra e destra per $a \ne 0$. Qui $b = as$. Per $a$ fisso si ha $db = |a| \, ds$ come misure, quindi $da \, db = |a| \, da \, ds$. La misura di Haar sinistra è $\frac{da \, ds}{|a|}$, mentre quella destra è $da \, ds$.
:::

::: solution exr:lhaa-gl
Nell'ordine $x_{11}, x_{21}, x_{12}, x_{22}$ degli elementi l'applicazione $x \mapsto gx$ ha matrice $\begin{pmatrix} g & 0 \\ 0 & g \end{pmatrix}$. Nell'ordine $x_{11}, x_{12}, x_{21}, x_{22}$ l'applicazione $x \mapsto xg$ ha matrice $\begin{pmatrix} g^{\mathsf{T}} & 0 \\ 0 & g^{\mathsf{T}} \end{pmatrix}$. Tutte e due hanno determinante $(\det g)^2$. Il fattore $|\det x|^{-2}$ viene moltiplicato per $|\det g|^{-2}$ in tutti e due i casi, quindi la misura è invariante.

Un'applicazione lineare complessa con determinante $d$ ha determinante reale $|d|^2$. Quindi $x \mapsto gx$ su $\mathbb{C}^{n^2}$ ha determinante reale $|\det g|^{2n}$ e la misura di Haar è $|\det x|^{-2n} \, dx$.
:::

::: solution exr:lhaa-traces
Sia $c = \cos\theta$, quindi $\operatorname{tr} g = 1 + 2c$ con densità $(1 - c)/\pi$ di $\theta$. Su $[0, \pi]$ le medie di $c$, $c^2$ e $c^3$ per la densità uniforme $1/\pi$ sono $0$, $\frac12$ e $0$. Vale $(1 + 2c)(1 - c) = 1 + c - 2c^2$ con media $0$, e $(1 + 2c)^2(1 - c) = 1 + 3c - 4c^3$ con media $1$. Il secondo numero coincide con il valore dell'@ex:lhaa-trace.
:::

::: solution exr:lhaa-triangular
$G$ è un insieme aperto nello spazio delle matrici triangolari superiori. Sia $g \in G$ con diagonale $s_1, \dots, s_n$. L'applicazione $x \mapsto gx$ agisce sulla colonna $(x_{1j}, \dots, x_{jj})$ con il blocco superiore sinistro $j \times j$ di $g$. Il suo determinante è $\prod_j s_1 \cdots s_j = \prod_i s_i^{n-i+1}$. L'applicazione $x \mapsto xg$ agisce sulla riga $(x_{ii}, \dots, x_{in})$ con il blocco inferiore destro, quindi il suo determinante è $\prod_i s_i \cdots s_n = \prod_i s_i^i$. Il prodotto $gx$ ha diagonale $s_it_i$. Quindi una misura di Haar a sinistra e una a destra sono
$$ \prod_i t_i^{-(n-i+1)} \, dx \qquad \text{e} \qquad \prod_i t_i^{-i} \, dx . $$
Per la parte 2 della @prop:lhaa-modular la seconda è $\Delta_G^{-1}$ volte la prima, a meno di un fattore che vale $1$ in $e$. Quindi $\Delta_G(x) = \prod_i t_i^{2i-n-1}$. Per $n = 2$ ottieni $t_2/t_1$.
:::

::: solution exr:lhaa-small-angle
Per l'@eq:lhaa-angle la probabilità è $(t - \sin t)/\pi$. Poiché $\sin t = t - t^3/6 + \cdots$, questa è circa $t^3/(6\pi)$. Nella palla dei vettori di rotazione la densità @eq:lhaa-so3-density è vicina a $1$ per $\theta$ piccolo. La palla di raggio $t$ ha volume $\frac43\pi t^3$ e la massa totale è $8\pi^2$. Il rapporto è $t^3/(6\pi)$.

Per la mediana risolviamo $t - \sin t = \frac{\pi}{2}$ e otteniamo $t \approx 2.30988$, cioè $132.35^\circ$.
:::

::: solution exr:lhaa-line-measure
Il gruppo $M$ agisce transitivamente sulle rette, e le rette con $\varphi$ e $p$ sono i punti di $M/H$, dove $H$ è il gruppo chiuso dei moti che mandano una retta in sé. La misura $dp \, d\varphi$ è una misura di Radon invariante per l'@ex:lhaa-lines. Quindi per il @thm:lhaa-quotient-measure ogni altra è un multiplo di essa.

La misura $|p| \, dp \, d\varphi$ non è invariante. Le rette con $|p| \le 1$ hanno misura $\pi$ per essa. Una traslazione di un vettore $v$ con $0 < |v| \le 1$ le trasforma nelle rette con $|p - s| \le 1$, dove $s = v_1\cos\varphi + v_2\sin\varphi$. Per $\varphi$ fissato si ha $\int_{s-1}^{s+1} |p| \, dp = 1 + s^2$. Quindi la misura dopo la traslazione è $\int_0^\pi (1 + s^2) \, d\varphi > \pi$. Questa misura sta in un altro sorteggio casuale: il piede della perpendicolare da $0$ è un punto uniforme del disco.
:::

::: solution exr:lhaa-perfect
$\Delta_G$ è un omomorfismo in un gruppo commutativo. Quindi vale $1$ su ogni commutatore $xyx^{-1}y^{-1}$, e quindi sul gruppo che essi generano.

Se $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$, allora ogni $\operatorname{ad} X$ è una somma di applicazioni $\operatorname{ad}[Y, Z] = \operatorname{ad} Y\operatorname{ad} Z - \operatorname{ad} Z\operatorname{ad} Y$, e queste hanno traccia $0$. Quindi $\det\operatorname{Ad}(\exp X) = e^{\operatorname{tr}\operatorname{ad} X} = 1$. Gli elementi $\exp X$ generano il gruppo connesso $G$, e $\Delta_G = 1$.

::: solution exr:lhaa-unique-product
Siano $\langle\ ,\ \rangle$ e $\langle\ ,\ \rangle'$ prodotti scalari inarianti. Esiste un'applicazione $S$ di $\mathfrak{g}$, simmetrica rispetto al primo, tale che $\langle X, Y \rangle' = \langle SX, Y \rangle$. Per ogni $X, Y, Z$
$$ \langle S[X, Y], Z \rangle = \langle [X, Y], Z \rangle' = -\langle Y, [X, Z] \rangle' = -\langle SY, [X, Z] \rangle = \langle [X, SY], Z \rangle . $$
Quindi $S$ commuta con tutti gli $\operatorname{ad} X$. $S$ ha un autovalore reale $c$ e il suo autospazio è un ideale non nullo. Quindi coincide con $\mathfrak{g}$ e $\langle X, Y \rangle' = c\langle X, Y \rangle$.

Su $\mathfrak{su}(2) \cong \mathbb{R}^3$ con il prodotto vettoriale, un ideale che contiene $X \ne 0$ contiene tutti i vettori ortogonali a $X$, e quindi tutti i vettori. Così la prima parte si applica. Sia $-\kappa$ e $-\operatorname{tr}(XY) = \operatorname{tr}(XY^*)$ tutti e due prodotti scalari invarianti. Sia $X = \frac12\operatorname{diag}(i, -i)$. Gli autovalori di $\operatorname{ad} X$ sono $0$ e $\pm i$, quindi $\kappa(X, X) = -2$. Inoltre $\operatorname{tr} X^2 = -\frac12$. Così $-\kappa(X, Y) = -4\operatorname{tr}(XY)$.
:::

::: solution exr:lhaa-su2-mass
Prendi la base $i, j, k$ dei quaternioni immaginari. È ortonormale in $\mathbb{R}^4$, e la moltiplicazione a sinistra conserva la lunghezza, quindi $|\omega|$ è la misura superficiale $\sigma$. Per un versore $\mathbf{n}$ si ha $\exp(t\mathbf{n}) = \cos t + \sin t \, \mathbf{n}$. Quindi $\exp$ è iniettiva sulla palla $|X| < \pi$, e la sua immagine è $S^3$ private del punto $-1$. Poiché $[X, Y] = XY - YX = 2X \times Y$, gli autovalori di $\operatorname{ad} X$ per $|X| = t$ sono $0$ e $\pm 2it$. Quindi $j(X) = (\sin t/t)^2$, e la massa totale è
$$ \int_0^\pi 4\pi t^2 \, \frac{\sin^2 t}{t^2} \, dt = 4\pi \cdot \frac{\pi}{2} = 2\pi^2 . $$
L'omomorfismo $\rho$ manda $\exp(t\mathbf{n})$ nella rotazione di angolo $2t$ attorno ad $\mathbf{n}$. Quindi $d\rho$ raddoppia ogni vettore e moltiplica il volume per $8$, e $\rho$ prende ogni valore due volte. Questo dà $\frac12 \cdot 8 \cdot 2\pi^2 = 8\pi^2$.
:::

::: solution exr:lhaa-first-coordinate
Ragioniamo come nell'@ex:lhaa-angle. Sia $u_1 = \cos\psi$ con $0 < \psi < \pi$. I punti con $\psi$ fisso formano una sfera di dimensione $n - 2$ e raggio $\sin\psi$. Quindi la densità di $\psi$ è un multiplo di $\sin^{n-2}\psi$. Con $x = \cos\psi$ e $|dx| = \sin\psi \, d\psi$, la densità di $u_1$ è un multiplo di $(1 - x^2)^{(n-3)/2}$ su $(-1, 1)$. La massa totale deve essere $1$, quindi otteniamo
$$ n = 2 \colon \; \frac{1}{\pi\sqrt{1 - x^2}} , \qquad n = 3 \colon \; \frac12 , \qquad n = 4 \colon \; \frac2\pi\sqrt{1 - x^2} . $$
Solo per $n = 3$ la $u_1$ è uniforme. Questo è coerente con $\cos\beta$ nell'@ex:lhaa-euler.
:::

::: solution exr:lhaa-fixed-point
Scegli $x_0 \in C$ e poni $p = \int_G gx_0 \, dg \in \mathbb{R}^N$.

*$p$ sta in $C$.* In caso contrario, sia $c$ il punto di $C$ più vicino a $p$ e sia $\ell(x) = \langle x - c, p - c \rangle$. Allora $\ell \le 0$ su $C$ perché $C$ è convesso, mentre $\ell(p) > 0$. Ma $\ell(p) = \int_G \ell(gx_0) \, dg \le 0$, e questa è e questa è una contraddizione.

*$p$ è fissato.* Sia $h \in G$. Estendiamo $x \mapsto hx$ a un'applicazione affine. Scegli punti affinementemente indipendenti $c_0, \dots, c_k$ in $C$ con lo stesso inviluppo affine $E$ di $C$, e sia $T$ l'applicazione affine su $E$ tale che $Tc_i = hc_i$. Un punto $x \in C$ è della forma $\sum_i s_ic_i$ con $\sum_i s_i = 1$. Portiamo i termini con $s_i < 0$ dal lato di $x$ e dividiamo per la somma dei numeri in un lato. Allora due combinazioni di punti di $C$ con coefficienti $\ge 0$ e somma $1$ sono uguali. L'applicazione $h$ conserva queste combinazioni, per induzione sul numero dei punti. Quindi $hx = \sum_i s_i \, hc_i = Tx$. Ora
$$ hp = Tp = \int_G T(gx_0) \, dg = \int_G hgx_0 \, dg = p . $$

*Il teorema.* $G$ agisce linearmente sullo spazio delle forme simmetriche (o hermitiane) $B$ su $V$ con $(gB)(v, w) = B(\rho(g)^{-1}v, \rho(g)^{-1}w)$. Sia $B_0$ un prodotto scalare e sia $C$ la chiusura dell'insieme di tutte le somme $\sum_i s_i \, g_iB_0$ con $s_i \ge 0$ e $\sum_i s_i = 1$. È convesso e $G$ lo conserva. L'orbita di $B_0$ è compatta, quindi $C$ è limitata e quindi compatta. Fissa una norma su $V$. La funzione continua $(gB_0)(v, v)$ sull'insieme compatto di tutti i $g \in G$ con $|v| = 1$ ha un minimo $m > 0$. Quindi $B(v, v) \ge m$ per ogni $B \in C$ e $|v| = 1$. Un punto fisso in $C$ è un prodotto scalare invariante.
:::

::: solution exr:lhaa-spheres
$S^0 = \{1, -1\}$, $S^1$ e $S^3 = SU(2)$ sono gruppi di Lie. Sia $G$ un gruppo di Lie diffeomorfo a $S^n$ con $n \ge 2$. È compatto e connesso.

1. Sia $\alpha$ una forma lineare su $\mathfrak{g}$ che vale $0$ su tutti i commutatori. Come $1$-forma invarianti a sinistra è chiusa per l'@eq:lgp-maurer-cartan, che dice $d\alpha(X, Y) = -\alpha([X, Y])$. Poiché $H^1(S^n) = 0$ (@thm:drc-spheres), $\alpha = df$ per una funzione $f$. In un massimo di $f$ la forma $\alpha$ vale $0$, ed essendo invarianti a sinistra, $\alpha = 0$. Quindi $[\mathfrak{g}, \mathfrak{g}] = \mathfrak{g}$.
2. Prendi un prodotto scalare invariante rispetto a $\operatorname{Ad}(G)$ e poni $\varphi(X, Y, Z) = \langle [X, Y], Z \rangle$. Cambia segno se si scambiano $X$ e $Y$. Per l'@eq:lhaa-invariant si ha $\varphi(X, Y, Z) = -\langle Y, [X, Z] \rangle = -\varphi(X, Z, Y)$. Quindi $\varphi$ è alternante. Non vale $0$, perché qualche $[X, Y]$ non è $0$, e si può prendere $Z = [X, Y]$. Indica ancora con $\varphi$ la $3$-forma invarianti a sinistra che assume questo valore in $e$. Per la dimostrazione della @prop:lhaa-modular $R_g^*\varphi$ è la forma invarianti a sinistra che assume il valore $\varphi(\operatorname{Ad}(g^{-1})X, \operatorname{Ad}(g^{-1})Y, \operatorname{Ad}(g^{-1})Z)$ in $e$. Questo coincide con $\varphi(X, Y, Z)$, poiché $\operatorname{Ad}(g^{-1})$ conserva la parentesi e il prodotto scalare.
3. Sia $\omega$ una $k$-forma invariante da tutte e due le parti e sia $\iota(g) = g^{-1}$. Poiché $\iota \circ L_g = R_{g^{-1}} \circ \iota$ e $\iota \circ R_g = L_{g^{-1}} \circ \iota$, la forma $\iota^*\omega$ è ancora invariante da tutte e due le parti. Il differenziale di $\iota$ in $e$ è $-1$. Quindi $\iota^*\omega = (-1)^k\omega$ in $e$, e quindi dappertutto. La forma $d\omega$ è una $(k + 1)$-forma invariante da tutte e due le parti. Quindi $(-1)^{k+1}d\omega = \iota^*d\omega = d\iota^*\omega = (-1)^kd\omega$, e $d\omega = 0$.
4. Supponi che $\varphi = d\eta$. Poni $\bar\eta = \int_G\int_G L_g^*R_h^*\eta \, dg \, dh$, con l'integrale inteso punto per punto. La funzione integranda è liscio e $G$ è compatta, quindi si può differenziare sotto il segno di integrale. Si ottiene $d\bar\eta = \int_G\int_G L_g^*R_h^*\varphi \, dg \, dh = \varphi$. La forma $\bar\eta$ è invariante da tutte e due le parti, perché lo sono $dg$ e $dh$. Per la parte 3 essa è chiusa, quindi $\varphi = 0$, e questa è e questa è una contraddizione.

Quindi $\varphi$ è una forma chiusa che non è esatta, e $H^3(S^n) \ne 0$. Per il @thm:drc-spheres si ha $n = 3$.
:::

::: solution exr:lhaa-finite-quotient
Per il @thm:lhaa-quotient-measure si ha $\Delta_G = \Delta_H = 1$ su $H$. Quindi $\delta(gH) = \Delta_G(g)$ è una funzione continua su $G/H$. Sia $\nu(B) = \lambda(\delta^{-1}(B))$ per gli insiemi di Borel $B \subseteq (0, \infty)$. Questa è una misura finita e non nulla. Poiché $\delta(g \cdot xH) = \Delta_G(g)\delta(xH)$ e $\lambda$ è invariante, si ha $\nu(\Delta_G(g)B) = \nu(B)$ per ogni $g \in G$.

Supponi che $\Delta_G$ non sia $1$ dappertutto. Allora esiste un $g$ con $c = \Delta_G(g) > 1$. Gli intervalli $[c^k, c^{k+1})$ con $k \in \mathbb{Z}$ sono disgiunti, coprono $(0, \infty)$ e hanno tutti la stessa misura rispetto a $\nu$. Quindi $\nu$ ha massa totale $0$ o $\infty$, e questa è e questa è una contraddizione.

Un sottogruppo discreto $\Gamma$ è chiuso e unimodulare. Il gruppo $G$ delle applicazioni $ax + b$ non è unimodulare. Quindi per nessun sottogruppo discreto $\Gamma$ lo spazio $G/\Gamma$ ha una misura invariante di massa totale finita non nulla.
:::

::: solution exr:lhaa-crofton
1\. Sia $u(\varphi) = (\cos\varphi, \sin\varphi)$ e $h_\varphi(s) = c(s) \cdot u(\varphi)$. Allora $n(p, \varphi)$ è il numero dei valori di $s$ tali che $h_\varphi(s) = p$. Dividi $[0, L]$ in $2^m$ intervalli disgiunti $I_1, \dots, I_{2^m}$ di lunghezza $L/2^m$, ognuno metà di uno del passo precedente. Sia $N_m(p, \varphi)$ il numero degli indici $j$ tali che $p \in h_\varphi(I_j)$. I numeri $N_m$ crescono verso $n$, perché soluzioni diverse di $s$ stanno in intervalli diversi se $m$ è abbastanza grande.

L'insieme dei $(p, \varphi)$ con $p \in h_\varphi(I_j)$ è l'immagine di $I_j \times [0, \pi)$ con un'applicazione continua. $I_j \times [0, \pi)$ è un'unione numerabile di insiemi compatti, quindi l'immagine è un insieme di Borel. Quindi $N_m$ e $n$ sono funzioni di Borel. Per $\varphi$ fissato e $h = h_\varphi$, l'insieme $h(I_j)$ è un intervallo, e la sua lunghezza $l_j$ soddisfa
$$ |h(b_j) - h(a_j)| \le l_j \le \int_{I_j} |h'(s)| \, ds , $$
dove $a_j$ e $b_j$ sono gli estremi di $I_j$. Per il teorema del valor medio il primo membro è $|h'(\xi_j)|(b_j - a_j)$ con $\xi_j$ compreso tra $a_j$ e $b_j$. Quindi la somma su $j$ dei membri sinistri è una somma di Riemann di $|h'|$, e tende a $\int_0^L |h'| \, ds$. Per la convergenza monotona
$$ \int_{\mathbb{R}} n(p, \varphi) \, dp = \lim_m \sum_j l_j = \int_0^L |c'(s) \cdot u(\varphi)| \, ds . $$
Sia $c'(s) = u(\psi)$. Allora $c'(s) \cdot u(\varphi) = \cos(\varphi - \psi)$, e $\int_0^\pi |\cos(\varphi - \psi)| \, d\varphi = 2$. Quindi il @thm:fub-tonelli dà
$$ \int_0^\pi\int_{\mathbb{R}} n(p, \varphi) \, dp \, d\varphi = \int_0^L\int_0^\pi |c'(s) \cdot u(\varphi)| \, d\varphi \, ds = 2L . $$

2\. Fissa $\varphi$. I valori $x \cdot u(\varphi)$ per $x \in B$ formano un intervallo $[p_1, p_2]$, e quelli per i punti interni $x$ formano l'intervallo aperto $(p_1, p_2)$. Quindi per quasi tutte le rette che incontrano $B$, la retta $\ell$ contiene un punto interno $x$. Allora $\ell \cap B$ è un segmento con $x$ nel suo interno. Tutti i punti del segmento tranne gli estremi sono punti interni di $B$, perché $B$ contiene l'insieme convesso generato dall'estremo e da un disco attorno a $x$. Quindi $\ell$ incontra il bordo in esattamente due punti. La curva passa per ogni punto del bordo una sola volta, tranne per il punto $c(0) = c(L)$. Le rette per $c(0)$ hanno misura nulla, poiché esiste un solo $p$ per ogni $\varphi$. Quindi $n = 2$ per quasi tutte le rette che incontrano $B$. Le rette che non incontrano $B$ hanno $n = 0$. Per la parte 1 la misura delle rette che incontrano $B$ è $\frac12 \cdot 2L = L$.

3\. Ogni retta che incontra $B_1$ incontra $B_2$. Quindi $L_1 \le L_2$ per la parte 2.
:::

::: solution exr:lhaa-unitary-moments
Le medie non cambiano se moltiplichiamo $u$ a sinistra o a destra per una matrice unitaria fissa. Con le matrici di permutazione questo significa che possiamo permutare le righe e le colonne.

1. Moltiplica per $e^{it}I$. La media di $u_{ij}$ viene moltiplicata per $e^{it}$ per ogni $t$, quindi è $0$. Moltiplica a sinistra per $\operatorname{diag}(e^{it_1}, \dots, e^{it_n})$. La media di $u_{ij}\overline{u_{kl}}$ viene moltiplicata per $e^{i(t_i - t_k)}$, quindi è $0$ per $i \ne k$. A destra si ottiene lo stesso per $j \ne l$. Le medie di $|u_{ij}|^2$ sono tutte uguali, e la somma su $j$ è $1$. Quindi la media di $u_{ij}\overline{u_{kl}}$ è $\frac1n$ per $(i, j) = (k, l)$ e $0$ altrimenti.
2. Siano $a$ e $b$ le medie di $|u_{11}|^4$ e, per $n \ge 2$, di $|u_{11}|^2|u_{12}|^2$. Ruotando le prime due colonne di $45^\circ$ si sostituisce $u_{11}$ con $(x + y)/\sqrt2$ con $x = u_{11}$, $y = u_{12}$. Quindi $4a$ è la media di
$$ |x + y|^4 = |x|^4 + |y|^4 + 2|x|^2|y|^2 + 4(\operatorname{Re} x\bar y)^2 + 4(|x|^2 + |y|^2)\operatorname{Re} x\bar y . $$
Possibile moltiplicare $x$ per $e^{it}$ senza cambiare le medie. Quindi l'ultimo termine ha media $0$, e $4(\operatorname{Re} x\bar y)^2 = 2|x|^2|y|^2 + 2\operatorname{Re}(x^2\bar y^2)$ ha media $2b$. Si ottiene $4a = 2a + 4b$, cioè $a = 2b$. La media di $|u_{11}|^2\sum_j |u_{1j}|^2 = |u_{11}|^2$ è $a + (n - 1)b = \frac1n$. Quindi $b = \frac{1}{n(n + 1)}$ e $a = \frac{2}{n(n + 1)}$. Per $n = 1$ la seconda formula dà $a = 1$, il che è corretto.
3. Gli stessi passaggi con righe e colonne scambiate mostrano che la media di $|u_{11}|^2|u_{21}|^2$ è ancora $b$. Sia $e$ la media di $|u_{11}|^2|u_{22}|^2$. La media di $|u_{11}|^2\sum_j |u_{2j}|^2 = |u_{11}|^2$ è $b + (n - 1)e = \frac1n$. Quindi $e = \frac{1}{n^2 - 1}$. Le prime due righe sono ortogonali, quindi $\sum_j u_{1j}\overline{u_{2j}} = 0$. Moltiplica questa per $u_{22}\overline{u_{12}}$ e prendiamo la media. Il termine con $j = 2$ dà $b$. Ognuno degli altri $n - 1$ termini dà la stessa media $f$ del termine con $j = 1$, che è il prodotto in questione. Quindi $b + (n - 1)f = 0$ e $f = -\frac{1}{n(n^2 - 1)}$.
:::

::: solution exr:lhaa-two-laws
Il pacchetto `examples/G12/haar` contiene le funzioni `AxisAngle` per la prima legge, `RandomRotation` per la seconda, `Turn` per la rotazione $h$, e `Times` e `Angle`. Con il seme $1$ il test `TestTwoLaws` trova questi angoli medi:

| legge | angolo medio di $g$ | angolo medio di $hg$ |
| --- | --- | --- |
| asse e angolo uniformi | $89.92^\circ$ | $114.15^\circ$ |
| misura di Haar | $126.34^\circ$ | $126.57^\circ$ |

Gli errori standard sono compresi tra $0.11^\circ$ e $0.17^\circ$. Quindi la prima legge non è invariante. Per la seconda legge tutte e due le medie coincidono con $126.48^\circ$ entro $1.3$ errori standard.
:::

::: solution exr:lhaa-lean
La libreria ha la sostituzione $x \to cx$ per gli integrali su $(0, \infty)$. La applichiamo a $f(x)/x$ e usiamo $\frac{1}{cx} = \frac1c \cdot \frac1x$.

```lean
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open MeasureTheory Set

example (f : ℝ → ℝ) {c : ℝ} (hc : 0 < c) :
    ∫ x in Ioi 0, f (c * x) * x⁻¹ = ∫ x in Ioi 0, f x * x⁻¹ := by
  have h := integral_comp_mul_left_Ioi (fun x => f x * x⁻¹) 0 hc
  have e : ∀ x, f (c * x) * (c * x)⁻¹ = c⁻¹ * (f (c * x) * x⁻¹) := by
    intro x
    rw [mul_inv]
    ring
  simp only [e, integral_const_mul, mul_zero, smul_eq_mul] at h
  exact mul_left_cancel₀ (inv_ne_zero hc.ne') h
```
```
:::
