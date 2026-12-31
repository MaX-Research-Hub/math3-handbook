---
title: Calcolo dell'indice e dei punti di taglio
source: content/G8-riemannian-geometry/07-second-variation/09-svar-computing.md
source_hash: "b4d1163a"
translator: agent
reviewed_by: ""
---

## La matrice della forma indice

Restringiamo $I$ ai campi lineari a tratti e contiamo lì le sue direzioni negative.

::: algorithm alg:svar-index (Indice di una geodetica)
In ingresso: la funzione matriciale $r(t)$ di $R_\gamma$ in un riferimento ortonormale parallelo, una lunghezza $L$ e un numero $N$ di tratti.

1. Sia $h = L/N$. I campi sono quelli continui, lineari su ogni tratto $[ih, (i+1)h]$ e nulli in $0$ e $L$. Hanno $(N - 1)(n - 1)$ coordinate, i valori nei nodi interni.
2. Calcola la matrice di $I$ in queste coordinate. Il termine $\langle V', W' \rangle$ è costante su ogni tratto. Integra $\langle rV, W \rangle$ con la regola di Gauss a $3$ punti.
3. Elimina sotto la diagonale. Restituisci il numero di pivot negativi. Per il teorema di Sylvester è il numero di autovalori negativi. Se un pivot è quasi nullo, segnalalo.
:::

```go file=examples/G8/variation/variation.go region=index

// Index returns the number of negative eigenvalues of the matrix of I on the normal fields that vanish at 0 and at
// length and are linear on each of n equal pieces, in a parallel orthonormal frame. There r(t) is the matrix of R_c.
// The integrals over a piece use the 3 points of Gauss. If a pivot is almost 0, the second value is false.
func Index(r func(t float64) [][]float64, length float64, n int) (int, bool) {
    h, m := length/float64(n), len(r(0))
    a := make([][]float64, (n-1)*m)
    for i := range a {
        a[i] = make([]float64, len(a))
    }
    add := func(p, q, b, c int, v float64) { // the nodes 0 and n carry no field
        if p > 0 && q > 0 && p < n && q < n {
            a[(p-1)*m+b][(q-1)*m+c] += v
        }
    }
    for i := range n {
        for b := range m {
            add(i, i, b, b, 1/h)
            add(i+1, i+1, b, b, 1/h)
            add(i, i+1, b, b, -1/h)
            add(i+1, i, b, b, -1/h)
        }
        for g, x := range []float64{0.5 - math.Sqrt(0.15), 0.5, 0.5 + math.Sqrt(0.15)} {
            w, R, f := h*[]float64{5, 8, 5}[g]/18, r((float64(i)+x)*h), []float64{1 - x, x}
            for k := range 4 {
                for b := range m {
                    for c := range m {
                        add(i+k/2, i+k%2, b, c, -w*f[k/2]*f[k%2]*R[b][c])
                    }
                }
            }
        }
    }
    return negative(a, 2*m, 1e-9/h)
}
```

*Che cosa dimostra questo numero.* I campi lineari a tratti formano un sottospazio di $\mathcal{V}$. Quindi con integrali esatti il numero di autovalori negativi è una minorazione dell'indice, per ogni $N$. Se $r$ è costante, la regola di Gauss è esatta e resta solo l'arrotondamento. In generale gli integrali hanno un errore e il numero è un indizio. La limitazione può essere troppo piccola.

Su $S^3$ con $N = 200$ il programma trova $0$, $2$, $4$ e $6$ per le lunghezze $3$, $4$, $7$ e $10$, come nell'@ex:svar-sphere-index. Il primo autovalore negativo appare alla lunghezza $\pi + 3.23 \cdot 10^{-5}$. Per $\mathbb{C}P^2$, con $r$ costante e uguale a $\operatorname{diag}(4, 1, 1)$, trova $0, 1, 1, 4, 5$ per le lunghezze $1.5, 2, 3, 4, 5$ (@exr:svar-cpn-index).

## Punti di taglio da un ventaglio di geodetiche

Per la @def:svar-cut-point, i punti di $\gamma_\xi$ dopo il punto di taglio sono esattamente quelli con una geodetica più corta da $p$. Su una superficie possiamo cercarne uno. Un *ventaglio* è una tabella dei punti $\exp_p(s \, u(\beta))$ per molte direzioni $\beta$ e tempi $s$, dove $u(\beta)$ è il versore di angolo $\beta$.

::: algorithm alg:svar-cut (Punto di taglio su una superficie)
In ingresso: la funzione $F(\beta, s) = \exp_p(s \, u(\beta))$, il suo ventaglio con passo temporale $h$, e una direzione $\alpha$.

1. Per un tempo $t = mh$ cerca una geodetica più corta verso $q = F(\alpha, t)$. In ogni punto del ventaglio più vicino a $q$ dei suoi vicini e non oltre $2h$, avvia il metodo di Newton per $F(\beta, s) = q$. Le sue equazioni lineari si risolvono per minimi quadrati. Accetta una soluzione con $s < t$ e $\beta$ non vicino ad $\alpha$.
2. Usa la bisezione su $m$ per trovare il primo $m$ per cui esiste una soluzione. È poco dopo il punto di taglio.
3. Da questa soluzione avvia il metodo di Newton per $F(\alpha, c) = F(\beta, c)$ nelle incognite $\beta$ e $c$. Restituisci $c$ e $\beta$.
:::

Il metodo `Fan.Cut` in `examples/G8/variation/cut.go` esegue questi passi. Il risultato è un indizio, non una dimostrazione. Se il ventaglio è troppo grossolano, il programma può perdere una geodetica più corta e allora $c$ è troppo grande. Trova solo punti di taglio con due geodetiche minime diverse.

Sul toro $\mathbb{R}^2/\mathbb{Z}^2$, con $72$ direzioni e $30$ tempi fino a $0.75$, le distanze di taglio in $144$ direzioni coincidono con $\frac{1}{2 \max(|\xi_1|, |\xi_2|)}$ entro $3 \cdot 10^{-16}$.

## Il luogo di taglio di un punto di un ellissoide

Prendi l'ellissoide con semiassi $1$, $1.2$, $1.5$ e il punto $p = (0.7821, 0.5127, 0.6804)$ della @sec:jac-computing. Una direzione è data dal suo angolo nel piano tangente: $0$ è orizzontale e punta a est, $\frac{\pi}{2}$ punta in alto. Il ventaglio ha $90$ direzioni e $60$ tempi fino a $4.2$, e le geodetiche sono calcolate con passi di lunghezza $0.05$. Per $20$ direzioni con angoli equidistanti le distanze di taglio vanno da $2.93808$ a $3.62195$ (@fig:svar-cut-ellipsoid). Ognuna è minore della distanza dal primo punto coniugato, di almeno $0.0128$. Per la direzione $1$ il programma dà $3.1524465$, e dimezzando il passo il risultato cambia per meno di $3 \cdot 10^{-7}$.

::: figure fig:svar-cut-ellipsoid {fig=g8-svar-cut-ellipsoid width=1.0}
(a) Il luogo di taglio (spesso) di $p$, visto dal lato opposto, dentro il luogo coniugato con le sue quattro cuspidi, e due geodetiche della stessa lunghezza verso un punto di taglio. (b) La distanza di taglio e la distanza dal primo punto coniugato come funzioni della direzione. Si toccano nelle direzioni $1.7209$ e $4.8625$.
:::

I punti calcolati formano un arco. Le due geodetiche verso un punto di taglio hanno direzioni $\alpha$ e $\beta$ con $\alpha + \beta = 3.4419$ modulo $2\pi$, quindi sono simmetriche rispetto alla retta di angolo $1.7209$. Per $\alpha = 1.7209$ e per la direzione opposta le due si fondono in una, e il punto di taglio è il primo punto coniugato, alle distanze $2.92666$ e $3.45612$. Questi sono i due estremi dell'arco. Itoh e Kiyohara hanno dimostrato che su un ellissoide con tre semiassi diversi il luogo di taglio di un punto non ombelicale è un arco della linea di curvatura per il punto opposto $-p$ [@itohkiyohara2004]. Questo concorda con il @thm:svar-cut-domain: la sfera privata di un arco è un disco aperto.

::: check chk:svar-computing
1. Su $S^2$, usa un campo lineare a tratti con $N = 2$ tratti su $[0, L]$. Per quali $L$ mostra che l'indice è almeno $1$?
2. Perché l'@alg:svar-cut non funziona sulla sfera rotonda?
3. L'algoritmo usa il ventaglio solo per avviare il metodo di Newton. Che cosa succede se il ventaglio ha $4$ direzioni?
:::
