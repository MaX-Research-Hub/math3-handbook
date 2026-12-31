---
title: Metriche riemanniane
source: content/G4-manifolds/07-tensors-lie-derivative/03-tlie-metrics.md
source_hash: "1c7a3911"
translator: agent
reviewed_by: ""
---

Un [[inner-product|prodotto scalare]] su uno spazio vettoriale misura lunghezze e angoli. Una metrica riemanniana ne mette uno su ogni spazio tangente di una varietà e richiede che vari in modo liscio con il punto.

::: definition def:tlie-riemannian-metric (Metrica riemanniana)
Una **metrica riemanniana** su una varietà liscia $M$ è un campo tensoriale covariante simmetrico liscio $g$ di ordine $2$ su $M$ che è definito positivo in ogni punto: $g_p(v, v) > 0$ per ogni $p \in M$ e ogni $v \ne 0$ in $T_pM$.
:::

::: lean def:tlie-riemannian-metric
:::

::: definition def:tlie-riemannian-manifold (Varietà riemanniana)
Una **varietà riemanniana** è una coppia $(M, g)$ formata da una varietà liscia $M$ e una metrica riemanniana $g$ su $M$.
:::

::: lean def:tlie-riemannian-manifold
:::

Scrivi $\langle v, w \rangle_g = g_p(v, w)$ e $\lvert v \rvert_g = \sqrt{g_p(v, v)}$ per $v, w \in T_pM$. In una carta,
$$ g = \sum_{i, j} g_{ij} \, dx^i \, dx^j , \qquad g_{ij} = g\Big( \frac{\partial}{\partial x^i}, \frac{\partial}{\partial x^j} \Big) , $$ {#eq:tlie-metric-components}
con i prodotti simmetrici dell'@eq:tlie-symmetric-product. In ogni punto la matrice $(g_{ij})$ è simmetrica e [[positive-definite|definita positiva]], e i suoi elementi sono funzioni lisce. La metrica euclidea di $\mathbb{R}^n$ è $\bar{g} = (dx^1)^2 + \dots + (dx^n)^2$, il prodotto scalare in ogni punto. In coordinate polari è $dr^2 + r^2 \, dt^2$, per l'@eq:tlie-polar-metric.

## Metriche indotte

La maggior parte delle metriche di questo capitolo viene da $\mathbb{R}^N$. Un vettore tangente a una sottovarietà di $\mathbb{R}^N$ è un vettore di $\mathbb{R}^N$, quindi il prodotto scalare lo misura. In generale, una metrica ha un pullback con ogni immersione (la @def:sie-immersion).

::: proposition prop:tlie-induced-metric (Metriche indotte) {lean="none: this library has not stated it yet"}
Sia $F \colon M \to N$ un'immersione e $h$ una metrica riemanniana su $N$. Allora $F^*h$ è una metrica riemanniana su $M$. In particolare, una sottovarietà regolare $M \subseteq \mathbb{R}^N$ ha la metrica $\iota^*\bar{g}$, con $\iota^*\bar{g}(v, w) = v \cdot w$ per $v, w \in T_pM \subseteq \mathbb{R}^N$. Se $\psi$ è l'inversa di una carta di $M$, le sue componenti sono
$$ g_{ij} = \frac{\partial \psi}{\partial u^i} \cdot \frac{\partial \psi}{\partial u^j} . $$ {#eq:tlie-induced-components}
:::

::: proof
Il campo tensoriale $F^*h$ è liscio e simmetrico, per l'@eq:tlie-pullback-tensor. Per $v \ne 0$ in $T_pM$, $dF_p(v) \ne 0$ poiché $dF_p$ è iniettiva, quindi $(F^*h)_p(v, v) = h(dF_p v, dF_p v) > 0$. Per l'inclusione $\iota$, $d\iota_p$ manda $v \in T_pM$ in se stesso come vettore di $\mathbb{R}^N$ (la @prop:sie-tangent-subspace). Nella carta, $\partial/\partial u^i$ va nella colonna $\partial\psi/\partial u^i$ di $D\psi$, e questo dà l'@eq:tlie-induced-components.
:::

La metrica $\iota^*\bar{g}$ è la **metrica indotta** della sottovarietà. La **metrica rotonda** della sfera $S^n$ è la metrica indotta da $\mathbb{R}^{n + 1}$. In longitudine e latitudine $(\theta, \varphi)$ è $\cos^2\varphi \, d\theta^2 + d\varphi^2$, per l'@eq:tlie-induced-components, che è l'@eq:ffm-sphere di G3. Nella carta stereografica ha una forma semplice.

::: proposition prop:tlie-round-metric (La metrica rotonda nella carta stereografica) {lean="none: this library has not stated it yet"}
Nella carta stereografica $\varphi_N$ dell'@eq:smf-stereographic, con le coordinate $(u, v)$, la metrica rotonda di $S^2$ è
$$ g = \frac{4 \, (du^2 + dv^2)}{(1 + u^2 + v^2)^2} . $$ {#eq:tlie-round-metric}
:::

::: proof
Poni $D = 1 + u^2 + v^2$. L'inversa della carta è
$$ \psi(u, v) = \Big( \frac{2u}{D}, \ \frac{2v}{D}, \ 1 - \frac{2}{D} \Big) . $$
Il punto appartiene a $S^2$, e $\varphi_N(\psi(u, v)) = (u, v)$, poiché $1 - z = 2/D$. Le sue derivate parziali sono
$$ \frac{\partial\psi}{\partial u} = \frac{1}{D^2} \big( 2D - 4u^2, \ -4uv, \ 4u \big) , \qquad \frac{\partial\psi}{\partial v} = \frac{1}{D^2} \big( -4uv, \ 2D - 4v^2, \ 4v \big) . $$
Allora $D^4 g_{11} = (2D - 4u^2)^2 + 16u^2v^2 + 16u^2 = 4D^2 - 16u^2 D + 16u^2(u^2 + v^2 + 1) = 4D^2$. Allo stesso modo $D^4 g_{22} = 4D^2$, e
$$ D^4 g_{12} = -4uv(2D - 4u^2) - 4uv(2D - 4v^2) + 16uv = -16uvD + 16uv(u^2 + v^2 + 1) = 0 . $$
Quindi $g_{11} = g_{22} = 4/D^2$ e $g_{12} = 0$, per l'@eq:tlie-induced-components.
:::

La matrice dell'@eq:tlie-round-metric è un multiplo dell'identità, quindi la carta conserva gli angoli: è l'applicazione conforme della @prop:ffm-stereographic-conformal. Non conserva le lunghezze. Un vettore nel punto $(u, v)$ con lunghezza euclidea $\ell$ ha lunghezza $2\ell/D$ sulla sfera. Vicino a $0$ la sfera misura il doppio del piano, e lontano da $0$ misura molto meno. La @fig:tlie-round-metric mostra l'effetto sulle circonferenze: circonferenze di uno stesso raggio su $S^2$ diventano circonferenze nel piano che crescono man mano che i loro centri si allontanano da $0$.

::: figure fig:tlie-round-metric {fig=g4-tlie-round-metric width=1.0}
La metrica rotonda nella carta stereografica. (a) Cinque circonferenze su $S^2$ dello stesso raggio $0.3$, misurate sulla sfera, centrate su un meridiano alle latitudini $-90°$, $-55°$, $-20°$, $15°$ e $50°$. (b) Le loro immagini con $\varphi_N$. Le immagini sono circonferenze. Per circonferenze piccole il raggio è vicino a $0.3 \, D/2$, con $D = 1 + u^2 + v^2$ nell'immagine del centro. I raggi crescono da circa $0.15$ all'origine a circa $1.56$ alla latitudine $50°$, dove $0.3 \, D/2$ vale solo $1.28$.
:::

Il toro ha due metriche che confrontiamo. Il toro di rotazione con raggi $a > b > 0$ (l'@eq:smf-torus) riceve da $\mathbb{R}^3$ la metrica
$$ g_{\mathrm{rev}} = (a + b\cos v)^2 \, du^2 + b^2 \, dv^2 $$ {#eq:tlie-torus-metric}
negli angoli $(u, v)$, per l'@exr:tlie-torus-metric. Il prodotto $S^1 \times S^1 \subseteq \mathbb{R}^4$ di due circonferenze unitarie è l'immagine di $(u, v) \mapsto (\cos u, \sin u, \cos v, \sin v)$. Le sue derivate parziali sono ortonormali, quindi la sua metrica indotta è
$$ g_{\mathrm{flat}} = du^2 + dv^2 . $$ {#eq:tlie-flat-torus}
Tutte e due sono metriche su una stessa varietà, il toro $T^2$, con le stesse carte angolari. In $g_{\mathrm{flat}}$ la parametrizzazione con gli angoli manda ogni quadrato aperto piccolo su un insieme aperto di $T^2$ senza cambiare alcuna lunghezza. Il toro piatto è il quadrato con i lati opposti incollati, la superficie astratta dell'@ex:egr-flat-torus. In $g_{\mathrm{rev}}$ le circonferenze $v = \text{const}$ hanno lunghezze $2\pi(a + b\cos v)$, che variano con $v$. I riquadri (b) e (c) della @fig:tlie-opening mostrano la differenza, e l'@exr:tlie-tori-not-isometric dimostra che nessuna applicazione trasforma una metrica nell'altra.

## Ogni varietà ha una metrica

I prodotti scalari su uno spazio vettoriale formano un cono convesso. Se $g_1$ e $g_2$ sono prodotti scalari e $s, t \ge 0$ non sono tutti e due $0$, allora $s g_1 + t g_2$ è un prodotto scalare, poiché $s g_1(v, v) + t g_2(v, v) > 0$ per $v \ne 0$. Una partizione dell'unità fa queste somme con metriche locali.

::: theorem thm:tlie-metric-exists (Esistenza delle metriche riemanniane) {lean="none: this library has Riemannian metrics and smooth partitions of unity, but not this result"}
Ogni varietà liscia $M$ ammette una metrica riemanniana.
:::

::: proof
Siano $(U_\alpha, \varphi_\alpha)$ le carte di un atlante di $M$. Su $U_\alpha$, il pullback $g_\alpha = \varphi_\alpha^* \bar{g}$ della metrica euclidea è una metrica riemanniana, per la @prop:tlie-induced-metric, poiché una carta è un diffeomorfismo sulla sua immagine. Per il @thm:pou-partition-exists esiste una partizione dell'unità liscia $(\psi_\alpha)$ con $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$. Poni
$$ g = \sum_\alpha \psi_\alpha \, g_\alpha , $$ {#eq:tlie-glued-metric}
dove $\psi_\alpha g_\alpha$ significa $0$ fuori da $U_\alpha$. Ogni termine è un campo tensoriale simmetrico liscio di ordine $2$ su $M$: su $U_\alpha$ è liscio, ed è $0$ sull'insieme aperto $M \setminus \operatorname{supp}\psi_\alpha$. I supporti sono localmente finiti, quindi vicino a ogni punto solo un numero finito di termini non è $0$, e $g$ è liscia e simmetrica. In $p$, ogni termine $\psi_\alpha(p) g_\alpha(v, v)$ è almeno $0$. Almeno un $\psi_\alpha(p)$ è positivo, poiché i $\psi_\alpha(p)$ hanno somma $1$. Per $v \ne 0$ quel termine è positivo, quindi $g_p(v, v) > 0$.
:::

Questa è la metrica del fibrato dell'@eq:vbd-bundle-metric del Capitolo 6 per il fibrato $E = TM$ con le banalizzazioni delle carte. La @fig:tlie-metric-glue mostra la costruzione su $S^1$, con due carte. La metrica del teorema dipende da molte scelte, e una varietà ha molte metriche. La geometria riemanniana di G8 studia quali proprietà di $(M, g)$ dipendono da $g$.

::: figure fig:tlie-metric-glue {fig=g4-tlie-metric-glue width=1.0}
Una metrica su $S^1$ incollata da due carte, nell'angolo $\theta$. (a) Una partizione dell'unità $\psi_1 + \psi_2 = 1$, con $\psi_1 = 0$ vicino al polo nord $\theta = \pi/2$ e $\psi_2 = 0$ vicino al polo sud $\theta = -\pi/2$. (b) Le metriche delle carte stereografiche dal nord e dal sud, $g_1 = d\theta^2/(1 - \sin\theta)^2$ e $g_2 = d\theta^2/(1 + \sin\theta)^2$, ognuna definita fuori da un polo, e la metrica incollata $g = (\psi_1 / (1 - \sin\theta)^2 + \psi_2 / (1 + \sin\theta)^2) \, d\theta^2$, che è liscia e positiva su tutta $S^1$.
:::

## Lunghezze e distanze

::: definition def:tlie-length (Lunghezza di una curva)
Sia $(M, g)$ una varietà riemanniana e sia $\gamma \colon [a, b] \to M$ liscia a tratti. La sua lunghezza è
$$ L_g(\gamma) = \int_a^b \lvert \gamma'(t) \rvert_g \, dt , $$ {#eq:tlie-length}
la somma degli integrali sugli intervalli di una partizione su cui $\gamma$ è liscia.
:::

::: lean def:tlie-length
:::

In una carta, $\lvert \gamma'(t) \rvert_g = \big( \sum_{i, j} g_{ij}(\gamma(t)) \, (\gamma^i)'(t) \, (\gamma^j)'(t) \big)^{1/2}$. Un cambio di parametro non cambia la lunghezza, per la regola di sostituzione, poiché la velocità viene moltiplicata per $\lvert \phi'(s) \rvert$. Per la metrica indotta di una sottovarietà di $\mathbb{R}^N$, $\lvert \gamma'(t) \rvert_g$ è la lunghezza euclidea di $\gamma'(t)$. Quindi $L_g(\gamma)$ è la [[arc-length|lunghezza d'arco]] di $\gamma$ come curva in $\mathbb{R}^N$, e su una superficie di G3 è la lunghezza della @def:ffm-length. Nella carta stereografica, la circonferenza di raggio $\rho$ centrata in $0$ ha velocità $2\rho/(1 + \rho^2)$ rispetto alla metrica @eq:tlie-round-metric quando è percorsa come $t \mapsto (\rho\cos t, \rho\sin t)$, con velocità $\rho$ nel piano. Quindi la sua lunghezza su $S^2$ è $4\pi\rho/(1 + \rho^2)$. Questa è una circonferenza di latitudine, e la circonferenza unitaria è l'equatore, di lunghezza $2\pi$.

In generale l'integrale non ha una forma chiusa, e lo calcoliamo con la regola di Simpson.

::: algorithm alg:tlie-length (La lunghezza di una curva in una carta)
In ingresso: le componenti $g_{ij}$ di una metrica in una carta, come funzioni di $\mathbf{x}$; una curva liscia $\mathbf{c} \colon [a, b] \to \mathbb{R}^n$ nella carta con la sua velocità $\mathbf{c}'$; un numero pari $m$ di intervalli.

1. Poni $h = (b - a)/m$ e $t_k = a + kh$ per $k = 0, \dots, m$.
2. Calcola le velocità $s_k = \big( \mathbf{c}'(t_k)^{\mathsf T} \, G(\mathbf{c}(t_k)) \, \mathbf{c}'(t_k) \big)^{1/2}$, con la matrice $G = (g_{ij})$.
3. Restituisci $\frac{h}{3} \big( s_0 + 4s_1 + 2s_2 + 4s_3 + \dots + 2s_{m - 2} + 4s_{m - 1} + s_m \big)$.

In uscita: un'approssimazione di $L_g(\mathbf{c})$. Se la velocità è liscia su $[a, b]$, l'errore è $O(h^4)$.
:::

```go file=examples/G4/metric/metric.go region=length
// Metric is a Riemannian metric on an open set of R^n, given by its matrix of components g_ij(x) at the point x.
type Metric func(x []float64) [][]float64

// Curve is a smooth curve in a chart: it returns the point c(t) and the velocity c'(t).
type Curve func(t float64) (x, v []float64)

// Speed returns |v|_g = sqrt(g_ij(x) v^i v^j), the length of the vector v at x for the metric g.
func Speed(g Metric, x, v []float64) float64 {
    G := g(x)
    s := 0.0
    for i := range v {
        for j := range v {
            s += G[i][j] * v[i] * v[j]
        }
    }
    return math.Sqrt(s)
}

// Length returns the length of the curve c on [a, b] for the metric g, by Simpson's rule with n subintervals
// (n is rounded up to an even number).
func Length(g Metric, c Curve, a, b float64, n int) float64 {
    if n%2 == 1 {
        n++
    }
    h := (b - a) / float64(n)
    s := 0.0
    for k := 0; k <= n; k++ {
        x, v := c(a + float64(k)*h)
        w := 2.0
        if k == 0 || k == n {
            w = 1
        } else if k%2 == 1 {
            w = 4
        }
        s += w * Speed(g, x, v)
    }
    return s * h / 3
}

// ImageLength returns the length of the polygon through the points psi(c(t_k)) for n + 1 equally spaced times on
// [a, b], an approximation of the length of the image of c under a map psi into R^N.
func ImageLength(psi func(x []float64) []float64, c Curve, a, b float64, n int) float64 {
    h := (b - a) / float64(n)
    x0, _ := c(a)
    p := psi(x0)
    s := 0.0
    for k := 1; k <= n; k++ {
        x, _ := c(a + float64(k)*h)
        q := psi(x)
        d := 0.0
        for i := range q {
            d += (q[i] - p[i]) * (q[i] - p[i])
        }
        s += math.Sqrt(d)
        p = q
    }
    return s
}
```

I test verificano le circonferenze di latitudine nella carta stereografica rispetto a $4\pi\rho/(1 + \rho^2)$, e le circonferenze $u = \text{const}$ e $v = \text{const}$ del toro di rotazione rispetto a $2\pi b$ e $2\pi(a + b\cos v)$. Per una curva senza forma chiusa, confrontano la lunghezza data dalla metrica con la lunghezza dell'immagine della curva in $\mathbb{R}^3$, calcolata come lunghezza di un poligono fine. I due valori coincidono a $10^{-9}$, come prevede la @prop:tlie-induced-metric.

Il cammino più breve da $p$ a $q$ definisce la loro distanza.

::: definition def:tlie-riemannian-distance (Distanza riemanniana)
Sia $(M, g)$ una varietà riemanniana connessa. La **distanza riemanniana** di $p, q \in M$ è
$$ d_g(p, q) = \inf \{ L_g(\gamma) : \gamma \text{ è una curva liscia a tratti da } p \text{ a } q \} . $$ {#eq:tlie-distance}
:::

::: lean def:tlie-riemannian-distance
:::

Su $\mathbb{R}^n$ con $\bar{g}$, $d_g(p, q) = \lVert p - q \rVert$, poiché il segmento è la curva più breve. Sulla sfera rotonda $S^2$ la distanza è l'angolo $\arccos(p \cdot q)$ tra i due punti, la lunghezza dell'arco minore di una circonferenza massima (@exr:tlie-sphere-distance). La @fig:tlie-distance confronta questo arco con un'altra curva tra gli stessi due punti.

::: figure fig:tlie-distance {fig=g4-tlie-distance width=1.0}
Due curve sulla sfera rotonda $S^2$ tra i punti $p$ e $q$ della latitudine $45°$ le cui longitudini differiscono di $90°$. (a) L'arco della circonferenza di latitudine, di lunghezza $\pi/(2\sqrt{2}) \approx 1.1107$, e l'arco della circonferenza massima per $p$ e $q$, di lunghezza $\pi/3 \approx 1.0472$. (b) Le stesse curve nella carta stereografica, dove la circonferenza massima è un arco di circonferenza e la circonferenza di latitudine è un arco attorno all'origine. La circonferenza massima sembra più lunga nella carta, ma la metrica @eq:tlie-round-metric la pesa meno.
:::

::: theorem thm:tlie-distance-metrizes (La distanza riemanniana induce la topologia) {lean="none: the proof is long and is left to a later pass"}
Sia $(M, g)$ una varietà riemanniana connessa. Allora $d_g$ è una [[metric-space|metrica]] su $M$, e gli insiemi aperti dello spazio metrico $(M, d_g)$ sono gli insiemi aperti di $M$.
:::

::: proof
Due punti qualsiasi $p$ e $q$ sono uniti da una curva liscia a tratti. I punti che $p$ può raggiungere in questo modo formano un insieme aperto, poiché ogni punto di una palla in una carta raggiunge il suo centro lungo un segmento nella carta. Gli altri punti formano un insieme aperto per lo stesso motivo. Poiché $M$ è connessa, tutti i punti sono raggiunti, e $d_g(p, q)$ è finita. Una curva costante dà $d_g(p, p) = 0$. Invertire una curva dà $d_g(p, q) = d_g(q, p)$, e seguire una curva con un'altra dà la disuguaglianza triangolare.

Fissa $p$ e una carta $\varphi$ in $p$ con $\varphi(p) = 0$ la cui immagine contiene la palla chiusa $\bar{B}_r$ di raggio $r$ centrata in $0$. Poni $W = \varphi^{-1}(B_r)$. Nella carta, $(\mathbf{x}, \mathbf{v}) \mapsto \lvert \mathbf{v} \rvert_g$ è continua e positiva sul compatto $\bar{B}_r \times S^{n - 1}$. Siano $c > 0$ e $C$ il suo valore minimo e il suo valore massimo. Per omogeneità,
$$ c \, \lVert \mathbf{v} \rVert \le \lvert \mathbf{v} \rvert_g \le C \, \lVert \mathbf{v} \rVert \qquad \text{in ogni punto di } \bar{B}_r . $$ {#eq:tlie-compare-norms}

Sia $\gamma$ una curva liscia a tratti da $p$ a $q$. Se $\gamma$ resta in $W$, allora $L_g(\gamma) \ge c$ volte la lunghezza euclidea di $\varphi \circ \gamma$, che è almeno $\lVert \varphi(q) \rVert$. Altrimenti sia $t^*$ il primo istante con $\gamma(t^*) \notin W$. L'insieme $\varphi^{-1}(\bar{B}_r)$ è compatto, quindi è chiuso nello spazio di Hausdorff $M$. Contiene $\gamma(t)$ per $t < t^*$, quindi contiene $\gamma(t^*)$, e $\lVert \varphi(\gamma(t^*)) \rVert = r$. La parte di $\gamma$ fino a $t^*$ ha lunghezza almeno $cr$. In tutti e due i casi $L_g(\gamma) \ge c \min(r, \lVert \varphi(q) \rVert)$, con $\lVert \varphi(q) \rVert$ interpretato come $r$ quando $q \notin W$. Il segmento $s \mapsto \varphi^{-1}(s\varphi(q))$ dà la maggiorazione. Quindi
$$ d_g(p, q) \ge c \, \min(r, \lVert \varphi(q) \rVert) , \qquad d_g(p, q) \le C \, \lVert \varphi(q) \rVert \ \text{ per } q \in W . $$ {#eq:tlie-distance-bounds}
Per $q \ne p$ in $W$, $\varphi(q) \ne 0$, e per $q \notin W$ la prima limitazione è $cr$. Quindi $d_g(p, q) > 0$, e $d_g$ è una metrica.

Per l'@eq:tlie-distance-bounds, la palla $B_{d}(p, \varepsilon)$ della metrica $d_g$ è contenuta in $\varphi^{-1}(B_{\varepsilon/c})$ quando $\varepsilon \le cr$, e contiene $\varphi^{-1}(B_{\varepsilon/C})$ quando $\varepsilon \le Cr$. Sia $U$ aperto in $M$ e $p \in U$. Scegli la carta dentro $U$. Allora $B_d(p, \varepsilon) \subseteq U$ per $\varepsilon$ piccolo, quindi $U$ è aperto per $d_g$. Viceversa, sia $q \in B_d(p, \rho)$ e $\delta = \rho - d_g(p, q)$. Per la seconda inclusione in $q$, la palla $B_d(q, \delta)$ contiene una palla di una carta attorno a $q$, e $B_d(q, \delta) \subseteq B_d(p, \rho)$ per la disuguaglianza triangolare. Quindi ogni palla di $d_g$ è aperta in $M$, e così ogni insieme che è aperto per $d_g$.
:::

Ogni varietà ha una metrica per il @thm:tlie-metric-exists, e ogni sua componente è aperta e connessa. Su una componente, $d_g$ induce la topologia. Tra due punti di componenti diverse poni la distanza $1$, e sostituisci $d_g$ con $\min(d_g, 1)$. Il risultato è una metrica che induce la topologia di $M$. Quindi ogni varietà liscia è uno [[metrizable-space|spazio metrizzabile]], come chiedeva l'@exr:metz-manifold di G1. Per le varietà topologiche, G1 ottiene lo stesso risultato dal teorema di Urysohn senza alcuna metrica.

## Isometrie

::: definition def:tlie-isometry (Isometria)
Siano $(M, g)$ e $(N, h)$ varietà riemanniane. Un'**isometria tra varietà riemanniane** è un diffeomorfismo $F \colon M \to N$ con $F^*h = g$, tale che $\langle dF_p v, dF_p w \rangle_h = \langle v, w \rangle_g$ per ogni $p$ e ogni $v, w \in T_pM$. Un diffeomorfismo locale con $F^*h = g$ è un'isometria locale.
:::

::: lean def:tlie-isometry
:::

Un'isometria conserva le lunghezze delle curve, poiché $\lvert (F \circ \gamma)'(t) \rvert_h = \lvert dF(\gamma'(t)) \rvert_h = \lvert \gamma'(t) \rvert_g$. Manda le curve da $p$ a $q$ sulle curve da $F(p)$ a $F(q)$, quindi conserva le distanze: $d_h(F(p), F(q)) = d_g(p, q)$. Le isometrie di $(M, g)$ su se stessa formano un gruppo con la composizione.

::: example ex:tlie-sphere-isometries (Isometrie della sfera)
Sia $A$ una matrice ortogonale $3 \times 3$. L'applicazione lineare $A$ conserva il prodotto scalare, quindi manda $S^2$ su se stessa, e la sua restrizione $F$ è un diffeomorfismo di $S^2$. Il suo differenziale è $A$ stessa, sui vettori tangenti a $S^2$. Quindi $\langle dF v, dF w \rangle = Av \cdot Aw = v \cdot w$, e $F$ è un'isometria della metrica rotonda. Le rotazioni attorno a un asse e l'applicazione antipodale $\mathbf{x} \mapsto -\mathbf{x}$ sono esempi.
:::

::: example ex:tlie-so3-metric (La metrica del gruppo delle rotazioni)
Il gruppo $\mathrm{SO}(3)$ è una sottovarietà regolare dello spazio $\mathbb{R}^{3 \times 3} = \mathbb{R}^9$ delle matrici, per la @prop:sie-orthogonal-group. Il prodotto scalare di $\mathbb{R}^9$ è $\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$, e $\mathrm{SO}(3)$ riceve la sua metrica indotta. Per una rotazione $R$, le applicazioni $A \mapsto RA$ e $A \mapsto AR$ sono applicazioni lineari di $\mathbb{R}^9$ che conservano questo prodotto: $\operatorname{tr}((RA)^{\mathsf T} RB) = \operatorname{tr}(A^{\mathsf T} R^{\mathsf T} R B) = \operatorname{tr}(A^{\mathsf T} B)$, e lo stesso vale per $AR$ per la proprietà ciclica della traccia. Mandano $\mathrm{SO}(3)$ su se stesso, quindi sono isometrie. Una metrica con questa proprietà è detta bi-invariante. Il Capitolo 12 usa metriche bi-invarianti sui gruppi di Lie.
:::

::: check chk:tlie-metrics
1. $g = du^2 + 2 \, du \, dv + dv^2$ è una metrica riemanniana su $\mathbb{R}^2$? E $du^2 + du \, dv + dv^2$?
2. Usa l'@eq:tlie-induced-components per trovare la metrica indotta sul grafico di $f(x, y) = x^2 + y^2$, nella carta $(x, y)$.
3. Nella carta stereografica, quanto è lungo il segmento da $(0, 0)$ a $(1, 0)$ per la metrica rotonda? Quale curva su $S^2$ è?
:::
