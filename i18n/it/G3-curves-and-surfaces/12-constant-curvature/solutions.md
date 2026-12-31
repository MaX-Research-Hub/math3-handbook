---
title: Soluzioni
source: content/G3-curves-and-surfaces/12-constant-curvature/solutions.md
source_hash: "2d18b3d7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ccs-revolution
1. Per $s = \pi/2$ la velocità del profilo è $(\varphi', \psi') = (-\frac12, \frac{\sqrt3}{2})$. Il suo angolo con la direzione dell'asse $(0, 1)$ ha coseno $\frac{\sqrt3}{2}$, quindi vale $\pi/6$.
2. Gli estremi sono in $s = \pm\operatorname{arsinh} 1$, dove $\varphi = \cosh(\operatorname{arsinh} 1) = \sqrt{1 + 1} = \sqrt2$.
3. La metà con $z \ge 0$ è la parte con $\pi/2 \le v < \pi$. Lì $x = \sin v$ e $\cos v = -\sqrt{1 - x^2}$. Quindi $\tan\frac{v}{2} = (1 - \cos v)/\sin v = (1 + \sqrt{1 - x^2})/x$, e il suo logaritmo è $\operatorname{arcosh}(1/x)$, poiché $\operatorname{arcosh} y = \log(y + \sqrt{y^2 - 1})$.
:::

::: answer chk:ccs-minding
1. Le geodetiche dal polo nord sono i meridiani, e $\rho$ è l'angolo dal polo. Il punto è $(\sin\rho\cos\theta, \ \sin\rho\sin\theta, \ \cos\rho)$, con metrica $d\rho^2 + \sin^2\rho\,d\theta^2$. Quindi $\sqrt{G} = \sin\rho$, il caso $K = 1$ dell'@eq:ccs-polar-metric.
2. La sfera di raggio $2$ ha $K = \frac14$ e la sfera unitaria ha $K = 1$. Un'isometria conserva $K$ per il Theorema Egregium.
3. La circonferenza è $\rho = \text{cost}$ in coordinate polari, con lunghezza $\int_0^{2\pi} \sqrt{G}\,d\theta = 2\pi\sinh\rho$. Questa è maggiore della lunghezza $2\pi\rho$ nel piano.
:::

::: answer chk:ccs-hyperbolic-plane
1. Sul segmento $v = 1$, quindi la sua lunghezza è $\int_0^a du = a$.
2. Il centro $(c, 0)$ ha la stessa distanza da tutti e due i punti, quindi $c = 1$. La geodetica è la semicirconferenza $(u - 1)^2 + v^2 = 2$.
3. L'area è $\pi - (\frac{\pi}{2} + \frac{\pi}{4} + \frac{\pi}{6}) = \pi - \frac{11\pi}{12} = \frac{\pi}{12}$.
:::

::: answer chk:ccs-liebmann
1. Il fuso senza i suoi vertici non è compatto, e con i suoi vertici non è una superficie regolare. Il cilindro non è compatto.
2. Qui $k_2 = \cos v/(2 + \cos v)$ è massimo in $v = 0$, sull'equatore esterno, dove $k_2 = \frac13$ e $K = k_1k_2 = \frac13$. Nel lemma serve un minimo di $k_2$, e questo è un massimo. Il minimo di $k_2$ è in $v = \pi$, dove $K = -1 \le 0$, come dice il lemma.
3. Se $H$ fosse costante, l'ellissoide sarebbe una sfera. Quindi sull'ellissoide $H$ non è costante.
:::

::: answer chk:ccs-hilbert
1. Non ne vale nessuna. Per la condizione 3, la geodetica da $p \ne \mathbf{0}$ verso l'origine è un segmento che si ferma nell'origine, quindi $\exp_p$ non è definito su tutto $T_pS$, per ogni $p$.
2. Se $\theta$ fosse costante, allora $\theta_{uv} = 0$, mentre $\sin\theta > 0$ per $0 < \theta < \pi$.
3. L'applicazione $\mathbf{x}$ è un diffeomorfismo, quindi $\mathbf{x}^{-1}$ è continua e manda il disco compatto in un insieme compatto di $\mathbb{R}^2$. Un insieme compatto è limitato, quindi è contenuto in un quadrato.
:::

::: answer chk:ccs-beyond
1. La curvatura tende a $0$ per $v \to \pm\infty$, quindi non esiste $\delta > 0$ con $K \le -\delta$ sull'intero elicoide.
2. Per il @thm:gcv-compact-elliptic una superficie compatta di classe $C^2$ ha un punto con $K > 0$. Un'immagine isometrica del toro piatto ha $K = 0$ in ogni punto, per il Theorema Egregium.
3. No. Ogni curva ha lunghezza $2\pi$, mentre la circonferenza ha lunghezza $2\pi r < 2\pi$. La lunghezza non è continua rispetto alla convergenza uniforme.
:::

## Esercizi

::: solution exr:ccs-pseudosphere-curvature
1. Qui $\mathbf{x}_v = (\cos v\cos\lambda, \ \cos v\sin\lambda, \ \cos^2 v/\sin v)$, poiché $-\sin v + 1/\sin v = \cos^2 v/\sin v$, e $\mathbf{x}_\lambda = \sin v\,(-\sin\lambda, \ \cos\lambda, \ 0)$. Quindi $E = \cos^2 v + \cos^4 v/\sin^2 v = \cos^2 v/\sin^2 v = \cot^2 v$, $F = 0$ e $G = \sin^2 v$.
2. Il vettore $\mathbf{N}$ ha lunghezza $1$, e $\mathbf{N} \cdot \mathbf{x}_v = \cos^2 v - \cos^2 v = 0$ e $\mathbf{N} \cdot \mathbf{x}_\lambda = 0$. La derivata di $\cos^2 v/\sin v$ è $-\cos v\,(1 + \sin^2 v)/\sin^2 v$. Quindi
$$ e = \mathbf{x}_{vv} \cdot \mathbf{N} = -\sin v\cos v + \frac{\cos v\,(1 + \sin^2 v)}{\sin v} = \frac{\cos v}{\sin v} = \cot v . $$
Anche $\mathbf{x}_{v\lambda} = \cos v\,(-\sin\lambda, \cos\lambda, 0)$ dà $f = 0$, e $\mathbf{x}_{\lambda\lambda} = -\sin v\,(\cos\lambda, \sin\lambda, 0)$ dà $g = -\sin v\cos v$.
3. $K = (eg - f^2)/(EG - F^2) = -\cos^2 v/(\cot^2 v\sin^2 v) = -1$.
:::

::: solution exr:ccs-tractrix-length
1. Dalla formula per $\boldsymbol{\beta}'$ nella @sec:ccs-revolution, $\lVert \boldsymbol{\beta}' \rVert = \lvert \cos v \rvert/\sin v$, e $\int_{\pi/2}^{v} \cos t/\sin t\,dt = \log\sin v$. Su tutte e due le metà la lunghezza è $\lvert \log\sin v \rvert$.
2. Il punto è $v = 5\pi/6$, con lunghezza $\log 2$. L'altezza è $\cos\frac{5\pi}{6} + \log\tan\frac{5\pi}{12} = -\frac{\sqrt3}{2} + \log(2 + \sqrt3) \approx 0.451$.
3. Qui $s = -\log\sin v$ e $\tan\frac{v}{2} = \sin v/(1 + \cos v)$. Con $\sin^2 v = (1 - \cos v)(1 + \cos v)$,
$$ s - z = -2\log\sin v + \log(1 + \cos v) - \cos v = -\log(1 - \cos v) - \cos v , $$
che tende a $-\log 2 + 1$ per $\cos v \to -1$. Quindi la trattrice si avvicina al suo asintoto, e la lunghezza supera l'altezza di una quantità che tende a una costante.
:::

::: solution exr:ccs-pseudosphere-area
1. Nella carta della @prop:ccs-pseudosphere, $\sqrt{EG - F^2} = e^{-s}$, quindi l'area è $\int_0^{2\pi}\int_0^\infty e^{-s}\,ds\,d\theta = 2\pi$.
2. Il raggio è $\varphi = e^{-s}$ e l'altezza cresce di $dz = \psi'\,ds = \sqrt{1 - e^{-2s}}\,ds$. Con $t = e^{-2s}$ e $ds = -dt/(2t)$,
$$ \int_0^\infty \pi e^{-2s}\sqrt{1 - e^{-2s}}\,ds = \frac{\pi}{2}\int_0^1 \sqrt{1 - t}\,dt = \frac{\pi}{3} . $$
3. L'emisfero ha area $2\pi$ e volume $\frac{2\pi}{3}$. Quindi le due superfici hanno la stessa area, e il volume dentro la pseudosfera è la metà.
:::

::: solution exr:ccs-half-circles
1. Con $u = 0$ la prima equazione è soddisfatta. Con $v = e^t$, $v'' + (0 - v'^2)/v = e^t - e^{2t}/e^t = 0$.
2. L'inversione è $w = 1/\bar z$. Per $z = 1 + iy$ otteniamo $w = (1 + iy)/(1 + y^2)$ e
$$ \Big\lvert w - \frac12 \Big\rvert^2 = \frac{(1 - y^2)^2 + 4y^2}{4(1 + y^2)^2} = \frac14 . $$
Per $y > 0$ il punto $w$ ha $\operatorname{Im} w > 0$ e ogni punto della semicirconferenza viene da un unico $y > 0$.
3. La traslazione di $1$ manda la geodetica $u = 0$ sulla retta $u = 1$, quindi la semicirconferenza $\lvert z - \frac12 \rvert = \frac12$ contiene una geodetica per la parte 2. La dilatazione di fattore $2r$ la manda nella semicirconferenza di centro $r$ e raggio $r$, e la traslazione di $a - r$ porta il centro in $a$.
:::

::: solution exr:ccs-distance
1. Scrivi $\boldsymbol{\alpha} = (u, v)$ su $[a, b]$. Allora
$$ \int_a^b \frac{\sqrt{u'^2 + v'^2}}{v}\,dt \ge \int_a^b \frac{\lvert v' \rvert}{v}\,dt \ge \Big\lvert \int_a^b \frac{v'}{v}\,dt \Big\rvert = \log 2 . $$
L'uguaglianza vale per $u' = 0$ e $v' \ge 0$, il segmento verticale.
2. La geodetica è la semicirconferenza di centro $(1, 0)$ e raggio $\sqrt2$ (@chk:ccs-hyperbolic-plane). Con $u = 1 + \sqrt2\cos\phi$ e $v = \sqrt2\sin\phi$, i punti corrispondono a $\phi = 3\pi/4$ e $\phi = \pi/4$. L'elemento di lunghezza è $d\phi/\sin\phi$, quindi la lunghezza è
$$ \Big[ \log\tan\frac{\phi}{2} \Big]_{\pi/4}^{3\pi/4} = \log\frac{\tan(3\pi/8)}{\tan(\pi/8)} = \log\frac{\sqrt2 + 1}{\sqrt2 - 1} = 2\log(1 + \sqrt2) \approx 1.763 . $$
Il segmento orizzontale ha lunghezza $2$, quindi è più lungo. La geodetica sale verso valori di $v$ maggiori, dove le lunghezze sono minori.
:::

::: solution exr:ccs-spindle-axis
1. Ogni rotazione $R$ attorno all'asse $z$ fissa $\mathbf{p}$ e manda $S$ in $S$, quindi manda $T_{\mathbf{p}}S$ in se stesso. L'unico piano per $\mathbf{0}$ fissato da tutte queste rotazioni è quello orizzontale, poiché una rotazione di un angolo piccolo sposta ogni altro piano.
2. Vicino a $\mathbf{p}$, $S$ è un grafico $z = h(x, y)$ sul suo piano tangente orizzontale con $h_x = h_y = 0$ in $\mathbf{p}$ (@prop:rsf-local-graph). Il profilo è la curva $z = h(x, 0)$ per $x > 0$, quindi il suo versore tangente tende a $(1, 0)$ e $\lvert \varphi' \rvert \to 1$. Il profilo $C\cos s$ raggiunge l'asse in $s = \pm\pi/2$, dove $\lvert \varphi' \rvert = C$. Quindi $C = 1$.
3. Il fuso ha $C < 1$, quindi i suoi vertici contraddirebbero la parte 2 se fossero punti regolari. Per il cono della @prop:rsf-cone, la superficie vicino a un vertice non è un grafico su alcun piano per il vertice.
:::

::: solution exr:ccs-angle-sum
1. La geodetica per $A$ e $B$ è la retta $u = 0$. La semicirconferenza per $A$ e $C$ ha il centro sulla mediatrice $u = \frac12$, quindi ha centro $(\frac12, 0)$ e raggio $\frac{\sqrt5}{2}$. Il centro $(c, 0)$ della semicirconferenza per $B$ e $C$ soddisfa $c^2 + 4 = (1 - c)^2 + 1$, quindi $c = -1$ e il raggio è $\sqrt5$.
2. La tangente a una semicirconferenza è ortogonale al raggio, e gli angoli in $\mathbb{H}$ sono angoli euclidei. In $A$ il raggio è $(-\frac12, 1)$, il lato verso $C$ ha direzione $(1, \frac12)$ e il lato verso $B$ ha direzione $(0, 1)$. Il coseno dell'angolo è $\frac12/\sqrt{5/4} = 1/\sqrt5$, quindi l'angolo è $\arctan 2$. In $B$ le direzioni sono $(0, -1)$ e $(2, -1)$, con lo stesso coseno. In $C$ le direzioni sono $(-1, \frac12)$ e $(-1, 2)$, con coseno $2/(\frac{\sqrt5}{2}\sqrt5) = \frac45$.
3. Sia $\alpha = \arctan 2$. Allora $\tan 2\alpha = 4/(1 - 4) = -\frac43$, quindi $2\alpha = \pi - \arctan\frac43$. Inoltre $\arccos\frac45 = \arctan\frac34$. L'area è
$$ \pi - 2\alpha - \arctan\frac34 = \arctan\frac43 - \arctan\frac34 = \arctan\frac{4/3 - 3/4}{1 + 1} = \arctan\frac{7}{24} \approx 0.284 . $$
:::

::: solution exr:ccs-minding-explicit
1. Sia $w(s) = \tanh s + i\operatorname{sech} s$. Allora $\lvert w \rvert = 1$ e $w' = \operatorname{sech}^2 s - i\operatorname{sech} s\tanh s = -i\operatorname{sech} s\,w$. Quindi $dz = e^t w\,(dt - i\operatorname{sech} s\,ds)$ e $\lvert dz \rvert^2 = e^{2t}(dt^2 + \operatorname{sech}^2 s\,ds^2)$. Con $v = \operatorname{Im} z = e^t\operatorname{sech} s$ otteniamo $\lvert dz \rvert^2/v^2 = \cosh^2 s\,dt^2 + ds^2$, e $dt = C\,d\theta$.
2. Un meridiano ha $t$ fisso, quindi va in un arco della semicirconferenza $\lvert z \rvert = e^t$, una geodetica. Un parallelo ha $s$ fisso, quindi va in una parte di un raggio dall'origine. Il parallelo $s = 0$, il più stretto, va nella retta $u = 0$. Il punto $z$ determina $t = \log\lvert z \rvert$ e $w = z/\lvert z \rvert$, quindi l'applicazione è iniettiva per $0 \le t < 2\pi C$. I punti con $\theta = 0$ e $\theta = 2\pi$ soddisfano $z(s, 2\pi) = e^{2\pi C}z(s, 0)$.
3. Le geodetiche per $(0, 1)$ sono la retta $u = 0$ e le semicirconferenze per $(0, 1)$. Due di esse si incontrano solo in $(0, 1)$, ogni punto di $\mathbb{H}$ appartiene a una di loro, e sono definite per ogni $t$. Quindi $\exp$ in $(0, 1)$ è iniettiva e suriettiva, ed esistono coordinate polari geodetiche $(\rho, \phi)$ per ogni $\rho > 0$, con la metrica $d\rho^2 + \sinh^2\rho\,d\phi^2$ dell'@eq:ccs-polar-metric. L'applicazione $(s, \theta) \mapsto (\rho, \phi) = (s, C\theta)$ è un'isometria locale. È iniettiva per $0 \le \theta < 2\pi$ quando $2\pi C \le 2\pi$, il che vale per tutte le superfici di tipo conico, poiché hanno $C < 1$. L'immagine è un settore di angolo $2\pi C$ attorno a $(0, 1)$, i cui due lati si incollano con una rotazione attorno a $(0, 1)$.
:::

::: solution exr:ccs-codazzi-lines
1. Per $F = 0$ i simboli di Christoffel sono $\Gamma^1_{12} = E_v/2E$, $\Gamma^2_{11} = -E_v/2G$, $\Gamma^1_{22} = -G_u/2E$ e $\Gamma^2_{12} = G_u/2G$. Con $f = 0$ le equazioni di Codazzi-Mainardi diventano $e_v = e\Gamma^1_{12} - g\Gamma^2_{11}$ e $-g_u = e\Gamma^1_{22} - g\Gamma^2_{12}$, che sono l'@eq:ccs-codazzi-lines. Con $e = k_1E$ la prima diventa $(k_1)_vE + k_1E_v = \frac12 E_v(k_1 + k_2)$, quindi $(k_1)_vE = -\frac12 E_v(k_1 - k_2)$. Con $g = k_2G$ la seconda è $(k_2)_uG = \frac12 G_u(k_1 - k_2)$.
2. Nella carta $(\bar u, \bar v)$, $\bar E = 1$, $\bar G = (2 + \cos\bar u)^2$, $k_1 = 1$ e $k_2 = \cos\bar u/(2 + \cos\bar u)$. La prima formula dice $0 = 0$. Per la seconda, $\bar G_{\bar u} = -2\sin\bar u\,(2 + \cos\bar u)$, $(k_2)_{\bar u} = -2\sin\bar u/(2 + \cos\bar u)^2$ e $k_1 - k_2 = 2/(2 + \cos\bar u)$. Quindi
$$ \frac{2\bar G\,(k_2)_{\bar u}}{k_1 - k_2} = 2(2 + \cos\bar u)^2 \cdot \frac{-2\sin\bar u}{(2 + \cos\bar u)^2} \cdot \frac{2 + \cos\bar u}{2} = -2\sin\bar u\,(2 + \cos\bar u) = \bar G_{\bar u} . $$
3. Ogni punto della sfera è ombelicale, quindi $k_1 > k_2$ non vale. Non esiste allora una carta formata da linee di curvatura con l'@eq:ccs-ev-gu, e la dimostrazione non può cominciare.
:::

::: solution exr:ccs-net-angles
1. In $\mathbf{x}(u_1, v_1)$ i due lati partono nelle direzioni $\mathbf{x}_u$ e $\mathbf{x}_v$, con angolo $\theta_{11}$. In $\mathbf{x}(u_2, v_1)$ partono nelle direzioni $-\mathbf{x}_u$ e $\mathbf{x}_v$, con angolo $\pi - \theta_{21}$. In $\mathbf{x}(u_2, v_2)$ le direzioni sono $-\mathbf{x}_u$ e $-\mathbf{x}_v$, con angolo $\theta_{22}$, e in $\mathbf{x}(u_1, v_2)$ sono $\mathbf{x}_u$ e $-\mathbf{x}_v$, con angolo $\pi - \theta_{12}$.
2. La somma è $2\pi + \theta_{11} - \theta_{21} + \theta_{22} - \theta_{12} = 2\pi + A$. Nel piano la somma è $2\pi$. Un quadrilatero con lati geodetici su una superficie con $K = -1$ ha somma $2\pi - A$, quindi i lati della rete non sono geodetiche.
3. Gli angoli esterni valgono $\pi$ meno quelli interni, con somma $4\pi - (2\pi + A) = 2\pi - A$, e $\iint K\,dA = -A$. Quindi $\oint \kappa_g\,ds - A + 2\pi - A = 2\pi$, e $\oint \kappa_g\,ds = 2A$.
:::

::: solution exr:ccs-sine-gordon-gauss
1. Poiché $E = 1$, $\mathbf{x}_{uu} \cdot \mathbf{x}_u = \frac12 E_u = 0$ e $\mathbf{x}_{uu} \cdot \mathbf{x}_v = F_u - \frac12 E_v = -\theta_u\sin\theta$. Scrivi $\mathbf{x}_{uu} = a\mathbf{x}_u + b\mathbf{x}_v + e\mathbf{N}$ con $e = 0$. Allora $a + b\cos\theta = 0$ e $a\cos\theta + b = -\theta_u\sin\theta$, quindi $b\sin^2\theta = -\theta_u\sin\theta$, $b = -\theta_u/\sin\theta$ e $a = \theta_u\cot\theta$. Per $\mathbf{N}_u = c\mathbf{x}_u + d\mathbf{x}_v$ vale $\mathbf{N}_u \cdot \mathbf{x}_u = -e = 0$ e $\mathbf{N}_u \cdot \mathbf{x}_v = -f = -\sin\theta$. Gli stessi passaggi danno $d = -1/\sin\theta$ e $c = \cot\theta$.
2. Per l'@eq:ccs-frame, $(\mathbf{x}_{uv})_u = \theta_u\cos\theta\,\mathbf{N} + \sin\theta\,\mathbf{N}_u = \cos\theta\,\mathbf{x}_u - \mathbf{x}_v + \theta_u\cos\theta\,\mathbf{N}$. In $(\mathbf{x}_{uu})_v$, la derivata di $\theta_u$ dà $\theta_{uv}(\cot\theta\,\mathbf{x}_u - \mathbf{x}_v/\sin\theta)$. Gli altri termini sono $\theta_u$ per
$$ -\frac{\theta_v}{\sin^2\theta}\,\mathbf{x}_u + \cot\theta\,\mathbf{x}_{uv} + \frac{\theta_v\cos\theta}{\sin^2\theta}\,\mathbf{x}_v - \frac{\mathbf{x}_{vv}}{\sin\theta} , $$
e con $\mathbf{x}_{uv} = \sin\theta\,\mathbf{N}$ e $\mathbf{x}_{vv} = \theta_v(\cot\theta\,\mathbf{x}_v - \mathbf{x}_u/\sin\theta)$ otteniamo $\cos\theta\,\mathbf{N}$. Quindi $(\mathbf{x}_{uu})_v = \theta_{uv}(\cot\theta\,\mathbf{x}_u - \mathbf{x}_v/\sin\theta) + \theta_u\cos\theta\,\mathbf{N}$. I due vettori sono uguali e le loro componenti lungo $\mathbf{x}_v$ danno $-\theta_{uv}/\sin\theta = -1$.
:::

::: solution exr:ccs-pseudosphere-net
1. Qui $\psi' = \sqrt{1 - e^{-2s}}$, quindi $k_p = \sqrt{V^2 - 1}$ e $k_m = -1/\sqrt{V^2 - 1}$. Nella carta, $\mathrm{II} = k_m\,ds^2 + k_p\varphi^2\,d\lambda^2$, e $\mathrm{II} = 0$ dà $(d\lambda/ds)^2 = V^2/(V^2 - 1) = 1/(1 - e^{-2s})$. Con $ds = dV/V$ abbiamo $d\lambda = \pm dV/\sqrt{V^2 - 1}$, quindi $\lambda = c \pm \operatorname{arcosh} V$.
2. Lungo la curva, $d\sigma^2 = ds^2 + V^{-2}\,d\lambda^2 = ds^2\,V^2/(V^2 - 1)$, quindi $d\sigma = dV/\sqrt{V^2 - 1}$ e la lunghezza da $V = 1$ è $\operatorname{arcosh} V$. Il meridiano ha come versore tangente $\mathbf{x}_s$, quindi $\cos\alpha = ds/d\sigma = \sqrt{V^2 - 1}/V$ e $\sin\alpha = 1/V$.
3. Su una curva $\lambda = c + \operatorname{arcosh} V$ il valore $v = c/2$ è fisso e $du = -d\operatorname{arcosh} V = -d\sigma$. Su una curva $\lambda = c - \operatorname{arcosh} V$ il valore $u = -c/2$ è fisso e $dv = -d\sigma$. Quindi $u$ e $v$ sono lunghezze d'arco, e $u + v = -\operatorname{arcosh} V$. I vettori $\mathbf{x}_u$ e $\mathbf{x}_v$ vanno tutti e due verso il bordo, con angolo $\alpha$ rispetto al meridiano sui suoi due lati, quindi $\theta = 2\alpha$. Allora $\sin\frac{\theta}{2} = 1/V = \operatorname{sech}(u + v)$, che è il valore del kink nell'@ex:ccs-kink. Tutti e due i semiangoli stanno in $(0, \pi/2)$, quindi gli angoli sono uguali.
4. Nella carta $(u, v)$ la pseudosfera ha $E = G = 1$, $F = \cos\theta$, $e = g = 0$ e $f = \sin\theta$ per una scelta della normale, poiché $f^2 = EG - F^2$ quando $K = -1$. La superficie del kink ha gli stessi sei coefficienti sul semipiano $u + v < 0$, che è connesso. Per il @thm:egr-bonnet-unique le due differiscono per un moto rigido.
:::

::: solution exr:ccs-compute-net
1. Con $z = uv$, vale $\theta_u = v\,g'(z)$ e $\theta_{uv} = g'(z) + z\,g''(z)$. Per $z = 0$ l'equazione dà $g'(0) = \sin g(0) = 1$.
2. Il programma dà $\theta(1, 1) \approx 2.51883$ e l'equazione differenziale ordinaria della parte 1 dà lo stesso valore a cinque cifre. Sulla diagonale $\theta$ raggiunge $\pi$ per $u = v \approx 1.364$, cioè per $uv \approx 1.862$. Oltre la curva $uv \approx 1.862$ non c'è superficie, poiché per l'@alg:ccs-surface serve $0 < \theta < \pi$, e lì la superficie ha un bordo.
3. Sulla retta $v = 0$ vale $\theta = \pi/2$ costante, quindi $\theta_u = 0$ e $\mathbf{x}_{uu} = 0$ per l'@eq:ccs-frame. Quindi $\mathbf{x}_u$ è costante e la curva è un segmento. Lo stesso vale per $u = 0$, e i due segmenti si incontrano con angolo $\theta(0, 0) = \pi/2$. Il programma dà $\mathbf{x}(1.2, 0) = (1.2, 0, 0)$ e $\mathbf{x}(0, 1.2) = (0, 1.2, 0)$ a meno degli arrotondamenti, e $\lvert K + 1 \rvert < 4 \cdot 10^{-4}$ nei punti campionati. Quindi una superficie con $K = -1$ può contenere rette, che sono curve asintotiche.
:::

::: solution exr:ccs-lean
I due limiti sono somma delle otto ipotesi, quindi `linarith` li dimostra. L'identità è `Real.sin_two_mul` in $x/2$, dopo che `ring_nf` scrive $2 \cdot (x/2)$ come $x$.

```lean
example (a b c d : ℝ) (ha : 0 < a) (ha' : a < Real.pi) (hb : 0 < b) (hb' : b < Real.pi)
    (hc : 0 < c) (hc' : c < Real.pi) (hd : 0 < d) (hd' : d < Real.pi) :
    -(2 * Real.pi) < a - b - c + d ∧ a - b - c + d < 2 * Real.pi ∧
    ∀ x : ℝ, 2 * Real.sin (x / 2) * Real.cos (x / 2) = Real.sin x := by
  refine ⟨by linarith, by linarith, fun x => ?_⟩
  rw [← Real.sin_two_mul]
  ring_nf
```

Il limite superiore usa $a < \pi$, $d < \pi$, $b > 0$ e $c > 0$. Il limite inferiore usa $a > 0$, $d > 0$, $b < \pi$ e $c < \pi$.
:::

::: solution exr:ccs-minding-source
Nel @thm:ccs-minding il punto $\bar p$ è libero in $\bar S$, e dà due parametri. Fissati $p$ e $\bar p$, le isometrie lineari $L$ sono le rotazioni e le riflessioni del piano, un angolo e una scelta di orientazione. Quindi le isometrie di un intorno di $p$ in $\bar S$ formano una famiglia con tre parametri, come i moti rigidi del piano e le rotazioni della sfera. Questo è il significato di «in infiniti modi». Per le superfici con curvatura non costante la famiglia è più piccola, poiché un'isometria deve mandare ogni curva $K = c$ in una curva con lo stesso valore. La superficie di rotazione della trattrice è il caso $\varphi = e^{-s}$ del @thm:ccs-revolution. Poiché l'@eq:ccs-profile è lineare, ogni superficie di rotazione con $K = -1$ è di uno dei tre tipi, e tra questi ci sono gli esempi di Minding.
:::

::: solution exr:ccs-beltrami-source
1. La retta $u = 0$ passa per il centro di $\gamma$, quindi incontra $\gamma$ in $(0, 1)$ ad angolo retto. La distanza da $(0, 1)$ a $P$ lungo questa retta è $\log(e^\delta/1) = \delta$, per l'@exr:ccs-distance.
2. La geodetica è una semicirconferenza per $P$ e $(1, 0)$ con centro $(c, 0)$ sull'asse $u$. Allora $(1 - c)^2 = c^2 + e^{2\delta}$, da cui $c = (1 - e^{2\delta})/2 < 0$. Il raggio in $P$ ha direzione $(\lvert c \rvert, e^\delta)$ e la tangente verso $(1, 0)$ ha direzione $(e^\delta, -\lvert c \rvert)$. Il suo angolo $\Delta$ con la verticale verso il basso soddisfa $\tan\Delta = e^\delta/\lvert c \rvert = 2/(e^\delta - e^{-\delta}) = 1/\sinh\delta$. Con $t = e^{-\delta}$ vale anche $\tan 2\arctan t = 2t/(1 - t^2) = 1/\sinh\delta$, quindi $\tan\frac{\Delta}{2} = e^{-\delta}$. Le geodetiche per $P$ con un angolo minore rispetto alla verticale verso il basso incontrano $\gamma$, quelle con un angolo maggiore no.
3. Per l'@ex:ccs-pseudosphere-map la pseudosfera corrisponde alla regione $v > 1$ di $\mathbb{H}$, che è una parte di tutto il piano. L'applicazione $\Phi$ soddisfa $\Phi(u + 2\pi k, v) = \Phi(u, v)$ per ogni intero $k$, quindi ogni punto della pseudosfera corrisponde a infiniti punti di questa regione.
:::

::: solution exr:ccs-liebmann-source
1. Sia $S_t$ una flessione della sfera unitaria $S_0$. Ogni $S_t$ è isometrica a $S_0$, quindi è compatta e connessa, e ha $K = 1$ per il Theorema Egregium (@thm:egr-theorema-egregium). Per il @thm:ccs-liebmann è una sfera di raggio $1$, quindi differisce da $S_0$ per un moto rigido. Quindi la flessione non cambia la forma.
2. Sia $P$ la parte della sfera unitaria con $\lvert s \rvert < s_0$ e $0 < \lambda < \beta$, per qualche $s_0 < \pi/2$ e $\beta < 2\pi$. Per $\beta/2\pi < C < 1/\sin s_0$, l'applicazione $\boldsymbol{\sigma}(s, \lambda) \mapsto \mathbf{x}(s, \lambda/C)$ dell'@ex:ccs-spindle è un'isometria di $P$ su una parte del fuso o del rigonfiamento con parametro $C$. Quando $C$ si allontana da $1$, queste parti sono flessioni di $P$. Per $s = 0$ il meridiano ha curvatura $C$, quindi per $C \ne 1$ la parte non è congruente a $P$.
3. Per il @thm:gcv-compact-elliptic ogni superficie compatta ha un punto con $K > 0$. Quindi una curvatura costante di una superficie compatta è $1/r^2$ per qualche $r > 0$. L'omotetia di fattore $1/r$ dà $K = 1$, e per il @thm:ccs-liebmann la superficie è una sfera di raggio $r$.
:::

::: solution exr:ccs-hilbert-source
1. I Passi 1 e 2 usano solo la prima forma fondamentale, con il @thm:ccs-hadamard e l'@eq:ccs-polar-metric. Il Passo 3 usa l'applicazione in $\mathbb{R}^3$: le curve asintotiche provengono dalla seconda forma fondamentale, e servono per il @lem:ccs-global-net. Il Passo 4 usa la @prop:ccs-net-area per questa rete. Il piano $\mathbb{H}$ è completo con $K = -1$ (@thm:ccs-hyperbolic-geodesics) e non ha una rete asintotica, quindi la dimostrazione si ferma al Passo 3.
2. Serve una superficie regolare nel senso della @def:rsf-regular-surface, con carte lisce. La dimostrazione usa derivate delle carte solo fino a un ordine fissato, nelle equazioni di Codazzi-Mainardi e nelle formule per $K$.
3. I meridiani sono geodetiche con lunghezza d'arco $s$, e un meridiano dal parallelo $s_1$ raggiunge il bordo $s = 0$ dopo una lunghezza $s_1$. Quindi per ogni $p$ la geodetica da $p$ lungo il meridiano non è definita per ogni $t$, la condizione 3 del @thm:ccs-hopf-rinow non è soddisfatta e la pseudosfera non è completa. Per l'@exr:ccs-pseudosphere-net la curvatura principale $k_m = -1/\sqrt{V^2 - 1}$ tende a $-\infty$ sul bordo. Su una superficie regolare le curvature principali sono continue, per la @prop:gcv-principal-from-kh, quindi sono limitate vicino a ogni punto. Quindi nessuna superficie regolare contiene la pseudosfera e un punto del suo bordo.
:::

::: solution exr:ccs-flat-torus-source
1. Per il @thm:gcv-compact-elliptic una superficie compatta regolare ha un punto con $K > 0$. Un'immagine isometrica del toro piatto ha $K = 0$ per il Theorema Egregium. L'immersione dell'articolo è solo di classe $C^1$. Per la curvatura gaussiana servono le derivate seconde, quindi nessuno dei due teoremi vale per questa immersione.
2. Un termine $c\,\ell^2$ è una forma quadratica di rango $1$. È $0$ nella direzione in cui $\ell = 0$, mentre $\varepsilon(du^2 + dv^2)$ non lo è. Quindi una sola corrugazione non può correggere questo difetto. I quadrati di tre forme lineari in direzioni fissate generano lo spazio tridimensionale delle forme quadratiche in $du$ e $dv$. Quindi un difetto positivo vicino a uno dato è una somma di tre termini di questo tipo con $c > 0$, e gli autori corrugano in tre direzioni a ogni stadio.
3. Il limite è di classe $C^1$, quindi ha un piano tangente in ogni punto e la sua normale è continua. Ogni stadio aggiunge corrugazioni di dimensione minore, quindi la normale oscilla su tutte le scale. Non ha derivata e la sua immagine ha l'aspetto di un frattale.
:::
