---
title: Confrontare schemi al calcolatore
source: content/G13-schemes/07-proj/09-prj-computing.md
source_hash: "1d106d3e"
translator: agent
reviewed_by: ""
---

## Coordinate primitive

Un punto razionale ha molti vettori, e un programma deve sceglierne uno. Allora due punti sono uguali esattamente quando i loro vettori sono uguali.

::: algorithm alg:prj-clear (Coordinate intere primitive)
*Input:* numeri razionali $a_0, \dots, a_n$, non tutti $0$. *Output:* il vettore intero primitivo di $(a_0 : \dots : a_n)$ con la prima componente non nulla positiva.

1. Sia $d$ il minimo comune multiplo dei denominatori e sia $z_i = da_i$.
2. Sia $g$ il massimo comun divisore degli $z_i$, con il segno del primo $z_i$ non nullo.
3. Restituisci $(z_0/g, \dots, z_n/g)$.
:::

*Perché è corretto.* Gli $z_i/g$ sono interi senza un fattore comune e danno lo stesso punto. Due vettori primitivi di uno stesso punto differiscono per un fattore $r \in \mathbb{Q}^\times$. Per ogni primo $p$ entrambi i vettori hanno una componente prima con $p$, quindi $v_p(r) = 0$. Quindi $r = \pm 1$ e la regola sul segno lascia un solo vettore.

```go file=examples/G13/proj/proj.go region=clear
// Clear returns the primitive integer vector of the point (a[0] : ... : a[n]) over Q whose first nonzero entry is
// positive. Not all a[i] are 0.
func Clear(a []*big.Rat) []*big.Int {
    d := big.NewInt(1)
    for _, x := range a {
        g := new(big.Int).GCD(nil, nil, d, x.Denom())
        d.Mul(d, new(big.Int).Quo(x.Denom(), g)) // the least common multiple
    }
    z, g := make([]*big.Int, len(a)), new(big.Int)
    for i, x := range a {
        z[i] = new(big.Int).Mul(x.Num(), new(big.Int).Quo(d, x.Denom()))
        if g.Sign() == 0 {
            g.Set(z[i]) // the first nonzero entry gives the sign
        } else if s := g.Sign(); z[i].Sign() != 0 {
            g.GCD(nil, nil, new(big.Int).Abs(g), new(big.Int).Abs(z[i]))
            g.Mul(g, big.NewInt(int64(s)))
        }
    }
    for i := range z {
        z[i].Quo(z[i], g)
    }
    return z
}
```

Per $(2/3 : 5/7)$ il programma dà $(14 : 15)$ e per $(-3/5 : 9/10)$ dà $(2 : -3)$.

## Saturazione per quozienti

Sia $k$ un campo e sia $I$ un ideale omogeneo di $k[x_0, \dots, x_n]$, dato da un numero finito di forme. Per il @thm:prj-saturation due ideali di questo tipo definiscono lo stesso sottoschema chiuso di $\mathbb{P}^n_k$ esattamente quando le loro saturazioni sono uguali. Per l'@eq:prj-saturation-charts la saturazione è un'intersezione,
$$ I^{\mathrm{sat}} = \bigcap_{i = 0}^n (I : x_i^\infty) , \qquad (I : x_i^\infty) = \{ F : x_i^NF \in I \text{ per qualche } N \} . $$ {#eq:prj-quotients}
Entrambi i passaggi, il quoziente e l'intersezione, sono eliminazioni di una nuova variabile $t$ (@thm:grob-elimination).

::: algorithm alg:prj-saturate (Saturazione e schemi uguali)
*Input:* forme che generano $I$. *Output:* la base di Gröbner ridotta di $I^{\mathrm{sat}}$ per l'ordine lessicografico.

1. Per $i = 0, \dots, n$ elimina $t$ dall'ideale $(I, 1 - tx_i)$. Ottieni $Q_i = (I : x_i^\infty)$.
2. Sia $J = Q_0$. Per $i = 1, \dots, n$ elimina $t$ da $tJ + (1 - t)Q_i$ e sia $J$ il risultato.
3. Restituisci la base di Gröbner ridotta di $J$.

Per verificare se $I$ e $I'$ definiscono lo stesso sottoschema chiuso di $\mathbb{P}^n_k$, confronta i due risultati.
:::

*Perché è corretto.* Sia $F \in k[x_0, \dots, x_n]$ un elemento di $(I, 1 - tx_i)$. Sostituisci $t = 1/x_i$ in un'espressione di $F$ ed elimina i denominatori. Ottieni $x_i^NF \in I$. Viceversa, se $x_i^NF \in I$, allora
$$ F = t^N \cdot x_i^NF + (1 - t^Nx_i^N)F , $$ {#eq:prj-quotient-trick}
e $1 - tx_i$ divide $1 - t^Nx_i^N$. Quindi il passo 1 è corretto. Il passo 2 calcola l'intersezione $J \cap Q_i$ per la @prop:grob-intersection. Un ideale ha una sola base di Gröbner ridotta per un ordine fissato (@thm:grob-reduced), quindi il confronto decide l'uguaglianza.

Il programma lavora su $\mathbb{Q}$ e usa il pacchetto per le basi di Gröbner di A7.

```go file=examples/G13/proj/proj.go region=saturate
// Quotient returns the reduced lex Gröbner basis of the ideal of all F such that x_i^N F is in the ideal of the
// polynomials fs in n variables for some N.
func Quotient(n int, fs []groebner.Poly, i int) []groebner.Poly {
    one := groebner.Poly{{C: big.NewRat(1, 1), E: make([]int, n)}}
    x := groebner.Poly{{C: big.NewRat(1, 1), E: make([]int, n)}}
    x[0].E[i] = 1
    gs := []groebner.Poly{append(times(-1, 1, x), times(1, 0, one)...)} // 1 - t x_i
    for _, f := range fs {
        gs = append(gs, times(1, 0, f))
    }
    return eliminate(gs)
}

// Intersect returns the reduced lex Gröbner basis of the intersection of the ideals of fs and gs.
func Intersect(fs, gs []groebner.Poly) []groebner.Poly {
    var hs []groebner.Poly
    for _, f := range fs {
        hs = append(hs, times(1, 1, f)) // t f
    }
    for _, g := range gs {
        hs = append(hs, append(times(-1, 1, g), times(1, 0, g)...)) // (1 - t) g
    }
    return eliminate(hs)
}

// Saturate returns the reduced lex Gröbner basis of the saturation of the ideal of the forms fs in n variables.
func Saturate(n int, fs []groebner.Poly) []groebner.Poly {
    sat := Quotient(n, fs, 0)
    for i := 1; i < n; i++ {
        sat = Intersect(sat, Quotient(n, fs, i))
    }
    return sat
}

// SameSubscheme reports whether the forms fs and gs in n variables define the same closed subscheme of P^(n-1) over Q.
func SameSubscheme(n int, fs, gs []groebner.Poly) bool {
    return slices.EqualFunc(Saturate(n, fs), Saturate(n, gs), equal)
}
```

::: example ex:prj-saturate (Tre ideali)
In $k[x, y, z]$ siano $I_1 = (x)$, $I_2 = (x^2, xy, xz)$ e $I_3 = (x^2, xy)$. A mano: $I_2 = S_+I_1$, quindi $I_2$ ha saturazione $(x)$. L'ideale $I_3$ è saturato. Il programma dà le stesse risposte. Quindi $I_1$ e $I_2$ definiscono la retta $x = 0$, mentre $I_3$ definisce un sottoschema diverso, la retta con una funzione nilpotente nel punto $(0 : 0 : 1)$. Le dimensioni dei quozienti mostrano la stessa cosa:

| grado | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $k[x, y, z]/I_1$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| $k[x, y, z]/I_2$ | $1$ | $3$ | $3$ | $4$ | $5$ | $6$ |
| $k[x, y, z]/I_3$ | $1$ | $3$ | $4$ | $5$ | $6$ | $7$ |

Le prime due righe coincidono dal grado $2$ in poi, come afferma la parte 3 del @thm:prj-saturation. I polinomi di Hilbert sono $d + 1$, $d + 1$ e $d + 2$.
:::

Due quadriche in $\mathbb{P}^3$ mostrano che le equazioni possono definire più di quanto si vuole. Per l'ideale $(xz - y^2, xw - yz)$ il programma aggiunge la forma $y^2w - yz^2 = y(yw - z^2)$. Quindi sugli zeri comuni delle due quadriche $y = 0$ oppure $yw = z^2$. Il secondo caso è la cubica sghemba e il primo dà anche la retta $x = y = 0$.

Polinomi di Hilbert uguali non bastano per schemi uguali: gli ideali $(x)$ e $(y)$ hanno lo stesso. Se $I \subseteq I'$, invece bastano. Allora i quozienti hanno la stessa dimensione in tutti i gradi abbastanza grandi, quindi $I$ e $I'$ coincidono lì, e si applica il @thm:prj-saturation.

::: check chk:prj-computing
1. Segui l'@alg:prj-clear per $(0 : -6/5 : 4)$.
2. Calcola $(I : x^\infty)$ e $(I : y^\infty)$ per $I = (x^2, xy)$ in $k[x, y]$, e poi la saturazione.
3. Che cosa dà l'@alg:prj-saturate per $(x^3, y^5)$ in $k[x, y]$ e perché?
4. Per quali degli ideali $I = (x, y)$, $(x^2, y)$ e $(x)$ di $k[x, y, z]$ cambia la saturazione se si sostituisce $I$ con $S_+I$?
:::
