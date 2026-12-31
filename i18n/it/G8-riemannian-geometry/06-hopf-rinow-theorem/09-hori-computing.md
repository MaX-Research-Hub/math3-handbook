---
title: Calcolo delle geodetiche minime
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/09-hori-computing.md
source_hash: "fa3b5356"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:hori-closed-geodesic non dice come trovare il laccio. Il pacchetto `examples/G8/completeness` accorcia un laccio passo dopo passo.

## Accorciare un laccio

Sia $M$ il quoziente di un dominio di $\mathbb{R}^n$ per un gruppo di isometrie, per esempio un toro o il cilindro $C_\lambda$. Sia $T$ un elemento del gruppo. Il programma mantiene i punti $x_0, \dots, x_{n-1}$ del dominio, con $x_n = T(x_0)$. Le geodetiche minime tra punti vicini formano con questi un laccio in $M$.

::: algorithm alg:hori-shorten (Accorciare un laccio)
In ingresso: una metrica $g$, un'isometria $T$, punti $x_0, \dots, x_{n-1}$ con $n \ge 2$ e vicini tra loro, e un numero $\varepsilon > 0$.

1. Per $i = 0, 1, \dots, n - 1$ a turno, sostituisci $x_i$ con il punto medio della geodetica minima da $x_{i-1}$ a $x_{i+1}$. Qui $x_{-1} = T^{-1}(x_{n-1})$ e $x_n = T(x_0)$. Questa è una passata.
2. Dopo dieci passate calcola la lunghezza $\sum_i d(x_i, x_{i+1})$.
3. Fermati quando dieci passate rendono il laccio più corto di meno di $\varepsilon$.
:::

::: proposition prop:hori-shorten (Che cosa fa una passata)
Sia $M$ compatta e connessa, prendi $\delta$ dal @lem:hori-near-loops, e supponi che tutti i vicini di un laccio siano a distanza minore di $\frac{\delta}{2}$.

1. Nessun passo rende il laccio più lungo, né aumenta la massima distanza tra vicini. Il laccio resta nella sua classe.
2. Se un laccio è il limite di una sottosuccessione delle passate, è una geodetica chiusa oppure costante.
:::

::: proof
Sia $x$ un punto con vicini $p$ e $q$, e sia $m$ il punto medio. Allora $d(p, m) + d(m, q) = d(p, q) \le d(p, x) + d(x, q)$, e $d(p, m) = d(m, q) = \frac{1}{2} d(p, q)$ è al massimo la maggiore tra $d(p, x)$ e $d(x, q)$. Il pezzo da $p$ a $x$ e il pezzo da $p$ a $m$ restano tutti e due a distanza minore di $\frac{\delta}{2}$ da $p$, e gli altri due pezzi restano a distanza minore da $q$. Così il laccio vecchio e quello nuovo sono a distanza minore di $\delta$ uno dall'altro, e stanno nella stessa classe.

Per la parte 2, sia $z$ il laccio limite. Una passata $S$ dipende continuamente dai punti. Le lunghezze dei lacci decrescono verso un limite $\ell$, quindi $L(z) = \ell$ e $L(S(z)) = \ell$. Nessun passo della passata di $z$ cambia la lunghezza. Quindi in ogni passo $d(p, x) + d(x, q) = d(p, q)$. I due pezzi in $x$ formano allora la geodetica minima da $p$ a $q$. Così il laccio non ha un angolo in $x$, e il passo sposta solo $x$ lungo il laccio. Questo vale per ogni punto a turno, quindi $z$ non ha angoli. Se alcuni vicini coincidono e $\ell > 0$, usa $S(S(z))$: è la stessa curva, e tutti i suoi vicini sono distinti.
:::

```go file=examples/G8/completeness/completeness.go region=shorten
// Sweep moves each point of the loop in turn to the middle of the geodesic between its two neighbours.
func Sweep(g Metric, T Deck, loop [][]float64, steps int) {
    for i := range loop {
        p, q := neighbours(T, loop, i)
        loop[i], _ = geodesics.Flow(g, p, between(g, p, q, steps, 1e-7), 0.5, steps)
    }
}

// Shorten sweeps in rounds of ten until one round makes the loop shorter by less than tol. It returns the length and
// the number of sweeps, at most most.
func Shorten(g Metric, T Deck, loop [][]float64, steps, most int, tol float64) (float64, int) {
    last, k := Length(g, T, loop, steps), 0
    for k < most {
        for range 10 {
            Sweep(g, T, loop, steps)
        }
        k += 10
        next := Length(g, T, loop, steps)
        if last-next < tol {
            return next, k
        }
        last = next
    }
    return last, k
}
```

La funzione `between` trova il vettore $v$ con $\exp_p(v) = q$, con passi come quelli dell'@alg:rgeo-shooting. `neighbours` restituisce i punti prima e dopo `loop[i]`, e `Length` somma le lunghezze dei pezzi.

## Quale laccio è il più corto?

Il limite può non essere un laccio minimo, e può dipendere dal punto di partenza. Quindi il programma prova diverse partenze.

::: algorithm alg:hori-classes (Lacci minimi su un toro)
In ingresso: una metrica $g$ su $\mathbb{R}^2/\mathbb{Z}^2$, una classe $(a, b) \ne (0, 0)$, e numeri $m$ e $n$.

1. Prendi $m$ segmenti paralleli da $x$ a $x + (a, b)$, con $n$ punti su ognuno.
2. Applica dieci passate a ogni laccio, e conserva il risultato più corto.
3. Applica l'@alg:hori-shorten a questo laccio.
:::

```go file=examples/G8/completeness/completeness.go region=classes
// Shortest looks for a shortest loop of the class (a, b) on the torus R^2/Z^2 with the metric g.
func Shortest(g Metric, a, b float64, m, n int) ([][]float64, float64) {
    T := Shift(a, b)
    var best [][]float64
    length := math.Inf(1)
    for i := range m {
        s := float64(i) / float64(m) / (a*a + b*b)
        loop := Line(T, []float64{-b * s, a * s}, n)
        if l, _ := Shorten(g, T, loop, 3, 10, 1e-4); l < length {
            best, length = loop, l
        }
    }
    length, _ = Shorten(g, T, best, 4, 100, 1e-6)
    return best, length
}
```

I test confrontano i risultati con lunghezze note.

- *Il toro piatto, classe $(1, 2)$.* Otto punti di un segmento vengono spostati a caso fino a $0.2$ in ogni coordinata. Dopo $40$ passate la lunghezza è $2.236067977$, vicina a $\sqrt5$.
- *Il cilindro $C_2$.* Quattro punti sulla retta $x = y$ danno un laccio di lunghezza $0.97890$. Dopo 320 passate la lunghezza è $0.693147$, cioè $\log 2$ (@ex:hori-cylinder-geodesic).
- *Il corno dell'@ex:hori-horn.* Dodici punti partono sulla circonferenza $r = 0$. Dopo 5 passate il primo punto sta a $r = 0.585$ e dopo 15 passate a $r = 1.066$. Le lunghezze sono $3.416$ e $2.143$. Il laccio scivola via.

::: example ex:hori-bump (Un toro con una gobba)
Dai a $\mathbb{R}^2/\mathbb{Z}^2$ la metrica $g = dx^2 + dy^2 + dh^2$ del grafico di $h = \frac{1}{2} \sin^2(\pi x) \sin^2(\pi y)$. Vale $g \ge dx^2 + dy^2$, quindi ogni laccio della classe $(a, b)$ ha lunghezza almeno $\sqrt{a^2 + b^2}$. Le rette $y = 0$ e $x = 0$ hanno lunghezza $1$, poiché $h = 0$ lì. Questa è quindi la lunghezza minima delle classi $(1, 0)$ e $(0, 1)$, e il programma trova queste rette.

Per la classe $(1, 1)$ il programma trova un laccio di lunghezza $1.4679$ che aggira la gobba (@fig:hori-shorten). La diagonale $x = y$ passa per la cima. È una geodetica chiusa per la @prop:rgeo-fixed-set, poiché la riflessione $(x, y) \mapsto (y, x)$ lascia invariata $g$. La sua lunghezza è $1.8394$. Le passate che partono sulla diagonale vi restano, e le passate che partono vicino alla diagonale se ne allontanano.

Che cosa abbiamo dimostrato? Entro gli errori del calcolo, la lunghezza minima è compresa tra $\sqrt2 = 1.4142$ e $1.4679$. I numeri non dimostrano che nessun altro laccio sia più corto.
:::

::: figure fig:hori-shorten {fig=g8-hori-shorten width=1.0}
Lacci della classe $(1, 1)$ sul toro con una gobba, con le curve di livello dell'altezza. (a) Un laccio con 8 punti (punti; l'ultimo punto è di nuovo il primo) e i lacci dopo una, due, tre e quattro passate. (b) Il laccio del programma, e la geodetica chiusa che passa per la cima (tratteggiata).
:::

::: check chk:hori-computing
1. I punti stanno su una geodetica chiusa, ma le loro distanze non sono uguali. Che cosa fa una passata?
2. Parti da punti su un parallelo di $S^2$ a nord dell'equatore, con vicini tra loro. Che cosa succede alle lunghezze dei lacci?
3. Dai una maggiorazione e una minorazione per la lunghezza di un laccio minimo della classe $(1, 2)$ sul toro con una gobba.
:::
