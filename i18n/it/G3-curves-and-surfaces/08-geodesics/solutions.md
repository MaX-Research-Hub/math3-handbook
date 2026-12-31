---
title: Soluzioni
source: content/G3-curves-and-surfaces/08-geodesics/solutions.md
source_hash: "8ec3a4fd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:geo-covariant
1. La normale del piano è $(0, 0, 1)$ in tutti i punti. Il campo $\mathbf{w}$ sta nel piano $xy$, quindi ci sta anche $\mathbf{w}'$ e la sua parte normale è nulla. Quindi $D\mathbf{w}/dt = \mathbf{w}'$.
2. Il campo $\mathbf{x}_v$ ha $a = 0$ e $b = 1$. Sull'equatore $v_0 = 0$, il sistema dell'@ex:geo-transport-latitude dà $a' = \tan 0 = 0$ e $b' = 0$, quindi $\mathbf{x}_v$ è parallelo. Su $v = \pi/4$ otteniamo $a' = \tan(\pi/4) = 1 \ne 0$, quindi lì $\mathbf{x}_v$ non è parallelo.
3. Il vettore ruota di $-2\pi\sin v_0$. Diventa l'opposto di sé quando $2\pi\sin v_0 = \pi$, cioè alla latitudine $v_0 = \pi/6$.
:::

::: answer chk:geo-geodesic-curvature
1. L'accelerazione della circonferenza sta nel piano, quindi $k_n = 0$. Allora $\kappa_g = \pm 1/r$, con $+1/r$ quando la circonferenza è percorsa in senso antiorario, vista da $(0, 0, 1)$, poiché $\mathbf{N} \times \mathbf{T}$ punta allora verso il centro.
2. Ogni curva sulla sfera unitaria ha $\lvert k_n \rvert = 1$. Per l'@eq:geo-split, $\kappa_g^2 = \kappa^2 - k_n^2 = 4 - 1 = 3$, quindi $\lvert \kappa_g \rvert = \sqrt{3}$.
3. Qui $u = r$, $v = \theta$, $E = 1$ e $G = r^2$, e la normale della carta è $(0, 0, 1)$. I raggi sono le $u$-linee, e $E_v = 0$ dà $\kappa_g = 0$. Le circonferenze sono le $v$-linee, e $\kappa_g = 2r/(2r^2) = 1/r$.
:::

::: answer chk:geo-geodesics
1. No. La sua velocità $2t$ non è costante, quindi non è una geodetica per la @prop:geo-constant-speed. La sua traccia è l'equatore, che è la traccia della geodetica $(\cos t, \sin t, 0)$.
2. Con $\Gamma^1_{22} = -r$ e $\Gamma^2_{12} = 1/r$ le equazioni sono $r'' - r\theta'^2 = 0$ e $\theta'' + 2r'\theta'/r = 0$. Per $r = \sqrt{1 + t^2}$ vale $r' = t/r$ e $r'' = (r^2 - t^2)/r^3 = 1/r^3$. Vale anche $\theta' = -1/(1 + t^2) = -1/r^2$, quindi $r\theta'^2 = 1/r^3 = r''$.
3. Tutte. La circonferenza $(\cos t, \sin t, c)$ ha accelerazione $-(\cos t, \sin t, 0)$, che è normale al cilindro, e la sua velocità è $1$.
:::

::: answer chk:geo-clairaut
1. Qui $r = \cos v$. La latitudine è massima dove $\theta = 0$, quindi $\cos v = 1/2$ e $v = \pi/3$. La geodetica è una circonferenza massima il cui piano forma l'angolo $\pi/3$ con il piano dell'equatore.
2. Sul cilindro $r = 1$ in tutti i punti, quindi $\cos\theta$ è costante. Una geodetica incontra tutti i paralleli con lo stesso angolo, quindi è una circonferenza, una retta o un'elica.
3. All'inizio $r = A + R = 2.8$, quindi $c = 2.8\cos\theta$. La geodetica resta dove $r \ge \lvert c \rvert$, e l'equatore interno ha $r = A - R = 1.2$. Raggiunge l'equatore interno esattamente quando $\lvert \cos\theta \rvert < 1.2/2.8 = 3/7$. Per $\lvert \cos\theta \rvert = 3/7$ sarebbe tangente all'equatore interno, che è una geodetica, quindi per unicità si avvicina sempre di più all'equatore interno senza raggiungerlo.
:::

::: answer chk:geo-exponential
1. Le geodetiche del piano sono le rette $\mathbf{p} + t\mathbf{w}$, quindi $\exp_{\mathbf{p}}(\mathbf{w}) = \mathbf{p} + \mathbf{w}$ su tutto $T_{\mathbf{p}}S$. Le coordinate polari geodetiche sono le coordinate polari rispetto a $\mathbf{p}$, con $G = \rho^2$.
2. Per l'@eq:geo-exp-sphere, $\exp_{\mathbf{p}}(\pi/2, 0, 0) = \cos(\pi/2)\,\mathbf{p} + \sin(\pi/2)\,(1, 0, 0) = (1, 0, 0)$, e $\exp_{\mathbf{p}}(2\pi, 0, 0) = \mathbf{p}$.
3. Due. Una geodetica da $\mathbf{p}$ è un'elica, una circonferenza o una retta. Per terminare alla stessa altezza deve essere la circonferenza, e si può percorrere in due versi.
:::

::: answer chk:geo-shortest
1. $d(\mathbf{p}, -\mathbf{p}) = \pi$. Ogni semicirconferenza massima da $\mathbf{p}$ a $-\mathbf{p}$ è una curva più breve, quindi ce ne sono infinite, una per ogni versore di $T_{\mathbf{p}}S$.
2. La lunghezza è $1 + 2 = 3$. L'energia è $\frac12(1 + 4) = 5/2$. Allora $L^2 = 9 < 2 \cdot 2 \cdot 5/2 = 10$, poiché la velocità non è costante.
3. Se gli estremi possono muoversi, la lunghezza varia anche con gli estremi, pure lungo una geodetica. Nella dimostrazione, l'integrazione per parti produce termini $\langle \mathbf{W}, \boldsymbol{\alpha}' \rangle$ in $a$ e in $b$, che si annullano solo quando $\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$. Per esempio, un segmento del piano aumenta di lunghezza al primo ordine quando si sposta un estremo nella direzione del segmento.
:::

::: answer chk:geo-polar-curvature
1. $g_{\rho\rho} = -\sin\rho$ e $K = 1$, quindi $g_{\rho\rho} + Kg = 0$. Vale anche $g(0) = 0$ e $g_\rho(0) = 1$.
2. Qui $2\pi r = 0.628319$. Per l'@eq:geo-circumference, $K(\mathbf{p}) \approx \frac{3}{\pi} \cdot \frac{0.628319 - 0.6280}{0.001} \approx 0.30$.
3. Qui $g = \rho + \rho^2$, quindi $g_{\rho\rho} = 2$. In coordinate polari geodetiche $g_{\rho\rho}(0, \theta) = 0$ per l'@eq:geo-g-taylor. In un altro modo: l'@eq:geo-jacobi darebbe $K = -2/(\rho + \rho^2)$, che non è limitato intorno a $\mathbf{p}$.
:::

::: answer chk:geo-numeric
1. Un passo richiede quattro valori di $\mathbf{f}$, quindi quattro valutazioni dei simboli. Un'iterazione dell'@alg:geo-shooting integra cinque geodetiche, in $\mathbf{w}$ e in $\mathbf{w} \pm \delta\mathbf{e}_j$, quindi richiede $20n$ valutazioni.
2. Una geodetica ha velocità costante per la @prop:geo-constant-speed. La soluzione esatta non è nota, ma se la velocità cambia lungo la curva calcolata, vediamo l'errore dell'integrazione. Anche con un simbolo sbagliato di solito la velocità non resta costante.
3. Allora $\mathbf{F}(\mathbf{0}) = \mathbf{0}$, quindi il metodo si ferma subito con $\mathbf{w} = \mathbf{0}$ e l'errore $0$. La geodetica è la curva costante in $\mathbf{p}$.
:::

## Esercizi

::: solution exr:geo-sphere-equations
1. I simboli che non sono nulli sono $\Gamma^1_{12} = -\tan v$ e $\Gamma^2_{11} = \sin v\cos v$. Quindi l'@eq:geo-equations è $u'' - 2\tan v\,u'v' = 0$ e $v'' + \sin v\cos v\,u'^2 = 0$.
2. In $(t, 0)$, $u'' = v'' = 0$ e $\sin 0 = 0$. In $(u_0, t)$, $u' = 0$ e $v'' = 0$. Tutte e due le equazioni sono soddisfatte.
3. $(u'\cos^2 v)' = \cos^2 v\,u'' - 2\sin v\cos v\,u'v' = \cos^2 v\,(u'' - 2\tan v\,u'v')$. Quindi la prima equazione dice che $u'\cos^2 v = \varphi^2 u'$ è costante. Questa è la relazione di Clairaut dell'@eq:geo-clairaut-integral per $\varphi = \cos v$.
:::

::: solution exr:geo-torus-kg
1. Sia $\varphi = A + R\cos v$. Allora $E = \varphi^2$, $G = R^2$ e $E_v = -2R\varphi\sin v$. Per l'@eq:geo-kg-lines, $\kappa_g = 2R\varphi\sin v_0/(2\varphi^2R) = \sin v_0/(A + R\cos v_0)$.
2. I paralleli con $\sin v_0 = 0$: l'equatore esterno $v_0 = 0$ e l'equatore interno $v_0 = \pi$.
3. $\kappa = 1/(A + R\cos v_0)$, quindi $k_n^2 = \kappa^2 - \kappa_g^2 = \cos^2 v_0/(A + R\cos v_0)^2$. Quindi $\lvert k_n \rvert = \lvert \cos v_0 \rvert/(A + R\cos v_0)$. I paralleli sono linee di curvatura del toro, e questo è il valore assoluto della curvatura principale nella direzione dei paralleli.
:::

::: solution exr:geo-cylinder-transport
1. $E = G = 1$ e $F = 0$ sono costanti, quindi tutti i simboli sono nulli per la @prop:egr-christoffel-formulas. Il risultato concorda con le derivate: $\mathbf{x}_{uu} = -(\cos u, \sin u, 0)$ è normale e $\mathbf{x}_{uz} = \mathbf{x}_{zz} = \mathbf{0}$.
2. Con i simboli nulli, l'@eq:geo-transport-system dice $a' = b' = 0$. Quindi un campo è parallelo esattamente quando le sue componenti sono costanti. Intorno alla circonferenza la base $\mathbf{x}_u$, $\mathbf{x}_z$ torna uguale a quella iniziale, quindi ogni vettore torna se stesso.
3. L'elica è $\mathbf{x}(t, t)$, con tangente $\mathbf{x}_u + \mathbf{x}_z$, cioè $a = b = 1$. Il campo $\mathbf{x}_z$ ha $a = 0$ e $b = 1$. Tutti e due hanno componenti costanti, quindi tutti e due sono paralleli. Il primo fatto dice di nuovo che l'elica è una geodetica.
:::

::: solution exr:geo-helix
1. Una geodetica $(\cos(u_0 + at), \sin(u_0 + at), z_0 + bt)$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$ ha $z_0 = 0$ e $u_0 \in 2\pi\mathbb{Z}$, e possiamo prendere $u_0 = 0$. Allora $\boldsymbol{\gamma}(1) = \mathbf{q}$ dà $b = h$ e $a = 2\pi k$ con $k \in \mathbb{Z}$. La velocità è $\sqrt{a^2 + b^2}$, quindi $L(\boldsymbol{\gamma}_k) = \sqrt{4\pi^2k^2 + h^2}$.
2. Sia $\boldsymbol{\alpha} = (\cos u, \sin u, z)$ con $u$ continua e liscia a tratti. La sua velocità è $\sqrt{u'^2 + z'^2} \ge \lvert z' \rvert$, quindi $L(\boldsymbol{\alpha}) \ge \int \lvert z' \rvert \ge z(b) - z(a) = h$. Poiché $L(\boldsymbol{\gamma}_0) = h$, il segmento $\boldsymbol{\gamma}_0$ è una curva più breve, e le altre geodetiche sono più lunghe. Quindi solo $\boldsymbol{\gamma}_0$ è una curva più breve.
3. Ora $a = (2k + 1)\pi$, e le lunghezze sono $\sqrt{(2k + 1)^2\pi^2 + h^2}$. La minima è $\sqrt{\pi^2 + h^2}$, per $k = 0$ e $k = -1$. Per una curva $\boldsymbol{\alpha}$ da $\mathbf{p}$ a $\mathbf{q}'$ la curva piana $(u, z)$ va da $(0, 0)$ a $((2m + 1)\pi, h)$ per qualche $m \in \mathbb{Z}$. Ha la stessa lunghezza di $\boldsymbol{\alpha}$, quindi $L(\boldsymbol{\alpha}) \ge \sqrt{(2m + 1)^2\pi^2 + h^2} \ge \sqrt{\pi^2 + h^2}$. L'uguaglianza richiede un segmento con $m \in \{0, -1\}$, quindi esistono esattamente due curve più brevi, i mezzi giri delle due eliche.
:::

::: solution exr:geo-holonomy
1. Sia $\boldsymbol{\gamma}$ una geodetica e $\mathbf{w}$ un campo parallelo lungo $\boldsymbol{\gamma}$. Sia $\boldsymbol{\gamma}'$ sia $\mathbf{w}$ sono paralleli, quindi $\langle \mathbf{w}, \boldsymbol{\gamma}' \rangle$, $\lVert \mathbf{w} \rVert$ e $\lVert \boldsymbol{\gamma}' \rVert$ sono costanti per il @thm:geo-transport-isometry. Quindi l'angolo tra loro è costante.
2. Sul primo arco $(\sin t, 0, \cos t)$, il vettore $(1, 0, 0)$ è la tangente in $\mathbf{n}$, quindi resta il versore tangente e arriva in $\mathbf{a}$ come $(0, 0, -1)$. Il secondo arco $(\cos t, \sin t, 0)$ ha tangente $(0, 1, 0)$ in $\mathbf{a}$, e $(0, 0, -1)$ le è ortogonale. Per la parte 1 il campo resta un versore ortogonale alla tangente e, per continuità, resta $(0, 0, -1)$, che è tangente alla sfera lungo l'equatore. Sul terzo arco $(0, \cos t, \sin t)$ il vettore $(0, 0, -1)$ è l'opposto della tangente in $\mathbf{b}$. Quindi resta l'opposto della tangente, e in $\mathbf{n}$ è $-(0, -1, 0) = (0, 1, 0)$.
3. È ruotato di $\pi/2$. Il triangolo è un ottavo della sfera, quindi anche la sua area è $4\pi/8 = \pi/2$. Il Capitolo 9 mostra che non è un caso.
:::

::: solution exr:geo-cone-clairaut
1. Qui $\varphi = v\sin\alpha$ e $G = 1$, quindi l'@eq:geo-clairaut-integral diventa $v\sin\alpha\cos\theta = v^2\sin^2\alpha\,u' = c$. Se $c = 0$, allora $u' = 0$ a ogni istante, e la geodetica è una generatrice. Per la parte 1 dell'@exr:geo-clairaut-region, oppure poiché $\lvert \cos\theta \rvert \le 1$, otteniamo $v\sin\alpha \ge \lvert c \rvert$.
2. $E\,du^2 = v^2\sin^2\alpha\,du^2 = v^2\,d\psi^2$, e $G = 1$. Quindi l'applicazione $(v, \psi) \mapsto (v\cos\psi, v\sin\psi)$ è un'isometria locale da questa superficie astratta al piano privato dell'origine. Per la @prop:geo-isometry trasforma geodetiche in geodetiche, che sono rette. Una geodetica che non è una generatrice va in una retta che non passa per l'origine. In coordinate polari una retta di questo tipo è $v\cos(\psi - \psi_0) = d$, dove $d > 0$ è la sua distanza dall'origine, e lungo essa $\psi - \psi_0$ percorre $(-\pi/2, \pi/2)$.
3. Due istanti della geodetica danno lo stesso punto del cono quando hanno lo stesso $v$ e i loro valori di $u$ differiscono di $2\pi k$ con $k \ne 0$. Lo stesso $v$ significa $\psi = \psi_0 \pm \delta$, quindi i valori di $u$ differiscono di $2\delta/\sin\alpha$. Quindi la geodetica incontra se stessa quando $\delta = \pi k\sin\alpha < \pi/2$ per un intero $k \ge 1$, cioè quando $k < 1/(2\sin\alpha)$. Un $k$ di questo tipo esiste se e solo se $\sin\alpha < 1/2$. La geodetica incontra se stessa una volta per ognuno di questi $k$, quindi tante volte quanti sono gli interi $k$ con $1 \le k < 1/(2\sin\alpha)$.
:::

::: solution exr:geo-energy-length
1. Per la disuguaglianza di Cauchy-Schwarz applicata alle funzioni $\lVert \boldsymbol{\alpha}' \rVert$ e $1$, vale $L^2 = \big( \int_a^b \lVert \boldsymbol{\alpha}' \rVert \cdot 1\,dt \big)^2 \le (b - a)\int_a^b \lVert \boldsymbol{\alpha}' \rVert^2\,dt = 2(b - a)\,\mathcal{E}$. L'uguaglianza vale se e solo se $\lVert \boldsymbol{\alpha}' \rVert$ è costante, tranne che in un numero finito di punti angolosi.
2. Sia $\tilde{\boldsymbol{\alpha}}$ la parametrizzazione di $\boldsymbol{\alpha}$ su $[a, b]$ a velocità costante. Ha la stessa lunghezza, quindi $\mathcal{E}(\tilde{\boldsymbol{\alpha}}) = L^2/(2(b - a)) \le \mathcal{E}(\boldsymbol{\alpha})$. Poiché $\boldsymbol{\alpha}$ ha l'energia minima, vale l'uguaglianza e per la parte 1 la curva $\boldsymbol{\alpha}$ ha velocità costante. Per ogni curva $\boldsymbol{\beta}$ da $\mathbf{p}$ a $\mathbf{q}$ con tratti regolari, $L(\boldsymbol{\alpha})^2 = 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha}) \le 2(b - a)\,\mathcal{E}(\tilde{\boldsymbol{\beta}}) = L(\boldsymbol{\beta})^2$.
3. Per ogni curva $\boldsymbol{\beta}$ della parte 2, $\mathcal{E}(\boldsymbol{\alpha}) = L(\boldsymbol{\alpha})^2/(2(b - a)) \le L(\boldsymbol{\beta})^2/(2(b - a)) \le \mathcal{E}(\boldsymbol{\beta})$, usando due volte la parte 1.
:::

::: solution exr:geo-half-plane
1. I simboli sono $\Gamma^2_{11} = 1/v$, $\Gamma^1_{12} = -1/v$ e $\Gamma^2_{22} = -1/v$, e gli altri tre sono nulli. Quindi le equazioni sono $u'' - 2u'v'/v = 0$ e $v'' + (u'^2 - v'^2)/v = 0$. Per $(u_0, e^t)$, $u' = 0$ e $v'' = e^t = v'^2/v$. La sua velocità è $\sqrt{v'^2/v^2} = 1$.
2. $(u'/v^2)' = (u''v - 2u'v')/v^3 = (u'' - 2u'v'/v)/v^2 = 0$.
3. Sia $s = 1/\cosh t$. Allora $u' = Rs^2$, $v = Rs$ e $v' = -Rs\tanh t$. Poiché $s^2 + \tanh^2 t = 1$, la velocità è $\sqrt{u'^2 + v'^2}/v = Rs\sqrt{s^2 + \tanh^2 t}/(Rs) = 1$. Anche $u'/v^2 = 1/R$ è costante, e $u'' = -2Rs^2\tanh t = 2u'v'/v$. Per la seconda equazione, $v'' = Rs(\tanh^2 t - s^2)$, $u'^2/v = Rs^3$ e $v'^2/v = Rs\tanh^2 t$, e la somma è nulla. La traccia soddisfa $(u - a)^2 + v^2 = R^2(\tanh^2 t + s^2) = R^2$. Per ogni punto $(u_0, v_0)$ e ogni direzione passa una di queste curve. Una direzione verticale dà la semiretta, e qualsiasi altra direzione dà la semicirconferenza con centro nel punto in cui la perpendicolare alla direzione incontra l'asse $u$. Per l'unicità del @thm:geo-existence ogni geodetica percorre una di queste curve.
:::

::: solution exr:geo-area-proof
1. La carta polare $\mathbf{x}(\rho, \theta)$ su $(0, r) \times (\theta_0, \theta_0 + 2\pi)$ copre il disco privato di $\mathbf{p}$ e di una geodetica radiale. Il suo elemento di area è $\sqrt{EG - F^2} = \sqrt{G} = g$. Il raggio e il punto sono l'immagine di un segmento con un'applicazione liscia, quindi hanno area nulla, e $A(r) = \int_0^{2\pi}\!\int_0^r g\,d\rho\,d\theta$.
2. Per l'@eq:geo-g-taylor, $\int_0^r g\,d\rho = r^2/2 - K(\mathbf{p})r^4/24 + O(r^5)$, uniformemente in $\theta$. Integrando rispetto a $\theta$ otteniamo $A(r) = \pi r^2 - \frac{\pi}{12}K(\mathbf{p})r^4 + O(r^5)$. Vale anche $A'(r) = \int_0^{2\pi} g(r, \theta)\,d\theta = C(r)$, poiché $g = \lVert \mathbf{x}_\theta \rVert$. La derivata della formula è $2\pi r - \frac{\pi}{3}K(\mathbf{p})r^3$, come nell'@eq:geo-circumference.
3. $2\pi(1 - \cos r) = 2\pi(r^2/2 - r^4/24 + \dots) = \pi r^2 - \pi r^4/12 + \dots$, che è la formula con $K = 1$.
:::

::: solution exr:geo-clairaut-region
1. Per l'@eq:geo-clairaut-angle, $\lvert c \rvert = \varphi\lvert \cos\theta \rvert \le \varphi$. L'uguaglianza vale esattamente quando $\cos\theta = \pm 1$, cioè quando $\boldsymbol{\gamma}'$ è parallelo a $\mathbf{x}_u$.
2. Qui $\varphi = \cosh v$ e $G = \sinh^2 v + 1 = \cosh^2 v$. La velocità unitaria dà $\varphi^2u'^2 + Gv'^2 = 1$, e $\varphi^2u'^2 = c^2/\varphi^2$. Quindi $Gv'^2 = 1 - c^2/\cosh^2 v \ge 1 - c^2 > 0$ per $\lvert c \rvert < 1$. Allora $v'$ non si annulla mai e $v$ è monotona, diciamo crescente. Il catenoide è chiuso in $\mathbb{R}^3$, quindi la geodetica è definita per ogni $t$. Se $v(t)$ avesse un limite finito $v_\infty$ per $t \to \infty$, allora $v'^2 \ge (1 - c^2)/\cosh^2 v_\infty$ per $t$ grande, e $v$ crescerebbe senza limite. Quindi $v \to \infty$ e nello stesso modo $v \to -\infty$ per $t \to -\infty$.
3. Per $\lvert c \rvert > 1$, la parte 1 dà $\cosh v \ge \lvert c \rvert > 1$, quindi $v$ non si annulla mai. Diciamo $v \ge v_1 > 0$, con $\cosh v_1 = \lvert c \rvert$. Per l'@eq:geo-equations e l'@eq:geo-revolution-symbols, $v'' = (\varphi\varphi'/G)\,u'^2 - (G'/2G)\,v'^2$. Dove $v' = 0$, questa espressione vale $\varphi\varphi'u'^2/G > 0$, quindi ogni zero di $v'$ è un minimo stretto di $v$. Tra due minimi stretti ci sarebbe un massimo, quindi $v'$ ha al più uno zero. Se $v'$ non avesse zeri, diciamo $v' < 0$, allora $v$ tenderebbe a un limite $v_\infty \ge v_1$ per $t \to \infty$. Per $v_\infty > v_1$ la relazione della parte 2 tiene $v'^2$ lontano da $0$. Per $v_\infty = v_1$ avremmo $v' \to 0$ e $v'' \ge \delta > 0$ per $t$ grande. Tutti e due i casi sono impossibili. Quindi $v'$ cambia segno esattamente una volta: la geodetica arriva da lontano, gira al parallelo $v = v_1$ e torna indietro. Per $\lvert c \rvert = 1$, una geodetica che tocca il collo gli è tangente, quindi coincide con il collo, che è una geodetica. Ogni altra geodetica con $\lvert c \rvert = 1$ ha $v' \ne 0$ e, come nella parte 2, a un estremo si avvicina sempre di più al collo girandogli attorno.
:::

::: solution exr:geo-sphere-shortest
1. Il vettore $\mathbf{e} = (\boldsymbol{\alpha} - \cos\psi\,\mathbf{p})/\sin\psi$ è liscio su ogni tratto. Allora $\boldsymbol{\alpha}' = \psi'(-\sin\psi\,\mathbf{p} + \cos\psi\,\mathbf{e}) + \sin\psi\,\mathbf{e}'$. Da $\langle \mathbf{e}, \mathbf{e} \rangle = 1$ e $\langle \mathbf{e}, \mathbf{p} \rangle = 0$ si ricava $\langle \mathbf{e}', \mathbf{e} \rangle = \langle \mathbf{e}', \mathbf{p} \rangle = 0$. Quindi $\mathbf{e}'$ è ortogonale al versore $-\sin\psi\,\mathbf{p} + \cos\psi\,\mathbf{e}$, e otteniamo la formula.
2. Sia $t_0$ l'ultimo istante con $\psi = 0$. Se $\psi = \pi$ in un istante successivo a $t_0$, sia $t_1$ il primo. Tra i due $0 < \psi < \pi$, e la parte 1 dà $L(\boldsymbol{\alpha}) \ge \int_{t_0}^{t_1} \lvert \psi' \rvert\,dt \ge \pi > r$. Altrimenti $0 < \psi < \pi$ su $(t_0, b]$, e $L(\boldsymbol{\alpha}) \ge \int_{t_0}^b \psi'\,dt = \psi(b) - \psi(t_0) = r$.
3. Se $L(\boldsymbol{\alpha}) = r$, vale il secondo caso della parte 2, $\boldsymbol{\alpha} = \mathbf{p}$ su $[a, t_0]$, e su $(t_0, b]$ vale $\mathbf{e}' = \mathbf{0}$ e $\psi' \ge 0$. Quindi $\mathbf{e}$ è costante, e $\boldsymbol{\alpha} = \cos\psi\,\mathbf{p} + \sin\psi\,\mathbf{e}$ percorre la circonferenza massima per $\mathbf{p}$ e $\mathbf{e}$ con $\psi$ crescente da $0$ a $r$. È l'arco minore fino a $\mathbf{q}$. Per $r = \pi$ la stessa dimostrazione dà $L \ge \pi$, ma il vettore $\mathbf{e}$ non è determinato da $\mathbf{q} = -\mathbf{p}$, e ogni semicirconferenza massima è una curva più breve.
:::

::: solution exr:geo-clairaut1733
1. Il piano osculatore è generato da $\mathbf{T}$ e $\mathbf{n}$. Se contiene $\mathbf{N}$, che è ortogonale a $\mathbf{T}$, allora $\mathbf{n} = \pm\mathbf{N}$. Quindi $\kappa\mathbf{n}$ è normale, e l'@eq:geo-split dà $\kappa_g = 0$. Con velocità unitaria la curva è una geodetica per la @prop:geo-constant-speed.
2. La direzione $\mathbf{x}_v$ del meridiano è ortogonale a $\mathbf{x}_u$. Quindi per $0 \le \theta \le \pi/2$ l'angolo con il meridiano è $\psi = \pi/2 - \theta$, e $r\cos\theta = r\sin\psi$.
3. Qui $r = \varphi(v) = a\cos v$ e $G = a^2\sin^2 v + b^2\cos^2 v$, quindi $b^2 \le G \le a^2$. All'inizio $\theta = 0$, quindi $c = a\cos v_0$. Per la parte 1 dell'@exr:geo-clairaut-region, $a\cos v \ge a\cos v_0$, cioè $\lvert v \rvert \le v_0$. I simboli non dipendono da $u$, e $\lvert u' \rvert = c/r^2 \le 1/(a\cos v_0)$ e $v'^2 \le 1/b^2$, quindi lo stato $(v, u', v')$ resta in un insieme compatto. Un numero finito di intorni $V$ del @thm:geo-existence copre la zona $\lvert v \rvert \le v_0$. Quindi per la parte 3 di quel teorema la geodetica si prolunga per un tempo fisso da ognuno dei suoi punti, ed è definita per ogni $t$. Per l'@eq:geo-turning, $v''(0) = c^2\varphi'(v_0)/(\varphi^3 G) < 0$, poiché $\varphi'(v_0) = -a\sin v_0 < 0$. Quindi esiste un $t_1 > 0$ con $v' < 0$ su $(0, t_1]$ e $v_1 = v(t_1) < v_0$. La relazione sulla velocità $Gv'^2 = 1 - c^2/r^2 = 1 - \cos^2 v_0/\cos^2 v$ mostra che $v' \ne 0$ finché $\lvert v \rvert < v_0$, quindi $v' < 0$ dopo $t_1$ finché $v > -v_0$. Nell'intervallo $\lvert v \rvert \le v_1$, strettamente dentro $\lvert v \rvert < v_0$, dà $v'^2 \ge m^2/a^2$ con $m^2 = 1 - \cos^2 v_0/\cos^2 v_1 > 0$. Quindi $v$ scende da $v_1$ a $0$ entro il tempo $a v_1/m$ dopo $t_1$, e la geodetica raggiunge l'equatore. Lì $r = a$ e $\cos\theta = a\cos v_0/a = \cos v_0$, quindi attraversa l'equatore con un angolo $v_0$.
:::

::: solution exr:geo-gauss1827
1. In un intorno normale le geodetiche radiali da $\mathbf{p}$ sono le curve più brevi verso i loro punti, per il @thm:geo-locally-shortest. I loro estremi a distanza $r$ formano la circonferenza geodetica di raggio $r$. Per il @thm:geo-gauss-lemma, $F = 0$ in coordinate polari geodetiche, quindi la circonferenza geodetica è ortogonale a ogni geodetica radiale.
2. Per il teorema del cosseno, $CB'^2 = BC^2 + BB'^2 - 2\,BC \cdot BB'\sin\omega = BC^2 + BC^2\sin^2\omega - 2BC^2\sin^2\omega = BC^2\cos^2\omega$. Quindi $AC + CB' = AB - BC + BC\cos\omega = AB' - BC(1 - \cos\omega)$, che è più breve della linea più breve $AB'$. Il passaggio non esatto è il triangolo piano $BB'C$. Sulla superficie i suoi lati differiscono dai valori piani per termini di ordine superiore in $BB'$, mentre il guadagno $BC(1 - \cos\omega)$ è del primo ordine in $BB'$, poiché $BC = BB'/\sin\omega$ con $\omega$ fisso.
3. La $m$ di Gauss è la funzione $g = \sqrt{G}$, e la sua formula è l'@eq:geo-jacobi. Le sue condizioni in $p = 0$ sono $g(0, \theta) = 0$ e $g_\rho(0, \theta) = 1$, dalla dimostrazione dell'@eq:geo-g-taylor. Allora $\int_0^P k\,m\,dp = -\int_0^P m_{pp}\,dp = -(m_p(P, q) - m_p(0, q)) = 1 - m_p(P, q)$.
:::

::: solution exr:geo-bertrand1848
1. Una geodetica radiale $\boldsymbol{\gamma}$ ha $\kappa_g = 0$, quindi $\boldsymbol{\gamma}'' = k_n\mathbf{N}$ in $O$ per l'@eq:geo-split, e $k_n$ dipende solo dalla direzione per l'@eq:gmap-kn-second. Per Taylor, $\boldsymbol{\gamma}(s) = s\mathbf{T} + \frac{s^2}{2}k_n\mathbf{N} + \frac{s^3}{6}\boldsymbol{\gamma}'''(0) + O(s^4)$. Poiché $\langle \boldsymbol{\gamma}'', \mathbf{T} \rangle = 0$ a ogni istante, $\langle \boldsymbol{\gamma}''', \mathbf{T} \rangle = -\lVert \boldsymbol{\gamma}'' \rVert^2 = -k_n^2$ in $O$. Quindi la proiezione è $(s - k_n^2s^3/6)\mathbf{T} + \mu s^3\mathbf{b} + O(s^4)$, con $\mathbf{b} \perp \mathbf{T}$ nel piano tangente. La sua lunghezza è $s - k_n^2s^3/6 + O(s^4)$ e il suo angolo polare differisce da $\omega$ di $O(s^2)$, e questo cambia $\rho$ solo all'ordine $s^5$.
2. La lunghezza è $\int \sqrt{\rho^2 + \rho_\omega^2 + h_\omega^2}\,d\omega$, e $\rho_\omega = O(s^3)$, quindi a questo ordine è $\int (\rho + h_\omega^2/(2s))\,d\omega$. Con $\int_0^{2\pi}\cos^4\omega\,d\omega = \int_0^{2\pi}\sin^4\omega\,d\omega = 3\pi/4$ e $\int_0^{2\pi}\cos^2\omega\sin^2\omega\,d\omega = \pi/4$, otteniamo $\int k_n^2\,d\omega = \frac{3\pi}{4}(k_1^2 + k_2^2) + \frac{\pi}{2}k_1k_2$. Vale anche $\partial_\omega k_n = (k_2 - k_1)\sin 2\omega$ e $\int (\partial_\omega k_n)^2\,d\omega = \pi(k_2 - k_1)^2$. Quindi la lunghezza è $2\pi s - \frac{s^3}{6}\big( \frac{3\pi}{4}(k_1^2 + k_2^2) + \frac{\pi}{2}k_1k_2 \big) + \frac{\pi s^3}{8}(k_2 - k_1)^2 = 2\pi s - \frac{\pi}{3}k_1k_2\,s^3$. I quadrati si cancellano e resta solo il prodotto $k_1k_2 = K$.
3. $2\pi s - 2\pi\sin s = \frac{\pi}{3}s^3 - \frac{\pi}{60}s^5 + O(s^7)$, quindi la stima è $1 - s^2/20 + O(s^4)$ e il suo errore è $s^2/20 + O(s^4)$.
:::

::: solution exr:geo-shooting-compute
1. Per il bersaglio $(1.5, 2.0 - 2\pi)$ il metodo di Newton si ferma dopo $9$ passi in $\mathbf{w} = (0.499762000, -5.219585790)$, con uno scarto di $6.8 \cdot 10^{-15}$. Questa geodetica avvolge il tubo nell'altro verso e la sua lunghezza è $4.398259$, maggiore di $3.346648$ del test. Per il bersaglio $(1.5 - 2\pi, 2.0)$ il metodo non converge da questa ipotesi: dopo $20$ passi lo scarto è ancora $2.10$. L'ipotesi chiede una geodetica che fa quasi un giro completo attorno all'asse. Su un tratto così lungo il punto finale è lontano dall'essere una funzione lineare di $\mathbf{w}$, quindi i passi di Newton saltano da una parte all'altra.
2. Le distanze dal valore per $n = 800$ sono:

| $n$ | $25$ | $50$ | $100$ | $200$ | $400$ |
|---|---|---|---|---|---|
| errore di $\mathbf{w}$ | $2.35 \cdot 10^{-6}$ | $1.49 \cdot 10^{-7}$ | $9.34 \cdot 10^{-9}$ | $5.83 \cdot 10^{-10}$ | $3.43 \cdot 10^{-11}$ |

I rapporti sono $15.8$, $15.9$, $16.0$ e $17.0$. Il metodo di Runge-Kutta ha ordine $4$, quindi il punto finale ha un errore dell'ordine di $h^4 = n^{-4}$, e la radice $\mathbf{w}$ di $\mathbf{F}$ calcolato si sposta dello stesso ordine, poiché $\mathbf{F}'$ è invertibile. L'ultimo rapporto si discosta perché il valore per $n = 800$ ha un errore proprio, vicino a $2 \cdot 10^{-12}$.
3. La geodetica ha velocità $3.346648$, quindi la costante per la velocità unitaria è $\varphi^2u'/\lVert \boldsymbol{\gamma}' \rVert = 1.570476$. Nei $401$ punti varia di $2 \cdot 10^{-11}$, e la velocità varia di $3 \cdot 10^{-11}$.
:::

::: solution exr:geo-lean
In tutti e due gli esempi la derivata del prodotto scalare è nulla, per `HasDerivAt.inner` e per l'ipotesi `h`. Quindi `is_const_of_deriv_eq_zero` dà una funzione costante. Nel primo esempio la costante è $\lVert \mathbf{v} \rVert^2$, e `sq_eq_sq₀` prende la radice quadrata. Le dimostrazioni seguenti compilano con Mathlib.

```lean
example (v a : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (s t : ℝ) : ‖v s‖ = ‖v t‖ := by
  have hd : ∀ x, HasDerivAt (fun t => inner ℝ (v t) (v t)) 0 x := by
    intro x
    have := (hv x).inner ℝ (hv x)
    have h' : inner ℝ (a x) (v x) = 0 := by rw [real_inner_comm]; exact h x
    simp only [h x, h', add_zero] at this
    exact this
  have hc : ∀ x y, inner ℝ (v x) (v x) = inner ℝ (v y) (v y) := by
    intro x y
    exact is_const_of_deriv_eq_zero (fun x => (hd x).differentiableAt)
      (fun x => (hd x).deriv) x y
  have h2 : ‖v s‖ ^ 2 = ‖v t‖ ^ 2 := by
    rw [← real_inner_self_eq_norm_sq, ← real_inner_self_eq_norm_sq]
    exact hc s t
  exact (sq_eq_sq₀ (norm_nonneg _) (norm_nonneg _)).1 h2

example (v w a b : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (hw : ∀ t, HasDerivAt w (b t) t) (h : ∀ t, inner ℝ (a t) (w t) + inner ℝ (v t) (b t) = 0)
    (s t : ℝ) : inner ℝ (v s) (w s) = inner ℝ (v t) (w t) := by
  have hd : ∀ x, HasDerivAt (fun t => inner ℝ (v t) (w t)) 0 x := by
    intro x
    have := (hv x).inner ℝ (hw x)
    rwa [add_comm, h x] at this
  exact is_const_of_deriv_eq_zero (fun x => (hd x).differentiableAt) (fun x => (hd x).deriv) s t
```
:::
