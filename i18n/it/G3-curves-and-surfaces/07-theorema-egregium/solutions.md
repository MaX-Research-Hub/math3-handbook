---
title: Soluzioni
source: content/G3-curves-and-surfaces/07-theorema-egregium/solutions.md
source_hash: "e4a96c3c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:egr-christoffel
1. Tutte e due le carte hanno $E = G = 1$ e $F = 0$, con coefficienti costanti. Quindi i secondi membri dell'@eq:egr-christoffel-systems sono nulli e tutti e sei i simboli sono $0$ in tutti e due i casi. Per il cilindro, $\mathbf{x}_{uu} = (-\cos u, -\sin u, 0)$ è normale e $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$, e il risultato concorda.
2. Per l'@eq:egr-christoffel-orthogonal con $E = G = \lambda$: $\Gamma^1_{11} = \lambda_u/(2\lambda)$, $\Gamma^2_{11} = -\lambda_v/(2\lambda)$, $\Gamma^1_{12} = \lambda_v/(2\lambda)$, $\Gamma^2_{12} = \lambda_u/(2\lambda)$, $\Gamma^1_{22} = -\lambda_u/(2\lambda)$ e $\Gamma^2_{22} = \lambda_v/(2\lambda)$.
:::

::: answer chk:egr-compatibility
1. Gli unici simboli non nulli sono $\Gamma^2_{12} = 1/r$ e $\Gamma^1_{22} = -r$. Il primo membro dell'@eq:egr-gauss è $(1/r)_r + (1/r)^2 = -1/r^2 + 1/r^2 = 0$, mentre il secondo è $-E \cdot 0 = 0$.
2. Tutti i simboli di Christoffel sono nulli, quindi l'@eq:egr-codazzi dice $e_v = f_u$ e $f_v = g_u$.
:::

::: answer chk:egr-theorem
1. Qui $\sqrt{EG} = r$, $E_v = 0$ e $G_u/\sqrt{EG} = 2r/r = 2$. La derivata di $2$ è $0$, quindi $K = 0$, come per il piano in coordinate polari.
2. Con $\lambda = e^{2\mu}$, $\log\lambda = 2\mu$, e l'@eq:egr-isothermal dà $K = -e^{-2\mu}\Delta\mu$. Quindi $K = 0$ esattamente quando $\Delta\mu = 0$, cioè quando $\mu$ è una funzione armonica.
:::

::: answer chk:egr-consequences
1. No. Per l'@eq:gcv-torus, $K = 0$ sul toro solo sulle due circonferenze $v = \pm\pi/2$. Quindi ogni insieme aperto del toro contiene punti con $K \ne 0$, mentre il cilindro ha $K = 0$ in tutti i punti. Un'isometria locale conserverebbe $K$.
2. $k_1k_2 = 0$, quindi una delle due è $0$ e l'altra è $k_1 + k_2 = 2H$.
:::

::: answer chk:egr-bonnet
1. Sia $\rho$ la riflessione rispetto a un piano per l'origine. Per una matrice ortogonale $Q$, $Q\mathbf{a} \times Q\mathbf{b} = (\det Q)\,Q(\mathbf{a} \times \mathbf{b})$. Quindi la carta $\rho \circ \mathbf{x}$ ha gli stessi $E$, $F$, $G$ di $\mathbf{x}$, la normale della carta $-\rho\mathbf{N}$ e i coefficienti $-e$, $-f$, $-g$. Per il @thm:egr-bonnet-unique la seconda carta è $T \circ \rho \circ \mathbf{x}$ per un moto rigido $T$: è un'immagine speculare della prima, spostata nello spazio.
2. L'insieme $A$ della dimostrazione è ancora aperto e chiuso, ma può essere uno dei due dischi. Su ogni disco esiste un moto rigido, e i due moti possono essere diversi. Per esempio, sia $\mathbf{x}(u, v) = (u, v, 0)$ su tutti e due i dischi, e sia $\bar{\mathbf{x}} = \mathbf{x}$ sul primo disco e $\bar{\mathbf{x}} = \mathbf{x} + (0, 0, 1)$ sul secondo.
:::

::: answer chk:egr-intrinsic
1. Tutte e due sono intrinseche. Il bordo è una curva e le lunghezze delle curve sono intrinseche. L'integrale è $\iint K\sqrt{EG - F^2}\,du\,dv$ e $K$ insieme a $E$, $F$, $G$ sono conservati da un'isometria locale.
2. Per $E = 1$ e $F = 0$, l'@eq:egr-orthogonal diventa $K = -(\sqrt G)_{uu}/\sqrt G$, poiché $G_u/\sqrt G = 2(\sqrt G)_u$. Con $\sqrt G = \cosh u$ si ottiene $K = -1$, mentre con $\sqrt G = \sin u$ si ottiene $K = 1$.
:::

## Esercizi

::: solution exr:egr-sphere-symbols
1. $\mathbf{x}_u = r\cos v\,(-\sin u, \cos u, 0)$ e $\mathbf{x}_v = r(-\sin v\cos u, -\sin v\sin u, \cos v)$, quindi $E = r^2\cos^2 v$, $F = 0$, $G = r^2$. Tra le derivate, solo $E_v = -2r^2\sin v\cos v$ non è nulla. Per l'@eq:egr-christoffel-orthogonal, $\Gamma^2_{11} = -E_v/(2G) = \sin v\cos v$ e $\Gamma^1_{12} = E_v/(2E) = -\tan v$, e gli altri quattro simboli sono $0$.
2. Il primo membro dell'@eq:egr-gauss è $-(\sin v\cos v)_v + (-\tan v)\sin v\cos v = -\cos^2 v + \sin^2 v - \sin^2 v = -\cos^2 v$. Quindi $-\cos^2 v = -r^2\cos^2 v\,K$ e $K = 1/r^2$.
3. $\sqrt{EG} = r^2\cos v$, $E_v/\sqrt{EG} = -2\sin v$ e $G_u = 0$. Quindi $K = -\frac{1}{2r^2\cos v}(-2\cos v) = 1/r^2$.
:::

::: solution exr:egr-half-plane-symbols
1. Qui $\lambda = v^{-2}$, $\lambda_u = 0$ e $\lambda_v/\lambda = -2/v$. Per il @chk:egr-christoffel, $\Gamma^2_{11} = 1/v$, $\Gamma^1_{12} = -1/v$, $\Gamma^2_{22} = -1/v$ e $\Gamma^1_{11} = \Gamma^2_{12} = \Gamma^1_{22} = 0$.
2. Il primo membro dell'@eq:egr-gauss è $-(1/v)_v + (-1/v)(1/v) - (1/v)(-1/v) = 1/v^2$. Quindi $1/v^2 = -K/v^2$ e $K = -1$.
3. Con $E = 1$, $F = 0$ e $\sqrt G = e^u$, il @chk:egr-intrinsic dà $K = -e^u/e^u = -1$. Se $w = e^{-u}$, allora $dw = -w\,du$, quindi $du^2 = dw^2/w^2$ e $e^{2u} = 1/w^2$. La metrica diventa $(dw^2 + dv^2)/w^2$ e $w$ percorre tutto $(0, \infty)$ quando $u$ percorre $\mathbb{R}$.
:::

::: solution exr:egr-parabolic
1. $\mathbf{x}_u = (2u, 2v, 0)$ e $\mathbf{x}_v = (-2v, 2u, 0)$, quindi $E = G = 4(u^2 + v^2)$ e $F = -4uv + 4uv = 0$.
2. Sia $\rho = u^2 + v^2$. Allora $\lambda = 4\rho$, $\lambda_u/(2\lambda) = u/\rho$ e $\lambda_v/(2\lambda) = v/\rho$. Per il @chk:egr-christoffel, $\Gamma^1_{11} = \Gamma^2_{12} = u/\rho$, $\Gamma^1_{22} = -u/\rho$, $\Gamma^1_{12} = \Gamma^2_{22} = v/\rho$ e $\Gamma^2_{11} = -v/\rho$. Nessuno è nullo su tutto $U$, anche se la superficie è un piano.
3. $\log\lambda = \log 4 + \log\rho$, e $(\log\rho)_{uu} = 2(v^2 - u^2)/\rho^2$, $(\log\rho)_{vv} = 2(u^2 - v^2)/\rho^2$. Quindi $\Delta(\log\lambda) = 0$ e $K = 0$, come deve essere per un pezzo di piano.
:::

::: solution exr:egr-torus-brioschi
1. Sia $\varphi = A + R\cos v$. Allora $\sqrt{EG} = R\varphi$, $E_v = 2\varphi\varphi' = -2R\varphi\sin v$ e $G_u = 0$. Quindi $E_v/\sqrt{EG} = -2\sin v$ e l'@eq:egr-orthogonal dà $K = -\frac{1}{2R\varphi}(-2\cos v) = \cos v/(R\varphi)$. Questa è l'@eq:gcv-torus.
2. Con $F = 0$, $E_u = 0$ e $G$ costante, il primo determinante ha righe $(-\frac12E_{vv}, 0, -\frac12E_v)$, $(0, E, 0)$, $(0, 0, G)$ e il suo valore è $-\frac12E_{vv}EG$. Il secondo ha righe $(0, \frac12E_v, 0)$, $(\frac12E_v, E, 0)$, $(0, 0, G)$ e il suo valore è $-\frac14E_v^2G$. Quindi $K = -E_{vv}/(2EG) + E_v^2/(4E^2G)$. Con $E_v = 2\varphi\varphi'$ e $E_{vv} = 2\varphi'^2 + 2\varphi\varphi''$ si ottiene $-(\varphi'^2 + \varphi\varphi'')/(\varphi^2G) + \varphi'^2/(\varphi^2G) = -\varphi''/(\varphi G)$. Poiché $\varphi'' = -R\cos v$ e $G = R^2$, ritroviamo la parte 1.
3. $K = 0$ esattamente dove $\cos v = 0$, cioè sulla circonferenza superiore $v = \pi/2$ e su quella inferiore $v = -\pi/2$. Sulla circonferenza $v = 0$ vale $K = 1/(R(A + R)) > 0$ e, per continuità, $K > 0$ in un suo intorno. Un'isometria locale su un insieme aperto del piano lì darebbe $K = 0$ per l'@eq:egr-keeps-k.
:::

::: solution exr:egr-codazzi-revolution
1. $\mathbf{x}_u = \varphi(-\sin u, \cos u, 0)$ e $\mathbf{x}_v = (\varphi'\cos u, \varphi'\sin u, \psi')$ danno $\mathbf{x}_u \times \mathbf{x}_v = \varphi(\psi'\cos u, \psi'\sin u, -\varphi')$, di lunghezza $\varphi$. Quindi $\mathbf{N} = (\psi'\cos u, \psi'\sin u, -\varphi')$. Con $\mathbf{x}_{uu} = -\varphi(\cos u, \sin u, 0)$, $\mathbf{x}_{uv} = \varphi'(-\sin u, \cos u, 0)$ e $\mathbf{x}_{vv} = (\varphi''\cos u, \varphi''\sin u, \psi'')$ si ottiene $e = -\varphi\psi'$, $f = 0$ e $g = \varphi''\psi' - \varphi'\psi''$.
2. Con $\Gamma^1_{12} = \varphi'/\varphi$ e $\Gamma^2_{11} = -\varphi\varphi'$, la prima riga diventa
$$ -\varphi'\psi' - \varphi\psi'' = -\varphi'\psi' + \varphi\varphi'(\varphi''\psi' - \varphi'\psi'') . $$
Dividiamo per $\varphi$ e usiamo $1 - \varphi'^2 = \psi'^2$: otteniamo $-\psi'^2\psi'' = \varphi'\varphi''\psi'$, cioè $\psi'(\varphi'\varphi'' + \psi'\psi'') = 0$. Questa identità vale perché $\varphi'\varphi'' + \psi'\psi''$ è la metà della derivata di $\varphi'^2 + \psi'^2 = 1$.
3. $f = 0$, $g$ non dipende da $u$, e $\Gamma^1_{22} = \Gamma^2_{12} = 0$. Quindi tutti e due i membri della seconda riga sono $0$.
:::

::: solution exr:egr-flat-metrics
1. $E$, $F$, $G$ sono costanti, quindi tutti i simboli di Christoffel sono $0$, e l'@eq:egr-gauss dà $-EK = 0$. La carta ha $\mathbf{x}_u = (1, 0, 0)$ e $\mathbf{x}_v = (\cos\alpha, \sin\alpha, 0)$, quindi $E = 1$, $F = \cos\alpha$, $G = 1$.
2. Per il @chk:egr-theorem, $K = 0$. Sia $w = v/\sin a$. Allora $\mathbf{x}_u = (\sin a\cos w, \sin a\sin w, \cos a)$ e $\mathbf{x}_v = u(-\sin w, \cos w, 0)$. Quindi $E = \sin^2 a + \cos^2 a = 1$, $F = 0$ e $G = u^2$. I punti soddisfano $z = \cot a\,\sqrt{x^2 + y^2}$, un cono con semiapertura $a$.
3. $\log\lambda = 2u$ è armonica, quindi $K = 0$ per l'@eq:egr-isothermal. La carta ha $\mathbf{x}_u = e^u(\cos v, \sin v, 0)$ e $\mathbf{x}_v = e^u(-\sin v, \cos v, 0)$, quindi $E = G = e^{2u}$ e $F = 0$. È il piano in coordinate polari con $r = e^u$.
:::

::: solution exr:egr-log-helicoid
1. $h_x = x/r^2$, $h_y = y/r^2$, $h_{xx} = (y^2 - x^2)/r^4$, $h_{yy} = (x^2 - y^2)/r^4$ e $h_{xy} = -2xy/r^4$. Quindi $h_{xx}h_{yy} - h_{xy}^2 = -(x^2 + y^2)^2/r^8 = -1/r^4$ e $w^2 = 1 + 1/r^2$. Per la @prop:gcv-graph, $K = -1/(r^4(1 + 1/r^2)^2) = -1/(1 + r^2)^2$.
2. $\mathbf{y}_u \times \mathbf{y}_v = (\sin v, -\cos v, u)$ ha lunghezza $\sqrt{1 + u^2}$. Con $\mathbf{y}_{uu} = \mathbf{0}$, $\mathbf{y}_{uv} = (-\sin v, \cos v, 0)$ e $\mathbf{y}_{vv} = -u(\cos v, \sin v, 0)$ si ottiene $e = 0$, $f = -1/\sqrt{1 + u^2}$ e $g = 0$. Con $EG - F^2 = 1 + u^2$, l'@eq:gcv-formulas dà $K = -f^2/(1 + u^2) = -1/(1 + u^2)^2$.
3. Su $S_1$ la lunghezza è $\int_1^2 \sqrt{1 + 1/u^2}\,du = \big[\sqrt{1 + u^2} - \operatorname{arsinh}(1/u)\big]_1^2 = (\sqrt5 - \operatorname{arsinh}\tfrac12) - (\sqrt2 - \operatorname{arsinh}1) \approx 1.2220$. Sull'elicoide $E = 1$, quindi la lunghezza è $1$. Un'isometria locale conserva le lunghezze delle curve, quindi non può mandare la prima curva su una curva di lunghezza $1$.
:::

::: solution exr:egr-isothermal-gauss
1. Questa è l'@eq:egr-christoffel-orthogonal con $E = G = \lambda$, come nel @chk:egr-christoffel.
2. Il primo membro dell'@eq:egr-gauss è
$$ a_u - (-b)_v + b(-b) + a^2 - a \cdot a - (-b)\,b = a_u + b_v . $$
Poiché $a = \frac12(\log\lambda)_u$ e $b = \frac12(\log\lambda)_v$, vale $a_u + b_v = \frac12\Delta(\log\lambda)$. L'equazione di Gauss dice che $\frac12\Delta(\log\lambda) = -\lambda K$, che è l'@eq:egr-isothermal.
3. Il primo membro dell'@eq:egr-gauss-f è $b_u - a_v + ab - (-b)(-a) = b_u - a_v$. Sia $b_u$ sia $a_v$ valgono $\frac12(\log\lambda)_{uv}$, quindi il primo membro è $0$, e lo è anche $FK$.
4. Qui $\log\lambda = \log 4 - 2\log(1 - r^2)$ con $r^2 = u^2 + v^2$. Come nell'@ex:egr-sphere-stereo, $\Delta\log(1 - r^2) = \frac1r\big( -2r^2/(1 - r^2) \big)' = -4/(1 - r^2)^2$. Quindi $\Delta(\log\lambda) = 8/(1 - r^2)^2$, e $K = -\frac{8}{(1 - r^2)^2} \cdot \frac{(1 - r^2)^2}{8} = -1$. Il passaggio da $1 + r^2$ a $1 - r^2$ trasforma $K = 1$ in $K = -1$. Questo è il disco di Poincaré, che il Capitolo 12 dà come seconda immagine del semipiano dell'@ex:egr-half-plane.
:::

::: solution exr:egr-gradient-k
1. Scrivi $\nabla K = \alpha\mathbf{x}_u + \beta\mathbf{x}_v$. Poiché $dK(\mathbf{x}_u) = K_u$ e $dK(\mathbf{x}_v) = K_v$, vale $E\alpha + F\beta = K_u$ e $F\alpha + G\beta = K_v$. Quindi $\alpha = (GK_u - FK_v)/D$ e $\beta = (EK_v - FK_u)/D$ con $D = EG - F^2$, e
$$ \lVert \nabla K \rVert^2 = \langle \nabla K, \alpha\mathbf{x}_u + \beta\mathbf{x}_v \rangle = \alpha K_u + \beta K_v = \frac{GK_u^2 - 2FK_uK_v + EK_v^2}{D} . $$
Se $\boldsymbol{\varphi}$ è un'isometria locale e $\mathbf{x}$ una carta, allora $\boldsymbol{\varphi} \circ \mathbf{x}$ ha gli stessi $E$, $F$, $G$ e, per l'@eq:egr-keeps-k, la stessa funzione $K(u, v)$. Quindi la formula dà lo stesso valore nei punti corrispondenti.
2. Su tutte e due le superfici $K = -(1 + u^2)^{-2}$, $K_u = 4u/(1 + u^2)^3$, $K_v = 0$ e $F = 0$, quindi $\lVert \nabla K \rVert^2 = K_u^2/E$. Su $S_1$, $E = (1 + u^2)/u^2$ e $\lVert \nabla K \rVert^2 = 16u^4/(1 + u^2)^7$. Su $S_2$, $E = 1$ e $\lVert \nabla K \rVert^2 = 16u^2/(1 + u^2)^6$.
3. Come nella dimostrazione della @prop:egr-same-k-not-isometric, un'isometria locale manda $\mathbf{x}(u, v)$ in un punto $\mathbf{y}(u, b)$ con lo stesso $u$, perché conserva $K$. Per la parte 1 conserva anche $\lVert \nabla K \rVert^2$, quindi $16u^4/(1 + u^2)^7 = 16u^2/(1 + u^2)^6$, cioè $u^2 = 1 + u^2$. Questo è falso in ogni punto.
:::

::: solution exr:egr-constant-principal
1. Per l'@ex:egr-codazzi-lines, $0 = (k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$, e $k_2 \ne k_1$. Quindi $E_v = 0$.
2. Per il @thm:gmap-weingarten con $F = f = 0$, vale $a_{11} = -e/E = -c$ e $a_{21} = 0$, quindi $\mathbf{N}_u = -c\,\mathbf{x}_u$. Allora $(\mathbf{x} + \mathbf{N}/c)_u = \mathbf{x}_u - \mathbf{x}_u = \mathbf{0}$.
3. Poiché $E$ dipende solo da $u$, $s = \int\sqrt{E}\,du$ è una nuova coordinata, e la carta in $s$, $v$ ha $E = 1$, $F = 0$, $f = 0$, e sempre $e/E = c$. Ora $E_u = E_v = 0$, quindi $\Gamma^1_{11} = \Gamma^2_{11} = 0$ per l'@eq:egr-christoffel-orthogonal, e l'@eq:egr-frame dà $\mathbf{x}_{uu} = e\mathbf{N} = c\mathbf{N}$. Per la parte 2, $\mathbf{N} = c(\mathbf{m} - \mathbf{x})$, quindi $\mathbf{x}_{uu} = -c^2(\mathbf{x} - \mathbf{m})$. Sia $\mathbf{y} = \mathbf{x} - \mathbf{m}$ lungo la curva. Allora $\mathbf{y}'' = -c^2\mathbf{y}$, quindi $\mathbf{y}(u) = \mathbf{y}_0\cos cu + (\mathbf{y}_0'/c)\sin cu$. Qui $\mathbf{y}_0 = -\mathbf{N}/c$ ha lunghezza $1/\lvert c \rvert$ e $\mathbf{y}_0' = \mathbf{x}_u$ è un versore ortogonale a $\mathbf{y}_0$. Quindi $\mathbf{y}$ percorre una circonferenza di raggio $1/\lvert c \rvert$ con centro $\mathbf{0}$, e $\mathbf{x}$ percorre la circonferenza con centro $\mathbf{m}$.
4. Per l'@eq:gmap-torus, $g/G = -1/R$ è costante e $e/E = -\cos v/(A + R\cos v)$ non è mai uguale a questo valore, poiché $A > 0$. Con i ruoli di $u$ e $v$ scambiati, la parte 3 dà le circonferenze $u = u_0$ di raggio $R$, i meridiani. I loro centri $\mathbf{x} - R\mathbf{N}$ stanno sulla circonferenza di raggio $A$ nel piano $xy$.
:::

::: solution exr:egr-normal-mixed
1. Deriva $\langle \mathbf{N}_u, \mathbf{x}_u \rangle = -e$ rispetto a $v$ e $\langle \mathbf{N}_v, \mathbf{x}_u \rangle = -f$ rispetto a $u$:
$$ \langle \mathbf{N}_{uv}, \mathbf{x}_u \rangle = -e_v - \langle \mathbf{N}_u, \mathbf{x}_{uv} \rangle , \qquad \langle \mathbf{N}_{vu}, \mathbf{x}_u \rangle = -f_u - \langle \mathbf{N}_v, \mathbf{x}_{uu} \rangle . $$
Per l'@eq:egr-frame e $\langle \mathbf{N}_u, \mathbf{N} \rangle = 0$, vale $\langle \mathbf{N}_u, \mathbf{x}_{uv} \rangle = -e\Gamma^1_{12} - f\Gamma^2_{12}$ e $\langle \mathbf{N}_v, \mathbf{x}_{uu} \rangle = -f\Gamma^1_{11} - g\Gamma^2_{11}$. La differenza dà l'espressione enunciata.
2. Nello stesso modo, da $\langle \mathbf{N}_u, \mathbf{x}_v \rangle = -f$ e $\langle \mathbf{N}_v, \mathbf{x}_v \rangle = -g$,
$$ \langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_v \rangle = g_u - f_v + e\,\Gamma^1_{22} + f\,(\Gamma^2_{22} - \Gamma^1_{12}) - g\,\Gamma^2_{12} . $$
3. Deriva $\langle \mathbf{N}_u, \mathbf{N} \rangle = 0$ rispetto a $v$: $\langle \mathbf{N}_{uv}, \mathbf{N} \rangle = -\langle \mathbf{N}_u, \mathbf{N}_v \rangle$. Nello stesso modo $\langle \mathbf{N}_{vu}, \mathbf{N} \rangle = -\langle \mathbf{N}_v, \mathbf{N}_u \rangle$, lo stesso numero. Poiché $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ formano una base, $\mathbf{N}_{uv} - \mathbf{N}_{vu} = \mathbf{0}$ vale esattamente quando le espressioni delle parti 1 e 2 sono nulle, e queste sono le due righe dell'@eq:egr-codazzi. Quindi il @thm:schwarz per $\mathbf{N}$ dà per la seconda volta le equazioni di Codazzi-Mainardi e nulla di più.
:::

::: solution exr:egr-gauss1827
1. Con $F = 0$, la formula di Gauss diventa $4E^2G^2k = E(E_qG_q + G_p^2) + G(E_pG_p + E_q^2) - 2EG(E_{qq} + G_{pp})$. Dividi per $4E^2G^2$ e poni $p = u$, $q = v$:
$$ k = -\frac{E_{vv} + G_{uu}}{2EG} + \frac{E_vG_v + G_u^2}{4EG^2} + \frac{E_uG_u + E_v^2}{4E^2G} . $$
Questa è la seconda espressione nella dimostrazione del @thm:egr-orthogonal con la parentesi quadra sviluppata.
2. Sia $D = EG - F^2$. Sviluppa il primo determinante dell'@eq:egr-brioschi lungo la sua prima riga:
$$ \big( -\tfrac12E_{vv} + F_{uv} - \tfrac12G_{uu} \big)D - \tfrac12E_u\big( (F_v - \tfrac12G_u)G - \tfrac12FG_v \big) + (F_u - \tfrac12E_v)\big( (F_v - \tfrac12G_u)F - \tfrac12EG_v \big) . $$
Il secondo determinante è $-\frac14E_v^2G + \frac12FE_vG_u - \frac14EG_u^2$. Quattro volte la differenza è
$$ \begin{aligned} &{-2}D(E_{vv} - 2F_{uv} + G_{uu}) + E(E_vG_v - 2F_uG_v + G_u^2) \\ &\quad + G(E_uG_u - 2E_uF_v + E_v^2) + F(E_uG_v - E_vG_u - 2E_vF_v + 4F_uF_v - 2F_uG_u) . \end{aligned} $$
Con $p = u$ e $q = v$ questo è il secondo membro della formula di Gauss, termine per termine.
3. Sia $\boldsymbol{\varphi}$ un'isometria locale iniettiva su una regione $R = \mathbf{x}(Q)$ in una carta $\mathbf{x}$. Allora $\boldsymbol{\varphi}(R) = (\boldsymbol{\varphi} \circ \mathbf{x})(Q)$, e la carta $\boldsymbol{\varphi} \circ \mathbf{x}$ ha gli stessi $E$, $F$, $G$. Per l'@eq:egr-keeps-k ha anche la stessa funzione $K(u, v)$. Quindi $\iint_R K\,dA$ e $\iint_{\boldsymbol{\varphi}(R)} \bar K\,dA$ sono lo stesso integrale $\iint_Q K\sqrt{EG - F^2}\,du\,dv$.
:::

::: solution exr:egr-brioschi1852
1. La carta normale è $\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v/\sqrt{EG - F^2}$, quindi $e = \langle \mathbf{x}_{uu}, \mathbf{x}_u \times \mathbf{x}_v \rangle/\sqrt{EG - F^2} = D/\sqrt{EG - F^2}$, e lo stesso per $f$ e $g$. Allora $(DD_1 - D'^2)/(EG - F^2)^2 = (eg - f^2)/(EG - F^2)$, che è $K$ per l'@eq:gcv-formulas. I raggi di curvatura sono $1/\lvert k_i \rvert$, e $1/(R_1R_2)$ ha il segno di $K$.
2. Per $\mathbf{x} = (u, v, h)$ le righe $\mathbf{x}_u = (1, 0, h_u)$ e $\mathbf{x}_v = (0, 1, h_v)$ e le derivate seconde $(0, 0, h_{uu})$, $(0, 0, h_{uv})$, $(0, 0, h_{vv})$ danno $D = h_{uu}$, $D' = h_{uv}$, $D_1 = h_{vv}$. Vale anche $EG - F^2 = (1 + h_u^2)(1 + h_v^2) - h_u^2h_v^2 = 1 + h_u^2 + h_v^2 = w^2$. Quindi $K = (h_{uu}h_{vv} - h_{uv}^2)/w^4$.
3. Poiché $s_u = s_v = 1/\sqrt2$ e $t_u = -t_v = 1/\sqrt2$, la carta del piano ha $\mathbf{x}_u = (1, 1, 0)/\sqrt2$ e $\mathbf{x}_v = (1, -1, 0)/\sqrt2$, e la carta del cilindro ha $\mathbf{y}_u = (-\sin s, \cos s, 1)/\sqrt2$ e $\mathbf{y}_v = (-\sin s, \cos s, -1)/\sqrt2$. Tutte e due hanno $E = G = 1$ e $F = 0$. La carta del piano ha tutte le derivate seconde nulle, quindi $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle = \lvert \mathbf{x}_{uv} \rvert^2 = 0$. La carta del cilindro ha $\mathbf{y}_{uu} = \mathbf{y}_{uv} = \mathbf{y}_{vv} = -\frac12(\cos s, \sin s, 0)$, quindi tutti e due i numeri sono $\frac14$. La differenza è $0$ per tutte e due le carte, come afferma la formula $-\frac12E_{vv} + F_{uv} - \frac12G_{uu} = 0$.
:::

::: solution exr:egr-codazzi1868
1. Per l'@eq:egr-christoffel-orthogonal il secondo membro della prima riga dell'@eq:egr-codazzi è
$$ e\frac{E_v}{2E} + f\Big( \frac{G_u}{2G} - \frac{E_u}{2E} \Big) + g\frac{E_v}{2G} , $$
che è la prima riga dell'enunciato. Il secondo membro della seconda riga è $-e\frac{G_u}{2E} + f\big( \frac{G_v}{2G} - \frac{E_v}{2E} \big) - g\frac{G_u}{2G}$, e la seconda riga dell'enunciato è questa equazione moltiplicata per $-1$.
2. Con $f = 0$ le righe sono $e_v = \frac{E_v}{2}(k_1 + k_2)$ e $g_u = \frac{G_u}{2}(k_1 + k_2)$. Con $e = k_1E$ e $g = k_2G$ diventano $(k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$ e $(k_2)_u = \frac{G_u}{2G}(k_1 - k_2)$.
3. Poiché $k_1$ e $k_2$ sono costanti, la parte 2 dà $E_v(k_2 - k_1) = 0$ e $G_u(k_1 - k_2) = 0$, quindi $E_v = G_u = 0$. Allora tutti e due i termini dell'@eq:egr-orthogonal sono nulli e $k_1k_2 = K = 0$. Quindi una curvatura principale è $0$ e l'altra è una costante $c \ne 0$. Ora $E$ dipende solo da $u$ e $G$ solo da $v$, quindi nuove coordinate $\int\sqrt E\,du$ e $\int\sqrt G\,dv$ danno $E = G = 1$, $F = 0$. Poniamo $k_2 = 0$. Allora $e = c$ e $f = g = 0$, che sono le forme di un cilindro di raggio $1/\lvert c \rvert$ (@exr:egr-bonnet1867). Per il @thm:egr-bonnet-unique queste carte sono pezzi di cilindri circolari.
:::

::: solution exr:egr-bonnet1867
1. $E$, $F$, $G$ sono costanti, quindi tutti i simboli di Christoffel sono nulli e $eg - f^2 = 0$. Tutti e due i membri dell'@eq:egr-gauss sono allora $0$. Le equazioni di Codazzi-Mainardi si riducono a $e_v = f_u = 0$ e $f_v = g_u$, e $f_v = g_u$ vale sempre. Quindi valgono tutte e due esattamente quando $e_v = 0$, cioè quando $e$ dipende solo da $u$, poiché il disco incontra ogni retta $u = u_0$ in un segmento.
2. Per il @thm:gmap-weingarten, $a_{11} = -c$ e $a_{12} = a_{21} = a_{22} = 0$. Quindi il triedro soddisfa $\mathbf{x}_{uu} = c\mathbf{N}$, $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$, $\mathbf{N}_u = -c\,\mathbf{x}_u$ e $\mathbf{N}_v = \mathbf{0}$. Poiché tutte e due le derivate di $\mathbf{x}_v$ sono nulle, $\mathbf{x}_v = \mathbf{b}$ è costante, con $\lvert \mathbf{b} \rvert^2 = G = 1$. Vale anche $\mathbf{x}_{uuu} = c\mathbf{N}_u = -c^2\mathbf{x}_u$, e $\mathbf{x}_u$ dipende solo da $u$. Quindi $\mathbf{x}_u = \mathbf{p}\cos cu + \mathbf{q}\sin cu$, dove $\mathbf{p}$ e $c\mathbf{q}$ sono i valori di $\mathbf{x}_u$ e $\mathbf{x}_{uu} = c\mathbf{N}$ in $u = 0$. Allora $\mathbf{p}$, $\mathbf{q}$, $\mathbf{b}$ sono ortonormali e
$$ \mathbf{x}(u, v) = \mathbf{m} + \frac1c\big( \mathbf{p}\sin cu - \mathbf{q}\cos cu \big) + v\,\mathbf{b} $$
per un punto costante $\mathbf{m}$. Questo è il cilindro di raggio $1/\lvert c \rvert$ con asse $\mathbf{m} + v\mathbf{b}$.
3. Come nella parte 2, $\mathbf{x}_v = \mathbf{b}$ è un versore costante, $\mathbf{x}_u = \mathbf{T}(u)$ dipende solo da $u$, $\mathbf{N}$ dipende solo da $u$, e $\mathbf{T}' = e\mathbf{N}$, $\mathbf{N}' = -e\mathbf{T}$. Quindi $\mathbf{x}(u, v) = \boldsymbol{\gamma}(u) + v\mathbf{b}$ con $\boldsymbol{\gamma}(u) = \mathbf{x}(u, 0)$. Poiché $\langle \boldsymbol{\gamma}, \mathbf{b} \rangle' = \langle \mathbf{T}, \mathbf{b} \rangle = F = 0$, la curva $\boldsymbol{\gamma}$ sta in un piano ortogonale a $\mathbf{b}$. Ha velocità unitaria, e $\mathbf{T}' = e\mathbf{N}$ con un versore $\mathbf{N}$ in questo piano, quindi la sua curvatura è $\lvert e(u) \rvert$. Per $e(u) = u$ la curvatura alla lunghezza d'arco $u$ è $\lvert u \rvert$, e la curva è la clotoide, o spirale di Cornu.
:::

::: solution exr:egr-brioschi-compute
1. Gli errori sono:

| $v$ | $h = 10^{-3}$ | $h = 10^{-4}$ | $h = 10^{-3}v$ |
|---|---|---|---|
| $1$ | $3.00 \cdot 10^{-6}$ | $3.16 \cdot 10^{-8}$ | $3.00 \cdot 10^{-6}$ |
| $0.1$ | $3.00 \cdot 10^{-4}$ | $3.00 \cdot 10^{-6}$ | $3.00 \cdot 10^{-6}$ |
| $0.01$ | $3.13 \cdot 10^{-2}$ | $3.00 \cdot 10^{-4}$ | $3.00 \cdot 10^{-6}$ |

Concordano con $3(h/v)^2$. L'applicazione $(u, v) \mapsto (cu, cv)$ moltiplica $E$ e $G$ per $1/c^2$ e conserva la forma della metrica. I nove campioni in $(0, cv)$ con passo $ch$ sono i campioni in $(0, v)$ con passo $h$ divisi per $c^2$, e la formula di `BrioschiK` dà lo stesso numero in tutti e due i casi, salvo arrotondamento. Quindi l'errore dipende solo da $h/v$. Vicino al bordo $v = 0$ il passo deve ridursi con $v$.

2. Il valore esatto è $K = 0.2633693$. Gli errori sono:

| $h_1$ | $h_2 = 10^{-2}$ | $h_2 = 10^{-3}$ | $h_2 = 10^{-4}$ |
|---|---|---|---|
| $10^{-3}$ | $2.1 \cdot 10^{-6}$ | $5.7 \cdot 10^{-8}$ | $8.1 \cdot 10^{-7}$ |
| $10^{-5}$ | $2.0 \cdot 10^{-6}$ | $5.1 \cdot 10^{-6}$ | $9.4 \cdot 10^{-4}$ |
| $10^{-7}$ | $3.4 \cdot 10^{-6}$ | $3.2 \cdot 10^{-4}$ | $5.5 \cdot 10^{-3}$ |

La coppia migliore è $h_1 = h_2 = 10^{-3}$. `Induced` calcola $\mathbf{x}_u$ e $\mathbf{x}_v$ con differenze centrali, quindi la metrica ha un errore dell'ordine di $h_1^2$ che varia in modo liscio con il punto, e un errore di arrotondamento dell'ordine di $\varepsilon/h_1$ che non varia in modo liscio. Le seconde differenze di `BrioschiK` dividono la seconda parte per $h_2^2$, quindi producono un errore dell'ordine di $\varepsilon/(h_1h_2^2)$, che cresce al diminuire di tutti e due i passi. Per $h_2 = 10^{-2}$ l'errore $h_2^2$ delle seconde differenze è maggiore di questo. L'operatore di forma nell'@alg:gcv-curvatures deriva la carta solo due volte e ha l'errore $4.9 \cdot 10^{-9}$ in questo punto. `BrioschiK` su una metrica indotta deriva di fatto la carta tre volte, e per questo perde precisione.
:::

::: solution exr:egr-lean
Nel primo esempio porta tutti e due i membri al denominatore $D = EG - F^2$ con `field_simp` e confronta i numeratori con `ring`. Questo è il calcolo nella dimostrazione del @thm:egr-gauss-equation e l'identità $e\,a_{12} - f\,a_{11} = FK$ che la segue. Nel secondo, `Matrix.det_fin_three` sviluppa tutti e due i determinanti e `ring` conclude.

```lean
example (E F G e f g : ℝ) (hD : E * G - F ^ 2 ≠ 0) :
    e * ((f * F - g * E) / (E * G - F ^ 2)) - f * ((e * F - f * E) / (E * G - F ^ 2))
        = -E * ((e * g - f ^ 2) / (E * G - F ^ 2)) ∧
      e * ((g * F - f * G) / (E * G - F ^ 2)) - f * ((f * F - e * G) / (E * G - F ^ 2))
        = F * ((e * g - f ^ 2) / (E * G - F ^ 2)) := by
  constructor
  · field_simp
    ring
  · field_simp
    ring

example (E G Eu Ev Gu Gv Evv Guu : ℝ) :
    Matrix.det !![-Evv / 2 - Guu / 2, Eu / 2, -Ev / 2; -Gu / 2, E, 0; Gv / 2, 0, G]
        - Matrix.det !![0, Ev / 2, Gu / 2; Ev / 2, E, 0; Gu / 2, 0, G]
      = -(Evv + Guu) * E * G / 2 + (Eu * Gu * G + Ev * Gv * E + Ev ^ 2 * G + Gu ^ 2 * E) / 4 := by
  simp [Matrix.det_fin_three]
  ring
```
:::
