---
title: Il problema di Keplero
source: content/C8-classical-mechanics/01-newton-two-body/06-nwtn-kepler.md
source_hash: "2f38f1d5"
translator: agent
reviewed_by: ""
---

Il **problema di Keplero** è il moto di un punto di massa $m$ in un campo centrale con energia potenziale $U(r) = -k/r$, $k > 0$. Per un pianeta attorno a un sole fisso di massa $m_0$, $k = G m_0 m$. Per l'@eq:nwtn-relative-gravity il problema dei due corpi nella gravitazione è il caso $m = \mu$, $k = G m_1 m_2$. In questa sezione dimostriamo le **leggi di Keplero** [@arnold1989, §8], [@landau1976, §15]. I pianeti si muovono su ellissi con il sole in un fuoco e spazzano aree uguali in tempi uguali. Il quadrato del periodo è proporzionale al cubo del semiasse maggiore.

## L'equazione di Binet

Il trucco è descrivere l'orbita con $u = 1/r$ come funzione dell'angolo. Sia $M > 0$. Allora $\theta$ è strettamente crescente in $t$ per l'@eq:nwtn-m-polar, quindi $r$ e $u$ sono funzioni di classe $C^2$ di $\theta$. Scrivi $\dot u = du/d\theta$.

::: proposition prop:nwtn-binet (Equazione di Binet)
In un campo centrale con energia potenziale $U(r)$ e $M > 0$, la funzione $u(\theta) = 1/r$ soddisfa
$$ \ddot u + u = -\frac{m}{M^2} \frac{d}{du} U(1/u) . $$ {#eq:nwtn-binet-general}
Per il problema di Keplero questa è $\ddot u + u = mk/M^2$.
:::

::: proof
Per l'@eq:nwtn-m-polar, $\theta' = Mu^2/m$. Quindi $r' = -\dot u \, \theta'/u^2 = -(M/m)\dot u$ e $r'' = -(M/m)\ddot u \, \theta' = -(M^2/m^2) u^2 \ddot u$. L'equazione radiale $m r'' = -U'(r) + M^2/(mr^3)$ della @prop:nwtn-effective-potential diventa
$$ -\frac{M^2}{m} u^2 \ddot u = -U'(1/u) + \frac{M^2}{m} u^3 . $$
Dividi per $-M^2u^2/m$ e usa $\frac{d}{du} U(1/u) = -U'(1/u)/u^2$. Per $U = -k/r$, $U(1/u) = -ku$.
:::

::: lean prop:nwtn-binet
:::

## Le orbite sono coniche

::: theorem thm:nwtn-kepler-orbit (Le orbite del problema di Keplero)
Sia dato un moto del problema di Keplero con energia $E$ e $M > 0$, e sia
$$ p = \frac{M^2}{mk} , \qquad e = \sqrt{1 + \frac{2EM^2}{mk^2}} . $$ {#eq:nwtn-p-e}
Allora per un certo angolo $\theta_0$ l'orbita è la curva
$$ r = \frac{p}{1 + e\cos(\theta - \theta_0)} , $$ {#eq:nwtn-conic}
dove $1 + e\cos(\theta - \theta_0) > 0$. È una conica con un fuoco nel centro ed eccentricità $e$: una circonferenza se $e = 0$, un'ellisse se $E < 0$, una parabola se $E = 0$ e un ramo di iperbole se $E > 0$. Per $E < 0$ il semiasse maggiore è $a = -k/(2E)$, e $p = a(1 - e^2)$.
:::

::: proof
Le soluzioni di $\ddot u + u = 1/p$ sono $u = (1 + \varepsilon\cos\varphi)/p$ con $\varphi = \theta - \theta_0$, per costanti $\varepsilon \ge 0$ e $\theta_0$. Per l'energia della @prop:nwtn-effective-potential e $r' = -(M/m)\dot u$,
$$ E = \frac{M^2}{2m}(\dot u^2 + u^2) - ku = \frac{k}{2p}(1 + \varepsilon^2 + 2\varepsilon\cos\varphi) - \frac{k}{p}(1 + \varepsilon\cos\varphi) = \frac{k}{2p}(\varepsilon^2 - 1) , $$
poiché $M^2/(mp) = k$. Quindi $\varepsilon^2 = 1 + 2pE/k$, e $\varepsilon = e$.

Se $e = 0$, l'orbita è la circonferenza $r = p$. Sia $e > 0$ e $\theta_0 = 0$. Con $\psi = \theta + \pi$, l'@eq:nwtn-conic diventa $r = e(p/e)/(1 - e\cos\psi)$. Per il @thm:plr-conic questa è la conica con il fuoco nel polo, eccentricità $e$ e direttrice alla distanza $p/e$, ruotata di $\pi$. Per il @thm:fdx-eccentricity è un'ellisse, una parabola o un'iperbole a seconda che $e < 1$, $e = 1$ o $e > 1$, cioè a seconda che $E < 0$, $E = 0$ o $E > 0$. Per $e > 1$ il moto ha $r > 0$, il ramo attorno al fuoco per il @thm:plr-conic.

Il moto percorre tutta la curva. Poiché $r \ge p/(1 + e)$, l'energia limita la velocità, quindi su ogni intervallo di tempo limitato lo stato resta in un insieme compatto. Quindi la soluzione esiste per tutti i tempi (N4, @thm:exu-blowup). Inoltre $\theta' = M/(mr^2) > 0$. Se $\theta$ avesse un limite dove $1 + e\cos(\theta - \theta_0) > 0$, allora $r$ resterebbe limitato e $\theta'$ rimarrebbe sopra una costante positiva, una contraddizione. Lo stesso vale per $t \to -\infty$.

Per $e < 1$ i punti più vicino e più lontano hanno $r = p/(1 + e)$ e $r = p/(1 - e)$. La loro somma è $2a = 2p/(1 - e^2)$, e $1 - e^2 = -2pE/k$ dà $a = -k/(2E)$.
:::

::: lean thm:nwtn-kepler-orbit
:::

Su un'ellisse, $\theta' = M/(mr^2) \ge M/(m r_{\max}^2) > 0$, quindi il punto percorre l'ellisse infinite volte. Il suo semiasse minore è $b = a\sqrt{1 - e^2} = \sqrt{ap}$. L'energia fissa $a$, e poi il momento angolare fissa $e$. La @fig:nwtn-conics mostra i quattro tipi di orbita da una stessa condizione iniziale.

::: figure fig:nwtn-conics {fig=c8-nwtn-conics width=0.75}
Orbite di una massa unitaria nel campo $-\mathbf{x}/\lvert\mathbf{x}\rvert^3$ da $(1, 0)$ con velocità $(0, v)$. Qui $M = v$, $p = v^2$ ed $E = v^2/2 - 1$, quindi $e = \lvert v^2 - 1 \rvert$. Le velocità $1$, $1.2$, $\sqrt2$ e $1.6$ danno una circonferenza, l'ellisse di esempio, una parabola e un'iperbole, con $e = 0$, $0.44$, $1$ e $1.56$.
:::

## La terza legge di Keplero

::: proposition prop:nwtn-third-law (Terza legge di Keplero)
Un'orbita ellittica con semiasse maggiore $a$ ha periodo $T = 2\pi \sqrt{m a^3/k}$. Quindi $T^2 = 4\pi^2 a^3/(G m_0)$ attorno a un sole fisso di massa $m_0$, e $T^2 = 4\pi^2 a^3/(G(m_1 + m_2))$ per due corpi, con $a$ calcolato dall'orbita relativa.
:::

::: proof
La prima formula è l'@exr:nwtn-third-law: l'area $\pi ab$ è spazzata con la velocità areolare $M/(2m)$ del @cor:nwtn-areal. Poi poni $k = G m_0 m$, oppure $m = \mu$ e $k = G m_1 m_2$. La @sec:nwtn-kepler-equation fornisce una seconda dimostrazione.
:::

::: lean prop:nwtn-third-law
:::

::: example ex:nwtn-running-elements (Gli elementi dell'orbita di esempio)
L'orbita di esempio ha $m = k = 1$, $\mathbf{x}_0 = (1, 0, 0)$ e $\mathbf{v}_0 = (0, 1.2, 0)$. Allora $E = 0.72 - 1 = -0.28$ e $\mathbf{M} = (0, 0, 1.2)$. Quindi $p = 1.44$, $e^2 = 1 - 2 \cdot 0.28 \cdot 1.44 = 0.1936$ e $e = 0.44$. Poi $a = 1/0.56 = 25/14 = 1.785714$, $b = \sqrt{ap} = 1.603567$, $r_{\min} = p/(1 + e) = 1$ e $r_{\max} = p/(1 - e) = 2.571429$. Il periodo è $T = 2\pi (25/14)^{3/2} = 14.993321$. All'inizio $r = r_{\min}$, quindi $\theta_0 = 0$, e l'orbita è $r = 1.44/(1 + 0.44\cos\theta)$, come nella @fig:nwtn-opening.
:::

::: example ex:nwtn-escape (La velocità di fuga)
Un punto con $M > 0$ fugge all'infinito esattamente quando la sua orbita è una parabola o un'iperbole, cioè quando $E \ge 0$, oppure $\frac12 m v^2 \ge k/r$:
$$ v \ge v_{\mathrm{esc}} = \sqrt{\frac{2k}{mr}} = \sqrt{\frac{2Gm_0}{r}} . $$
Questa è $\sqrt2$ volte la velocità circolare dell'@ex:nwtn-circular. Nelle unità dell'orbita di esempio, in $r = 1$, è $\sqrt2 = 1.414214$, la velocità della parabola nella @fig:nwtn-conics.
:::

::: pitfall pit:nwtn-binet-zero (L'equazione di Binet richiede M > 0)
Per $M = 0$ l'angolo non cambia e $u$ non è una funzione di $\theta$. L'orbita sta su una semiretta uscente dal centro, non una conica, benché l'@eq:nwtn-p-e dia $p = 0$ ed $e = 1$.
:::

::: check chk:nwtn-kepler
1. Per $m = k = 1$, un moto ha $E = -0.5$ e $M = 1$. Trova $p$, $e$, $a$ e $T$.
2. Una cometa ha $e = 0.9$ e $r_{\min} = 0.5$ con $m = k = 1$. Trova $a$, $r_{\max}$ e $T$.
3. Quale orbita ha il periodo più lungo nel campo $-\mathbf{x}/\lvert\mathbf{x}\rvert^3$: la circonferenza di raggio 2, oppure l'orbita da $(1, 0)$ con velocità $(0, 1.3)$?
:::
