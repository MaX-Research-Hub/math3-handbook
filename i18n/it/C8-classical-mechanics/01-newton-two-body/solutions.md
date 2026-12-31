---
title: Soluzioni
source: content/C8-classical-mechanics/01-newton-two-body/solutions.md
source_hash: "17d83258"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nwtn-opening
1. Nessuna delle due. L'applicazione $(t, \mathbf{x}) \mapsto (2t, \mathbf{x})$ raddoppia ogni intervallo di tempo. L'applicazione $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + (t^2, 0, 0))$ conserva gli intervalli di tempo e le distanze tra eventi simultanei, ma non è affine, quindi non è della forma @eq:nwtn-galilean.
2. Solo per $\mathbf{u} = \mathbf{0}$. Applicare prima la traslazione e poi il moto uniforme dà $(t + 1, \mathbf{x} + \mathbf{u}(t + 1))$. L'altro ordine dà $(t + 1, \mathbf{x} + \mathbf{u}t)$.
3. No. Per l'@ex:nwtn-inertia la forza su un singolo punto è $\mathbf{0}$ in ogni sistema di riferimento inerziale. La forza $-\mathbf{x}$ richiede un secondo corpo nell'origine, e allora il sistema di un punto non è chiuso.
:::

::: answer chk:nwtn-energy
1. $\mathbf{X} = (1 \cdot (0, 0, 0) + 3 \cdot (4, 0, 0))/4 = (3, 0, 0)$.
2. $U = x^2/2 + 2y^2$, poiché $-\nabla U = (-x, -4y, 0)$. L'energia è $E = \frac12 \cdot 1 + U(1, 0, 0) = 1$.
3. No. Il campo $(P, Q) = (-y, x)$ ha $\partial Q/\partial x - \partial P/\partial y = 2 \ne 0$, quindi non è un gradiente. Sulla circonferenza la velocità è $s(-y, x, 0)$ con modulo $s > 0$, quindi $T' = \mathbf{F} \cdot \mathbf{x}' = s(x^2 + y^2) = s > 0$. L'energia cinetica cresce, di $2\pi$ a ogni giro, per l'@eq:nwtn-work.
:::

::: answer chk:nwtn-one-degree
1. Un moto con energia $E > 0$ si inverte in $\pm\sqrt{E}$, e l'@eq:nwtn-period dà $T = \sqrt4 \int_{-\sqrt E}^{\sqrt E} dx/\sqrt{E - x^2} = 2\pi$, per ogni ampiezza.
2. Si inverte dove $x^4/4 = 1/4$, cioè a $x = \pm 1$, dove $U'(\pm1) = \pm1 \ne 0$. Per l'@eq:nwtn-period e per simmetria, $T = \sqrt2 \cdot 2 \int_0^1 dx/\sqrt{(1 - x^4)/4} = 4\sqrt2 \int_0^1 dx/\sqrt{1 - x^4} = 7.416299$. L'@exr:nwtn-quartic trova questo valore in forma chiusa.
3. $K(k) \to \infty$, per l'@exr:nwtn-pendulum-elliptic. Quindi le oscillazioni vicino alla separatrice richiedono tempi sempre più lunghi. Sulla separatrice il pendolo non raggiunge mai la posizione verticale: quella posizione è un equilibrio e per il @thm:exu-picard-lindelof nessuna altra soluzione la incontra a tempo finito.
:::

::: answer chk:nwtn-central
1. $\mathbf{M} = (2, 0, 0) \times (0, 0.5, 0.5) = (0, -1, 1)$. Il moto sta nel piano $-y + z = 0$, cioè $y = z$, per la @prop:nwtn-central-planar.
2. L'area è $\pi ab = 8.995992$, spazzata con velocità areolare $M/(2m) = 0.6$, quindi il tempo è $14.99332$, il periodo $T$.
3. $U_{\mathrm{eff}} = -1/r + 1/(2r^2)$ ha $U_{\mathrm{eff}}' = 1/r^2 - 1/r^3$, che si annulla per $r = 1$. L'orbita circolare lì ha $E = U_{\mathrm{eff}}(1) = -1/2$.
:::

::: answer chk:nwtn-two-body
1. $\mu = 1/2$. Per l'@eq:nwtn-bodies, $\mathbf{x}_1 = \mathbf{x}/2$ e $\mathbf{x}_2 = -\mathbf{x}/2$.
2. Il corpo leggero si trova in $-\frac34\mathbf{x}$ e $\lvert\mathbf{x}\rvert \le r_{\max} = 18/7$. Quindi la sua distanza massima è $\frac34 \cdot \frac{18}{7} = 27/14 = 1.928571$.
3. Con $\mu = 1/2$ e $U' = 1/r^2$, l'@eq:nwtn-relative dà $\mathbf{x}'' = -2\mathbf{x}/\lvert\mathbf{x}\rvert^3$. Per $m_1 = 2$, $\mu = 2/3$ e $\mathbf{x}'' = -\frac32 \mathbf{x}/\lvert\mathbf{x}\rvert^3$.
:::

::: answer chk:nwtn-kepler
1. $p = 1$, $e = \sqrt{1 - 1} = 0$, $a = 1/(2 \cdot 0.5) = 1$ e $T = 2\pi$. L'orbita è la circonferenza unitaria.
2. $r_{\min} = a(1 - e) = 0.1a = 0.5$, quindi $a = 5$, $r_{\max} = a(1 + e) = 9.5$ e $T = 2\pi \cdot 5^{3/2} = 70.248$.
3. La circonferenza ha $a = 2$ e $T = 2\pi \cdot 2^{3/2} = 17.772$. L'altra orbita ha $E = 0.845 - 1 = -0.155$, quindi $a = 1/0.31 = 3.2258$ e $T = 36.403$. Il secondo periodo è più lungo, poiché $T$ cresce con $a$.
:::

::: answer chk:nwtn-runge-lenz
1. $\mathbf{M} = (0, 0, 1)$ e $\mathbf{x}' \times \mathbf{M} = (0, 1, 0) \times (0, 0, 1) = (1, 0, 0)$, quindi $\mathbf{A} = \mathbf{0}$. Per il @cor:nwtn-orbit-from-a l'orbita è la circonferenza $r = p = 1$.
2. $\mathbf{M} = (0, 0, 1.6)$ e $\mathbf{x}' \times \mathbf{M} = (2.56, 0, 0)$, quindi $\mathbf{A} = (1.56, 0, 0)$ e $e = 1.56$, un'iperbole.
3. No. Il moto $\mathbf{x} = (\alpha\cos\omega t, \beta\sin\omega t, 0)$ con $\omega = \sqrt2$ risolve $\mathbf{x}'' = -2\mathbf{x}$, e $\mathbf{M} = \alpha\beta\omega\mathbf{e}_3$. Allora $\mathbf{x}' \times \mathbf{M} = \alpha\beta\omega^2(\beta\cos\omega t, \alpha\sin\omega t, 0)$. A $t = 0$ il vettore è $(\alpha\beta^2\omega^2 - k, 0, 0)$, e a $\omega t = \pi/2$ è $(0, \alpha^2\beta\omega^2 - k, 0)$. Si annullano tutti e due solo se $\alpha = \beta$. Quindi per $\alpha \ne \beta$ nessun $k$ lo rende costante.
:::

::: answer chk:nwtn-kepler-equation
1. $u = \pi$, poiché $\pi - e\sin\pi = \pi$, e la soluzione è unica per la @prop:nwtn-kepler-unique. Il punto è $(-a(1 + e), 0)$, il punto più lontano, con $r = a(1 + e)$.
2. Per le simmetrie della @prop:nwtn-kepler-unique e dell'@ex:nwtn-kepler-quarter, $u(-\pi/2) = -1.975289$ e $u(5\pi/2) = 2\pi + 1.975289 = 8.258475$.
3. In $t_0 + T/2$, $\ell = nT/2 = \pi$. Per la parte 1, $u = \pi$, il punto più lontano.
:::

## Esercizi

::: solution exr:nwtn-center-of-mass
La massa totale è $6$. Quindi $\mathbf{X}(0) = (1 \cdot (0, 0, 0) + 2 \cdot (3, 0, 0) + 3 \cdot (0, 2, 0))/6 = (1, 1, 0)$ e $\mathbf{P} = (1, 0, 0) + (0, 2, 0) + (0, 0, 3) = (1, 2, 3)$. In un sistema chiuso le forze interne si presentano a coppie, quindi la @prop:nwtn-momentum dà
$$ \mathbf{X}(t) = (1, 1, 0) + \frac{t}{6}(1, 2, 3) = \Bigl(1 + \frac{t}{6}, \ 1 + \frac{t}{3}, \ \frac{t}{2}\Bigr) . $$
:::

::: solution exr:nwtn-escape-speed
Per l'@ex:nwtn-escape, $v_{\mathrm{esc}} = \sqrt{2k/(mr)} = \sqrt{1/2} = 0.707107$. Chi parte con velocità $1$ ha $E = \frac12 - \frac14 = \frac14 > 0$, quindi la sua orbita è un'iperbole e $r \to \infty$. Inoltre $\frac12 v^2 = E + 1/r \to E$, quindi la velocità tende a $v_\infty = \sqrt{2E} = 0.707107$. In generale $v_\infty^2 = v^2 - v_{\mathrm{esc}}^2$.
:::

::: solution exr:nwtn-circular-energy
Per l'@ex:nwtn-circular, $k/r_0^2 = M^2/(mr_0^3)$ e $v = M/(mr_0)$. Quindi $mv^2 = M^2/(mr_0^2) = k/r_0$ e l'energia cinetica è $\frac12 mv^2 = k/(2r_0)$. Allora $E = k/(2r_0) - k/r_0 = -k/(2r_0) = U/2$ e l'energia cinetica è $E - U = -E$.
:::

::: solution exr:nwtn-equal-masses
Per l'@eq:nwtn-relative-gravity, $\mathbf{x} = \mathbf{x}_1 - \mathbf{x}_2$ si muove secondo $\mathbf{x}'' = -2Gm\,\mathbf{x}/\lvert\mathbf{x}\rvert^3$. Con $\mathbf{X} = \mathbf{0}$, l'@eq:nwtn-bodies dà $\mathbf{x}_1 = \mathbf{x}/2$ e $\mathbf{x}_2 = -\mathbf{x}/2$, quindi $\mathbf{x}$ percorre una circonferenza di raggio $2R$. Per la @prop:nwtn-third-law con $a = 2R$ e $m_1 + m_2 = 2m$,
$$ T = 2\pi\sqrt{\frac{(2R)^3}{2Gm}} = 4\pi\sqrt{\frac{R^3}{Gm}} . $$
:::

::: solution exr:nwtn-central-planar
Il campo è definito su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$, quindi $\mathbf{x}(t) \ne \mathbf{0}$, e $r = \lvert\mathbf{x}\rvert$ è di classe $C^1$ con $r' = \mathbf{x} \cdot \mathbf{x}'/r$. Per (A1, @exr:double-cross), $\mathbf{x} \times (\mathbf{x} \times \mathbf{x}') = (\mathbf{x} \cdot \mathbf{x}')\mathbf{x} - r^2\mathbf{x}'$. Il primo membro è $\mathbf{0}$, poiché $\mathbf{x} \times \mathbf{x}' = \mathbf{M}/m = \mathbf{0}$. Quindi $\mathbf{x}' = (\mathbf{x} \cdot \mathbf{x}')\mathbf{x}/r^2$. Sia $\mathbf{w} = \mathbf{x}/r$. Allora
$$ \mathbf{w}' = \frac{\mathbf{x}'}{r} - \frac{(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} = \mathbf{0} . $$
Quindi $\mathbf{w}$ è un versore costante e $\mathbf{x}(t) = r(t)\mathbf{w}$ sta sulla retta per $\mathbf{0}$ nella direzione $\mathbf{w}$.
:::

::: solution exr:nwtn-third-law
Sia $M > 0$ ed $E < 0$. L'orbita è l'ellisse $r = p/(1 + e\cos(\theta - \theta_0))$ e per l'@eq:nwtn-m-polar l'angolo cresce. Lo stato $(\mathbf{x}, \mathbf{x}')$ è una funzione di $\theta$, poiché $r = r(\theta)$ e $\theta' = M/(mr^2)$. Quindi il moto si ripete esattamente quando $\theta$ è aumentato di $2\pi$ e in un periodo $T$ il segmento spazza una volta tutta l'ellisse. Per il @cor:nwtn-areal, $\pi ab = MT/(2m)$. Con $b = \sqrt{ap}$ e $M = \sqrt{mkp}$ per l'@eq:nwtn-p-e,
$$ T = \frac{2\pi m a\sqrt{ap}}{\sqrt{mkp}} = 2\pi\sqrt{\frac{ma^3}{k}} . $$
:::

::: solution exr:nwtn-hyperbola
Qui $m = k = 1$, $E = 1.28 - 1 = 0.28$, $M = 1.6$, $p = 2.56$ e $e = \sqrt{1 + 2 \cdot 0.28 \cdot 2.56} = \sqrt{2.4336} = 1.56$. Lontano dal centro $\frac12 v^2 \to E$, quindi $v_\infty = \sqrt{0.56} = 0.748331$ e il parametro d'urto è $M/v_\infty = 2.138090$.

L'orbita è $r = 2.56/(1 + 1.56\cos\theta)$ per $\lvert\theta\rvert < \theta_\infty$, dove $\cos\theta_\infty = -1/1.56$, quindi $\theta_\infty = 2.266630$. Quando $r \to \infty$, la parte $r\theta' = M/(mr)$ della velocità nell'@eq:nwtn-polar-velocity tende a $0$, quindi la velocità è diretta lungo $\pm\mathbf{e}_r$. Il punto entra nella direzione $-\mathbf{e}_r(-\theta_\infty) = \mathbf{e}_r(\pi - \theta_\infty)$ ed esce lungo $\mathbf{e}_r(\theta_\infty)$. L'angolo tra le due direzioni è $\chi = 2\theta_\infty - \pi$, quindi $\sin(\chi/2) = -\cos\theta_\infty = 1/e$. Qui $\chi = 1.391668$, ovvero $79.7367°$.
:::

::: solution exr:nwtn-virial
Sia $T = \frac12 m\lvert\mathbf{x}'\rvert^2$ l'energia cinetica. Allora
$$ (m\,\mathbf{x} \cdot \mathbf{x}')' = m\lvert\mathbf{x}'\rvert^2 + \mathbf{x} \cdot m\mathbf{x}'' = 2T - k\frac{\mathbf{x} \cdot \mathbf{x}}{\lvert\mathbf{x}\rvert^3} = 2T + U . $$
Il primo membro è la derivata di una funzione periodica, quindi la sua media su un periodo è $0$. Quindi $2\langle T \rangle + \langle U \rangle = 0$. Con $\langle T \rangle + \langle U \rangle = E$ ottieni $\langle U \rangle = 2E$ e $\langle T \rangle = -E$. Per l'orbita di esempio, $\langle U \rangle = -0.56$ e $\langle T \rangle = 0.28$.
:::

::: solution exr:nwtn-galilean-dimension
Applica $g' = g(s', \mathbf{u}', \mathbf{b}', R')$ e poi $g = g(s, \mathbf{u}, \mathbf{b}, R)$:
$$ g(g'(t, \mathbf{x})) = (t + s + s', \ RR'\mathbf{x} + (R\mathbf{u}' + \mathbf{u})t + R\mathbf{b}' + \mathbf{u}s' + \mathbf{b}) . $$
Quindi il prodotto ha parametri $(s + s', \mathbf{u} + R\mathbf{u}', \mathbf{b} + R\mathbf{b}' + \mathbf{u}s', RR')$. L'inversa nella dimostrazione della @prop:nwtn-galilean-structure è $(t - s, R^{\mathsf T}\mathbf{x} - R^{\mathsf T}\mathbf{u}t + R^{\mathsf T}(\mathbf{u}s - \mathbf{b}))$, con parametri $(-s, -R^{\mathsf T}\mathbf{u}, R^{\mathsf T}(\mathbf{u}s - \mathbf{b}), R^{\mathsf T})$.

Per la @prop:nwtn-galilean-structure l'applicazione dei parametri da $\mathbb{R} \times \mathbb{R}^3 \times \mathbb{R}^3 \times O(3)$ sul gruppo è una biiezione. Per (G4, @prop:sie-orthogonal-group) con $n = 3$, $O(3)$ è una varietà di dimensione $3$. Quindi il gruppo, con la struttura trasportata, è una varietà di dimensione $1 + 3 + 3 + 3 = 10$. Le formule sopra sono polinomi nelle componenti dei parametri, quindi il prodotto e l'inverso sono lisci.
:::

::: solution exr:nwtn-quartic
Il moto cambia verso in $\pm1$, e l'@eq:nwtn-period con la simmetria dà $T = 4\sqrt2\int_0^1 dx/\sqrt{1 - x^4}$, come nel @chk:nwtn-one-degree. Scrivi $1 - x^4 = (1 - x^2)(1 + x^2)$ e poni $x = \cos\varphi$, $0 \le \varphi \le \pi/2$. Allora $dx = -\sin\varphi \, d\varphi$ e $\sqrt{1 - x^2} = \sin\varphi$, quindi
$$ \int_0^1 \frac{dx}{\sqrt{1 - x^4}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 + \cos^2\varphi}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{2 - \sin^2\varphi}} = \frac{1}{\sqrt2} K\Bigl(\frac{1}{\sqrt2}\Bigr) . $$
Quindi $T = 4K(1/\sqrt2)$. Poiché $\sin(\pi/4) = 1/\sqrt2$, si ha $T(\pi/2) = 7.416299$ come nella @prop:nwtn-pendulum-period.
:::

::: solution exr:nwtn-runge-lenz
Sia $r = \lvert\mathbf{x}\rvert$, quindi $r' = \mathbf{x} \cdot \mathbf{x}'/r$. Per la @prop:nwtn-central-planar, $\mathbf{M}$ è costante, quindi $(\mathbf{x}' \times \mathbf{M})' = \mathbf{x}'' \times \mathbf{M}$. Con $\mathbf{x}'' = -k\mathbf{x}/(mr^3)$ e (A1, @exr:double-cross),
$$ \mathbf{x}'' \times \mathbf{M} = -\frac{k}{r^3}\,\mathbf{x} \times (\mathbf{x} \times \mathbf{x}') = -\frac{k}{r^3}\bigl((\mathbf{x} \cdot \mathbf{x}')\mathbf{x} - r^2\mathbf{x}'\bigr) = \frac{k\,\mathbf{x}'}{r} - \frac{k(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} . $$
Inoltre
$$ \Bigl(k\frac{\mathbf{x}}{r}\Bigr)' = \frac{k\,\mathbf{x}'}{r} - \frac{k\,r'\mathbf{x}}{r^2} = \frac{k\,\mathbf{x}'}{r} - \frac{k(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} . $$
Le due derivate coincidono, quindi $\mathbf{A}' = \mathbf{0}$.
:::

::: solution exr:nwtn-pendulum-elliptic
Per ogni $\varphi \in (0, \pi/2]$ la funzione integranda dell'@eq:nwtn-k è strettamente crescente in $k$ e maggiore di $1$ per $k > 0$. Quindi $K$ è crescente e $K(k) > \pi/2$ per $0 < k < 1$. Poiché $\sin(A/2)$ è crescente su $(0, \pi)$, $T$ è crescente e $T(A) > 4 \cdot \pi/2 = 2\pi$.

Sia $k' = \sqrt{1 - k^2}$. Allora $1 - k^2\sin^2\varphi = \cos^2\varphi + k'^2\sin^2\varphi \le (\cos\varphi + k'\sin\varphi)^2$ su $[0, \pi/2]$. Quindi per ogni $\delta \in (0, \pi/2)$,
$$ K(k) \ge \int_0^{\pi/2 - \delta} \frac{d\varphi}{\cos\varphi + k'\sin\varphi} \to \int_0^{\pi/2 - \delta} \frac{d\varphi}{\cos\varphi} \quad (k \to 1) . $$
Il secondo membro è $\log(\sec\varphi + \tan\varphi)$ in $\pi/2 - \delta$, che è grande quanto si vuole per $\delta$ piccolo. Quindi $K(k) \to \infty$ per $k \to 1$, e $T(A) \to \infty$ per $A \to \pi$.

Per $0 \le s \le \frac12$, la formula di Taylor dà $(1 - s)^{-1/2} = 1 + s/2 + R(s)$ con $0 \le R(s) \le \frac38 (\frac12)^{-5/2} s^2 \le 3s^2$. Con $s = k^2\sin^2\varphi$ e $\int_0^{\pi/2}\sin^2\varphi \, d\varphi = \pi/4$,
$$ K(k) = \frac{\pi}{2}\Bigl(1 + \frac{k^2}{4}\Bigr) + O(k^4) . $$
Poiché $k^2 = \sin^2(A/2) = A^2/4 + O(A^4)$, si ha $T(A) = 4K = 2\pi(1 + A^2/16) + O(A^4)$.
:::

::: solution exr:nwtn-rosette
Qui $U(1/u) = -ku + cu^2$, quindi $\frac{d}{du}U(1/u) = -k + 2cu$, e l'@eq:nwtn-binet-general dà $\ddot u + u = mk/M^2 - 2mcu/M^2$, cioè $\ddot u + \gamma^2 u = mk/M^2$ con $\gamma > 0$. Le sue soluzioni sono
$$ u = \frac{mk}{M^2\gamma^2} + C\cos\bigl(\gamma(\theta - \theta_0)\bigr) , \qquad C \ge 0 . $$
Per $C > 0$, $u$ è massima, e $r$ minima, in $\theta = \theta_0 + 2\pi j/\gamma$ per $j$ interi. Quindi da un punto più vicino al successivo l'angolo aumenta di $2\pi/\gamma$, e il punto più vicino ruota di $2\pi/\gamma - 2\pi$ a ogni giro.

Nella @fig:nwtn-rosette, $m = k = 1$, $c = -0.05$ e $M = 1.2$. Quindi $\gamma^2 = 1 - 0.1/1.44 = 67/72$ e $mk/(M^2\gamma^2) = 1/1.34 = 50/67$. All'inizio si ha $u = 1$ e $\dot u = -(m/M)r' = 0$, quindi $\theta_0 = 0$ e $C = 17/67$. Il valore minimo di $u$ è $33/67$, quindi $r_{\max} = 67/33 = 2.030303$. L'angolo di rotazione è $2\pi\sqrt{72/67} - 2\pi = 0.230229$. Poiché $72 \cdot 67 = 4824$ è strettamente compreso tra $69^2$ e $70^2$, $\sqrt{72/67} = \sqrt{4824}/67$ è irrazionale.
:::

::: solution exr:nwtn-kepler-contraction
Per il teorema del valore medio, $\lvert\sin u - \sin v\rvert \le \lvert u - v\rvert$, quindi $\lvert\varphi(u) - \varphi(v)\rvert \le e\lvert u - v\rvert$. Allora $\lvert u_{j+1} - u_j\rvert \le e^j\lvert u_1 - u_0\rvert$ e per $i < j$,
$$ \lvert u_j - u_i\rvert \le \frac{e^i}{1 - e}\lvert u_1 - u_0\rvert . $$
Quindi $(u_j)$ è una successione di Cauchy con un limite $L$. Per continuità $\varphi(L) = L$, cioè $L - e\sin L = \ell$, e $L = u^*$ per la @prop:nwtn-kepler-unique. Inoltre $\lvert u_j - u^*\rvert = \lvert\varphi(u_{j-1}) - \varphi(u^*)\rvert \le e^j\lvert u_0 - u^*\rvert$. Per $u_0 = \ell$, $\lvert\ell - u^*\rvert = e\lvert\sin u^*\rvert \le e$, quindi $\lvert u_j - u^*\rvert \le e^{j+1}$.

Per $e = 0.44$, $0.44^{j+1} \le 10^{-12}$ richiede $j + 1 \ge 12/\log_{10}(1/0.44) = 33.66$, quindi $j = 33$ passi. Nell'@ex:nwtn-kepler-quarter l'errore scende sotto $10^{-12}$ dopo $15$ passi, poiché vicino alla radice il fattore è $e\lvert\cos u^*\rvert = 0.173$.
:::

::: solution exr:nwtn-bertrand
1. Sia $M > 0$. Per la @prop:nwtn-effective-potential, mentre $r$ cresce da $r_{\min}$ a $r_{\max}$, $d\theta/dr = \theta'/r' = (M/r^2)/\sqrt{2(E - U_{\mathrm{eff}}(r))}$. Poni $x = M/r$, quindi $dx = -M\,dr/r^2$ e $U_{\mathrm{eff}}(M/x) = W(x)$. L'angolo dal punto più vicino a quello più lontano è $\int_{x_1}^{x_2} dx/\sqrt{2(E - W(x))}$ e per la simmetria nel tempo il ritorno occupa lo stesso angolo.

2. Una circonferenza di raggio $r$ ha $W'(x_0) = 0$ in $x_0 = M/r$. Ora $W'(x) = x - (M/x^2)U'(M/x)$, quindi $x_0^3 = MU'(r)$ e $U'(r) > 0$. Poi $W''(x) = 1 + (2M/x^3)U' + (M^2/x^4)U''$. Con $M/x_0^3 = 1/U'(r)$ e $M^2/x_0^4 = r/U'(r)$,
$$ W''(x_0) = \frac{3U'(r) + rU''(r)}{U'(r)} . $$
Per l'@eq:nwtn-period con la massa $1$, $\Phi$ è il periodo del moto $y'' = -W'(y)$ con energia $E$. Per $W''(x_0) > 0$ e $E \to W(x_0)$ poni $u = \pm\sqrt{2(W - W(x_0))}$ con il segno di $x - x_0$. Questa è una coordinata liscia vicino a $x_0$, con $du/dx = \sqrt{W''(x_0)}$ in $x_0$. Con $u = \sqrt{2(E - W(x_0))}\sin\varphi$, $\Phi = 2\int_{-\pi/2}^{\pi/2} (dx/du)\,d\varphi \to 2\pi/\sqrt{W''(x_0)} = \Phi_c$.

3. La parte 2 serve per ogni $r > 0$, quindi mostriamo prima che esiste una circonferenza stabile, con $W''(x_0) > 0$, a ogni raggio. Prendi un'orbita limitata con $M > 0$ che non è una circonferenza, come dato. È chiusa, quindi esistono $x_1 < x_2$ con $W < E$ tra essi. Allora $W$ raggiunge il suo valore minimo $W_0$ su $[x_1, x_2]$ in un punto interno $x_0$, con $W'(x_0) = 0$. Supponi che $W''(x_0) = 0$. Per la formula di Taylor, $W(x) - W_0 \le C|x - x_0|^3$ vicino a $x_0$. Prendi $E'$ un po' sopra $W_0$ e $\delta = ((E' - W_0)/C)^{1/3}$. Sia $(x_1', x_2')$ l'intervallo attorno a $x_0$ dove $W < E'$, quindi contiene $(x_0 - \delta, x_0 + \delta)$. Se $W' = 0$ a un estremo, un'orbita con energia $E'$ in questo intervallo è limitata, tende a una circonferenza e non si chiude. Quindi $W' \ne 0$ a tutti e due gli estremi, e la parte 1 dà $\Phi \ge 4\delta/\sqrt{2(E' - W_0)}$. Questo tende a $\infty$ per $E' \to W_0$, ma $\Phi$ è costante. Quindi $W''(x_0) > 0$.

Sia ora $G$ l'insieme di tutti gli $r > 0$ con $U'(r) > 0$ e $3U'(r) + rU''(r) > 0$. Posto $M^2 = r^3U'(r)$, questi sono i raggi delle circonferenze stabili, quindi $G$ è aperto e contiene $M/x_0$. Per la parte 2, $\Phi_c = \Phi$ su $G$. Sia $\Phi = 2\pi c$ con una costante $c > 0$. Allora $U'/(3U' + rU'') = c^2$ su $G$, quindi $rU''/U' = \alpha - 1$ con $\alpha = 1/c^2 - 2 > -2$. Sia $I$ l'intervallo di $G$ che contiene $M/x_0$. Su $I$, $(\log U')' = (\alpha - 1)/r$ e $U' = Cr^{\alpha - 1}$ con $C > 0$. Supponi che $I$ abbia un estremo $r_2$ con $0 < r_2 < \infty$. Per continuità, $U'(r_2) = Cr_2^{\alpha - 1} > 0$ e $3U' + rU'' = (\alpha + 2)U' > 0$ in $r_2$. Quindi $r_2 \in G$, il che è impossibile per un estremo di $I$. Quindi $I$ è tutta la semiretta $r > 0$. Per $\alpha \ne 0$, $U = ar^\alpha$ con $a = C/\alpha$, a meno di una costante. Per $\alpha = 0$, $U = C\log r$, a meno di una costante. In tutti e due i casi $U'/(3U' + rU'') = 1/(\alpha + 2)$.

4. Sia $\alpha > 0$, quindi $a > 0$ e $W(x) = x^2/2 + aM^\alpha x^{-\alpha}$. Quando $E \to \infty$, $x_2 \to \infty$ e $x_1 \to 0$. Poni $x = x_2 y$. Allora $2(E - W) = x_2^2\bigl((1 - y^2) - \varepsilon(y^{-\alpha} - 1)\bigr)$ con $\varepsilon = 2aM^\alpha x_2^{-\alpha - 2} \to 0$. Poni $g(y) = (1 - y^2) - \varepsilon(y^{-\alpha} - 1)$, così $\Phi = 2\int_{y_1}^1 dy/\sqrt{g(y)}$ con $y_1 = x_1/x_2$. Qui $g$ è concava e $g(y_1) = g(1) = 0$. Fissa $\delta \in (0, 1)$. Per $\varepsilon$ piccolo, $g(\delta) > 0$, quindi $y_1 < \delta$ e $g(y) \ge g(\delta)(y - y_1)/(\delta - y_1)$ su $[y_1, \delta]$. Quindi $\int_{y_1}^\delta dy/\sqrt{g} \le 2\delta/\sqrt{g(\delta)}$ che tende a $2\delta/\sqrt{1 - \delta^2}$. Su $[\delta, 1]$ il rapporto $(y^{-\alpha} - 1)/(1 - y)$ è limitato. Quindi $g(y)/(1 - y^2) \to 1$ uniformemente lì e $\int_\delta^1 dy/\sqrt{g} \to \int_\delta^1 dy/\sqrt{1 - y^2}$. Ora fai tendere $\delta$ a $0$. Allora $\Phi \to 2\int_0^1 dy/\sqrt{1 - y^2} = \pi$.

Sia $-2 < \alpha < 0$ e $\beta = -\alpha$, quindi $U = -br^{-\beta}$ con $b > 0$ e $W(x) = x^2/2 - bM^{-\beta}x^\beta$. Le orbite limitate soddisfano $\min W < E < 0$. Quando $E$ cresce verso $0$, $x_1 \to 0$ e $x_2^{2 - \beta} \to 2bM^{-\beta}$. Ponendo $x = x_2 y$, si ha $2(E - W) = x_2^2 g(y)$, dove $g(y) = \eta y^\beta - y^2 - (\eta - 1)$ e $\eta = 2bM^{-\beta}x_2^{\beta - 2} \to 1$. In $z = y^\beta$, la funzione $G(z) = \eta z - z^{2/\beta} - (\eta - 1)$ è concava, poiché $2/\beta > 1$. Si annulla in $z_1 = y_1^\beta$ e in $1$. Fissa $\delta \in (0, 1)$. Come sopra, per $\eta$ vicino a $1$, $z_1 < \delta$ e $G(z) \ge G(\delta)(z - z_1)/\delta$ su $[z_1, \delta]$. Poni $\gamma = 1/\beta - 1 > -1/2$, quindi $dy = z^\gamma dz/\beta$. Allora la parte di $\int dy/\sqrt{g}$ con $z \in [z_1, \delta]$ è al più $\beta^{-1}\sqrt{\delta/G(\delta)}\int_{z_1}^\delta z^\gamma(z - z_1)^{-1/2}\,dz \le C_\beta\,\delta^{1/\beta}/\sqrt{G(\delta)}$. Qui $G(\delta) \to \delta - \delta^{2/\beta}$, e $1/\beta > 1/2$, quindi questa maggiorazione tende a $0$ per $\delta \to 0$. La costante $C_\beta$ non dipende da $z_1$, poiché $z^\gamma \le \delta^\gamma$ per $\gamma \ge 0$ e $z^\gamma \le (z - z_1)^\gamma$ per $\gamma < 0$. Per $y \ge \delta^{1/\beta}$, $g(y)/(1 - y) \to (y^\beta - y^2)/(1 - y)$ uniformemente. Questo limite è positivo, con valore $2 - \beta$ in $y = 1$. Quindi, come nel caso $\alpha > 0$, $\Phi$ tende all'integrale del limite. Poni $s = y^{(2 - \beta)/2}$. Allora
$$ \Phi \to 2\int_0^1 \frac{dy}{\sqrt{y^\beta - y^2}} = \frac{4}{2 - \beta}\int_0^1 \frac{ds}{\sqrt{1 - s^2}} = \frac{2\pi}{2 + \alpha} . $$
Poiché $\Phi$ è costante e uguale a $\Phi_c$: per $\alpha > 0$, $\pi = 2\pi/\sqrt{\alpha + 2}$ dà $\alpha = 2$. Per $\alpha < 0$, $2\pi/(2 + \alpha) = 2\pi/\sqrt{2 + \alpha}$ dà $\alpha = -1$, quindi $U = -k/r$ con $k = -a > 0$. Per $U = C\log r$, $\Phi = \Phi_c = 2\pi/\sqrt2$, un multiplo irrazionale di $2\pi$, quindi le orbite non si chiudono. Con i fatti assunti come dati nella parte 3, questo dimostra il @thm:nwtn-bertrand.
:::

::: solution exr:nwtn-newton-areas
1. Per le due regole, $\mathbf{x}_{j+1} \times \mathbf{v}_{j+1} = \mathbf{x}_{j+1} \times (\mathbf{v}_j + c_{j+1}\mathbf{x}_{j+1}) = \mathbf{x}_{j+1} \times \mathbf{v}_j = (\mathbf{x}_j + h\mathbf{v}_j) \times \mathbf{v}_j = \mathbf{x}_j \times \mathbf{v}_j$, per la @prop:cross-rules. Il triangolo $\mathbf{0}\mathbf{x}_j\mathbf{x}_{j+1}$ ha area $\frac12\lvert\mathbf{x}_j \times h\mathbf{v}_j\rvert$, la stessa per ogni $j$.

2. Sia $S$ il centro e sia il corpo che va da $A$ a $B$ nel tempo $h$. Senza il momento continuerebbe fino a $c$ con $Bc = AB$ sulla stessa retta. I triangoli $SAB$ e $SBc$ hanno basi uguali su una retta e lo stesso vertice $S$, quindi hanno aree uguali. Il momento in $B$ è diretto lungo $BS$, così il corpo va in un punto $C$ con $cC$ parallelo a $SB$. I triangoli $SBC$ e $SBc$ hanno la base comune $SB$, e $C$ e $c$ stanno su una retta parallela ad essa. Quindi hanno altezze uguali e aree uguali. Quindi $SAB$ e $SBC$ hanno aree uguali, e così via per ogni passo.

3. Per l'@eq:nwtn-torque, $\mathbf{x} \times \mathbf{F} = \mathbf{M}' = \mathbf{0}$. Per (A1, @exr:double-cross), $\mathbf{0} = \mathbf{x} \times (\mathbf{x} \times \mathbf{F}) = (\mathbf{x} \cdot \mathbf{F})\mathbf{x} - \lvert\mathbf{x}\rvert^2\mathbf{F}$. Quindi $\mathbf{F} = (\mathbf{x} \cdot \mathbf{F}/\lvert\mathbf{x}\rvert^2)\,\mathbf{x}$, parallelo a $\mathbf{x}$.
:::

::: solution exr:nwtn-compute
`OrbitElements(1, 1, x0, v0)` restituisce $T = 14.993321$. Dieci periodi di `Step` con il campo `Newton(1)` danno queste variazioni massime di $\mathbf{A}$ ed $E$ nel corso della simulazione, e la distanza dal punto di partenza alla fine:

| $h$ | variazione di $\mathbf{A}$ | variazione di $E$ | distanza dall'inizio |
| --- | --- | --- | --- |
| $T/1000$ | $2.0 \times 10^{-8}$ | $5.0 \times 10^{-10}$ | $3.4 \times 10^{-7}$ |
| $T/4000$ | $7.8 \times 10^{-11}$ | $1.1 \times 10^{-12}$ | $9.1 \times 10^{-10}$ |

Quando $h$ si riduce di un fattore $4$, i tre errori diminuiscono dei fattori $256$, $456$ e $377$. Per un metodo di ordine $4$, come l'@alg:foe-rk4, il fattore $4^4 = 256$ è quello atteso, mentre qui l'energia e la distanza fanno un po' meglio. Il test `TestTenPeriods` del pacchetto controlla tutte e due le righe.
:::

::: solution exr:nwtn-lean-torque
L'applicazione `crossProduct x` è lineare, quindi `map_smul` trasforma `crossProduct x (c • x)` in `c • crossProduct x x`. Poi `cross_self` dà `c • 0` e `smul_zero` dà `0`.

```lean
example (x : Fin 3 → ℝ) (c : ℝ) : crossProduct x (c • x) = 0 := by
  rw [map_smul, cross_self, smul_zero]
```
:::
