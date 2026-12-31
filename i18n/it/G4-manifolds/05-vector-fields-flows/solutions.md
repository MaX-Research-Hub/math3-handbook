---
title: Soluzioni
source: content/G4-manifolds/05-vector-fields-flows/solutions.md
source_hash: "298493e8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vff-fields
1. In $p = (x, y, z)$ il prodotto scalare $p \cdot (y, -x, 1) = xy - yx + z = z$ non è $0$ fuori dall'equatore, quindi la prima applicazione non è tangente a $S^2$ in ogni punto. Per la seconda, $p \cdot (-z, 0, x) = -xz + zx = 0$, quindi è tangente ovunque. È il campo $-Y$ dell'@ex:vff-sphere-rotation.
2. Come vettore di $\mathbb{R}^3$, $\partial/\partial u$ è $\mathbf{x}_u = \big( -(a + b\cos v)\sin u, \ (a + b\cos v)\cos u, \ 0 \big)$. La sua lunghezza è $a + b\cos v$, che vale $a + b$ sull'equatore esterno e $a - b$ su quello interno.
3. $Zf = -y \, \partial f/\partial x + x \, \partial f/\partial y = -y \cdot y + x \cdot x = x^2 - y^2$.
:::

::: answer chk:vff-integral-curves
1. Il sistema è $x' = 1$, $y' = y$, quindi $\gamma(t) = (x_0 + t, \ y_0 e^t)$ su $\mathbb{R}$. Le curve sono i grafici $y = c \, e^x$, uno per ogni costante $c$, e la retta $y = 0$ corrisponde al caso $c = 0$.
2. Sì. Qui $\alpha = -3/4 = a/b$ con $a = -3$ e $b = 4$, quindi per la @prop:vff-kronecker la curva soddisfa $\gamma(t + 8\pi) = \gamma(t)$. Per l'@exr:vff-kronecker-period ritorna per la prima volta al punto iniziale al tempo $8\pi$.
3. La curva è $x(t) = -1/(1 + t)$, poiché allora $x' = 1/(1 + t)^2 = x^2$ e $x(0) = -1$. Il suo dominio è $(-1, \infty)$: per $t \to -1$ la curva tende a $-\infty$, mentre per $t \to \infty$ tende allo zero $0$ del campo.
:::

::: answer chk:vff-flows
1. La curva per $x$ è $t \mapsto x + t$, purché non incontri $0$. Per $x > 0$ il dominio è $(-x, \infty)$, mentre per $x < 0$ è $(-\infty, -x)$. Quindi $\mathcal{D} = \{ (t, x) : x \ne 0, \ x(x + t) > 0 \}$.
2. Il sistema $x' = x$, $y' = 2y$ dà $\theta_t(x, y) = (e^t x, \ e^{2t} y)$ su $\mathbb{R} \times \mathbb{R}^2$. Allora $\theta_s(\theta_t(x, y)) = (e^{s + t} x, \ e^{2(s + t)} y) = \theta_{s + t}(x, y)$.
3. $R_t Z(p) = R_t(-y, x, 0) = (-y\cos t - x\sin t, \ -y\sin t + x\cos t, \ 0)$. Inoltre $R_t p = (x\cos t - y\sin t, \ x\sin t + y\cos t, \ z)$, e $Z$ in questo punto è $\big( -(x\sin t + y\cos t), \ x\cos t - y\sin t, \ 0 \big)$. I due vettori sono uguali.
:::

::: answer chk:vff-complete
1. No. La curva per $0$ risolve $x' = 1 + x^2$, $x(0) = 0$, quindi è $x(t) = \tan t$ su $(-\pi/2, \pi/2)$ e lascia ogni insieme compatto per $t \to \pi/2$.
2. Su $\mathbb{R}$ le curve sono $x_0 e^t$ su $\mathbb{R}$, quindi il campo è completo. Su $(0, \infty)$ le stesse curve restano in $(0, \infty)$, quindi è completo anche lì. Su $(0, 1)$ la curva per $x_0$ lascia l'intervallo al tempo $-\log x_0$, quindi il suo dominio è $(-\infty, -\log x_0)$ e il campo non è completo.
3. $\theta_0(x) = x$, $\theta_s(\theta_t(x)) = e^{s + t} x = \theta_{s + t}(x)$ e $(t, x) \mapsto e^t x$ è liscia. Per la @prop:vff-one-parameter il suo campo è $X_x = \frac{d}{dt}\big|_{t = 0} e^t x = x$, quindi $X = x \, d/dx$.
:::

::: answer chk:vff-related
1. Per l'@eq:vff-pushforward, $F_*(d/dx)$ in $q$ è $dF(d/dx) = 2 \, d/dx$. Per $x \, d/dx$, il punto è $x = q/2$, e $dF(x \, d/dx) = 2x \, d/dx = q \, d/dx$. Quindi $F_*(x \, d/dx) = x \, d/dx$: il campo è invariante per il cambio di scala.
2. Sì. $dF_{(x, y)}$ manda $(a, b)$ in $a$, quindi manda $(1, y)$ in $1$, che è $d/dx$ in $F(x, y)$.
3. Sull'equatore $z = 0$, quindi $\varphi_N(x, y, 0) = (x, y)$. L'immagine è la circonferenza unitaria.
:::

::: answer chk:vff-bracket
1. Con $X = (0, x)$ e $Y = (y, 0)$, @eq:vff-bracket-coordinates dà la prima componente $X(y) - Y(0) = x$ e la seconda $X(0) - Y(x) = -y$. Quindi $[x \, \partial/\partial y, \ y \, \partial/\partial x] = x \, \partial/\partial x - y \, \partial/\partial y$.
2. Sopravvive solo il termine $\partial(e^x)/\partial x = e^x$, quindi la parentesi è $e^x \, \partial/\partial y$. Dall'origine i quattro lati raggiungono $(t, 0)$, $(t, te^t)$, $(0, te^t)$ e $(0, te^t - t)$. Lo scarto è $\big( 0, t(e^t - 1) \big) = \big( 0, t^2 + t^3/2 + \dots \big)$, e $t^2$ volte la parentesi nell'origine è $(0, t^2)$, come afferma @eq:vff-gap.
3. $[L_x, [L_x, L_y]] = [L_x, -L_z] = [L_z, L_x] = -L_y$. Per l'identità di Jacobi, $[L_y, L_z] = -L_x$, $[L_z, L_x] = -L_y$ e $[L_x, L_y] = -L_z$ danno i tre termini $[L_x, -L_x]$, $[L_y, -L_y]$ e $[L_z, -L_z]$, ognuno dei quali è $0$.
:::

::: answer chk:vff-canonical
1. Usa la sezione $x = 0$. La costruzione dà $\psi(t, u) = \theta_t(0, u) = (t, u + t)$, con l'inversa $(x, y) \mapsto (x, y - x)$. Nella carta $x^1 = x$, $x^2 = y - x$ si ha $\partial/\partial x^1 = \partial/\partial x + \partial/\partial y = X$, e questa carta funziona su tutto $\mathbb{R}^2$.
2. Il centro. Le sue curve $e^{tA}\mathbf{x}_0$ sono circonferenze centrate nell'origine, ognuna chiusa con periodo $2\pi$. Le curve della sorgente, del pozzo e della sella, esclusa la curva costante nell'origine, vanno tutte all'infinito in una direzione del tempo.
3. Su $(0, \infty)$ prendi $y = \log x$. Allora $dy(x \, d/dx) = (1/x) \cdot x = 1$, quindi $x \, d/dx = d/dy$ lì, e $\log x$ è una carta a scatola di flusso vicino a $1$ e su tutto $(0, \infty)$.
:::

## Esercizi

::: solution exr:vff-saddle
Il sistema $x' = x$, $y' = -y$ dà $\gamma(t) = (x_0 e^t, \ y_0 e^{-t})$ su $\mathbb{R}$, e $\theta_t(x, y) = (e^t x, \ e^{-t} y)$. Allora $\theta_s \circ \theta_t = \theta_{s + t}$, poiché $e^s e^t = e^{s + t}$. Il prodotto $x(t) y(t) = x_0 y_0$ è costante, quindi una curva con $x_0 y_0 = c \ne 0$ scorre lungo un ramo dell'iperbole $xy = c$. Quando $c = 0$ la curva sta su un asse. Ci sono cinque curve di questo tipo: la curva costante nell'origine e i quattro semiassi aperti. I due semiassi dell'asse $x$ si allontanano dall'origine, e i due dell'asse $y$ vi convergono. Il campo è completo, poiché ogni curva è definita su $\mathbb{R}$. Questa è la sella della @fig:vff-singular-points.
:::

::: solution exr:vff-circle-sine
1. $\partial_\theta$ è $(-y, x)$ in $(x, y) = (\cos\theta, \sin\theta)$, quindi $X = y \, (-y, x) = (-y^2, xy)$. I suoi zeri sono i punti con $y = \sin\theta = 0$, cioè $(1, 0)$ e $(-1, 0)$.
2. Nella carta angolare l'equazione è $\theta' = \sin\theta$. Con $\sin\theta = 2\sin(\theta/2)\cos(\theta/2)$,
$$ \frac{d}{dt} \tan\frac{\theta}{2} = \frac{\theta'}{2\cos^2(\theta/2)} = \frac{\sin(\theta/2)}{\cos(\theta/2)} = \tan\frac{\theta}{2} . $$
Quindi $\tan(\theta/2) = e^t \tan(\theta_0/2)$ e $\theta(t) = 2\arctan\big( e^t \tan(\theta_0/2) \big)$ resta in $(0, \pi)$ per ogni $t$.
3. Per $t \to \infty$ si ha $\tan(\theta/2) \to \infty$ e $\theta \to \pi$, quindi la curva tende a $(-1, 0)$. Per $t \to -\infty$ tende a $(1, 0)$. La semicirconferenza inferiore si comporta allo stesso modo, con $\theta \to -\pi$ e $\theta \to 0$. Quindi tutte e due le semicirconferenze aperte scorrono da $(1, 0)$ a $(-1, 0)$. Il campo è completo, per il @thm:vff-compact-complete, e la formula mostra direttamente il dominio $\mathbb{R}$.
:::

::: solution exr:vff-plane-brackets
1. Tutti e due i campi sono lineari: $X = A\mathbf{x}$ e $Y = \mathbf{x}$ con $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. Per l'@eq:vff-bracket-coordinates, $[X, Y] = DY \, X - DX \, Y = A\mathbf{x} - A\mathbf{x} = 0$. Per il @thm:vff-commuting-flows i flussi commutano: una rotazione commuta con la dilatazione $\mathbf{x} \mapsto e^s \mathbf{x}$.
2. Per $[\partial/\partial x, x^2 \, \partial/\partial y]$ sopravvive solo $X^1 \, \partial Y^2/\partial x = 2x$, quindi la parentesi è $2x \, \partial/\partial y$. Per $X = (x, 0)$ e $Y = (0, x^2)$ la seconda componente è $X^1 \, \partial Y^2/\partial x = 2x^2$, e la prima è $-Y^2 \, \partial X^1/\partial y = 0$. Quindi $[x \, \partial/\partial x, \ x^2 \, \partial/\partial y] = 2x^2 \, \partial/\partial y$.
:::

::: solution exr:vff-linear-pushforward
Il differenziale di $A$ in ogni punto è $A$. Per l'@eq:vff-pushforward, $(A_*X)_{\mathbf{q}} = A \, X(A^{-1}\mathbf{q}) = ABA^{-1}\mathbf{q}$. Per $A = \operatorname{diag}(2, 1)$ e la matrice di rotazione $B$,
$$ ABA^{-1} = \begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix} , \qquad A_*X = -2y \, \frac{\partial}{\partial x} + \frac{x}{2} \, \frac{\partial}{\partial y} . $$
Per la @prop:vff-related-flows le curve di $A_*X$ sono le immagini delle circonferenze $x^2 + y^2 = r^2$ con $A$, che sono le ellissi $x^2 + 4y^2 = 4r^2$. Come verifica, $A_*X$ applicato a $x^2 + 4y^2$ dà $2x(-2y) + 8y(x/2) = 0$.
:::

::: solution exr:vff-stereographic-coordinate
1. Sull'intersezione $\mathbf{u} \ne \mathbf{0}$, poni $s = \lVert \mathbf{u} \rVert^2$ e $\mathbf{w} = \mathbf{u}/s$. Per la formula di cambio di base del Capitolo 2,
$$ \frac{\partial}{\partial u^1} = \frac{\partial w^1}{\partial u^1} \frac{\partial}{\partial w^1} + \frac{\partial w^2}{\partial u^1} \frac{\partial}{\partial w^2} , \qquad \frac{\partial w^1}{\partial u^1} = \frac{(u^2)^2 - (u^1)^2}{s^2} , \quad \frac{\partial w^2}{\partial u^1} = \frac{-2u^1 u^2}{s^2} . $$
L'inversa dell'applicazione di transizione è $\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert^2$, quindi $u^i/s = w^i$ e $u^i u^j/s^2 = w^i w^j$. Questo dà la formula.
2. Il secondo membro è un polinomio in $\mathbf{w}$, quindi è un campo liscio su tutto il dominio $S^2 \setminus \{S\}$ di $\varphi_S$, con valore $0$ in $\mathbf{w} = \mathbf{0}$, il polo nord. Sull'intersezione coincide con $\partial/\partial u^1$, che è liscio su $S^2 \setminus \{N\}$. Così i due insieme formano un campo liscio su $S^2$. Non ha zeri su $S^2 \setminus \{N\}$, dove è un campo coordinato, quindi il suo unico zero è il polo nord. Nel numero complesso $w = w^1 + iw^2$ il campo è $-w^2$. Ha uno zero, come G3 dice che deve averne almeno uno, vedi la @sec:vff-link-g3.
:::

::: solution exr:vff-bracket-derivation
Per la regola del prodotto rispetto a $Y$ e poi rispetto a $X$,
$$ X\big( Y(fg) \big) = X(f \, Yg + g \, Yf) = (Xf)(Yg) + f \, X(Yg) + (Xg)(Yf) + g \, X(Yf) . $$
Scambia $X$ e $Y$ e sottrai. I termini $(Xf)(Yg) + (Xg)(Yf)$ compaiono in tutte e due le espressioni e si cancellano, e ciò che resta è $f \, [X, Y]g + g \, [X, Y]f$. Nell'esempio prendi $X = Y = d/dx$ su $\mathbb{R}$ e $f = g = x$, nel punto $0$. Allora $X(Y(x^2)) = 2$, mentre $f(0) \, X(Yg)(0) + g(0) \, X(Yf)(0) = 0$. Quindi $X \circ Y$ non è una derivazione: la regola del prodotto non vale a causa delle derivate seconde.
:::

::: solution exr:vff-s3-frame
1. Scrivi $X_i = A_i \mathbf{x}$. Ogni matrice $A_i$ è antisimmetrica e ortogonale, e $A_1 A_2 = A_3$, $A_2 A_3 = A_1$, $A_3 A_1 = A_2$, come puoi verificare moltiplicando. Per una $A$ antisimmetrica, $\mathbf{x} \cdot A\mathbf{x} = 0$, quindi ogni $X_i$ è tangente a $S^3$, ed è liscio su $S^3$ per la @prop:vff-restriction. Poiché $A_i$ è ortogonale, $\lVert X_i \rVert = \lVert \mathbf{x} \rVert = 1$. Per $i \ne j$, $A_i\mathbf{x} \cdot A_j\mathbf{x} = -\mathbf{x} \cdot A_i A_j \mathbf{x}$, e $A_i A_j = \pm A_k$ è antisimmetrica, quindi questo è $0$. Tre vettori ortonormali nello spazio $3$-dimensionale $T_pS^3$ formano una base.
2. $D(B\mathbf{x}) = B$ e $D(A\mathbf{x}) = A$, quindi l'@eq:vff-bracket-coordinates dà $B A\mathbf{x} - A B\mathbf{x}$.
3. La trasposta di $A_1 A_2 = A_3$ è $A_2 A_1 = -A_3$. Quindi $[X_1, X_2] = (A_2 A_1 - A_1 A_2)\mathbf{x} = -2A_3\mathbf{x} = -2X_3$. Allo stesso modo $[X_2, X_3] = -2X_1$ e $[X_3, X_1] = -2X_2$. A meno del fattore $-1$, queste sono le regole $[i, j] = 2k$ dei quaternioni $i$, $j$, $k$, e il Capitolo 12 le incontra come campi invarianti a sinistra su $S^3$.
:::

::: solution exr:vff-linear-growth
Sia $\gamma \colon J \to \mathbb{R}^n$ una curva integrale massimale e supponi $b = \sup J < \infty$. Per $0 \le t < b$, poni $u(t) = 1 + \lVert \gamma(t) \rVert$. Da $\gamma(t) = \gamma(0) + \int_0^t X(\gamma(r)) \, dr$,
$$ u(t) \le u(0) + C \int_0^t u(r) \, dr = U(t) . $$
Allora $U' = Cu \le CU$, quindi $(e^{-Ct} U)' \le 0$ e $u(t) \le U(t) \le u(0) e^{Ct} \le u(0) e^{Cb}$. Quindi $\gamma(t)$ resta nella palla chiusa di raggio $u(0)e^{Cb}$ per $0 \le t < b$, che è compatta. Ciò contraddice la @prop:vff-escape. Quindi $\sup J = \infty$. Il campo $-X$ soddisfa la stessa limitazione, e le sue curve sono $t \mapsto \gamma(-t)$, quindi anche $\inf J = -\infty$.
:::

::: solution exr:vff-reparametrize
1. $\tau$ è liscia con $\tau' = f \circ \gamma > 0$, quindi è un diffeomorfismo di $J$ su un intervallo aperto $J'$ che contiene $0$. Da $\gamma = \beta \circ \tau$ e dalla regola della catena, $\gamma'(s) = \tau'(s) \, \beta'(\tau(s))$. Inoltre $\gamma'(s) = f(\gamma(s)) \, X(\gamma(s))$. Dividi per $\tau'(s) = f(\gamma(s))$: $\beta'(\tau(s)) = X(\beta(\tau(s)))$. Quindi $\beta$ è una curva integrale di $X$ su $J'$.
2. La funzione $f = 1/\sqrt{1 + \lVert X \rVert^2}$ è liscia e positiva, e $\lVert fX \rVert < 1$. Quindi vale l'@exr:vff-linear-growth con $C = 1$, e $fX$ è completo.
:::

::: solution exr:vff-cube
Supponi che $d/dx$ sia $F$-correlato a $Y = g \, d/dy$. Allora $g(x^3) = F'(x) = 3x^2$ per ogni $x$, quindi $g(y) = 3y^{2/3}$, dove $y^{1/3}$ è la radice cubica reale. Allora $(g(h) - g(0))/h = 3h^{-1/3}$ non è limitato per $h \to 0$, quindi $g$ non è derivabile in $0$ e non esiste un $Y$ liscio. Per $x \, d/dx$, $dF_x(x) = 3x^2 \cdot x = 3F(x)$, che è il valore di $3y \, d/dy$ in $F(x)$. I flussi sono $\theta_t(x) = e^t x$ e $\psi_t(y) = e^{3t} y$, e $F(\theta_t(x)) = e^{3t} x^3 = \psi_t(F(x))$.
:::

::: solution exr:vff-projective
1. Per una funzione $h$, $f(gh')' - g(fh')' = fg'h' + fgh'' - gf'h' - gfh'' = (fg' - gf')h'$. Quindi $[X_0, X_1] = X_0$, $[X_0, X_2] = 2X_1$ e $[X_1, X_2] = (x \cdot 2x - x^2) \, d/dx = X_2$.
2. Il flusso di $X_0$ è $x + t$, e quello di $X_1$ è $e^t x$, tutti e due su $\mathbb{R} \times \mathbb{R}$. Per $X_2$ l'equazione $x' = x^2$ dà
$$ \theta_t(x) = \frac{x}{1 - tx} , \qquad \mathcal{D} = \{ (t, x) : tx < 1 \} . $$
Tutti e tre hanno la forma $(ax + b)/(cx + d)$: le matrici sono $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$, $\begin{pmatrix} e^t & 0 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ -t & 1 \end{pmatrix}$.
3. $X_0$ e $X_1$ sono completi. $X_2$ non lo è: la curva per $x > 0$ è definita solo per $t < 1/x$, come nella @fig:vff-escape. I tre campi generano un'algebra di Lie di dimensione $3$ e sulla retta proiettiva $\mathbb{R}P^1$, dove la fuga all'infinito è un punto, tutti e tre i flussi sono completi.
:::

::: solution exr:vff-stereographic-x
1. Sulla sfera $u = x/(1 - z)$ e $v = y/(1 - z)$. Lungo $L_x$ le derivate di $x$, $y$, $z$ sono $0$, $-z$, $y$, quindi
$$ L_x u = \frac{xy}{(1 - z)^2} = uv , \qquad L_x v = \frac{-z(1 - z) + y^2}{(1 - z)^2} . $$
Con $s = u^2 + v^2$, $1 - z = 2/(1 + s)$, $z = (s - 1)/(s + 1)$ e $y = 2v/(1 + s)$, la seconda è $\big( -2(s - 1) + 4v^2 \big)/4 = \frac12(1 - u^2 + v^2)$. Per l'@eq:vff-pushforward queste sono le componenti di $(\varphi_N)_* L_x$. Uno zero richiede $uv = 0$ e $1 - u^2 + v^2 = 0$. Con $u = 0$ la seconda dà $1 + v^2 \ne 0$, quindi $v = 0$ e $u = \pm 1$: gli zeri sono $(\pm 1, 0)$, le immagini di $(\pm 1, 0, 0)$.
2. Il flusso di $L_x$ è la rotazione attorno all'asse $x$, quindi ogni curva sta su un piano $x = c$. Per la parte 2 della @prop:vff-related-flows, $\varphi_N$ trasforma queste curve nelle curve del pushforward. Sulla sfera $x = 2u/(1 + s)$. Per $c = 0$ la condizione è $u = 0$. Per $c \ne 0$ è $u^2 + v^2 - 2u/c + 1 = 0$, cioè $(u - 1/c)^2 + v^2 = 1/c^2 - 1$. Per $0 < |c| < 1$ questa è una circonferenza di centro $(1/c, 0)$, e per $c = \pm 1$ è lo zero $(\pm 1, 0)$.
3. Sia $g = u^2 + v^2 - 2u/c + 1$. Il campo applicato a $g$ dà $uv(2u - 2/c) + (1 - u^2 + v^2)v = v(u^2 + v^2 - 2u/c + 1) = vg$, che è $0$ sulla circonferenza $g = 0$.
:::

::: solution exr:vff-kronecker-period
1. L'applicazione $\mathbf{x}$ dell'@eq:smf-torus soddisfa $\mathbf{x}(u, v) = \mathbf{x}(u', v')$ esattamente quando $u - u'$ e $v - v'$ sono tutti e due in $2\pi\mathbb{Z}$. Quindi $\gamma(t + T) = \gamma(t)$ esattamente quando $T = 2\pi k$ e $\alpha T = 2\pi m$ per interi $k$ e $m$. La seconda condizione dice che $ka/b$ è un intero, quindi $b$ divide $ka$, e poiché $a$ e $b$ non hanno fattore comune, $b$ divide $k$. Il più piccolo $T > 0$ è $2\pi b$. In questo tempo l'angolo $u$ cresce di $2\pi b$ e $v$ di $2\pi a$, quindi la curva compie $b$ giri in $u$ e $|a|$ giri in $v$.
2. Un periodo $T \ne 0$ darebbe $T = 2\pi k$ e $\alpha T = 2\pi m$ con $k \ne 0$. Allora $\alpha = m/k$ è razionale.
:::

::: solution exr:vff-rotation-derivative
Qui $\theta_t = R_t$, che è lineare, quindi $d(\theta_{-t}) = R_{-t}$. Il vettore dell'@eq:vff-lie-derivative è
$$ R_{-t} \big( \mathbf{e}_1 \times R_t p \big) = R_{-t}\mathbf{e}_1 \times R_{-t} R_t p = (R_{-t}\mathbf{e}_1) \times p . $$
Poiché $R_{-t}\mathbf{e}_1 = (\cos t, -\sin t, 0)$, la sua derivata in $t = 0$ è $-\mathbf{e}_2$ e la derivata del vettore è $-\mathbf{e}_2 \times p = -L_y(p)$. L'@eq:vff-rotation-brackets dà $[L_z, L_x] = -L_y$, lo stesso campo.
:::

::: solution exr:vff-commuting-local
L'idea: dimostrare che $d\theta_t$ trasporta $Y$ in $Y$ vicino a $p$, così $\theta_t$ trasporta le curve $\psi$ in curve $\psi$, e poi scegliere $U$ ed $\varepsilon$ in modo che tutte le applicazioni siano definite.

Sostituisci $M$ con l'insieme aperto $W$, dove $[X, Y] = 0$. I flussi delle restrizioni a $W$ coincidono con $\theta$ e $\psi$ fintanto che le curve restano in $W$. Per il @lem:vff-uniform-time applicato a un intorno compatto, e per l'apertura dei domini del flusso nel @thm:vff-fundamental-flows, esistono un $\varepsilon > 0$ e insiemi aperti $U \subseteq U' \subseteq W$ con $p \in U$ e tre proprietà. Prima, $\psi_s(U) \subseteq U'$ per $|s| < \varepsilon$. Seconda, $\theta_t(q)$ è definito per $q \in U'$ e $|t| < \varepsilon$. Terza, $\psi_s(\theta_t(q))$ è definito per $q \in U$ e $|s|, |t| < \varepsilon$.

Passo 1. Per $q \in U'$ e $|t| < \varepsilon$, $d(\theta_t)_q(Y_q) = Y_{\theta_t(q)}$. Poni $V(r) = d(\theta_{-r})_{\theta_r(q)}\big( Y_{\theta_r(q)} \big)$ per $r$ compreso tra $0$ e $t$. Il calcolo nella dimostrazione del @thm:vff-commuting-flows usa solo la curva $r \mapsto \theta_r(q)$ e dà $V' = 0$. Quindi $V(t) = V(0) = Y_q$ e applicando $d\theta_t$ a questa ottieni la tesi.

Passo 2. Fissa $q \in U$ e $|t| < \varepsilon$, e poni $\sigma(s) = \theta_t(\psi_s(q))$ per $|s| < \varepsilon$. Per il Passo 1 nel punto $\psi_s(q) \in U'$, $\sigma'(s) = d\theta_t\big( Y_{\psi_s(q)} \big) = Y_{\sigma(s)}$. Quindi $\sigma$ è una curva integrale di $Y$ che parte da $\theta_t(q)$. Per l'unicità del @thm:vff-integral-curves, $\sigma(s) = \psi_s(\theta_t(q))$.
:::

::: solution exr:vff-two-parameter
Per il @thm:vff-fundamental-flows, $\hat{c}$ è liscia in un intorno di $(0, 0)$, quindi il teorema di Taylor dà
$$ \hat{c}(s, t) = \hat{p} + \sum_{1 \le k + l \le 2} \frac{s^k t^l}{k! \, l!} \, \partial_s^k \partial_t^l \hat{c}(0, 0) + O\big( (|s| + |t|)^3 \big) . $$
Poiché $c(s, 0) = \psi_{-s}\psi_s(p) = p$ per ogni $s$, ogni derivata $\partial_s^k \hat{c}(0, 0)$ è $0$; e poiché $c(0, t) = \theta_{-t}\theta_t(p) = p$, lo è anche ogni $\partial_t^l \hat{c}(0, 0)$. Resta solo il termine $st \, \partial_s \partial_t \hat{c}(0, 0)$. Poni $s = t$: allora $\hat{c}(t, t) = \hat{p} + t^2 \, \partial_s \partial_t \hat{c}(0, 0) + O(t^3)$. Per l'@eq:vff-gap il coefficiente di $t^2$ è $[X, Y]^\wedge(\hat{p})$, quindi $\partial_s \partial_t \hat{c}(0, 0) = [X, Y]^\wedge(\hat{p})$.
:::

::: solution exr:vff-linear-part
1. Nelle due carte il vettore $X_q$ ha componenti $\hat{X}(\mathbf{x})$ e $\tilde{X}(\tau(\mathbf{x}))$, dove $\mathbf{x}$ è la coordinata di $q$ nella prima carta. Per la formula di cambio di base del Capitolo 2, le componenti si trasformano con la matrice jacobiana $D\tau(\mathbf{x})$.
2. Deriva la parte 1 in $\hat{p}$ con la regola del prodotto:
$$ D\tilde{X}(\tau(\hat{p})) \, D\tau(\hat{p}) = D^2\tau(\hat{p})\big( \hat{X}(\hat{p}), \cdot \big) + D\tau(\hat{p}) \, D\hat{X}(\hat{p}) . $$
Il primo termine contiene $\hat{X}(\hat{p}) = \mathbf{0}$, quindi si annulla, e moltiplicando a destra per $D\tau(\hat{p})^{-1}$ ottieni la formula. Quando $X_p \ne 0$ le derivate seconde di $\tau$ restano nella formula.
3. Qui $\tau(x) = e^x$ e $\tilde{X}(e^x) = e^x$, quindi $\tilde{X}(y) = y$ e $X = y \, d/dy$. Allora $D\hat{X} = 0$ in ogni punto, ma $D\tilde{X} = 1$. La formula della parte 2 darebbe $0$, quindi non vale, come deve essere dato che $X$ non ha zeri.
:::

::: solution exr:vff-lie
Lie scrive una trasformazione infinitesimale come operatore del primo ordine $Xf = \xi_1(x) \, \partial f/\partial x_1 + \dots + \xi_n(x) \, \partial f/\partial x_n$ [@lie1888]. Nelle nostre parole è un campo vettoriale $X$, con componenti $\xi_i$, che agisce sulla funzione $f$ come nella @prop:vff-derivation. Un gruppo a un parametro di trasformazioni si ottiene integrando il sistema $dx_i/dt = \xi_i(x)$, ed è il flusso di $X$, come nella @prop:vff-one-parameter. Viceversa la derivata del gruppo in $t = 0$ restituisce $Xf$. Per due operatori di questo tipo forma $X(Yf) - Y(Xf)$, che scrive con parentesi. Le derivate seconde di $f$ si cancellano, come nella @def:vff-lie-bracket, quindi il risultato è di nuovo un operatore del primo ordine. La sua condizione principale afferma che $r$ trasformazioni infinitesimali indipendenti $X_1 f, \dots, X_r f$ generano un gruppo a $r$ parametri esattamente quando ogni parentesi di due di esse è una combinazione $\sum_s c_{iks} X_s f$ con coefficienti costanti. Le costanti $c_{iks}$ sono le costanti di struttura dell'algebra di Lie, e i campi di rotazione della @prop:vff-rotation-brackets sono l'esempio con $r = 3$.
:::

::: solution exr:vff-jacobi
Jacobi vuole integrare un'equazione alle derivate parziali del primo ordine, e un sistema di queste equazioni, trovando abbastanza funzioni che siano costanti lungo le soluzioni [@jacobi1862]. Per due operatori lineari del primo ordine $A(f) = \sum_i a_i \, \partial f/\partial x_i$ e $B(f) = \sum_i b_i \, \partial f/\partial x_i$ forma $A(B(f)) - B(A(f))$. Ogni termine $a_i b_j \, \partial^2 f/\partial x_i \partial x_j$ compare in tutti e due e si cancella, perché le derivate parziali miste sono uguali, quindi la combinazione è di nuovo un operatore lineare del primo ordine. Questa è l'@eq:vff-bracket-coordinates. Poi passa alla parentesi di Poisson $(f, g)$ di due funzioni delle variabili $x_i$ e $p_i$. Nella Sezione 26 dimostra che la somma delle tre parentesi della forma $((f, g), h)$, prese in ordine ciclico, è $0$. Questa è l'@eq:vff-jacobi per gli operatori $f \mapsto (g, f)$ definiti dalle funzioni $g$. Mostra che la parentesi di due integrali primi è di nuovo un integrale primo.
:::

::: solution exr:vff-compute
1. Il test `TestOrder` esegue questa verifica. Gli errori sono circa $2.666 \times 10^{-5}$, $1.667 \times 10^{-6}$ e $1.042 \times 10^{-7}$ per $n = 10$, $20$ e $40$. Ogni raddoppio divide l'errore per $16.00 = 2^4$. Quindi l'errore del metodo è $O(h^4)$ nel passo $h = t/n$ e il metodo ha ordine $4$.
2. I valori di $\lVert \text{scarto} \rVert / t^2$ sono circa $0.6712$, $0.6292$, $0.6067$, $0.5950$, $0.5891$ e $0.5861$. Tendono a $\lVert L_z(\mathbf{q}) \rVert = \sqrt{0.34} \approx 0.583095$, poiché $[L_x, L_y] = -L_z$ per l'@eq:vff-rotation-brackets. Le differenze rispetto a questo numero sono circa $0.088$, $0.046$, $0.024$, $0.012$, $0.006$ e $0.003$, quindi si dimezzano con $t$, il che corrisponde all'$O(t^3)$ dell'@eq:vff-gap dopo la divisione per $t^2$. Lo scarto diviso per $t^2$ tende al vettore $-L_z(\mathbf{q}) = (y, -x, 0) = (-0.5, -0.3, 0)$; per $t = 0.00625$ si ha $(-0.5022, -0.3022, -0.0006)$.
:::

::: solution exr:vff-lean
Il lemma `VectorField.lieBracket_swap` di Mathlib è questo enunciato per ogni spazio normato.

```lean
example (V W : ℝ × ℝ → ℝ × ℝ) (x : ℝ × ℝ) :
    VectorField.lieBracket ℝ V W x = - VectorField.lieBracket ℝ W V x :=
  VectorField.lieBracket_swap
```

La sua dimostrazione sviluppa la definizione: i due membri sono $DW \, V - DV \, W$ e $-(DV \, W - DW \, V)$, che sono uguali. La parentesi di campi su una varietà è `VectorField.mlieBracket`, definito con carte, e `VectorField.mlieBracket_swap` è la stessa regola lì.
:::
