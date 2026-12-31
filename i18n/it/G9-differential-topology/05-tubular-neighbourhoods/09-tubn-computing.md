---
title: Quanto può essere spesso un tubo?
source: content/G9-differential-topology/05-tubular-neighbourhoods/09-tubn-computing.md
source_hash: "d35cc8cd"
translator: agent
reviewed_by: ""
---

Il @thm:tubn-tubular dà un tubo, ma non dice quanto sia spesso. Per una sottovarietà compatta di $\mathbb{R}^n$ esiste uno spessore massimo. È un numero che possiamo calcolare e che un programma può limitare da un insieme finito di punti.

## Il reach

Sia $S \subset \mathbb{R}^n$ una sottovarietà compatta senza bordo, non vuota. Sia $d(y)$ la distanza da $y$ a $S$ e sia $U_r$ l'insieme dei punti $y$ con $d(y) < r$. Ogni $y$ ha un punto più vicino $z \in S$, poiché $S$ è compatta. Allora $y - z$ è ortogonale a $T_zS$, perché $z$ è un punto critico della distanza da $y$ su $S$. Un punto $y$ può avere più punti più vicini: tutti i punti di una circonferenza sono più vicini al suo centro.

Il **reach di una sottovarietà** $S$ è l'estremo superiore $\tau$ dei numeri $r > 0$ tali che ogni punto di $U_r$ abbia un solo punto più vicino in $S$. Per un insieme di un punto $\tau = \infty$. Sia
$$ E(z, v) = z + v , \qquad N_r = \{ (z, v) : z \in S, \ v \perp T_zS, \ |v| < r \} . $$ {#eq:tubn-normal-discs}

Per due punti distinti $x$ e $y$ di $S$ sia $d(y - x, T_xS)$ la lunghezza della parte di $y - x$ ortogonale a $T_xS$. Sia
$$ \varrho(x, y) = \frac{|y - x|^2}{2 \, d(y - x, T_xS)} , $$ {#eq:tubn-federer}
e $\varrho(x, y) = \infty$ se il denominatore è $0$. Questo numero ha un significato nel piano che contiene $x$, $y$ e la parte normale di $y - x$. È il raggio della circonferenza per $y$ che tocca $T_xS$ in $x$.

::: theorem thm:tubn-reach (Reach) {lean="none: Mathlib has no reach of a set"}
Sia $S \subset \mathbb{R}^n$ compatta, non vuota e senza bordo, con reach $\tau$.

1. $\tau > 0$.
2. L'applicazione $E \colon N_\tau \to U_\tau$ è un diffeomorfismo.
3. Per nessun $r > \tau$ l'applicazione $E$ è iniettiva su $N_r$. Quindi $\tau$ è il massimo raggio costante di un tubo con dischi normali.
4. $\tau$ è l'estremo inferiore di $\varrho(x, y)$ su tutte le coppie di punti distinti di $S$. Questa è una formula di Federer [@federer1959].
:::

::: proof
*Parte 1.* Per il @thm:vbd-tubular $E$ è iniettiva su $N_\varepsilon$ per un certo $\varepsilon > 0$. Se $z$ e $z'$ sono punti più vicini di $y$ e $d(y) < \varepsilon$, allora $E(z, y - z) = E(z', y - z')$, quindi $z = z'$. Quindi $\tau \geq \varepsilon$.

*Parte 2.* Per $w \in U_\tau$ sia $\pi(w)$ il punto più vicino. L'applicazione $\pi$ è continua: se $w_j \to w$, ogni punto limite della successione $\pi(w_j)$ nella compatta $S$ è un punto più vicino di $w$, quindi è $\pi(w)$. L'applicazione $G(w) = (\pi(w), w - \pi(w))$ da $U_\tau$ a $N_\tau$ è continua con $E \circ G = \mathrm{id}$. Quindi è iniettiva, e poiché tutti e due i lati sono varietà di dimensione $n$, è aperta (@thm:exc-invariance-domain).

$G$ è suriettiva. Sia $z \in S$ e sia $u$ un versore ortogonale a $T_zS$. Sia $T$ l'insieme dei $t \in [0, \tau)$ con $(z, tu) \in G(U_\tau)$. Contiene $0$ ed è aperto. È anche chiuso in $[0, \tau)$. Per vederlo, sia $t_j \to t$ con $t_j \in T$. Allora $|z + t_ju - s| \geq t_j$ per ogni $s \in S$, quindi $|z + tu - s| \geq t$. Quindi $z$ è un punto più vicino di $z + tu$, ed è l'unico poiché $t < \tau$. Quindi $T = [0, \tau)$. Così $G$ è biiettiva, e $E$ è la sua inversa.

Il differenziale di $E$ è invertibile. Sia $a \mapsto x(a)$ una parametrizzazione locale di $S$ con $x(\mathbf{0}) = z$, e sia $(z, v) \in N_\tau$. La funzione $a \mapsto |z + v - x(a)|^2$ ha un minimo in $\mathbf{0}$, quindi la sua matrice delle derivate seconde è semidefinita positiva lì:
$$ g_{ij} - \langle x_{ij}, v \rangle \geq 0 , \qquad g_{ij} = \langle x_i, x_j \rangle . $$ {#eq:tubn-focal}
Qui gli indici indicano derivate parziali in $\mathbf{0}$. Questo vale per tutti i vettori normali di lunghezza minore di $\tau$, quindi anche per $\lambda v$ con un certo $\lambda > 1$. La matrice per $v$ è $(1 - \frac1\lambda) \, g$ più $\frac1\lambda$ volte la matrice per $\lambda v$, quindi è definita positiva. Sia $n_1(a), n_2(a), \dots$ una base dello spazio normale in $x(a)$ che dipende in modo liscio da $a$, e si usino le coordinate $(a, c)$ per $E = x(a) + \sum c_k n_k(a)$. Le derivate nelle direzioni $c_k$ generano lo spazio normale. La derivata nella direzione $a_i$ ha prodotto scalare con $x_j$
$$ g_{ij} + \sum_k c_k \langle \partial_i n_k, x_j \rangle = g_{ij} - \langle v, x_{ij} \rangle , $$ {#eq:tubn-focal-differential}
poiché $\langle n_k, x_j \rangle = 0$ per ogni $a$. Questa matrice è invertibile, quindi $dE$ è invertibile in $(z, v)$. Quindi $E$ è un diffeomorfismo.

*Parte 3.* Se $r > \tau$, esiste un punto $w \in U_r$ con due punti più vicini $z$ e $z'$. Allora $E(z, w - z) = E(z', w - z')$.

*Parte 4.* Sia $x \neq y$ e $\varrho = \varrho(x, y) < \infty$. Sia $u$ il versore nella direzione della parte normale di $y - x$, e $a = \langle y - x, u \rangle = d(y - x, T_xS)$. Per $t > 0$
$$ |x + tu - y|^2 = t^2 - 2ta + |y - x|^2 , $$ {#eq:tubn-ball}
e questo è minore di $t^2$ esattamente quando $t > \varrho$. Quindi per $t > \varrho$ il punto $x$ non è il più vicino a $x + tu$. Se $\varrho < \tau$, prendi $t$ fra i due: ciò contraddice la parte 2, in cui $x = \pi(x + tu)$. Quindi $\tau \leq \varrho(x, y)$ per tutte le coppie.

Ora sia $r > \tau$. Esiste un punto $w$ con $d(w) < r$ e due punti più vicini $x$ e $y$. Sia $v = w - x$. È normale a $S$ in $x$, e $|v| = |w - y| = d(w) > 0$. Quindi $|y - x|^2 = 2 \langle y - x, v \rangle \leq 2 \, d(w) \, d(y - x, T_xS)$, e $\varrho(x, y) \leq d(w) < r$. Quindi l'estremo inferiore è al più $\tau$.
:::

## Curvatura e colli di bottiglia

Due cose limitano un tubo: $S$ può curvarsi troppo in un punto, oppure due parti di $S$ possono avvicinarsi. La @fig:tubn-reach mostra tutti e due i casi su un'ellisse.

::: figure fig:tubn-reach {fig=g9-tubn-reach width=0.95}
L'ellisse con semiassi $2$ e $1$. (a) Segmenti normali di lunghezza $1/2$. Non si incontrano, e solo i due sull'asse maggiore toccano il limite. (b) Normali più lunghe di punti vicini all'estremo dell'asse maggiore: i vicini si incontrano a distanza circa $1/2$. (c) L'asse minore è un collo di bottiglia, e le sue normali si incontrano a distanza $1$.
:::

Sia $\dim S \geq 1$. Per un versore $e \in T_zS$ prendi una curva $\gamma$ in $S$ con $\gamma(0) = z$ e $\gamma'(0) = e$, e sia $k_z(e)$ la parte di $\gamma''(0)$ ortogonale a $T_zS$. In una parametrizzazione locale con $e = \sum e_i x_i$ è la parte normale di $\sum e_ie_j x_{ij}$, quindi non dipende da $\gamma$. Sia $\kappa$ il massimo di $|k_z(e)|$ su tutti gli $z$ e $e$. Per una curva è la curvatura massima. Un *collo di bottiglia* è un segmento fra due punti distinti di $S$ che è ortogonale a $S$ in tutte e due le estremità. I due punti con la massima distanza ne danno uno. Sia $\beta$ l'estremo inferiore delle lunghezze dei colli di bottiglia.

::: proposition prop:tubn-bottleneck (Reach, curvatura e colli di bottiglia) {lean="none: Mathlib has no reach of a set"}
Sia $S \subset \mathbb{R}^n$ compatta senza bordo, con $\dim S \geq 1$. Allora $\kappa > 0$, $\beta > 0$, e
$$ \tau = \min \Bigl( \frac{1}{\kappa}, \ \frac{\beta}{2} \Bigr) . $$ {#eq:tubn-reach-formula}
:::

::: proof
*La curvatura non è zero.* Sia $z$ un punto di $S$ con il massimo $|z|$. Non è $\mathbf{0}$, poiché $S$ ha più di un punto. Per una curva $\gamma$ come sopra la funzione $|\gamma(s)|^2$ ha un massimo in $s = 0$. Quindi la sua derivata prima $2\langle e, z \rangle$ è $0$ per ogni $e$, e $z$ è normale a $S$ in $z$. La derivata seconda dà $2 + 2\langle k_z(e), z \rangle \leq 0$. Quindi $|k_z(e)| \geq 1/|z|$, e $\kappa > 0$.

*Il reach non è maggiore.* Per un collo di bottiglia con estremità $x$ e $y$ il vettore $y - x$ è normale in $x$, quindi $\varrho(x, y) = |y - x|/2$, e $\tau \leq \beta/2$. Sia $\gamma$ una curva in $S$ come sopra. Allora $|\gamma(s) - z|^2 = s^2 + O(s^3)$, e la distanza da $\gamma(s) - z$ a $T_zS$ è $\frac12 s^2 |k_z(e)| + O(s^3)$. Quindi $\varrho(z, \gamma(s))$ tende a $1/|k_z(e)|$ per $s \to 0$, e $\tau \leq 1/\kappa$. In particolare $\beta > 0$.

*Una successione minimizzante.* Siano $(x_j, y_j)$ coppie con $\varrho(x_j, y_j) \to \tau$. Per compattezza possiamo supporre che $x_j \to x$ e $y_j \to y$.

*Caso $x = y$.* Vicino a $x$ scrivi $S$ come grafico su ognuno dei suoi spazi tangenti $T_{x'}S$: i punti sono $x' + w + \phi_{x'}(w)$ con $w \in T_{x'}S$. La formula di Taylor dà $|\phi_{x'}(w)| \leq \frac12 \kappa |w|^2 + c|w|^3$, con una costante $c$ unica per tutti gli $x'$ vicini a $x$. Quindi
$$ \varrho(x_j, y_j) \geq \frac{|w_j|^2}{\kappa |w_j|^2 + 2c|w_j|^3} . $$ {#eq:tubn-near-diagonal}
Quindi $\tau \geq 1/\kappa$.

*Caso $x \neq y$.* Allora $\varrho(x, y) = \tau$, poiché $\varrho$ è continua dove il suo denominatore non è $0$, e i denominatori restano lontani da $0$. Sia $u$ come nell'@eq:tubn-ball, e $w = x + \tau u$. Per questa formula $|w - y| = \tau = |w - x|$, e per la parte 2 del @thm:tubn-reach e per continuità $d(w) = \tau$. Quindi $x$ e $y$ sono punti più vicini di $w$, e $w - x$ e $w - y$ sono normali a $S$.

Se $\tau \geq 1/\kappa$, abbiamo finito. Altrimenti la matrice @eq:tubn-focal è definita positiva per tutti i vettori normali di lunghezza $\tau$, poiché $|\langle k_z(e), v \rangle| \leq \kappa\tau < 1$ per versori $e$. Quindi $E$ è un diffeomorfismo locale in $(x, w - x)$ e in $(y, w - y)$. Esistono applicazioni lisce $x(w')$ e $y(w')$ in $S$ per $w'$ vicino a $w$, tali che $w' - x(w')$ sia normale a $S$ in $x(w')$, e analogamente per $y$. Le lunghezze $d_x$ e $d_y$ di questi vettori normali hanno in $w$ i gradienti
$$ g_x = \frac{w - x}{\tau} , \qquad g_y = \frac{w - y}{\tau} , $$ {#eq:tubn-two-gradients}
poiché le derivate di $x(w')$ e $y(w')$ sono ortogonali ai vettori normali. Supponi che $g_x + g_y \neq \mathbf{0}$. Nella direzione $-(g_x + g_y)$ tutte e due le funzioni hanno derivata $-(1 + \langle g_x, g_y \rangle) < 0$. Quindi esiste un punto $w'$ vicino a $w$ con $d_x(w') < \tau$ e $d_y(w') < \tau$. Ha le due controimmagini $(x(w'), w' - x(w'))$ e $(y(w'), w' - y(w'))$ in $N_\tau$, e ciò contraddice la parte 2 del @thm:tubn-reach. Quindi $g_x = -g_y$. Il punto $w$ è il punto medio di $x$ e $y$, il segmento è un collo di bottiglia, e la sua lunghezza è $2\tau$. Quindi $\tau \geq \beta/2$.
:::

::: example ex:tubn-ellipse (L'ellisse)
Sia $S$ l'ellisse $x(\theta) = (2 \cos \theta, \sin \theta)$. La sua curvatura è
$$ \kappa(\theta) = \frac{2}{(4 \sin^2 \theta + \cos^2 \theta)^{3/2}} . $$ {#eq:tubn-ellipse-curvature}
è massima agli estremi $(\pm 2, 0)$ dell'asse maggiore, con valore $2$. Agli estremi di un collo di bottiglia le tangenti sono parallele, quindi gli estremi sono punti opposti $P$ e $-P$, e la normale in $P$ passa per il centro. Ciò avviene solo sugli assi. I colli di bottiglia hanno lunghezze $4$ e $2$, quindi $\beta/2 = 1$. Quindi $\tau = \min(\frac12, 1) = \frac12$. È la curvatura a decidere, non l'asse minore.
:::

::: example ex:tubn-torus-reach (Il toro)
Sia $S$ il toro dei punti a distanza $1$ da una circonferenza di raggio $2$. All'angolo $\varphi$ della circonferenza piccola le due curvature principali sono $1$ e $\cos \varphi / (2 + \cos \varphi)$ a meno di segni. Quindi $\kappa = 1$. La retta normale in un punto $x$ passa per il centro della sua circonferenza piccola e sta nel piano passante per $x$ e l'asse del toro. Quindi tutte e due le estremità di un collo di bottiglia stanno in un piano contenente l'asse. Lì $S$ è fatto dalle due circonferenze di raggio $1$ i cui centri distano $4$. I segmenti ortogonali a tutte e due le estremità sono i diametri delle due circonferenze, di lunghezza $2$, e i segmenti sulla retta dei centri, di lunghezze $2$, $4$ e $6$. Quindi $\beta = 2$. Quindi $\tau = \min(1, 1) = 1$. Su questo toro la curvatura, il corpo sottile e il foro stretto danno lo stesso limite.
:::

## Un limite da un campione

Supponi di conoscere un numero finito di punti di $S$ e gli spazi tangenti in essi. Per la parte 4 del @thm:tubn-reach ogni coppia dà un limite superiore per il reach.

::: algorithm alg:tubn-reach (Limite superiore per il reach)
Input: punti $x_1, \dots, x_m$ di $S$ con basi ortonormali degli spazi tangenti $T_{x_i}S$.

1. Per ogni coppia ordinata $(i, j)$ con $i \neq j$ calcola $w = x_j - x_i$ e la parte normale $w^\perp$, che è $w$ meno la sua proiezione su $T_{x_i}S$.
2. Sia $\varrho_{ij} = |w|^2 / (2|w^\perp|)$, oppure $\infty$ se $w^\perp = \mathbf{0}$.

Output: il più piccolo $\varrho_{ij}$, e una coppia per cui è raggiunto.
:::

Il lavoro è proporzionale a $m^2$. L'output non è mai minore di $\tau$, salvo errori di arrotondamento. Se i campioni diventano densi in $S$, gli output convergono a $\tau$: per $\varepsilon > 0$ esiste una coppia con $\varrho(x, y) < \tau + \varepsilon$, e punti campione vicini a $x$ e $y$ danno quasi lo stesso valore. Nessun campione finito dà un limite inferiore, perché $S$ può avere una piega acuta fra due punti campione. Gli spazi tangenti devono essere esatti. Se sono stimati dai punti, l'output può essere minore di $\tau$.

```go file=examples/G9/tubes/reach.go region=reach
// Sample is a point of a submanifold with an orthonormal basis of the
// tangent space at this point.
type Sample struct {
    Point   Vec
    Tangent []Vec
}

// Federer returns |y - x|^2 / (2 d), where d is the distance from y - x to
// the tangent space at the point x of p.
func Federer(p Sample, y Vec) float64 {
    w := y.Sub(p.Point)
    normal := w
    for _, e := range p.Tangent {
        normal = normal.Add(-w.Dot(e), e)
    }
    return w.Dot(w) / (2 * normal.Norm())
}

// Reach returns the smallest quotient over all ordered pairs, and the pair.
func Reach(s []Sample) (tau float64, i, j int) {
    tau = math.Inf(1)
    for k, p := range s {
        for l, q := range s {
            if k == l {
                continue
            }
            if r := Federer(p, q.Point); r < tau {
                tau, i, j = r, k, l
            }
        }
    }
    return tau, i, j
}
```

Per $2000$ punti sull'ellisse dell'@ex:tubn-ellipse a passi uguali di $\theta$ il programma trova $0.5000037$, per i punti $0$ e $1$. Possiamo verificare questo numero a mano. Il punto $(2, 0)$ e il punto $x(\theta)$ danno
$$ \varrho = \frac{4(1 - \cos \theta)^2 + \sin^2 \theta}{4(1 - \cos \theta)} = \frac12 + \frac34 (1 - \cos \theta) , $$ {#eq:tubn-ellipse-pair}
e per il primo passo $\theta = \pi/1000$ questo dà $0.5000037$. Per $1800$ punti sul toro l'output è $1$ salvo errori di arrotondamento, poiché il campione contiene punti opposti delle circonferenze minori.

## Un'isotopia ambientale in numeri

La dimostrazione del @thm:tubn-isotopy-extension è anche un metodo. Prendi una circonferenza nel piano con centro $c(t)$ e raggio $\rho(t)$. L'isotopia è $F_t(u) = c(t) + \rho(t)u$ per $|u| = 1$. La sua velocità nel punto $y = F_t(u)$ è $c'(t) + \rho'(t)u$, e questa formula si prolunga al piano:
$$ V_t(y) = \eta\Bigl( \frac{|y - c(t)|}{\rho(t)} \Bigr) \Bigl( c'(t) + \frac{\rho'(t)}{\rho(t)} \, (y - c(t)) \Bigr) . $$ {#eq:tubn-circle-field}
Qui $\eta$ è una funzione liscia che vale $1$ vicino a $1$ e $0$ fuori da $[\frac12, \frac32]$.

::: algorithm alg:tubn-flow (Isotopia ambientale per integrazione)
Input: un'isotopia $F_t$ di $S$ in $\mathbb{R}^n$, un campo $V_t$ con supporto compatto che prolunga la sua velocità, un punto $y$, il numero $N$ di passi.

1. Sia $y_0 = y$ e $\Delta = 1/N$.
2. Per $j = 0, \dots, N - 1$ calcola $y_{j+1}$ da $y_j$ con un passo di lunghezza $\Delta$ del metodo di Runge e Kutta per $y' = V_t(y)$ al tempo $t = j\Delta$.

Output: $y_N$, un'approssimazione di $\Phi_1(y)$. Gli stessi passi con $-\Delta$ e i tempi da $1$ a $0$ approssimano $\Phi_1^{-1}(y)$.
:::

```go file=examples/G9/tubes/flow.go region=flow
// Field is the velocity of the moving circle, extended to the plane. The
// extension is the scaling around the centre near the circle, and it is zero
// at the distances from the centre outside [r/2, 3r/2].
func (m Moving) Field(y Vec, t float64) Vec {
    c, dc := m.Centre(t)
    r, dr := m.Radius(t)
    w := y.Sub(c)
    cut := 1 - step(4*math.Abs(w.Norm()/r-1)-1)
    return Vec{}.Add(cut, dc.Add(dr/r, w))
}

// Flow moves the point y from the time a to the time b with n steps of the
// method of Runge and Kutta. Its inverse is the flow from b to a.
func (m Moving) Flow(y Vec, a, b float64, n int) Vec {
    h := (b - a) / float64(n)
    for i := 0; i < n; i++ {
        t := a + float64(i)*h
        k1 := m.Field(y, t)
        k2 := m.Field(y.Add(h/2, k1), t+h/2)
        k3 := m.Field(y.Add(h/2, k2), t+h/2)
        k4 := m.Field(y.Add(h, k3), t+h)
        y = y.Add(h/6, k1).Add(h/3, k2).Add(h/3, k3).Add(h/6, k4)
    }
    return y
}
```

Sia $c(t) = (3t, t)$ e $\rho(t) = 1 - t/2$. La circonferenza unitaria attorno all'origine si trasforma nella circonferenza di raggio $\frac12$ attorno a $(3, 1)$. Il supporto di $V_t$ sta nel disco di raggio $\frac32 \rho(t)$ attorno a $c(t)$, quindi i suoi punti hanno norma al più $\sqrt{10} \, t + \frac32 - \frac34 t$. Questo è massimo per $t = 1$, con valore $\sqrt{10} + \frac34 < 4$. Quindi tutti i campi hanno il loro supporto nella palla di raggio $4$ attorno all'origine. Il programma sposta $100$ punti della circonferenza con $100$ passi. L'errore massimo alla fine è $2.5 \cdot 10^{-14}$. Sposta anche una griglia del quadrato $[-5, 5]^2$ con passo $0.1$. I $5188$ punti di griglia fuori dalla palla non si muovono affatto. L'applicazione inversa nel tempo riporta tutti i punti di griglia, con $200$ passi ed errori al più $2.4 \cdot 10^{-7}$. Quindi il programma mostra ciò che dice il teorema: un diffeomorfismo di tutto il piano trasforma la prima circonferenza nella seconda, e in lontananza non accade nulla.

::: check chk:tubn-computing
1. Qual è il reach della sfera di raggio $r$ in $\mathbb{R}^n$? Calcola $\varrho(x, y)$ per tutte le coppie.
2. Qual è il reach dell'unione delle due circonferenze di raggio $1$ in un piano, con distanza $3$ fra i centri?
3. Un programma riceve $10$ punti di una curva con tangenti esatte e stampa $0.7$. Che cosa sai sul reach?
4. Nella @prop:tubn-bottleneck, quale dei due numeri decide per l'ellisse con semiassi $a > b$?
:::
