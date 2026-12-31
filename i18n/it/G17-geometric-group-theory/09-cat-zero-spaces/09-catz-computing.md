---
title: Al calcolatore
source: content/G17-geometric-group-theory/09-cat-zero-spaces/09-catz-computing.md
source_hash: "c681a7a7"
translator: agent
reviewed_by: ""
---

Calcoliamo la condizione sul link per un complesso finito, e il centro di un insieme finito.

::: algorithm alg:catz-links (La condizione sul link in dimensione 2)
In ingresso: un elenco finito di poligoni regolari di lato $1$, ognuno come parola nei lati orientati del complesso. In uscita: la lunghezza del più corto laccio iniettivo nei link, oppure $\infty$.

1. Per ogni angolo tra due lati consecutivi $s$ e $t$ di un poligono con $n$ lati, unisci la fine di $s$ all'inizio di $t$ con un lato di lunghezza $(1 - \frac2n)\pi$.
2. Per ogni lato di questo grafo, toglilo e calcola il cammino più breve tra i suoi due estremi nel resto del grafo. Aggiungi la lunghezza del lato.
3. Restituisci il più piccolo di questi valori. Il complesso soddisfa la condizione sul link esattamente quando il risultato è almeno $2\pi$.
:::

Il grafo del passo 1 è l'unione di tutti i link. Una lettera maiuscola in una parola rappresenta un lato percorso dalla fine all'inizio. Le lunghezze sono in unità di $\pi$. La funzione `ShortestLoop` nello stesso file esegue i passi 2 e 3.

```go file=examples/G17/catzero/links.go region=links
// Edge è un arco di un link. La sua lunghezza è un angolo, in multipli di pi.
type Edge struct {
    U, V   int
    Length float64
}

// Links restituisce gli archi di tutti i link. L'inizio di a è il vertice 0, il suo fine è 1, l'inizio di b è 2, e così via.
func Links(polygons []string) []Edge {
    var link []Edge
    for _, w := range polygons {
        n := len(w)
        for i := range w {
            s, t := w[i], w[(i+1)%n]
            end, start := 2*int(s|0x20-'a')+1, 2*int(t|0x20-'a')
            if s < 'a' {
                end--
            }
            if t < 'a' {
                start++
            }
            link = append(link, Edge{end, start, 1 - 2/float64(n)})
        }
    }
    return link
}
```

| Complesso | Parole | Angoli | Laccio più breve | Condizione sul link |
|---|---|---|---|---|
| toro | $abAB$ | $4$ | $2\pi$ | soddisfatta |
| superficie di un cubo | sei quadrati | $24$ | $\frac{3\pi}{2}$ | non soddisfatta |
| sette triangoli | @ex:catz-seven | $21$ | $2\pi$ | soddisfatta |
| genere $2$ da tre quadrati | $abAP$, $pBqD$, $cdCQ$ | $12$ | $6\pi$ | soddisfatta |
| $BS(1, 2)$ come pentagono | $taTAA$ | $5$ | $\frac{9\pi}{5}$ | non soddisfatta |

## Il centro di un insieme finito

Per un insieme finito $Y$ sia $R(x)$ la massima distanza da $x$ a un punto di $Y$. Il centro $c_Y$ è il punto in cui $R$ è minimo.

::: algorithm alg:catz-centre (Passi verso il punto più lontano)
In ingresso: un insieme finito $Y$ in uno spazio CAT(0) completo in cui sappiamo calcolare distanze e punti delle geodetiche, e un numero $n$. In uscita: un punto $x_n$.

1. Sia $x_1$ un punto di $Y$.
2. Per $i = 1, \dots, n - 1$ sia $y$ un punto di $Y$ più lontano da $x_i$. Sia $x_{i+1}$ il punto alla frazione $\frac{1}{i+1}$ di $[x_i, y]$.
:::

::: proposition prop:catz-farthest (Errore dell'algoritmo)
Per i punti dell'@alg:catz-centre vale $d(x_i, c_Y) \leq \frac{r_Y}{\sqrt i}$, quindi $R(x_i) \leq r_Y \bigl( 1 + \frac{1}{\sqrt i} \bigr)$.
:::

::: proof
Sia $c = c_Y$ e $r = r_Y$. Prima dimostriamo che
$$ R(x)^2 \geq r^2 + d(x, c)^2 \qquad \text{per ogni } x . $$ {#eq:catz-far}
Sia $z$ il punto alla frazione $t > 0$ di $[c, x]$ e sia $y \in Y$ il punto più lontano da $z$. Allora $r^2 \leq d(y, z)^2 \leq (1 - t)r^2 + tR(x)^2 - t(1 - t)d(x, c)^2$ per l'@eq:catz-fraction. Quindi $R(x)^2 \geq r^2 + (1 - t)d(x, c)^2$. Ora fai tendere $t$ a $0$.

Ora sia $y$ il più lontano da $x_i$, sia $t = \frac{1}{i+1}$ e $\delta_i = d(x_i, c)^2$. Per l'@eq:catz-fraction con il vertice $c$ e per l'@eq:catz-far
$$ \delta_{i+1} \leq (1 - t)\delta_i + tr^2 - t(1 - t)(r^2 + \delta_i) = (1 - t)^2\delta_i + t^2r^2 . $$
Vale $\delta_1 \leq r^2$. Se $\delta_i \leq \frac{r^2}{i}$, allora $\delta_{i+1} \leq \frac{ir^2}{(i+1)^2} + \frac{r^2}{(i+1)^2} = \frac{r^2}{i+1}$.
:::

In un albero la risposta è esatta: $c_Y$ è il punto medio $m$ di due punti $y, z \in Y$ alla massima distanza. Altrimenti $d(m, w) > \frac12 d(y, z)$ per qualche $w \in Y$. Il cammino da $m$ a $w$ parte da $m$ in una direzione diversa da $[m, y]$ o da $[m, z]$, quindi $w$ è troppo lontano da $y$ o $z$. Nel piano questa regola non funziona. Per un triangolo equilatero di lato $1$ il raggio è $\frac{1}{\sqrt3} = 0.577$ e non $\frac12$.

```go file=examples/G17/catzero/centre.go region=centre
// Space è uno spazio geodetico. Along(x, y, t) è il punto alla frazione t di [x, y].
type Space[P any] interface {
    Dist(x, y P) float64
    Along(x, y P, t float64) P
}

// Farthest restituisce un punto più lontano di ys da x, e la sua distanza.
func Farthest[P any](s Space[P], x P, ys []P) (P, float64) {
    far, r := ys[0], 0.0
    for _, y := range ys {
        if d := s.Dist(x, y); d > r {
            far, r = y, d
        }
    }
    return far, r
}

// Centre parte da ys[0] e si muove verso il punto più lontano.
func Centre[P any](s Space[P], ys []P, steps int) P {
    x := ys[0]
    for i := 1; i <= steps; i++ {
        far, _ := Farthest(s, x, ys)
        x = s.Along(x, far, 1/float64(i+1))
    }
    return x
}
```

La tabella seguente mostra l'@alg:catz-centre per $1000$ vertici casuali di un albero casuale con $5000$ vertici, e per $1000$ punti casuali di un disco di raggio $3$ in $\mathbb{H}^2$.

| Passi | $R$ nell'albero | Distanza da $c_Y$ | Stima | $R$ in $\mathbb{H}^2$ |
|---|---|---|---|---|
| $10$ | $15.364$ | $0.364$ | $4.523$ | $3.207$ |
| $100$ | $15.040$ | $0.040$ | $1.493$ | $3.007$ |
| $1000$ | $15.004$ | $0.004$ | $0.474$ | $3.000$ |

Il raggio esatto nell'albero è $15$. In questi esempi l'algoritmo è molto migliore della sua stima.

::: check chk:catz-computing
1. Quale grafo produce il passo 1 dell'@alg:catz-links per la sola parola $aaa$, e qual è il laccio più breve?
2. Esegui a mano l'@alg:catz-centre per $Y = \{0, 1\} \subset \mathbb{R}$ con $x_1 = 0$. Quali sono $x_2$, $x_3$ e $x_4$?
:::
