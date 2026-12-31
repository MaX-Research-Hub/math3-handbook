---
title: Poliedri e maglie
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/07-ggb-discrete.md
source_hash: "d444a2c7"
translator: agent
reviewed_by: ""
---

Un cubo ha otto vertici e in ogni vertice si incontrano tre quadrati. I loro angoli hanno somma $\frac{3\pi}{2}$, cioè $\frac{\pi}{2}$ meno del giro completo. Nel Capitolo 6 abbiamo chiamato questo angolo mancante difetto angolare (@def:gcv-angle-defect). La somma degli otto difetti del cubo è $8 \cdot \frac{\pi}{2} = 4\pi$, la curvatura totale di una sfera. I dodici vertici di un icosaedro regolare, dove si incontrano cinque triangoli, hanno ognuno il difetto $2\pi - \frac{5\pi}{3} = \frac{\pi}{3}$, e di nuovo $12 \cdot \frac{\pi}{3} = 4\pi$. La @fig:ggb-descartes mostra tutti e due i casi. Un poliedro ha la sua curvatura nei vertici, e il totale è lo stesso che per una superficie liscia.

::: figure fig:ggb-descartes {fig=g3-ggb-descartes width=1.0}
(a) Un cubo con i tre quadrati in un vertice. (b) I tre quadrati distesi: il vuoto è il difetto angolare $\frac{\pi}{2}$. (c) Un icosaedro regolare con i cinque triangoli in un vertice. (d) I cinque triangoli distesi, con il vuoto $\frac{\pi}{3}$. In tutti e due i casi i difetti hanno somma $4\pi$.
:::

## Il teorema di Cartesio

Per un poliedro convesso, il [[angle-defect|difetto angolare]] in un vertice $\mathbf{v}$ è $2\pi$ meno la somma degli angoli in $\mathbf{v}$ delle facce che contengono $\mathbf{v}$. Le facce sono poligoni convessi, non solo triangoli. Per una maglia triangolare è la @def:gcv-angle-defect. Il teorema seguente, il **teorema di Cartesio**, è la forma più antica del teorema di Gauss-Bonnet.

::: theorem thm:ggb-descartes (Teorema di Cartesio)
La somma dei difetti angolari di un poliedro convesso è $4\pi$.
:::

::: proof
Una faccia con $n_f$ lati è un poligono convesso, quindi i suoi angoli hanno somma $(n_f - 2)\pi$. Sommiamo su tutte le facce. Con $\sum_f n_f = 2E$, la somma di tutti gli angoli delle facce è $2\pi E - 2\pi F$. La somma dei difetti angolari è $2\pi V$ meno questa somma, cioè $2\pi(V - E + F) = 4\pi$ per il @thm:ggb-euler-polyhedra.
:::

::: lean thm:ggb-descartes
:::

Il teorema è più antico della formula di Eulero: sta in un manoscritto di Cartesio del 1630 circa [@federico1982]. L'@exr:ggb-euler-from-descartes percorre la dimostrazione all'indietro: una dimostrazione diretta del teorema di Cartesio dà una dimostrazione della formula di Eulero.

I difetti possono anche non essere positivi. Un poliedro non convesso può avere un vertice in cui le facce hanno più di $2\pi$ di angolo. È un vertice a sella con difetto negativo, come i vertici dentro il foro di una cornice. Ogni vertice convesso di un poliedro convesso ha difetto positivo, poiché gli angoli delle facce in un vertice convesso hanno somma minore di $2\pi$.

## Il teorema di Gauss-Bonnet discreto

Una maglia chiusa è un insieme finito di triangoli in $\mathbb{R}^3$, dati con i loro vertici, in cui ogni spigolo appartiene a esattamente due triangoli. Il difetto angolare $D_i$ nel vertice $\mathbf{x}_i$ è $2\pi$ meno la somma degli angoli dei triangoli in $\mathbf{x}_i$.

::: theorem thm:ggb-discrete-gauss-bonnet (Teorema di Gauss-Bonnet discreto)
Sia $M$ una maglia chiusa con $V$ vertici, $E$ spigoli e $F$ triangoli, e siano $D_1, \dots, D_V$ i suoi difetti angolari. Allora
$$ \sum_{i=1}^{V} D_i = 2\pi(V - E + F) . $$ {#eq:ggb-discrete-gauss-bonnet}
:::

::: proof
Gli angoli di ogni triangolo hanno somma $\pi$, quindi la somma degli angoli in tutti i vertici è $\pi F$, e $\sum_i D_i = 2\pi V - \pi F$. Ogni triangolo ha tre spigoli e ogni spigolo appartiene a due triangoli, quindi $3F = 2E$, e $\pi F = 2\pi E - 2\pi F$. Quindi $\sum_i D_i = 2\pi V - 2\pi E + 2\pi F$.
:::

::: lean thm:ggb-discrete-gauss-bonnet
:::

Questa dimostrazione è la gemella discreta della dimostrazione del @thm:ggb-gauss-bonnet-region: anche lì gli angoli erano raggruppati per vertice, e il conteggio $3F = 2E_i + E_b$ faceva il resto.

Il teorema spiega un fatto che il Capitolo 6 aveva trovato con gli esperimenti. Il quoziente $D_i/A_i$ approssima $K$ in un vertice solo sulle maglie con uno schema regolare, ma la somma dei $D_i$ è esatta su ogni maglia chiusa, anche se è grossolana e irregolare.

## Una verifica al computer

::: algorithm alg:ggb-discrete (Caratteristica di Eulero e difetto totale di una maglia)
Input: una maglia, con i vertici $\mathbf{x}_i$ e i triangoli.

1. Per ogni triangolo e per ognuna delle sue tre spigoli $\{i, j\}$, scritta con $i < j$, aggiungi $1$ a un conteggio per $\{i, j\}$.
2. La maglia è chiusa se ogni conteggio è $2$. Il numero $E$ è il numero delle spigoli con un conteggio.
3. Restituisci $\chi = V - E + F$, e la somma dei difetti angolari $D_i$ dell'@alg:gcv-discrete.
4. Per una maglia chiusa, verifica che $\lvert \sum_i D_i - 2\pi\chi \rvert$ sia $0$ a meno degli arrotondamenti.
:::

::: lean alg:ggb-discrete
:::

Il conteggio del passo 1 è una funzione dalle coppie di indici ai numeri interi. Ogni spigolo viene trovata una volta da ognuno dei suoi due triangoli.

```go file=examples/G3/mesh/topology.go region=euler
// EdgeCounts returns each edge {i, j} of m, written with i < j, with the number of triangles that contain it.
func (m Mesh) EdgeCounts() map[[2]int]int {
    c := make(map[[2]int]int)
    for _, t := range m.T {
        for k := 0; k < 3; k++ {
            i, j := t[k], t[(k+1)%3]
            if i > j {
                i, j = j, i
            }
            c[[2]int{i, j}]++
        }
    }
    return c
}

// Closed reports whether every edge of m lies in exactly two triangles.
func (m Mesh) Closed() bool {
    for _, n := range m.EdgeCounts() {
        if n != 2 {
            return false
        }
    }
    return true
}

// EulerCharacteristic returns V - E + F for the vertices, edges and triangles of m.
func (m Mesh) EulerCharacteristic() int {
    return len(m.V) - len(m.EdgeCounts()) + len(m.T)
}

// DefectSum returns the sum of the angle defects of the vertices of m.
func (m Mesh) DefectSum() float64 {
    _, d, _ := m.Curvatures()
    s := 0.0
    for _, x := range d {
        s += x
    }
    return s
}
```

Per le maglie di prova di ogni genere prendiamo la superficie di un solido formato da cubi unitari. Il solido ha tre file di $2g + 1$ cubi, e nella fila centrale manca un cubo ogni due, quindi restano $g$ fori quadrati. Ogni quadrato sulla superficie diventa due triangoli, orientati dalla normale esterna.

```go file=examples/G3/mesh/topology.go region=genus
// Slab returns the closed mesh of the boundary of a solid made of unit cubes: the cells (i, j, 0) with
// 0 <= i < 3 and 0 <= j < 2g + 1, without the g cells (1, 2k + 1). The solid has g holes, so its boundary
// has the genus g. Each square of the boundary is cut into two triangles, oriented by the outer normal.
func Slab(g int) Mesh {
    full := func(i, j, k int) bool {
        if i < 0 || i >= 3 || j < 0 || j >= 2*g+1 || k != 0 {
            return false
        }
        return !(i == 1 && j%2 == 1)
    }
    var m Mesh
    index := make(map[[3]int]int)
    vertex := func(p [3]int) int {
        if n, ok := index[p]; ok {
            return n
        }
        index[p] = len(m.V)
        m.V = append(m.V, Vec{float64(p[0]), float64(p[1]), float64(p[2])})
        return index[p]
    }
    for i := 0; i < 3; i++ {
        for j := 0; j < 2*g+1; j++ {
            if !full(i, j, 0) {
                continue
            }
            cell := [3]int{i, j, 0}
            for a := 0; a < 3; a++ {
                for _, s := range []int{1, -1} {
                    nb := cell
                    nb[a] += s
                    if full(nb[0], nb[1], nb[2]) {
                        continue
                    }
                    // The face of the cell across the axis a, with b, c the next axes in cyclic order.
                    b, c := (a+1)%3, (a+2)%3
                    corner := func(db, dc int) int {
                        p := cell
                        if s > 0 {
                            p[a]++
                        }
                        p[b] += db
                        p[c] += dc
                        return vertex(p)
                    }
                    q := [4]int{corner(0, 0), corner(1, 0), corner(1, 1), corner(0, 1)}
                    if s < 0 {
                        q[1], q[3] = q[3], q[1]
                    }
                    m.T = append(m.T, [3]int{q[0], q[1], q[2]}, [3]int{q[0], q[2], q[3]})
                }
            }
        }
    }
    return m
}
```

I test del pacchetto verificano che ogni maglia sia chiusa, che ogni spigolo sia percorsa una volta in ogni senso dai suoi due triangoli, che $\chi = 2 - 2g$, e che la somma dei difetti sia $2\pi\chi$. I risultati:

| $g$ | $V$ | $E$ | $F$ | $\chi$ | $\sum_i D_i$ | $2\pi\chi$ |
|---:|---:|---:|---:|---:|-------:|-------:|
| 0 | 16 | 42 | 28 | 2 | 12.566370614359 | 12.566370614359 |
| 1 | 32 | 96 | 64 | 0 | 0.000000000000 | 0 |
| 2 | 48 | 150 | 100 | -2 | -12.566370614359 | -12.566370614359 |
| 3 | 64 | 204 | 136 | -4 | -25.132741228718 | -25.132741228718 |

Ogni foro aggiunge $16$ vertici, $54$ spigoli e $36$ triangoli, e $16 - 54 + 36 = -2$. La @fig:ggb-mesh-check mostra le quattro maglie con le loro somme. I test verificano anche le maglie a toro del Capitolo 6, dove $\chi = 0$ e la somma dei difetti è $0$ per tutti e due gli schemi di diagonali, e l'icosaedro regolare, con dodici difetti di $\frac{\pi}{3}$.

::: figure fig:ggb-mesh-check {fig=g3-ggb-mesh-check width=1.0}
Le maglie delle superfici di solidi formati da cubi unitari con $g = 0, 1, 2, 3$ fori. I vertici con difetto angolare positivo sono segnati con punti scuri, e i vertici con difetto negativo con punti chiari. Sotto ogni maglia ci sono $V - E + F$ e la somma dei suoi difetti: $\chi = 2 - 2g$ e $2\pi\chi$.
:::

::: pitfall pit:ggb-mesh-not-closed
Per il teorema discreto serve che ogni spigolo appartenga a esattamente due triangoli. Una maglia a cui manca un pezzo, oppure una maglia in cui due copie di un vertice non sono state unite, viola il conteggio $3F = 2E$, e allora la somma dei difetti non dice nulla. Se un file salva ogni triangolo con tre vertici tutti suoi, unisci prima i vertici uguali. Il passo 2 dell'@alg:ggb-discrete trova tutti e due i problemi.
:::

::: check chk:ggb-discrete
1. Trova il difetto angolare in un vertice di un ottaedro regolare e di un dodecaedro regolare, le cui facce sono pentagoni regolari, e verifica il @thm:ggb-descartes.
2. Una maglia chiusa ha solo vertici in cui si incontrano sei triangoli, ognuno equilatero. Qual è la sua caratteristica di Eulero?
3. Perché ogni foro del solido nella tabella aggiunge $16$ vertici?
:::
