---
title: Il problema di Plateau
source: content/G3-curves-and-surfaces/11-minimal-surfaces/06-msf-plateau.md
source_hash: "a414f509"
translator: agent
reviewed_by: ""
---

Un telaio di filo immerso nell'acqua saponata ne esce con una lamina, e la lamina è una superficie minima. Questa sezione enuncia il teorema di Douglas e Radó, secondo cui ogni curva chiusa è il bordo di una superficie di questo tipo, studia la lamina fra due anelli, enuncia il teorema di Bernstein e calcola grafici minimi per rilassamento.

## Lamine di sapone

La tensione superficiale di una lamina di sapone è una forza per unità di lunghezza nella lamina, la stessa in tutte le direzioni. L'energia della lamina è questa tensione moltiplicata per la sua area. In equilibrio l'area è critica rispetto a tutte le piccole deformazioni che lasciano fisso il telaio, quindi la lamina è minima per il @cor:msf-critical. La pressione è la stessa dalle due parti di una lamina aperta. Una bolla di sapone ha dentro una pressione maggiore, e la sua curvatura media è costante e diversa da $0$.

Plateau fece molti esperimenti di questo tipo e li pubblicò nel 1873 [@plateau1873]. Il problema che porta il suo nome è più antico: Lagrange lo aveva posto per i grafici.

::: definition def:msf-plateau-problem (Il problema di Plateau)
Il **problema di Plateau** chiede, data una curva chiusa semplice $\Gamma$ in $\mathbb{R}^3$, una superficie minima di tipo disco con bordo $\Gamma$.
:::

::: lean def:msf-plateau-problem
:::

Per una curva piana la risposta è la regione piana che racchiude. Per una curva qualsiasi dello spazio non conosciamo formule. Douglas e Radó risolsero il problema nel 1930 e nel 1931 nella forma seguente [@douglas1931; @rado1930].

::: theorem thm:msf-douglas-rado (Teorema di Douglas e Radó)
Sia $\Gamma$ una curva chiusa semplice di lunghezza finita in $\mathbb{R}^3$. Esiste un'applicazione continua $\mathbf{x}$ del disco unitario chiuso in $\mathbb{R}^3$ che manda la circonferenza unitaria in modo biunivoco su $\Gamma$. Le sue coordinate sono armoniche nel disco aperto, dove vale $E = G$ e $F = 0$. Fra tutte queste applicazioni del disco con bordo $\Gamma$ ha area minima.
:::

L'applicazione può non essere regolare in punti isolati del disco aperto, dove $E = G = 0$. Per l'@eq:msf-laplace è una superficie minima lontano da questi punti. Lavori successivi hanno mostrato che una soluzione di area minima non ha punti di questo tipo dentro il disco. Nella dimostrazione Douglas minimizza l'energia $\frac12 \iint (\lVert \mathbf{x}_u \rVert^2 + \lVert \mathbf{x}_v \rVert^2) \, du \, dv$ al posto dell'area, e l'@exr:msf-douglas-source spiega perché.

## Due anelli

Siano date due circonferenze di raggio $1$ nei piani $z = -c$ e $z = c$, con l'asse $z$ come asse comune. La superficie di rotazione di una catenaria $r = a\cosh(z/a)$ contiene tutte e due le circonferenze quando $a\cosh(c/a) = 1$. Con $t = c/a$ questo diventa
$$ \frac{t}{\cosh t} = c . $$ {#eq:msf-rings}
La funzione $t/\cosh t$ cresce da $0$ fino al suo valore massimo, raggiunto nella radice $t^* \approx 1.1997$ di $t\tanh t = 1$, e poi decresce fino a $0$. Il suo valore massimo è $c^* = t^*/\cosh t^* \approx 0.6627$. Quindi per $c < c^*$ esistono due catenoidi per gli anelli, per $c = c^*$ ce n'è una sola e per $c > c^*$ nessuna (@exr:msf-critical-distance). Per il @thm:msf-catenoid in quest'ultimo caso nessuna superficie minima connessa di rotazione unisce gli anelli.

::: algorithm alg:msf-catenoid (I catenoidi per due anelli)
In ingresso: la semidistanza $c > 0$ fra due anelli di raggio $1$.

1. Trova la radice $t^*$ di $t\tanh t = 1$ in $[0.5, 2]$ con il metodo della bisezione e poni $c^* = t^*/\cosh t^*$.
2. Se $c > c^*$, segnala che nessun catenoide unisce gli anelli.
3. Altrimenti trova le radici $t_1 \le t^* \le t_2$ dell'@eq:msf-rings con il metodo della bisezione in $[0, t^*]$ e in $[t^*, 50]$, e restituisci $a_1 = c/t_1$ e $a_2 = c/t_2$.
:::

::: lean alg:msf-catenoid
:::

```go file=examples/G3/minimal/minimal.go region=catenoid
// Critical returns the root t* of t tanh t = 1 and the largest half distance c* = t*/cosh t* of two rings of
// radius 1 that a catenoid can join, by bisection.
func Critical() (t, c float64) {
    lo, hi := 0.5, 2.0
    for k := 0; k < 100; k++ {
        m := (lo + hi) / 2
        if m*math.Tanh(m) < 1 {
            lo = m
        } else {
            hi = m
        }
    }
    t = (lo + hi) / 2
    return t, t / math.Cosh(t)
}

// Catenoids returns the parameters a1 > a2 of the two catenoids r = a cosh(z/a) through the rings r = 1 at
// z = -c and z = c. It solves t/cosh t = c for t = c/a on each side of t*, by bisection. The result ok is
// false when c > c*, and then no catenoid joins the rings.
func Catenoids(c float64) (a1, a2 float64, ok bool) {
    ts, cs := Critical()
    if c <= 0 || c > cs {
        return 0, 0, false
    }
    root := func(lo, hi float64, up bool) float64 {
        for k := 0; k < 200; k++ {
            m := (lo + hi) / 2
            if (m/math.Cosh(m) < c) == up {
                lo = m
            } else {
                hi = m
            }
        }
        return (lo + hi) / 2
    }
    t1 := root(0, ts, true)
    t2 := root(ts, 50, false)
    return c / t1, c / t2, true
}

// CatenoidArea returns the area pi a (2c + a sinh(2c/a)) of the catenoid r = a cosh(z/a) for -c <= z <= c.
func CatenoidArea(a, c float64) float64 {
    return math.Pi * a * (2*c + a*math.Sinh(2*c/a))
}
```

I test trovano $t^* = 1.199679$ e $c^* = 0.662743$. Per $c = 0.5$ trovano $a_1 = 0.848338$ e $a_2 = 0.235095$, e le differenze centrali danno $\lvert H \rvert < 10^{-5}$ su tutti e due i catenoidi. L'area del pezzo tra gli anelli è $\pi a(2c + a\sinh(2c/a))$, poiché $\sqrt{EG - F^2} = a\cosh^2(z/a)$ nella carta @eq:msf-revolution. Per $c = 0.5$ il catenoide largo ha area $5.9918$ e quello stretto $6.8457$.

Tutti e due i catenoidi sono minimi, ma solo quello largo può essere una lamina di sapone. La lamina può anche essere fatta di due dischi piani, uno in ogni anello, con area totale $2\pi$. Le tre aree sono confrontate nella @fig:msf-catenoid-break. Per $c$ minore di $c_G \approx 0.5277$ il catenoide largo ha area minore dei dischi. Tra $c_G$ e $c^*$ è critico e stabile, ma i due dischi hanno area minore. Quando gli anelli si allontanano oltre $c^*$, la lamina si stringe nella parte centrale e si rompe, e restano due dischi.

::: figure fig:msf-catenoid-break {fig=g3-msf-catenoid-break width=0.7}
Le aree del catenoide largo, del catenoide stretto e dei due dischi, in funzione della semidistanza $c$ tra gli anelli. Il catenoide largo ha l'area più piccola per $c < c_G \approx 0.5277$. I due catenoidi si incontrano in $c^* \approx 0.6627$ e oltre questo valore restano solo i dischi.
:::

## Il teorema di Bernstein

Le funzioni armoniche sull'intero piano possono crescere in molti modi, come $x^2 - y^2$ ed $e^x\cos y$. Le soluzioni dell'equazione delle superfici minime sull'intero piano invece no.

::: theorem thm:msf-bernstein (Il teorema di Bernstein)
Sia $h$ una funzione liscia su tutto $\mathbb{R}^2$ con grafico minimo. Allora $h$ è affine e il grafico è un piano.
:::

Bernstein lo dimostrò nel 1915 [@bernstein1915]. Nel **teorema di Bernstein** serve l'intero piano. La superficie di Scherk è un grafico minimo su $(-\pi/2, \pi/2)^2$ che non è un piano. La stessa domanda in dimensione più alta chiede se un grafico minimo su tutto $\mathbb{R}^n$ è un iperpiano. La risposta è sì per $n \le 7$, e Bombieri, De Giorgi e Giusti mostrarono nel 1969 che è no per $n \ge 8$ [@bombieri1969].

Per le superfici minime complete, immerse e a curvatura totale finita, il piano e il catenoide sono stati per due secoli gli unici esempi noti. Nel 1984 Costa trovò un nuovo esempio di genere uno con tre estremità [@costa1984], e Hoffman e Meeks dimostrarono che non ha autointersezioni [@hoffman1985]. Da allora ne sono state trovate molte altre, e l'@exr:msf-costa-source calcola la curvatura totale della superficie di Costa.

## Grafici minimi per rilassamento

Per un telaio che è un grafico sul bordo di un quadrato possiamo cercare la lamina come grafico $z = h(x, y)$ che risolve l'@eq:msf-minimal-equation con i valori al bordo assegnati. Su una griglia di passo $d$ le differenze centrali sostituiscono $h_x$, $h_y$, $h_{xx}$, $h_{yy}$ e $h_{xy}$. Risolviamo l'equazione che ne risulta nel punto $(i, j)$ della griglia rispetto a $h_{ij}$, tenendo fissi gli altri valori. Con $p$, $q$ e $d^2 h_{xy}$ ricavati dai vicini, $A = 1 + q^2$ e $C = 1 + p^2$, questo dà
$$ h_{ij} = \frac{A(h_{i+1,j} + h_{i-1,j}) + C(h_{i,j+1} + h_{i,j-1}) - 2pq \, d^2 h_{xy}}{2(A + C)} . $$ {#eq:msf-relax}
Per $p = q = 0$ questa è la media dei quattro vicini, la formula a cinque punti della @prop:hder-five-point per il laplaciano.

::: algorithm alg:msf-relax (Un grafico minimo per rilassamento)
In ingresso: i valori di $h$ sul bordo di una griglia di $(n + 1) \times (n + 1)$ punti di passo $d$, una prima approssimazione all'interno e il numero di passate.

1. In ogni passata visita i punti interni in ordine e sostituisci $h_{ij}$ con il secondo membro dell'@eq:msf-relax, usando i valori correnti dei vicini.
2. Registra la maggiore variazione di un valore nella passata.
3. Restituisci la griglia e l'elenco delle variazioni.
:::

::: lean alg:msf-relax
:::

```go file=examples/G3/minimal/minimal.go region=relax
// Relax solves the minimal surface equation (1 + h_y^2) h_xx - 2 h_x h_y h_xy + (1 + h_x^2) h_yy = 0 on the
// grid of (n+1) x (n+1) points (x0 + i d, y0 + j d) of a square of side n d. The grid h holds the boundary
// values on its edges and a first guess inside. Each sweep visits the inner points in order and sets h[i][j]
// to the value that solves the equation of central differences at that point, with h_x, h_y and h_xy taken
// from the neighbours. Relax runs the given number of sweeps and returns, after each sweep, the largest
// change of a value in that sweep.
func Relax(h [][]float64, d float64, sweeps int) []float64 {
    n := len(h) - 1
    changes := make([]float64, 0, sweeps)
    for s := 0; s < sweeps; s++ {
        worst := 0.0
        for i := 1; i < n; i++ {
            for j := 1; j < n; j++ {
                p := (h[i+1][j] - h[i-1][j]) / (2 * d)
                q := (h[i][j+1] - h[i][j-1]) / (2 * d)
                pq := (h[i+1][j+1] - h[i+1][j-1] - h[i-1][j+1] + h[i-1][j-1]) / 4
                a, c := 1+q*q, 1+p*p
                next := (a*(h[i+1][j]+h[i-1][j]) + c*(h[i][j+1]+h[i][j-1]) - 2*p*q*pq) / (2 * (a + c))
                worst = math.Max(worst, math.Abs(next-h[i][j]))
                h[i][j] = next
            }
        }
        changes = append(changes, worst)
    }
    return changes
}
```

I test prendono i valori al bordo della superficie di Scherk sul quadrato $[-1.2, 1.2]^2$ e partono da $0$ all'interno. Con $n = 16$ l'errore massimo rispetto all'@eq:msf-scherk è $1.20 \cdot 10^{-3}$, mentre con $n = 32$ è $3.03 \cdot 10^{-4}$. Il rapporto $3.94$ mostra un errore dell'ordine di $d^2$. Il numero di passate cresce con $n$: la variazione massima scende sotto $10^{-10}$ dopo $647$ passate per $n = 16$ e dopo $1968$ passate per $n = 32$. Il grafico nella @fig:msf-relaxation mostra come diminuisce l'errore.

::: figure fig:msf-relaxation {fig=g3-msf-relaxation width=0.7}
L'errore massimo rispetto alla superficie di Scherk (tratto pieno) e la massima variazione in una passata (tratteggiata) in funzione del numero di passate, per $n = 8$, $16$ e $32$ sul quadrato $[-1.2, 1.2]^2$. L'errore si ferma all'errore delle differenze, di ordine $d^2$, mentre la variazione continua a diminuire.
:::

::: check chk:msf-plateau
1. Che cosa dà il problema di Plateau per una circonferenza in un piano? Per due circonferenze in piani paralleli, la risposta è del tipo di un disco?
2. Per $c = 0.6$, chi ha l'area minore: il catenoide largo o i due dischi?
3. Perché l'@eq:msf-relax si riduce alla media dei quattro vicini quando $h$ è costante vicino al punto?
:::
