---
title: Primi esempi
source: content/G4-manifolds/01-smooth-manifolds/04-smf-examples.md
source_hash: "26f73e1b"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce la riserva di varietà lisce che il resto del libro usa. La maggior parte degli esempi viene da tre operazioni: prendere un insieme aperto, prendere un grafico, prendere un prodotto.

## Insiemi aperti e spazi vettoriali

Lo spazio $\mathbb{R}^n$ ha l'atlante con un'unica carta $(\mathbb{R}^n, \mathrm{id})$. Il suo atlante massimale è la struttura liscia standard di $\mathbb{R}^n$. Una carta di $\mathbb{R}^n$ appartiene a questa struttura esattamente quando è un diffeomorfismo da un insieme aperto di $\mathbb{R}^n$ su un insieme aperto di $\mathbb{R}^n$.

::: proposition prop:smf-open-subset (Insiemi aperti)
Sia $M$ una varietà liscia di dimensione $n$ e sia $W \subseteq M$ un insieme aperto. Le carte $(U \cap W, \varphi|_{U \cap W})$, al variare delle carte lisce $(U, \varphi)$ di $M$, formano un atlante liscio di $W$. Con questa struttura, $W$ è una varietà liscia di dimensione $n$, una sottovarietà aperta di $M$.
:::

::: proof
$W$ è di Hausdorff e a base numerabile come sottospazio di $M$. L'insieme $U \cap W$ è aperto in $U$, quindi $\varphi(U \cap W)$ è aperto in $\mathbb{R}^n$, e $\varphi$ si restringe a un omeomorfismo di $U \cap W$ su di esso. Questi domini coprono $W$. L'applicazione di transizione di due carte ristrette è la restrizione di un'applicazione di transizione di $M$ a un insieme aperto, quindi è liscia.
:::

::: lean prop:smf-open-subset
:::

Così ogni insieme aperto di $\mathbb{R}^n$ è una varietà liscia, e lo è ogni insieme aperto di $S^2$, come $S^2$ senza i poli.

Uno spazio vettoriale reale $V$ di dimensione $n$ non ha coordinate privilegiate. Ogni base $\mathbf{b}_1, \dots, \mathbf{b}_n$ determina l'isomorfismo lineare $E \colon \mathbb{R}^n \to V$, $E(\mathbf{x}) = x^1 \mathbf{b}_1 + \dots + x^n \mathbf{b}_n$. Diamo a $V$ la topologia che rende $E$ un omeomorfismo, e la carta $(V, E^{-1})$. Due basi danno carte la cui applicazione di transizione $E'^{-1} \circ E$ è lineare e invertibile, quindi liscia con inversa liscia. Quindi la topologia e la struttura liscia di $V$ non dipendono dalla base. Questa è la struttura liscia standard di $V$. Un esempio è lo spazio $M(m \times n, \mathbb{R})$ delle matrici reali $m \times n$, una varietà di dimensione $mn$ con gli elementi come coordinate.

::: example ex:smf-gl (Le matrici invertibili)
Le matrici invertibili $n \times n$ formano l'insieme
$$ \mathrm{GL}_n(\mathbb{R}) = \{ A \in M(n \times n, \mathbb{R}) : \det A \ne 0 \} . $$
Il determinante è un polinomio negli $n^2$ elementi, quindi è continuo, e $\mathrm{GL}_n(\mathbb{R})$ è la controimmagine dell'insieme aperto $\mathbb{R} \setminus \{ 0 \}$. Quindi è aperto in $\mathbb{R}^{n^2}$, e la @prop:smf-open-subset lo rende una varietà liscia di dimensione $n^2$. Per $n = 1$ è $\mathbb{R} \setminus \{ 0 \}$, due semirette aperte. Per ogni $n$ gli insiemi $\det A > 0$ e $\det A < 0$ sono disgiunti, aperti e non vuoti, e coprono $\mathrm{GL}_n(\mathbb{R})$. Quindi non è connesso.
:::

Il gruppo $SO(3)$ è contenuto in $\mathrm{GL}_3(\mathbb{R})$, ma non è aperto: una piccola variazione di un elemento di una rotazione dà una matrice che non è ortogonale. Quindi la @prop:smf-open-subset non vale per questo gruppo. La @sec:smf-rotations gli dà carte in un altro modo.

## Grafici

::: proposition prop:smf-graph-charts (Grafici di applicazioni lisce) {lean="none: this library has not stated it yet"}
Sia $U \subseteq \mathbb{R}^n$ aperto e sia $f \colon U \to \mathbb{R}^k$ liscia. Il suo grafico
$$ \Gamma(f) = \{ (\mathbf{x}, f(\mathbf{x})) : \mathbf{x} \in U \} \subseteq \mathbb{R}^{n+k} $$
con la topologia indotta è una $n$-varietà topologica, e l'unica carta $\pi(\mathbf{x}, \mathbf{y}) = \mathbf{x}$ ne è un atlante liscio.
:::

::: proof
$\Gamma(f)$ è di Hausdorff e a base numerabile come sottospazio di $\mathbb{R}^{n+k}$. L'applicazione $\pi \colon \Gamma(f) \to U$ è la restrizione di un'applicazione lineare, quindi è continua. È iniettiva e suriettiva, con inversa $\mathbf{x} \mapsto (\mathbf{x}, f(\mathbf{x}))$, che è continua perché $f$ lo è. Quindi $\pi$ è un omeomorfismo sull'insieme aperto $U$, e $\Gamma(f)$ è localmente euclidea. Un atlante con una sola carta è liscio.
:::

L'emisfero superiore $\{ z > 0 \}$ di $S^2$ è il grafico di $f(x, y) = \sqrt{1 - x^2 - y^2}$ sul disco unitario aperto. Quindi le carte grafico della @sec:smf-four-examples sono carte di questo tipo.

## Prodotti

::: proposition prop:smf-product (Prodotti)
Siano $M_1, \dots, M_k$ varietà lisce di dimensioni $n_1, \dots, n_k$. Le carte prodotto
$$ \big( U_1 \times \dots \times U_k, \ \varphi_1 \times \dots \times \varphi_k \big) , $$
al variare delle carte lisce $(U_i, \varphi_i)$ di $M_i$, formano un atlante liscio di $M_1 \times \dots \times M_k$ con la [[product-topology|topologia prodotto]]. Con questa struttura il prodotto è una varietà liscia di dimensione $n_1 + \dots + n_k$.
:::

::: proof
Un prodotto finito di spazi di Hausdorff è di Hausdorff, e un prodotto finito di spazi con base numerabile ha base numerabile: i prodotti degli insiemi di basi numerabili formano una base numerabile. Il prodotto degli omeomorfismi $\varphi_i \colon U_i \to \varphi_i(U_i)$ è un omeomorfismo dell'insieme aperto $U_1 \times \dots \times U_k$ sull'insieme aperto $\varphi_1(U_1) \times \dots \times \varphi_k(U_k)$ di $\mathbb{R}^{n_1 + \dots + n_k}$. Questi domini coprono il prodotto. L'applicazione di transizione di due carte prodotto è
$$ (\psi_1 \times \dots \times \psi_k) \circ (\varphi_1 \times \dots \times \varphi_k)^{-1} = (\psi_1 \circ \varphi_1^{-1}) \times \dots \times (\psi_k \circ \varphi_k^{-1}) , $$
e un'applicazione le cui componenti sono funzioni lisce di gruppi separati di variabili è liscia.
:::

::: lean prop:smf-product
:::

La circonferenza $S^1$ ha le due carte stereografiche della @sec:smf-charts, con $n = 1$. Ha anche carte angolari. L'applicazione $\theta \mapsto (\cos\theta, \sin\theta)$ è un omeomorfismo da $(0, 2\pi)$ su $S^1 \setminus \{ (1, 0) \}$ e da $(-\pi, \pi)$ su $S^1 \setminus \{ (-1, 0) \}$. Le loro inverse $\alpha_0$ e $\alpha_\pi$ sono carte. Sull'emisfero superiore l'applicazione di transizione $\alpha_\pi \circ \alpha_0^{-1}$ è $\theta \mapsto \theta$, e sull'emisfero inferiore è $\theta \mapsto \theta - 2\pi$. Quindi è liscia, e nello stesso modo lo è la sua inversa. L'@exr:smf-circle-charts mostra che le carte angolari sono compatibili con le carte stereografiche. Quindi tutte e quattro appartengono a un'unica struttura liscia su $S^1$.

::: example ex:smf-torus (Il toro $T^n$)
Il toro $T^n = S^1 \times \dots \times S^1$, con $n$ fattori, è una $n$-varietà liscia per la @prop:smf-product. I prodotti di carte angolari danno $2^n$ carte, ognuna corrispondente a una scelta dell'intervallo $(0, 2\pi)$ o $(-\pi, \pi)$ per ogni angolo. Le loro applicazioni di transizione sono traslazioni di multipli di $2\pi$ su ogni pezzo del dominio. Per $n = 2$ queste sono le quattro carte della @sec:smf-four-examples, attraverso l'omeomorfismo di $S^1 \times S^1$ sul toro di rotazione @eq:smf-torus. La @fig:smf-torus-charts mostra i quattro domini.
:::

::: figure fig:smf-torus-charts {fig=g4-smf-torus-charts width=1.0}
Le quattro carte angolari del toro. Ogni riquadro evidenzia il dominio di una carta. La carta omette la circonferenza attorno al tubo in $u = 0$ oppure $u = \pi$, e la circonferenza attorno al foro in $v = 0$ oppure $v = \pi$, come indicato nelle didascalie. Ogni punto del toro appartiene ad almeno un dominio.
:::

Altri prodotti danno ulteriori esempi: il cilindro $S^1 \times \mathbb{R}$, la varietà $S^2 \times S^1$ di dimensione $3$, e $S^2 \times S^2$ di dimensione $4$.

## La sfera $S^n$

Sia $S^n = \{ \mathbf{x} \in \mathbb{R}^{n+1} : \lVert \mathbf{x} \rVert = 1 \}$, con coordinate $\mathbf{x} = (x^1, \dots, x^{n+1})$. Ha due atlanti naturali. L'atlante stereografico ha le due carte
$$ \varphi_N(\mathbf{x}) = \frac{(x^1, \dots, x^n)}{1 - x^{n+1}} , \qquad \varphi_S(\mathbf{x}) = \frac{(x^1, \dots, x^n)}{1 + x^{n+1}} , $$ {#eq:smf-stereo-n}
con inversa $\varphi_N^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, \lVert \mathbf{u} \rVert^2 - 1 \big)/\big( \lVert \mathbf{u} \rVert^2 + 1 \big)$, come nell'@ex:smf-stereographic. L'atlante dei grafici ha $2n + 2$ carte. Per $i = 1, \dots, n + 1$ sia $U_i^\pm = \{ \mathbf{x} \in S^n : \pm x^i > 0 \}$, un emisfero aperto, e sia $\gamma_i^\pm \colon U_i^\pm \to B^n$ l'applicazione che dimentica la coordinata $x^i$, dove $B^n$ è la palla aperta unitaria di $\mathbb{R}^n$. L'inversa la rimette al suo posto:
$$ (\gamma_i^\pm)^{-1}(u^1, \dots, u^n) = \big( u^1, \dots, u^{i-1}, \ \pm\sqrt{1 - \lVert \mathbf{u} \rVert^2}, \ u^i, \dots, u^n \big) . $$
Per la @prop:smf-graph-charts, ogni $\gamma_i^\pm$ è un omeomorfismo su $B^n$.

I due atlanti hanno una caratteristica comune. Ogni carta è la restrizione a $S^n$ di un'applicazione liscia su un insieme aperto di $\mathbb{R}^{n+1}$, e ogni carta inversa è liscia come applicazione in $\mathbb{R}^{n+1}$. Questo basta per la compatibilità.

::: lemma lem:smf-ambient-charts (Carte che vengono dallo spazio ambiente) {lean="none: this library has not stated it yet"}
Sia $M \subseteq \mathbb{R}^N$ una $n$-varietà topologica con la topologia indotta. Siano $(U, \varphi)$ e $(V, \psi)$ carte di $M$ tali che $\varphi^{-1}$ e $\psi^{-1}$ siano lisce come applicazioni in $\mathbb{R}^N$. Supponi inoltre che $\varphi$ e $\psi$ siano restrizioni di applicazioni lisce $\Phi$ e $\Psi$ definite su insiemi aperti $O_\varphi \supseteq U$ e $O_\psi \supseteq V$ di $\mathbb{R}^N$. Allora le due carte sono compatibili in modo liscio.
:::

::: proof
Sull'insieme aperto $\varphi(U \cap V)$ si ha $\psi \circ \varphi^{-1} = \Psi \circ \varphi^{-1}$, poiché $\varphi^{-1}$ assume valori in $U \cap V \subseteq O_\psi$. Questa è una composizione di applicazioni lisce, quindi è liscia. Scambia le due carte per ottenere l'altra applicazione di transizione.
:::

::: theorem thm:smf-sphere (Un'unica struttura liscia sulla sfera) {lean="none: Mathlib has the stereographic atlas of the sphere, but not the graph charts"}
Le carte stereografiche e le carte grafico di $S^n$ formano insieme un atlante liscio. Quindi l'atlante stereografico e l'atlante dei grafici definiscono la stessa struttura liscia su $S^n$, la struttura liscia standard.
:::

::: proof
Verifichiamo le condizioni del @lem:smf-ambient-charts. La formula @eq:smf-stereo-n per $\varphi_N$ ha senso sull'insieme aperto $\{ x^{n+1} < 1 \}$ di $\mathbb{R}^{n+1}$, ed è liscia lì. Lo stesso vale per $\varphi_S$ su $\{ x^{n+1} > -1 \}$. L'inversa $\varphi_N^{-1}$ è un rapporto di polinomi con denominatore almeno $1$, quindi è liscia su $\mathbb{R}^n$, e lo stesso vale per $\varphi_S^{-1}$. La carta $\gamma_i^\pm$ è la restrizione di un'applicazione lineare di $\mathbb{R}^{n+1}$, che dimentica una coordinata. La sua inversa è liscia su $B^n$, poiché $1 - \lVert \mathbf{u} \rVert^2 > 0$ lì e la radice quadrata è liscia su $(0, \infty)$. Quindi due qualsiasi delle $2n + 4$ carte sono compatibili, e le carte coprono $S^n$. Per il @thm:smf-maximal-atlas, l'atlante stereografico, l'atlante dei grafici e la loro unione appartengono a un unico atlante massimale.
:::

Nella dimostrazione non si è mai scritta esplicitamente un'applicazione di transizione. Un calcolo diretto è comunque utile, come verifica e come fonte di valori numerici. Prendi $n = 2$. La terza coordinata di $\varphi_N^{-1}(\mathbf{u})$ è $(\lVert \mathbf{u} \rVert^2 - 1)/(\lVert \mathbf{u} \rVert^2 + 1)$, che è positiva esattamente quando $\lVert \mathbf{u} \rVert > 1$. Quindi l'intersezione di $U_N$ con l'emisfero superiore $U_3^+$ è l'insieme $\lVert \mathbf{u} \rVert > 1$ nella carta nord, non il disco unitario, e lì $\gamma_3^+ \circ \varphi_N^{-1}(\mathbf{u}) = 2\mathbf{u}/(\lVert \mathbf{u} \rVert^2 + 1)$. Un test al computer trova questi domini errati.

Il pacchetto `examples/G4/atlas` fornisce le otto carte di $S^2$ in questa forma. Esegue l'@alg:smf-transition su ogni coppia ordinata. Delle $8 \cdot 7 = 56$ coppie ordinate, esattamente $50$ si sovrappongono: solo le carte grafico opposte $U_i^+$ e $U_i^-$ non si incontrano. Su ogni intersezione il determinante jacobiano resta lontano da $0$, come prevede il @thm:smf-sphere.

```go file=examples/G4/atlas/atlas.go region=charts
// Chart is a chart of S^2: its domain as a test on points of S^2, the map Phi to R^2, the inverse Inv, and a test
// for the points of R^2 in the image.
type Chart struct {
    Name  string
    In    func(p Vec3) bool
    Phi   func(p Vec3) Vec2
    Inv   func(u Vec2) Vec3
    Image func(u Vec2) bool
}

// North is the stereographic projection from the north pole (0, 0, 1), defined on S^2 minus that pole.
var North = Chart{
    Name: "north",
    In:   func(p Vec3) bool { return p[2] < 1-1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 - p[2]), p[1] / (1 - p[2])} },
    Inv: func(u Vec2) Vec3 {
        r := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (r + 1), 2 * u[1] / (r + 1), (r - 1) / (r + 1)}
    },
    Image: func(u Vec2) bool { return true },
}

// South is the stereographic projection from the south pole (0, 0, -1), defined on S^2 minus that pole.
var South = Chart{
    Name: "south",
    In:   func(p Vec3) bool { return p[2] > -1+1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 + p[2]), p[1] / (1 + p[2])} },
    Inv: func(u Vec2) Vec3 {
        r := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (r + 1), 2 * u[1] / (r + 1), (1 - r) / (r + 1)}
    },
    Image: func(u Vec2) bool { return true },
}

// Graph returns the graph chart of S^2 on the open hemisphere where the coordinate i has the sign s (+1 or -1). The
// chart forgets the coordinate i, and the inverse puts it back as s sqrt(1 - |u|^2).
func Graph(i int, s float64) Chart {
    keep := [2]int{(i + 1) % 3, (i + 2) % 3}
    if keep[0] > keep[1] {
        keep[0], keep[1] = keep[1], keep[0]
    }
    name := [3]string{"x", "y", "z"}[i]
    if s > 0 {
        name += "+"
    } else {
        name += "-"
    }
    return Chart{
        Name: name,
        In:   func(p Vec3) bool { return s*p[i] > 1e-9 },
        Phi:  func(p Vec3) Vec2 { return Vec2{p[keep[0]], p[keep[1]]} },
        Inv: func(u Vec2) Vec3 {
            var p Vec3
            p[keep[0]], p[keep[1]] = u[0], u[1]
            p[i] = s * math.Sqrt(1-u[0]*u[0]-u[1]*u[1])
            return p
        },
        Image: func(u Vec2) bool { return u[0]*u[0]+u[1]*u[1] < 1 },
    }
}

// GraphAtlas returns the six graph charts of S^2.
func GraphAtlas() []Chart {
    var out []Chart
    for i := 0; i < 3; i++ {
        out = append(out, Graph(i, 1), Graph(i, -1))
    }
    return out
}

// Inversion is the closed form u / |u|^2 of the transition map from the north chart to the south chart.
func Inversion(u Vec2) Vec2 {
    r := u[0]*u[0] + u[1]*u[1]
    return Vec2{u[0] / r, u[1] / r}
}
```

::: check chk:smf-examples
1. L'insieme delle matrici $2 \times 2$ di rango esattamente $1$ è un sottoinsieme aperto di $M(2 \times 2, \mathbb{R})$?
2. Quante carte angolari ottiene il prodotto $T^3$ dalle due carte angolari di $S^1$, e qual è la sua dimensione?
3. Calcola $\gamma_3^+ \circ \varphi_S^{-1}(\mathbf{u})$ per $S^2$, e determina l'insieme dei $\mathbf{u}$ per cui è definita.
:::
