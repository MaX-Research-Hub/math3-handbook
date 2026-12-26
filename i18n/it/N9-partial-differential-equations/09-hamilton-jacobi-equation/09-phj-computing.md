---
title: Calcolo delle distanze
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/09-phj-computing.md
source_hash: "94805e7d"
translator: agent
reviewed_by: ""
---

## Il minimo su una griglia

Sia $n = 1$ e $H(p) = \frac12 p^2$, e sia $g$ nota nei punti della griglia $x_j = jh$, $0 \le j < N$. Sostituisci il minimo su $y$ con un minimo sulla griglia:
$$ U_i = \min_{0 \le j < N} \Big\{ \frac{(x_i - x_j)^2}{2t} + g(x_j) \Big\} . $$ {#eq:phj-grid-min}
Quanto è grande l'errore? Sia $y$ un punto di minimo per $u(x_i, t)$ e sia $x_j$ un punto della griglia con $|x_j - y| \le \frac h2$. Poiché $u(x_i, t) \le U_i$ e $|x_i - y| \le Kt$ (@exr:phj-lipschitz-slope), ottieni
$$ 0 \le U_i - u(x_i, t) \le \frac{|x_i - y|}{t} \cdot \frac h2 + \frac{h^2}{8t} + \frac{Kh}{2} \le Kh + \frac{h^2}{8t} , $$ {#eq:phj-grid-error}
purché $[x_i - Kt, x_i + Kt]$ sia contenuto nell'intervallo della griglia.

Il calcolo diretto richiede $N^2$ passaggi. Nel metodo che segue il numero di passaggi è proporzionale a $N$. Ogni $j$ dà una parabola $\frac{(x - x_j)^2}{2t} + g(x_j)$, e $u$ è l'inviluppo inferiore delle parabole. Tutte hanno lo stesso coefficiente direttivo, quindi due di loro si incontrano una e una sola volta. Con $x = \xi h$ e $a = \frac{h^2}{2t}$, le parabole $i < j$ si incontrano in
$$ \xi = \frac{i + j}{2} + \frac{g(x_j) - g(x_i)}{2a(j - i)} , $$ {#eq:phj-crossing}
e a destra di questo punto la parabola $j$ è più bassa. Quindi teniamo un elenco delle parabole sull'inviluppo, con i punti in cui iniziano.

::: algorithm alg:phj-hopf-lax (Formula di Hopf-Lax su una griglia)
1. In ingresso: i valori $g_0, \dots, g_{N-1}$, il passo $h$ e il tempo $t$
2. Per $j = 0, 1, \dots, N - 1$: calcola l'intersezione dell'@eq:phj-crossing della parabola $j$ con l'ultima parabola $i$ dell'elenco. Finché l'intersezione non sta a destra del punto in cui inizia $i$, cancella $i$ e prova con la parabola precedente. Poi aggiungi $j$ all'elenco con questa intersezione come punto in cui inizia
3. Scorri i punti della griglia da sinistra a destra, insieme all'elenco, e calcola in ogni punto il valore della parabola più bassa
4. Restituisci i valori $U_0, \dots, U_{N-1}$
:::

```go file=examples/N9/hopflax/hopflax.go region=envelope
a := h * h / (2 * t)
var hull []int     // the parabolas on the envelope, from left to right
var from []float64 // parabola hull[k] is the lowest one from from[k] on
for j := range g {
    s := math.Inf(-1)
    for len(hull) > 0 {
        i := hull[len(hull)-1]
        s = float64(i+j)/2 + (g[j]-g[i])/(2*a*float64(j-i))
        if s > from[len(from)-1] {
            break
        }
        hull, from = hull[:len(hull)-1], from[:len(from)-1]
    }
    hull, from = append(hull, j), append(from, s)
}
u, k := make([]float64, len(g)), 0
for i := range u {
    for k+1 < len(hull) && from[k+1] <= float64(i) {
        k++
    }
    d := float64(i - hull[k])
    u[i] = a*d*d + g[hull[k]]
}
return u
```

Una parabola $i$ cancellata non serve da nessuna parte: prima del suo punto di inizio è più bassa una parabola precedente, e dopo è più bassa la parabola $j$. Ogni parabola viene aggiunta una volta e cancellata al più una volta, quindi il numero di passaggi è proporzionale a $N$. Il metodo è dovuto a Felzenszwalb e Huttenlocher [@felzenszwalbhuttenlocher2012]. Per le soluzioni dell'@ex:phj-corners con $h = \frac{1}{100}$ e $t = \frac12, 1, \frac32$ il programma è esatto a meno degli errori di arrotondamento, perché i punti di minimo sono punti della griglia.

## Passate veloci

Per $|\nabla u| = 1$ su una griglia quadrata con passo $h$ sostituiamo le derivate con differenze che guardano verso il lato da cui arriva il fronte. Sia $a$ il più piccolo tra i valori dei due vicini orizzontali di un punto della griglia, e sia $b$ il più piccolo tra i due vicini verticali. Il valore $U$ nel punto è definito da
$$ \max(U - a, 0)^2 + \max(U - b, 0)^2 = h^2 . $$ {#eq:phj-upwind}
Il primo membro cresce con $U$ per $U > \min(a, b)$, quindi esiste una e una sola soluzione:
$$ U = \begin{cases} \min(a, b) + h , & |a - b| \ge h , \\ \frac12 \big( a + b + \sqrt{2h^2 - (a - b)^2} \big) , & |a - b| < h . \end{cases} $$ {#eq:phj-update}

::: algorithm alg:phj-sweeping (Passate veloci per la distanza)
1. In ingresso: una griglia quadrata con passo $h$, con valore $0$ nelle sorgenti e $\infty$ in tutti gli altri punti
2. Scorri tutti i punti della griglia e sostituisci ogni valore con il numero dell'@eq:phj-update se questo è minore
3. Ripeti il passaggio 2 con gli altri tre ordini dei punti: ciascuno dei due indici cresce o decresce
4. Ripeti i passaggi 2 e 3 finché nessun valore cambia più, e restituisci i valori
:::

```go file=examples/N9/hopflax/hopflax.go region=update
func update(a, b, h float64) float64 {
    if a > b {
        a, b = b, a
    }
    if !(b-a < h) { // also true if a and b are infinite
        return a + h
    }
    return (a + b + math.Sqrt(2*h*h-(b-a)*(b-a))) / 2
}
```

Ogni valore dipende solo dai vicini con valori minori, quindi l'informazione si propaga lungo le caratteristiche. Una passata con indici crescenti la trasporta lungo tutte le caratteristiche che vanno verso l'alto e a destra, in un solo passaggio. I quattro ordini servono per i quattro quadranti delle direzioni. Zhao ha dimostrato la convergenza e le stime dell'errore [@zhao2005].

Per una singola sorgente nel centro del quadrato unitario, un ciclo di quattro passate dà i valori finali. Gli errori massimi per $h = \frac{1}{40}, \frac{1}{80}, \frac{1}{160}, \frac{1}{320}$ sono $0.0256$, $0.0155$, $0.0092$ e $0.0053$. Il rapporto tra l'errore e $h|\log h|$ è compreso tra $0.27$ e $0.30$. Il logaritmo viene dalla sorgente, dove le derivate seconde della distanza sono dell'ordine di $\frac1r$.

::: check chk:phj-computing
1. Trova $U$ dall'@eq:phj-update per $h = 1$ e $a = b = 0$. Da quale retta è questa la distanza?
2. Perché la parabola con $j = 0$ non viene mai cancellata nell'@alg:phj-hopf-lax?
:::
