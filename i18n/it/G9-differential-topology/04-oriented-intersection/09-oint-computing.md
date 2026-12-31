---
title: Calcolo
source: content/G9-differential-topology/04-oriented-intersection/09-oint-computing.md
source_hash: "9041791f"
translator: agent
reviewed_by: ""
---

Un numero intero che un computer trova con numeri approssimati è solo una congettura. In questa sezione tutti e due i numeri derivano da segni di interi o di frazioni, così le risposte sono esatte.

## Intersezioni con segno

Guarda dall'alto due curve disgiunte $K$ e $L$. Nel loro diagramma si vedono intersezioni e in ogni intersezione una curva passa sopra l'altra. Il *segno di un'intersezione* è il segno della componente $z$ di
$$ (\text{direzione della curva superiore}) \times (\text{direzione della curva inferiore}) . $$ {#eq:oint-crossing-sign}
Un'intersezione positiva è destrorsa: ruota la freccia superiore in senso antiorario, di un angolo minore di $\pi$, per ottenere la direzione dell'inferiore. La @fig:oint-crossings mostra tutti e due i segni.

::: figure fig:oint-crossings {fig=g9-oint-crossings width=1}
(a) Un'intersezione positiva. (b) Un'intersezione negativa. (c) Un diagramma del link di Whitehead. Tra $K$ e $L$ ci sono due intersezioni positive e due negative.
:::

::: proposition prop:oint-crossings (Il numero di allacciamento da un diagramma) {lean="none: Mathlib has no degree of maps between manifolds"}
Siano $K$ e $L$ curve chiuse orientate e disgiunte in $\mathbb{R}^3$. Supponi che $-\mathbf{e}_3$ sia un valore regolare dell'applicazione $\lambda$ della @def:oint-linking-number. Allora $\operatorname{lk}(K, L)$ è la somma dei segni delle intersezioni in cui $K$ passa sopra $L$. Se $\mathbf{e}_3$ è un valore regolare, è anche la somma delle intersezioni in cui $L$ passa sopra $K$. Così quando tutti e due sono valori regolari, è la metà della somma su tutte le intersezioni di $K$ con $L$.
:::

::: proof
Si ha $\lambda(x, y) = -\mathbf{e}_3$ esattamente quando $x$ sta sopra $y$ su una retta verticale. Come nel calcolo dell'@eq:oint-gauss, il segno del punto è quello di
$$ \det(-\mathbf{e}_3, -x', y') = \det(\mathbf{e}_3, x', y') = (x' \times y')_z . $$
Qui $K$ è la curva superiore, quindi questo è il segno dell'intersezione. In un punto sopra $\mathbf{e}_3$ la curva $L$ è quella superiore e il segno è quello di $\det(\mathbf{e}_3, -x', y') = \det(\mathbf{e}_3, y', x') = (y' \times x')_z$. È di nuovo il segno dell'intersezione. Il grado è la somma sulle controimmagini di ogni valore regolare.
:::

Le intersezioni di $K$ con $K$ non si contano. Un diagramma con una tangente verticale, con un vertice sopra un lato o con tre curve in un punto non ha intersezioni ben definite. Per un poligono si evita il problema come nell'@alg:mint-ray-parity: la direzione $\mathbf{w} = (\varepsilon, \varepsilon^2, -1)$ va bene per ogni $\varepsilon > 0$ abbastanza piccolo e servono solo i segni.

Sia $ab$ un lato di $K$ e $cd$ un lato di $L$. Le differenze $y - x$ con $x \in ab$ e $y \in cd$ riempiono un parallelogramma con vertici
$$ \mathbf{p}_0 = c - a , \quad \mathbf{p}_1 = c - b , \quad \mathbf{p}_2 = d - b , \quad \mathbf{p}_3 = d - a , $$ {#eq:oint-parallelogram}
nell'ordine dell'orientazione di $ab \times cd$. Il grado di $\lambda$ è il numero di questi parallelogrammi che il raggio da $\mathbf{0}$ nella direzione $\mathbf{w}$ incontra, con i segni.

::: algorithm alg:oint-linking (Il numero di allacciamento di due poligoni)
Input: poligoni chiusi e disgiunti $K$ e $L$ in $\mathbb{R}^3$ con vertici a coordinate intere.

1. Per ogni lato $ab$ di $K$ e ogni lato $cd$ di $L$ calcola $\mathbf{p}_0, \dots, \mathbf{p}_3$ e il segno $\sigma$ di $\det(\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2)$.
2. Calcola il segno di $\mathbf{w} \cdot (\mathbf{p}_i \times \mathbf{p}_{i+1})$ per $i = 0, 1, 2, 3$, con $\mathbf{p}_4 = \mathbf{p}_0$. Per $\mathbf{n} = (n_1, n_2, n_3)$ il segno di $\mathbf{w} \cdot \mathbf{n}$ è quello del primo numero nell'elenco $-n_3, n_1, n_2$ che non è $0$.
3. Se tutti e quattro i segni sono $\sigma$ e $\sigma \neq 0$, aggiungi $\sigma$ alla somma.

Output: la somma, che è $\operatorname{lk}(K, L)$.
:::

*Perché è corretto.* Sia $\sigma \neq 0$. Allora il parallelogramma sta in un piano che non contiene $\mathbf{0}$. Così nessun $\mathbf{p}_i \times \mathbf{p}_{i+1}$ è $\mathbf{0}$ e il segno nel passo 2 è quello per ogni $\varepsilon > 0$ abbastanza piccolo. Il cono sul parallelogramma è l'insieme dei $\mathbf{v}$ per cui i quattro numeri $\mathbf{v} \cdot (\mathbf{p}_i \times \mathbf{p}_{i+1})$ hanno segno $\sigma$ oppure sono $0$. Così il passo 3 trova i parallelogrammi che il raggio incontra e li incontra nel loro interno. Se $\sigma = 0$, il piano contiene $\mathbf{0}$ oppure i lati $ab$ e $cd$ sono paralleli. Allora il parallelogramma sta in un piano per $\mathbf{0}$ e $\mathbf{w}$ non sta in questo piano per $\varepsilon$ abbastanza piccolo. Un poligono ha vertici, ma si possono arrotondare in piccoli intorni. Questo non cambia né il numero di allacciamento né le intersezioni con il raggio. L'orientazione del parallelogramma coincide con quella di $\lambda$, poiché $\det(\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2) = \det(\mathbf{p}_0, a - b, d - c)$ è $\det(r, \partial_s r, \partial_t r)$.

```go file=examples/G9/index/linking.go region=linking
// down returns the sign of the product w.(p x q) for the direction
// w = (e, e*e, -1), for all small e > 0.
func down(p, q Vec) int {
    n := p.cross(q)
    switch {
    case n[2] != 0:
        return -sign(n[2])
    case n[0] != 0:
        return sign(n[0])
    }
    return sign(n[1])
}

// crossing returns the sign with which the segment ab passes over the
// segment cd, seen from above, and 0 if it does not pass over it.
func crossing(a, b, c, d Vec) int {
    p := [4]Vec{c.sub(a), c.sub(b), d.sub(b), d.sub(a)}
    s := sign(p[0].cross(p[1]).dot(p[2]))
    for i := range p {
        if down(p[i], p[(i+1)%4]) != s {
            return 0
        }
    }
    return s
}

// Linking returns the linking number of two disjoint closed polygons.
func Linking(k, l Polygon) (int, error) {
    if err := check(k, l); err != nil {
        return 0, err
    }
    sum := 0
    for i, a := range k {
        for j, c := range l {
            sum += crossing(a, k[(i+1)%len(k)], c, l[(j+1)%len(l)])
        }
    }
    return sum, nil
}
```

La funzione `check` verifica che i poligoni siano disgiunti e che le coordinate siano al più $2^{19}$. Allora le differenze sono al più $2^{20}$ e i determinanti al più $6 \cdot 2^{60} < 2^{63}$, così bastano interi a 64 bit. Il tempo è proporzionale al prodotto del numero di lati. Prendi due curve parallele su un toro che lo percorrono una volta nel senso lungo e $n$ volte nel senso corto, come una vite destrorsa. Il test trova il numero di allacciamento $n$ per $n = 1, \dots, 10$, e $-n$ se una curva cambia direzione.

::: example ex:oint-whitehead (Il link di Whitehead)
Nella @fig:oint-crossings (c) seguiamo $L$. Passa sotto $K$, sopra $K$, sopra $K$ e sotto $K$, con i segni della figura. Le due intersezioni sopra $K$ hanno segno $+1$ e $-1$, e lo hanno anche le due sopra $L$. Così $\operatorname{lk}(K, L) = 0$. Per un poligono in questa posizione il programma dà comunque $0$. Ma le due curve non si possono separare. Il numero di allacciamento non lo vede e una dimostrazione richiede un invariante più fine di un grado. Non lo diamo qui.
:::

*L'integrale.* La formula dei trapezi per l'@eq:oint-gauss è un secondo test, con numeri approssimati. Per il link di Hopf dell'@ex:oint-hopf-link otteniamo:

| Punti su ogni curva | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- |
| Valore | $-1.016089793938$ | $-1.000061891856$ | $-1.000000000938$ | $-1.000000000000$ |

## L'indice di un campo polinomiale

Sia $V = (P, Q)$ un campo nel piano a coefficienti interi e sia $R$ un rettangolo a vertici razionali. Se $V$ non ha zeri su $\partial R$, allora il numero di avvolgimento di $V$ lungo $\partial R$ è la somma degli indici degli zeri in $R$, per il @lem:oint-direction. Per un $R$ piccolo attorno a un zero è l'indice di questo zero.

Per contare i giri, osserva come la curva $V(\partial R)$ attraversa il semiasse $x$ positivo, dove $P > 0$ e $Q = 0$. Attraversa verso l'alto se $Q$ passa da negativo a positivo, e questo conta $+1$. Un cambiamento nell'altro senso conta $-1$. Così spezziamo $\partial R$ in segmenti su ognuno dei quali $P$ oppure $Q$ ha un solo segno. Allora
$$ 2 \cdot (\text{numero di avvolgimento}) = \sum_{\text{segmenti con } P > 0} \bigl( \operatorname{sign} Q(\text{fine}) - \operatorname{sign} Q(\text{inizio}) \bigr) . $$ {#eq:oint-half-turns}
Su una successione di segmenti con $P > 0$ la somma si cancella a catena. Alle due estremità della successione $Q$ non è $0$, poiché lì il segmento successivo è uno su cui $Q$ ha un solo segno.

*Quando un polinomio ha un solo segno su un segmento?* Scrivilo nel parametro $t \in [0, 1]$ come $\sum_i b_i \binom{n}{i} t^i (1 - t)^{n-i}$. Se tutti i coefficienti $b_i$ sono positivi, allora il polinomio è positivo. L'algoritmo di de Casteljau dà i coefficienti per le due metà del segmento, solo con addizioni e divisioni per $2$. Se si dimezza ancora e ancora, i coefficienti si avvicinano ai valori sui segmenti piccoli. Così se $V \neq \mathbf{0}$ su $\partial R$, la ricerca termina.

::: algorithm alg:oint-planar-index (Il numero di avvolgimento di un campo polinomiale)
Input: polinomi $P$, $Q$ a coefficienti interi, e un rettangolo a vertici razionali.

1. Per ogni lato, in senso antiorario, calcola i coefficienti $b_i$ di $P$ e di $Q$ su quel lato come frazioni.
2. Se tutti i $b_i$ di $P$ sono positivi, restituisci $\operatorname{sign} Q(1) - \operatorname{sign} Q(0)$. Se sono tutti negativi, oppure se tutti i $b_i$ di $Q$ hanno lo stesso segno, restituisci $0$.
3. Negli altri casi dimezza il segmento, applica il passo 2 a tutte e due le metà e somma i risultati. Dopo troppi passi segnala che $V$ ha uno zero sul bordo o vicino ad esso.

Output: la metà della somma sui quattro lati.
:::

```go file=examples/G9/index/planar.go region=planar
// Winding returns the winding number of the field (p, q) along the boundary
// of the box, counterclockwise. If the field has finitely many zeros in the
// box and none on its boundary, this is the sum of their indices.
func Winding(p, q Poly, b Box) (int, error) {
    corners := [5][2]*big.Rat{{b.X0, b.Y0}, {b.X1, b.Y0}, {b.X1, b.Y1}, {b.X0, b.Y1}, {b.X0, b.Y0}}
    sum := 0
    for i := 0; i < 4; i++ {
        n := max(p.degree(), q.degree())
        s, err := halfTurns(p.side(corners[i], corners[i+1], n), q.side(corners[i], corners[i+1], n), 0)
        if err != nil {
            return 0, err
        }
        sum += s
    }
    return sum / 2, nil
}

// halfTurns adds the changes of the sign of q over the parts of a segment on
// which p is positive. The arguments are Bernstein coefficients.
func halfTurns(p, q []*big.Rat, depth int) (int, error) {
    if s := oneSign(p); s > 0 {
        return q[len(q)-1].Sign() - q[0].Sign(), nil
    } else if s < 0 || oneSign(q) != 0 {
        return 0, nil
    }
    if depth == MaxDepth {
        return 0, ErrZero
    }
    p0, p1 := halves(p)
    q0, q1 := halves(q)
    s0, err := halfTurns(p0, q0, depth+1)
    if err != nil {
        return 0, err
    }
    s1, err := halfTurns(p1, q1, depth+1)
    return s0 + s1, err
}

// oneSign returns 1 or -1 if all coefficients have this sign, and else 0.
func oneSign(c []*big.Rat) int {
    s := c[0].Sign()
    for _, x := range c {
        if x.Sign() != s {
            return 0
        }
    }
    return s
}

// halves is the algorithm of de Casteljau for the parameter 1/2.
func halves(c []*big.Rat) (left, right []*big.Rat) {
    n := len(c)
    row := append([]*big.Rat{}, c...)
    left, right = make([]*big.Rat, n), make([]*big.Rat, n)
    half := big.NewRat(1, 2)
    for k := 0; k < n; k++ {
        left[k], right[n-1-k] = row[0], row[n-1-k]
        for i := 0; i < n-1-k; i++ {
            m := new(big.Rat).Add(row[i], row[i+1])
            row[i] = m.Mul(m, half)
        }
    }
    return left, right
}
```

Per $z^k$ e $\bar{z}^k$ con $k \leq 5$ il test trova gli indici dell'@ex:oint-powers, su un rettangolo non simmetrico. Trova anche l'indice $0$ di $(x^2, y)$.

::: example ex:oint-cubic (Nove zeri)
Il campo $(x^3 - x, \, y^3 - y)$ ha i nove zeri $(x, y)$ con $x, y \in \{-1, 0, 1\}$. La derivata è diagonale con elementi $3x^2 - 1$ e $3y^2 - 1$. Così l'indice è $1$ al centro e ai quattro vertici, e $-1$ negli altri quattro punti. Il programma trova gli stessi nove numeri da quadratini piccoli e la loro somma è $1$. Sul bordo del quadrato $[-2, 2]^2$ il campo punta verso l'esterno e il programma trova lì il numero di avvolgimento $1$.
:::

::: check chk:oint-computing
1. Cambia la direzione di tutte e due le curve nella @fig:oint-crossings (a). Qual è il nuovo segno? E se cambi solo una direzione, o guardi l'intersezione da sotto?
2. Perché il numero di intersezioni tra due curve chiuse in un diagramma è pari?
3. Nel passo 2 dell'@alg:oint-planar-index sia $P$ sia $Q$ sono positivi su un segmento. Quale contributo dà e perché è corretto?
:::
