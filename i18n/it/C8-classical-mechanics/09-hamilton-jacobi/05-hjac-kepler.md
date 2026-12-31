---
title: Il problema di Keplero ancora una volta
source: content/C8-classical-mechanics/09-hamilton-jacobi/05-hjac-kepler.md
source_hash: "b580c4a0"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha risolto il problema di Keplero con il vettore di Runge-Lenz (@thm:nwtn-runge-lenz). Ora lo risolviamo nello spazio per separazione, e otteniamo coordinate canoniche in cui cinque delle sei variabili sono costanti [@goldsteinpoolesafko2002, Capitolo 10].

## Coordinate sferiche

Sia $U = -k/r$ con $k > 0$, e usa le coordinate sferiche $(r, \vartheta, \varphi)$, con l'angolo $\vartheta$ misurato dall'asse $x_3$. La funzione hamiltoniana è una catena (@prop:hjac-separation):
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{H_2}{r^2} \Bigr) - \frac kr , \qquad H_2 = p_\vartheta^2 + \frac{H_3^2}{\sin^2\vartheta} , \qquad H_3 = p_\varphi . $$ {#eq:hjac-spherical}
Qui $H_3$ è la componente $M_3$ del momento angolare $\mathbf{M}$, e $H_2 = \lvert\mathbf{M}\rvert^2$. La seconda affermazione vale perché $\lvert\mathbf{p}\rvert^2 = p_r^2 + \lvert\mathbf{M}\rvert^2/r^2$ per la @prop:cross-orthogonal. Come parametri prendiamo $E$, $M = \lvert\mathbf{M}\rvert$ e $M_3$. Supponi che
$$ \lvert M_3 \rvert < M , \qquad -\frac{mk^2}{2M^2} < E < 0 . $$ {#eq:hjac-kepler-domain}
Allora l'orbita è un'ellisse con $0 < e < 1$, e il suo piano non è il piano $x_3 = 0$. Il punto in cui il moto attraversa il piano $x_3 = 0$ verso l'alto è il nodo ascendente. Sia $\iota$ l'inclinazione, con $\cos\iota = M_3/M$ e $0 < \iota < \pi$.

Nel nodo ascendente $\vartheta$ decresce, quindi lì $p_\vartheta < 0$. Sia $r_{\min}$ il punto di inversione inferiore, e sia
$$ S = M_3\varphi + \int_\vartheta^{\pi/2}\sqrt{M^2 - \frac{M_3^2}{\sin^2s}}\,ds + \int_{r_{\min}}^r\sqrt{2mE + \frac{2mk}s - \frac{M^2}{s^2}}\,ds . $$ {#eq:hjac-kepler-s}

::: proposition prop:hjac-kepler (L'integrale completo del problema di Keplero) {lean="none: the integrals from the turning points are in Lean, but the angles of the orbit in space are not worked out there"}
Sull'insieme dove vale l'@eq:hjac-kepler-domain, con $p_r > 0$ e $p_\vartheta < 0$, la funzione $S$ è un integrale completo con parametri $(E, M, M_3)$. Sia $u$ l'anomalia eccentrica, e sia $f$ l'angolo al centro dal punto più vicino al corpo. Sia $\psi$ l'angolo dal nodo ascendente al corpo, e $h$ l'angolo dall'asse $x_1$ al nodo. Allora
$$ \frac{\partial S}{\partial E} = \frac T{2\pi}(u - e\sin u) , \qquad \frac{\partial S}{\partial M} = \psi - f , \qquad \frac{\partial S}{\partial M_3} = h . $$ {#eq:hjac-kepler-derivatives}
:::

::: proof
Per la @prop:hjac-separation $S$ è un integrale completo, e per il @lem:hjac-turning possiamo derivare sotto gli integrali.

*Il raggio.* Scrivi $r = a(1 - e\cos u)$ con $0 < u < \pi$. L'ultima radice nell'@eq:hjac-kepler-s è $w_r = \sqrt{mk/a}\;ae\sin u/r$, poiché il suo quadrato ha zeri in $a(1 \pm e)$. Per il secondo integrale poni $v = 1/r$ e usa $2mE + 2mkv - M^2v^2 = \frac{m^2k^2}{M^2}\bigl( e^2 - (\frac{M^2v}{mk} - 1)^2 \bigr)$. Gli integrali da $r_{\min}$ a $r$ sono
$$ \int\frac{m\,dr}{w_r} = \sqrt{\frac{ma^3}k}\,(u - e\sin u) , \qquad \int\frac{M\,dr}{r^2w_r} = \arccos\Bigl( \frac1e\Bigl( \frac{M^2}{mkr} - 1 \Bigr) \Bigr) . $$ {#eq:hjac-true-anomaly}
La radice è $T/(2\pi)$ per la @prop:nwtn-third-law, e il secondo integrale è $f$ per l'equazione della conica (@thm:nwtn-kepler-orbit).

*Gli angoli.* Per l'@exr:hjac-central l'integrale in $\vartheta$ ha derivata $\psi$ rispetto a $M$ e $-(\varphi - h)$ rispetto a $M_3$. Quindi $\partial S/\partial M = \psi - f$ e $\partial S/\partial M_3 = h$.
:::

Ora il @thm:hjac-jacobi dice tutto sul moto. La seconda e la terza funzione sono costanti: la direzione verso il punto più vicino e il nodo non si muovono. La prima funzione è $t + \text{const}$, che è l'equazione di Keplero (@prop:nwtn-kepler-equation). La @fig:hjac-kepler confronta questo con una soluzione numerica dell'equazione di Newton.

::: figure fig:hjac-kepler {fig=c8-hjac-kepler width=0.75}
L'orbita di esempio. La curva è una soluzione di Runge-Kutta dell'equazione di Newton. I punti vengono dagli integrali dell'@eq:hjac-central-motion, con passi uguali di $s$ nell'@eq:hjac-substitution. Tutti e due hanno $e = 0.44$. Per $U = -1/r$ la variabile $s$ è l'anomalia eccentrica $u$.
:::

## Variabili di Delaunay

La derivata rispetto a $E$ cresce di $T$ a ogni periodo. Un parametro migliore di $E$ lo trasforma in un angolo, che cresce di $2\pi$.

::: definition def:hjac-delaunay (Variabili di Delaunay) {lean="none: it needs the angles of the orbit in space from the complete integral of the Kepler problem, which is not in Lean"}
Sia $\mathcal{D}$ l'insieme degli stati $(\mathbf{x}, \mathbf{p})$ del problema di Keplero con $0 < e < 1$ e $\lvert M_3 \rvert < M$. Le **variabili di Delaunay** di uno stato in $\mathcal{D}$ sono i tre momenti
$$ \Lambda = \sqrt{mka} , \qquad M = \lvert\mathbf{M}\rvert , \qquad M_3 , $$ {#eq:hjac-delaunay}
e tre angoli modulo $2\pi$. L'anomalia media è $\ell = 2\pi(t - t_0)/T$, dove $t_0$ è un istante nel quale il corpo si trova nel punto più vicino. L'angolo $g$ è misurato nel piano dell'orbita dal nodo ascendente al punto più vicino, e $h$ dall'asse $x_1$ al nodo ascendente.
:::

In astronomia i momenti si scrivono $L$, $G$ e $H$. Qui $L$ è la lagrangiana e $H$ la funzione hamiltoniana, quindi usiamo lettere diverse.

::: proposition prop:hjac-delaunay (L'applicazione di Delaunay è canonica) {lean="none: it needs the complete integral of the Kepler problem, which is not in Lean"}
L'applicazione $(\mathbf{x}, \mathbf{p}) \mapsto (\ell, g, h, \Lambda, M, M_3)$ è un diffeomorfismo canonico da $\mathcal{D}$ su $(\mathbb{R}/2\pi\mathbb{Z})^3 \times \{0 < M < \Lambda, \lvert M_3 \rvert < M\}$, con la forma $d\ell \wedge d\Lambda + dg \wedge dM + dh \wedge dM_3$. In queste variabili
$$ H = -\frac{mk^2}{2\Lambda^2} , \qquad \ell' = \frac{mk^2}{\Lambda^3} = \frac{2\pi}T , $$ {#eq:hjac-delaunay-h}
e le altre cinque variabili sono costanti.
:::

::: proof
Da $E = -k/(2a)$ ottieni $H$. La sua derivata $mk^2/\Lambda^3 = \sqrt{k/(ma^3)}$ è $2\pi/T$.

*Dove $p_r > 0$ e $p_\vartheta < 0$.* Sostituisci $E = -mk^2/(2\Lambda^2)$ in $S$. Il risultato è una funzione generatrice con le nuovi momenti $\Lambda$, $M$, $M_3$. Per l'@eq:hjac-kepler-derivatives e la regola della catena, le sue derivate rispetto a questi momenti sono $u - e\sin u = \ell$, $\psi - f = g$ e $h$. Quindi l'applicazione, chiamala $\Delta$, lì è canonica per la @prop:hjac-generating.

*Dappertutto.* L'applicazione $\Delta$ è liscia su $\mathcal{D}$. Infatti $e\cos u = 1 - r/a$, $e\sin u = \mathbf{x} \cdot \mathbf{p}/\Lambda$ e $e > 0$ rendono $u$ e $\ell$ lisci. Gli angoli $g$ e $h$ sono angoli tra vettori lisci e non nulli. Sia $\sigma$ la differenza tra il pullback della forma e $\omega$. Il flusso di $H$ conserva $\omega$. L'applicazione $\Delta$ lo trasforma in $\ell \mapsto \ell + 2\pi s/T(\Lambda)$, il flusso dell'@eq:hjac-delaunay-h, che conserva la nuova forma. Quindi il flusso di $H$ conserva $\sigma$. Se $g \ne \pi/2$, allora da qualche parte sull'orbita si ha $0 < f < \pi$ e $\cos(f + g) > 0$, cioè $p_r > 0$ e $p_\vartheta < 0$. Lì $\sigma = 0$, e quindi $\sigma = 0$ lungo tutta l'orbita. Una piccola rotazione dello stato attorno a $\mathbf{M}$ cambia $g$, quindi gli stati con $g = \pi/2$ formano un insieme senza punti interni. E $\sigma$ è continua. Quindi $\sigma = 0$ su $\mathcal{D}$.

Un'applicazione canonica è un diffeomorfismo locale. I sei valori determinano l'ellisse, la sua posizione nello spazio e la posizione del corpo su di essa, e ogni valore nell'insieme dato si realizza. Quindi $\Delta$ è una biiezione, e quindi un diffeomorfismo.
:::

::: pitfall pit:hjac-delaunay (Dove le variabili non funzionano)
Per un'orbita circolare non esiste un punto più vicino, e $\ell$ e $g$ non sono definite. Se l'orbita sta nel piano $x_3 = 0$, non esiste un nodo, e $g$ e $h$ non sono definite. Per il moto in questo piano con $\mathbf{M} = M\mathbf{e}_3$, $0 < M < \Lambda$, usa le coppie $(\ell, \Lambda)$ e $(\varpi, M)$, dove $\varpi$ è l'angolo dall'asse $x_1$ al punto più vicino. La dimostrazione vale anche per queste coppie, con $S = M\theta + \int w_r\,dr$.
:::

::: algorithm alg:hjac-delaunay (Variabili di Delaunay da una posizione e un momento)
1. In ingresso: $m > 0$, $k > 0$, uno stato $(\mathbf{x}, \mathbf{p})$ con $\mathbf{x} \ne \mathbf{0}$
2. calcola $E = \lvert\mathbf{p}\rvert^2/(2m) - k/\lvert\mathbf{x}\rvert$, $\mathbf{M} = \mathbf{x} \times \mathbf{p}$ e $\mathbf{A} = \frac1m\mathbf{p} \times \mathbf{M} - k\,\mathbf{x}/\lvert\mathbf{x}\rvert$
3. fermati se $E \ge 0$, $\mathbf{M} = \mathbf{0}$, $\mathbf{A} = \mathbf{0}$ oppure $M_1 = M_2 = 0$: lo stato non appartiene a $\mathcal{D}$
4. poni $a = -k/(2E)$, $\Lambda = \sqrt{mka}$ e $M = \lvert\mathbf{M}\rvert$
5. sia $u$ l'angolo del vettore $(1 - \lvert\mathbf{x}\rvert/a, \; \mathbf{x} \cdot \mathbf{p}/\Lambda)$ e $e$ la sua lunghezza, e poni $\ell = u - e\sin u$
6. con $\mathbf{n} = (-M_2, M_1, 0)$, sia $h$ l'angolo di $(-M_2, M_1)$, e sia $g$ l'angolo di $\bigl( \mathbf{n} \cdot \mathbf{A}, \; (\mathbf{M} \times \mathbf{n}) \cdot \mathbf{A}/M \bigr)$
7. restituisci $(\ell, g, h, \Lambda, M, M_3)$ con gli angoli in $[0, 2\pi)$
:::

```go file=examples/C8/hamjac/hamjac.go region=delaunay

// Variables returns the Delaunay variables of the state (x, p) of a mass m in
// the potential energy -k/r. It fails if the orbit is not an ellipse with
// 0 < e < 1, or if its plane is the plane x3 = 0.
func Variables(m, k float64, x, p kepler.Vec) (Delaunay, error) {
    r := x.Norm()
    e := p.Dot(p)/(2*m) - k/r
    am := x.Cross(p)
    a := p.Cross(am).Scale(1 / m).Add(x.Scale(-k / r))
    if e >= 0 || am.Norm() == 0 || a.Norm() == 0 || (am[0] == 0 && am[1] == 0) {
        return Delaunay{}, ErrState
    }
    axis := -k / (2 * e)
    lambda := math.Sqrt(m * k * axis)
    ec, es := 1-r/axis, x.Dot(p)/lambda // e cos u and e sin u
    node := kepler.Vec{-am[1], am[0], 0}
    return Delaunay{
        L:      angle(math.Atan2(es, ec) - es),
        G:      angle(math.Atan2(am.Cross(node).Dot(a)/am.Norm(), node.Dot(a))),
        H:      angle(math.Atan2(am[0], -am[1])),
        Lambda: lambda, M: am.Norm(), M3: am[2],
    }, nil
}

// angle moves an angle to the interval [0, 2 pi).
func angle(x float64) float64 {
    x = math.Mod(x, 2*math.Pi)
    if x < 0 {
        x += 2 * math.Pi
    }
    if x >= 2*math.Pi {
        x = 0
    }
    return x
}

```

Nei casi esclusi i vettori nei passi 5 e 6 sono corti, e gli angoli hanno errori grandi.

::: example ex:hjac-running-delaunay (L'orbita di esempio)
Sia $m = k = 1$ e $a = 25/14$. Allora $\Lambda = \sqrt{25/14} = 1.336306$, $H = -1/(2\Lambda^2) = -0.28$ e $\ell' = \Lambda^{-3} = 0.419066$, che è $2\pi/14.993321$. L'orbita sta nel piano $x_3 = 0$, quindi per il @pit:hjac-delaunay le sue variabili sono $\ell$, $\varpi = 0$, $\Lambda$ e $M = 1.2$. Ruotala di $30$ gradi attorno all'asse $x_1$: $\mathbf{p}(0) = (0, 1.2\cos\frac\pi6, 0.6)$. Ora tutte e sei le variabili esistono. All'inizio $\ell = g = h = 0$, e $M_3 = 1.2\cos\frac\pi6 = 1.039230$.
:::

La @fig:hjac-delaunay confronta due angoli lungo questa orbita.

::: figure fig:hjac-delaunay {fig=c8-hjac-delaunay width=0.8}
Due periodi dell'orbita di esempio lungo una soluzione di Runge-Kutta. L'anomalia media $\ell$ (in colore), dal passo 5 dell'@alg:hjac-delaunay, cresce lungo una retta di pendenza $0.419066$. L'angolo $f$ al centro (linea tratteggiata) cresce rapidamente vicino al punto più vicino e lentamente lontano da lì. Tutti e due crescono di $2\pi$ a ogni periodo.
:::

Le variabili sono più utili quando $H$ è un po' diversa da quella del problema di Keplero, per esempio per la Luna. Allora tutte tranne $\ell$ cambiano lentamente. La @def:kam-averaging-principle descrive questi lenti cambiamenti, e la @prop:kam-homological mostra quali termini di una piccola perturbazione possono essere eliminati al primo ordine.

::: check chk:hjac-kepler
1. Trova $\Lambda$ e $\ell'$ per $m = k = 1$ e un'orbita circolare di raggio $r_0$. Quali delle variabili di Delaunay esistono per un'orbita circolare?
2. Esprimi $e$ in termini di $\Lambda$ e $M$.
3. Qual è la forma delle orbite con $M_3 = 0$ e $M > 0$? Quali di esse appartengono a $\mathcal{D}$?
:::
