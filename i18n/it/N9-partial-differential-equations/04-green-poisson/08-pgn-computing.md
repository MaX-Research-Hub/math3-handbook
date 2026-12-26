---
title: Calcolare con i nuclei
source: content/N9-partial-differential-equations/04-green-poisson/08-pgn-computing.md
source_hash: "bfaa5a99"
translator: agent
reviewed_by: ""
---

## L'integrale di Poisson sulla sfera

In $\mathbb{R}^3$ usiamo l'altezza $t$ e l'angolo $\phi$ attorno all'asse, come per le medie del Capitolo 3. Le altezze sono i nodi di una regola di Gauss-Legendre, che è esatta per polinomi di grado al più $2m - 1$. Gli angoli sono equispaziati. Per dati come quelli dell'introduzione, che hanno un salto all'altezza $0$, usiamo una regola di questo tipo su $[0, 1]$ e una su $[-1, 0]$.

::: algorithm alg:pgn-poisson-sphere (L'integrale di Poisson nella palla unitaria di $\mathbb{R}^3$)
In ingresso: una funzione $g$ sulla sfera unitaria, un punto $x$ con $|x| < 1$ e un numero $m$. In uscita: un valore approssimato della soluzione in $x$.

1. Trova gli $m$ nodi $h_i$ e i pesi $w_i$ della regola di Gauss-Legendre su $[0, 1]$. I pesi hanno somma $1$.
2. Per ogni nodo, per entrambe le altezze $t = \pm h_i$, e per gli angoli $\phi_j = \frac{\pi (j + 1/2)}{m}$ con $0 \le j < 2m$, sia $y$ il punto $(\sqrt{1 - t^2} \cos\phi_j, \sqrt{1 - t^2} \sin\phi_j, t)$. Aggiungi $w_i \, g(y) \, \frac{1 - |x|^2}{|x - y|^3}$ alla somma.
3. Dividi la somma per $4m$.
:::

```go file=examples/N9/green/green.go region=poisson

// Poisson returns Poisson's integral of g over the unit sphere at the point
// x with |x| < 1. It uses m heights in each half of the sphere and 2m angles.
func Poisson(g func(Point) float64, x Point, m int) float64 {
    heights, weights := gauss(m)
    top := 1 - dist2(x, Point{})
    sum := 0.0
    for i, h := range heights {
        for _, t := range []float64{h, -h} {
            s := math.Sqrt(1 - t*t)
            for j := range 2 * m {
                a := math.Pi * (float64(j) + 0.5) / float64(m)
                y := Point{s * math.Cos(a), s * math.Sin(a), t}
                d := dist2(x, y)
                sum += weights[i] * g(y) * top / (d * math.Sqrt(d))
            }
        }
    }
    return sum / float64(4*m)
}

```

L'@eq:pgn-hemisphere serve da controllo. All'altezza $\frac12$ il valore esatto è $0.8291796$. All'altezza $0.95$ è $0.9891$. Il programma trova:

| $m$ | Altezza $0.5$ | Errore | Altezza $0.95$ | Errore |
| --- | --- | --- | --- | --- |
| $4$ | $0.8275043$ | $1.7 \cdot 10^{-3}$ | $0.2185$ | $7.7 \cdot 10^{-1}$ |
| $8$ | $0.8291785$ | $1.1 \cdot 10^{-6}$ | $0.4216$ | $5.7 \cdot 10^{-1}$ |
| $16$ | $0.8291796$ | $3.2 \cdot 10^{-13}$ | $0.7194$ | $2.7 \cdot 10^{-1}$ |
| $32$ | $0.8291796$ | $< 10^{-14}$ | $0.9463$ | $4.3 \cdot 10^{-2}$ |

::: pitfall pit:pgn-near-boundary (Vicino alla sfera)
Quando $x$ è vicino alla sfera, il nucleo è un picco stretto di larghezza circa $1 - |x|$. Una regola i cui punti sono più distanziati di questo non vede il picco. Un controllo con $g = 1$ rivela il difetto, poiché il risultato deve essere $1$. Per un punto vicino alla sfera, calcola $u(x) = g(x_0) + \int K(x, y) (g(y) - g(x_0)) \, dS(y)$ con il punto più vicino $x_0$ della sfera. Il picco viene allora moltiplicato per un numero piccolo, come nel passo 4 della dimostrazione del @thm:pgn-poisson-ball.
:::

## Cariche esterne alla regione

Per altre regioni non abbiamo un nucleo, ma possiamo imitare il metodo delle immagini. Metti molte cariche all'esterno e scegli i loro valori in modo che il potenziale si adatti ai dati sul bordo. Questo è il metodo delle soluzioni fondamentali [@fairweather1998].

::: algorithm alg:pgn-charges (Cariche esterne alla regione)
In ingresso: una regione limitata $U \subset \mathbb{R}^3$, una funzione $g$ su $\partial U$ e numeri $k < p$. In uscita: una funzione armonica su $U$ vicina a $g$ su $\partial U$.

1. Scegli $k$ punti $s_1, \dots, s_k$ su una superficie attorno a $\bar U$, e $p$ punti $x_1, \dots, x_p$ su $\partial U$.
2. Trova le cariche $q_1, \dots, q_k$ per cui la somma dei quadrati degli errori $\sum_{j} q_j \Phi(x_i - s_j) - g(x_i)$ su $i = 1, \dots, p$ sia minima.
3. Restituisci $v(x) = \sum_j q_j \Phi(x - s_j)$. Calcola il massimo dell'errore $|v - g|$ in molti altri punti di $\partial U$.
:::

```go file=examples/N9/green/green.go region=charges

// Fit returns the charges q at the points sources for which the sum of the
// squares of the errors sum_j q[j] Phi(x, sources[j]) - g(x) over the
// points x is smallest.
func Fit(g func(Point) float64, points, sources []Point) []float64 {
    a := make([][]float64, len(points)) // the last column is g
    for i, x := range points {
        a[i] = make([]float64, len(sources)+1)
        for j, y := range sources {
            a[i][j] = Phi(x, y)
        }
        a[i][len(sources)] = g(x)
    }
    return leastSquares(a)
}

// Potential returns the potential at x of the charges q at sources.
func Potential(q []float64, sources []Point, x Point) float64 {
    sum := 0.0
    for j, y := range sources {
        sum += q[j] * Phi(x, y)
    }
    return sum
}

// MaxError returns the largest |u - g| over the points, where u is the
// potential of the charges.
func MaxError(g func(Point) float64, q []float64, sources, points []Point) float64 {
    worst := 0.0
    for _, x := range points {
        worst = math.Max(worst, math.Abs(Potential(q, sources, x)-g(x)))
    }
    return worst
}

```

La funzione `leastSquares` risolve il problema con riflessioni. Le colonne della matrice sono quasi dipendenti e le equazioni normali perderebbero metà delle cifre.

Quanto è buono il risultato? La funzione $v$ è esattamente armonica su $U$ e liscia fino al bordo. Tutto l'errore è sul bordo. Se $u$ è la soluzione, allora per il @cor:plp-uniqueness
$$ \max_{\bar U} |v - u| = \max_{\partial U} |v - g| . $$ {#eq:pgn-error-bound}
Quindi il passo 3 maggiora l'errore in tutta la regione, e non serve conoscere $u$. Un metodo con una griglia dentro $U$ non ha una maggiorazione così semplice. Per essere precisi, il programma prende il massimo su un insieme finito di punti, quindi trova questa maggiorazione solo in modo approssimato.

::: example ex:pgn-ellipsoid-green (La funzione di Green di un ellissoide)
Sia $U$ l'ellissoide con centro $0$ e semiassi $1$, $0.8$ e $0.6$. Per il @thm:pgn-regular ha una funzione di Green, poiché è convesso. Per $a = (0.3, 0, 0)$ occorre la funzione $h_a$ con valori $\Phi(y - a)$ sul bordo. Metti $k$ cariche su un ellissoide $1.7$ volte più grande, con $4k$ punti su $\partial U$. Allora $G(a, b) = \Phi(b - a) - h_a(b)$. Procedi allo stesso modo per $b = (-0.2, 0.3, 0.1)$.

| $k$ | $G(a, b)$ | $G(b, a)$ | Errore su $\partial U$ per $a$ | per $b$ |
| --- | --- | --- | --- | --- |
| $50$ | $0.03992743$ | $0.03992109$ | $4.5 \cdot 10^{-3}$ | $3.2 \cdot 10^{-3}$ |
| $100$ | $0.03992668$ | $0.03992678$ | $9.7 \cdot 10^{-4}$ | $2.2 \cdot 10^{-3}$ |
| $200$ | $0.03992628$ | $0.03992628$ | $1.4 \cdot 10^{-4}$ | $6.2 \cdot 10^{-4}$ |

I due valori vengono da due sistemi di equazioni diversi. Coincidono in un numero sempre maggiore di cifre, come prevede la simmetria della @prop:pgn-symmetry. Il potenziale senza il bordo è $\Phi(b - a) = 0.1345$. La superficie fredda ne toglie il $70$ per cento. All'interno, l'errore è molto minore che sul bordo, perché gli errori sul bordo hanno entrambi i segni e le loro medie sono piccole.
:::

Dove dovrebbero trovarsi le cariche? Per la palla e un polo $a$ la risposta è il punto immagine, e una sola carica basta. Se la superficie con le cariche racchiude quel punto immagine, nessuna carica può avvicinarsi ai dati $\Phi(y - a)$ con numeri $q_j$ piccoli. Il potenziale delle cariche è armonico fino alla superficie, e $h_a$ no. Se i dati si prolungano a una funzione armonica su tutto lo spazio, una superficie più grande è meglio (@exr:pgn-ellipsoid-square).

::: check chk:pgn-computing
1. La regola con $g = 1$ dà $0.23$ in un certo punto $x$. Che cosa concludi?
2. Nell'@alg:pgn-charges, perché nessuna carica deve trovarsi in $\bar U$?
3. L'errore massimo su $\partial U$ è $2 \cdot 10^{-6}$. Che cosa sai sull'errore al centro?
:::
