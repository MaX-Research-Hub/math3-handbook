---
title: Conti esatti
source: content/G9-differential-topology/03-intersection-mod-2/07-mint-computing.md
source_hash: "9400dfdf"
translator: agent
reviewed_by: ""
---

Un computer ha una superficie come elenco di triangoli. Un punto dato è interno? La parità delle intersezioni con un raggio risponde, ma un raggio passante per uno spigolo o per un vertice falsifica il conto. Questa sezione rende il conto esatto e mostra come evitare i raggi cattivi senza ricerca.

## Un punto e una maglia

Una *maglia* è un elenco finita di triangoli in $\mathbb{R}^3$, i cui vertici non stanno su un'unica retta. È *chiusa* se ogni spigolo sta in un numero pari di triangoli. Gli spigoli si contano uguali solo se hanno gli stessi due estremi. I triangoli possono intersecarsi tra loro. Sia $\mathbf{y}$ un punto che non sta in nessun triangolo. Chiamiamo una direzione $\mathbf{v}$ *buona* per $\mathbf{y}$ se il raggio $\mathbf{y} + s\mathbf{v}$, $s > 0$, non incontra alcuno spigolo. Le direzioni cattive stanno su un numero finito di piani per $\mathbf{0}$.

::: proposition prop:mint-mesh (I raggi buoni concordano) {lean="none: Mathlib has no triangle meshes"}
Sia $\mathbf{y}$ un punto che non sta in nessun triangolo di una maglia chiusa.

1. Il numero di triangoli che un raggio da $\mathbf{y}$ in una buona direzione incontra ha la stessa parità per tutte le buone direzioni.
2. Sia la maglia derivata da un'applicazione continua $f \colon X \to \mathbb{R}^3$ di una superficie compatta $X$ senza bordo, con una triangolazione liscia, tale che $f$ sia affine su ogni triangolo di $X$. Allora questa parità è $W_2(f, \mathbf{y})$.
:::

::: proof
1. Siano $\mathbf{v}_0$ e $\mathbf{v}_1$ buone. Per una direzione $\mathbf{w}$, sia $E_i$ il piano per $\mathbf{y}$ con le direzioni $\mathbf{v}_i$ e $\mathbf{w}$, per $i = 0, 1$. Quasi ogni $\mathbf{w}$ è buona e ha una seconda proprietà: $E_i$ non contiene alcun vertice della maglia, eccetto i vertici sulla retta $\mathbf{y} + \mathbb{R}\mathbf{v}_i$. Questi stanno dietro $\mathbf{y}$, poiché $\mathbf{v}_i$ è buona. Fai ruotare il raggio in $E_i$ da $\mathbf{v}_i$ a $\mathbf{w}$ attraverso un angolo minore di $\pi$. Non incontra alcun vertice. Incontra uno spigolo solo in singoli istanti, e in quegli istanti lo spigolo passa per il piano $E_i$.

Considera un tale istante e un triangolo $T$ che ha uno degli spigoli sul raggio. Se il piano di $T$ non contiene $\mathbf{y}$, allora $T \cap E_i$ è un segmento che inizia dallo spigolo e lascia il raggio da un lato. Quindi $T$ è incontrato da un lato dell'istante e non dall'altro, eha uno spigolo sul raggio. Se il piano di $T$ contiene $\mathbf{y}$, allora $T \cap E_i$ sta sul raggio e unisce due spigoli di $T$, e i raggi prima e dopo mancano $T$. Quindi modulo $2$ la variazione è il numero di coppie formate da uno spigolo sul raggio e un triangolo con questo spigolo. Questo numero è pari, perché la maglia è chiusa.

2. Sia $\mathbf{v}$ buona. Sul raggio, $f$ è affine vicino a ogni punto e trasversale al raggio, poiché un triangolo il cui piano contiene il raggio non è incontrato. Quindi la direzione $u$ della @def:mint-winding-number è liscia vicino a $u^{-1}(\mathbf{v})$ e regolare lì, e il numero di punti è il numero di triangoli incontrati.
:::

L'insieme dove la parità è $1$ è l'*interno* di una maglia chiusa. La @fig:mint-ray mostra un raggio buono e un raggio cattivo per un poligono nel piano.

::: figure fig:mint-ray {fig=g9-mint-ray width=0.8}
Un poligono e un punto $\mathbf{y}$ interno. Il raggio buono incontra tre spigoli. Il raggio orizzontale passa per due vertici, e un conto degli spigoli chiusi che incontra dà una parità errata. Il raggio tratteggiato è la spinta del raggio orizzontale di un piccolo angolo.
:::

Come troviamo una buona direzione? Prendi $\mathbf{v}(\varepsilon) = (1, \varepsilon, \varepsilon^2)$. Uno spigolo con estremi $\mathbf{y} + \mathbf{a}$ e $\mathbf{y} + \mathbf{b}$ può falsare il raggio solo se $\det(\mathbf{a}, \mathbf{b}, \mathbf{v}(\varepsilon)) = 0$. Con $\mathbf{n} = \mathbf{a} \times \mathbf{b}$ questo determinante è
$$ \det(\mathbf{a}, \mathbf{b}, \mathbf{v}(\varepsilon)) = n_0 + n_1\varepsilon + n_2\varepsilon^2 . $$ {#eq:mint-push}
Se $\mathbf{n} \neq \mathbf{0}$, non è $0$ per ogni piccolo $\varepsilon > 0$, e il suo segno è il segno del primo $n_i$ che non è $0$. Se $\mathbf{n} = \mathbf{0}$, lo spigolo sta su una retta per $\mathbf{y}$, e per $\varepsilon > 0$ piccolo il raggio non sta su questa retta. Quindi $\mathbf{v}(\varepsilon)$ è buona per ogni piccolo $\varepsilon > 0$, e non abbiamo mai bisogno di un valore di $\varepsilon$.

::: algorithm alg:mint-ray-parity (Il punto è interno?)
Input: una maglia chiusa e un punto $\mathbf{y}$, tutte le coordinate sono numeri interi.

1. Per ogni triangolo sposta $\mathbf{y}$ in $\mathbf{0}$. Siano $\mathbf{a}, \mathbf{b}, \mathbf{c}$ i vertici. Se $\mathbf{0}$ sta nel triangolo, fermati: il punto sta sulla maglia.
2. Sia $d$ il segno di $\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$. Se $d = 0$, il triangolo non è attraversato.
3. Calcola i segni dell'@eq:mint-push per $(\mathbf{a}, \mathbf{b})$, $(\mathbf{b}, \mathbf{c})$ e $(\mathbf{c}, \mathbf{a})$. Il triangolo è attraversato esattamente se tutti e tre sono $d$.
4. Il punto è interno esattamente se il numero di triangoli attraversati è dispari.
:::

Il Passo 3 è la regola di Cramer. Se $d \neq 0$ e $\mathbf{v} = \alpha\mathbf{a} + \beta\mathbf{b} + \gamma\mathbf{c}$, allora $\det(\mathbf{a}, \mathbf{b}, \mathbf{v}) = \gamma\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$, e così via, e il raggio incontra il triangolo esattamente se $\alpha, \beta, \gamma > 0$. Il tempo è lineare nel numero di triangoli. Con coordinate fino a $2^{19}$ le differenze sono al più $2^{20}$ e i determinanti al più $6 \cdot 2^{60} < 2^{63}$, quindi interi a 64 bit sono sufficienti e nulla viene approssimato.

```go file=examples/G9/intersection/mesh.go region=ray
// side returns the sign of det(a, b, v) for the direction v = (1, e, e*e),
// for all small e > 0. With n = a x b the determinant is n0 + n1 e + n2 e e,
// so the first coordinate of n that is not 0 decides.
func side(a, b Vec) int {
    for _, x := range a.cross(b) {
        if x != 0 {
            return sign(x)
        }
    }
    return 0
}

// crossed reports whether the ray from the origin in the direction
// (1, e, e*e) crosses the triangle abc, for all small e > 0.
func crossed(a, b, c Vec) bool {
    d := sign(a.cross(b).dot(c))
    return d != 0 && side(a, b) == d && side(b, c) == d && side(c, a) == d
}

// Inside returns the number modulo 2 of the triangles that the ray from y
// crosses. For a closed mesh this is the winding number modulo 2 at y.
func (m Mesh) Inside(y Vec) (bool, error) {
    odd := false
    for _, t := range m {
        if !(y.fits() && t[0].fits() && t[1].fits() && t[2].fits()) {
            return false, ErrSize
        }
        a, b, c := t[0].sub(y), t[1].sub(y), t[2].sub(y)
        if onTriangle(a, b, c) {
            return false, ErrOnMesh
        }
        if crossed(a, b, c) {
            odd = !odd
        }
    }
    return odd, nil
}
```

Il test confronta il programma con la risposta esatta per un cubo e per un anello quadrato di otto cubi, che è un toro, in $1000$ punti. Le coordinate sono numeri interi piccoli, quindi molti raggi nella direzione $(1, 0, 0)$ passano per spigoli e vertici.

## Due lacci sul toro

La stessa spinta decide le intersezioni di due poligoni chiusi su $T^2 = \mathbb{R}^2/\mathbb{Z}^2$.

::: algorithm alg:mint-torus-parity (Intersezioni sul toro)
Input: due poligoni chiusi $P$ e $Q$ sul toro, dati da vertici nel piano, dove l'ultimo vertice è il primo più la classe $(a, b)$ o $(c, d)$.

1. Per ogni lato di $P$ e ogni lato di $Q$ elenca gli spostamenti per $\mathbb{Z}^2$ per cui i due possono incontrarsi.
2. Spingi il lato di $Q$ di $(\varepsilon, \varepsilon^2)$. Conta un'intersezione se gli estremi di ogni lato stanno da parti diverse della retta per l'altro lato, per ogni piccolo $\varepsilon > 0$.
3. La parità del conto è $I_2(P, Q)$.
:::

Per piccolo $\varepsilon > 0$ nessun vertice di un poligono sta sull'altro dopo la spinta, quindi tutte le intersezioni sono trasversali. Un poligono è un'applicazione liscia dopo una nuova parametrizzazione che rallenta fino a fermarsi in ogni vertice, e la spinta è un'omotopia. Quindi il conto ha la parità dell'@eq:mint-two-maps, e per la @prop:mint-torus-loops questa è $ad - bc$ modulo $2$.

```go file=examples/G9/intersection/torus.go region=torus
// turn returns the sign of det(d, w + k t) for t = (e, e*e) and all small
// e > 0. The determinant is d0 w1 - d1 w0 - k d1 e + k d0 e e.
func turn(d, w Point, k int64) int {
    for _, x := range []int64{d[0]*w[1] - d[1]*w[0], -k * d[1], k * d[0]} {
        if x != 0 {
            return sign(x)
        }
    }
    return 0
}

// meet reports whether the segment pq crosses the segment rs, moved by
// (e, e*e), for all small e > 0.
func meet(p, q, r, s Point) bool {
    d, f := minus(q, p), minus(s, r)
    return turn(d, minus(r, p), 1) != turn(d, minus(s, p), 1) &&
        turn(f, minus(p, r), -1) != turn(f, minus(q, r), -1)
}
```

Il test conta le intersezioni di lacci rettilinei delle quattro classi dell'@ex:mint-torus e trova $1, 1, 1, 1, 2, 1$, i numeri della tabella. Per $200$ coppie di poligoni chiusi casuali i conti sono maggiori, e la parità è quella di $ad - bc$ ogni volta, come afferma la @prop:mint-torus-loops.

::: check chk:mint-computing
1. Che cosa risponde l'@alg:mint-ray-parity per un cubo senza la faccia superiore?
2. Due cubi uguali stanno nello stesso elenco di maglie. Quali punti sono interni?
3. Calcola il segno dell'@eq:mint-push per $\mathbf{a} = (1, 0, 0)$ e $\mathbf{b} = (2, 0, 1)$.
:::
