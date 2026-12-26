---
title: Esempi
source: content/A7-commutative-algebra/07-principal-ideal-theorem/07-kpit-examples.md
source_hash: "8651aa2d"
translator: agent
reviewed_by: ""
---

## La cubica gobba

Ritorniamo alla curva della @sec:kpit-opening. Sia $k$ un campo, $R = k[x, y, z, w]$ e $\varphi : R \to k[s, t]$ l'omomorfismo con
$$ \varphi(x) = s^3 , \quad \varphi(y) = s^2 t , \quad \varphi(z) = s t^2 , \quad \varphi(w) = t^3 . $$
Sia $\mathfrak{P}$ il suo nucleo. Per un campo infinito $k$, il nucleo è formato dai polinomi che si annullano sul cono sulla cubica gobba.

::: proposition prop:kpit-twisted-cubic (La cubica gobba)
1. $\mathfrak{P} = (xz - y^2, xw - yz, yw - z^2)$, e $\mathfrak{P}$ è primo.
2. $\operatorname{ht}(\mathfrak{P}) = 2$.
3. $\mathfrak{P}$ non può essere generato da due elementi.
:::

::: proof
1. Sia $I$ l'ideale dei tre minori dell'@eq:kpit-minors. Ciascuno appartiene a $\mathfrak{P}$. Modulo $I$ possiamo sostituire $y^2$ con $xz$, $yz$ con $xw$ e $z^2$ con $yw$. Ogni passaggio abbassa il grado totale in $y$ e $z$ di un monomio, quindi ogni polinomio è congruente modulo $I$ a una combinazione dei monomi
$$ x^i w^j , \qquad x^i y w^j , \qquad x^i z w^j . $$
Le loro immagini $s^{3i} t^{3j}$, $s^{3i + 2} t^{3j + 1}$ e $s^{3i + 1} t^{3j + 2}$ sono monomi distinti, poiché l'esponente di $s$ modulo $3$ determina il tipo, e quindi anche $i$ e $j$. Perciò una combinazione in $\mathfrak{P}$ è zero, e $\mathfrak{P} = I$. L'anello $R/\mathfrak{P}$ è isomorfo a un sottoanello di $k[s, t]$, che è un dominio d'integrità, quindi $\mathfrak{P}$ è primo.
2. L'anello $B = k[s^3, s^2 t, s t^2, t^3] \cong R/\mathfrak{P}$ contiene $k[s^3, t^3]$, un anello di polinomi in due variabili, e $s$ e $t$ sono interi su di esso. Quindi $B$ è intero su $k[s^3, t^3]$, e $\dim B = 2$ per il @cor:intx-dimension e il @cor:nlst-polynomial-dimension. Per l'@eq:nlst-height-dim, $\operatorname{ht}(\mathfrak{P}) = 4 - 2 = 2$.
3. Sia $\mathfrak{m} = (x, y, z, w)$. L'ideale $\mathfrak{P}$ non contiene nessuna forma non nulla di grado inferiore a $2$, e le sue forme di grado $2$ sono le combinazioni dei tre minori, che sono linearmente indipendenti. Ogni elemento di $\mathfrak{m}\mathfrak{P}$ ha solo termini di grado almeno $3$. Prendendo la parte di grado $2$ si ottiene una suriezione da $\mathfrak{P}/\mathfrak{m}\mathfrak{P}$ su uno spazio di dimensione $3$. Se $\mathfrak{P} = (g_1, g_2)$, le classi di $g_1$ e $g_2$ genererebbero $\mathfrak{P}/\mathfrak{m}\mathfrak{P}$, il che è impossibile.
:::

::: lean prop:kpit-twisted-cubic
:::

I minori di una matrice $2 \times n$ di forme lineari sono forme quadratiche, e un breve programma li elenca.

::: algorithm alg:kpit-minors (I minori $2 \times 2$ di una matrice $2 \times n$)
Ingressi: due righe $a_1, \dots, a_n$ e $b_1, \dots, b_n$ di forme lineari, date dai loro vettori di coefficienti. Uscita: le forme quadratiche $a_p b_q - a_q b_p$ per $p < q$.

1. Per ogni coppia $p < q$, espandi il prodotto $a_p b_q$ e sottrai $a_q b_p$, raccogliendo il coefficiente di ogni prodotto $x_i x_j$ con $i \le j$.
:::

```go file=examples/A7/height/height.go region=minors
mul := func(f, g []int64, sign int64, out Quadric) { // add sign * f * g to out
    for i, c := range f {
        for j, d := range g {
            key := [2]int{min(i, j), max(i, j)}
            out[key] += sign * c * d
        }
    }
}
var minors []Quadric
for p := range a {
    for q := p + 1; q < len(a); q++ {
        m := Quadric{}
        mul(a[p], b[q], 1, m)
        mul(a[q], b[p], -1, m)
        minors = append(minors, m)
    }
}
```

I test in `examples/A7/height/height_test.go` recuperano i tre minori dell'@eq:kpit-minors, nell'ordine $xz - y^2$, $xw - yz$, $yw - z^2$.

Quindi per $\mathfrak{P}$ stesso nel teorema dell'altezza non vale l'uguaglianza: l'altezza è $2$ e il numero minimo di generatori è $3$. A meno di radicali, due equazioni bastano. Sia $k$ algebricamente chiuso. I polinomi $y^2 - xz$ e $z^3 - 2yzw + xw^2$ appartengono a $\mathfrak{P}$, come mostra $\varphi$. Viceversa, sia $(x, y, z, w)$ uno zero comune. I due polinomi sono omogenei, quindi se $w \neq 0$ possiamo dividere le coordinate per $w$ e porre $w = 1$. Allora il secondo dà $x = 2yz - z^3$, e il primo dà $(y - z^2)^2 = 0$. Quindi il punto è $(z^3, z^2, z, 1)$, uno zero dei tre minori. Per $w = 0$ si ottiene $z = y = 0$, di nuovo uno zero dei minori. Per il @thm:nlst-strong,
$$ \operatorname{rad}(y^2 - xz, \ z^3 - 2yzw + xw^2) = \mathfrak{P} . $$
Le due quadriche della @fig:kpit-opening fanno meno: per lo stesso teorema e con il calcolo della @sec:kpit-opening, i primi minimali di $(xz - y^2, yw - z^2)$ sono $\mathfrak{P}$ e $(y, z)$.

::: example ex:kpit-converse-cubic (Il viceversa per la cubica gobba)
Su un campo qualsiasi, la dimostrazione del viceversa nella @sec:kpit-converse mostra che entrambi i primi sono minimali. Il polinomio $xz - y^2$ è irriducibile, poiché ha grado $1$ in $x$ con coefficienti primi tra loro $z$ e $-y^2$. Quindi $(xz - y^2)$ è un primo di altezza $1$. Le forme di grado $2$ in questo primo sono i multipli costanti di $xz - y^2$, quindi $yw - z^2$ non vi appartiene. Secondo quella dimostrazione, ogni primo minimale sopra $(xz - y^2, yw - z^2)$ ha altezza $2$. Il primo $\mathfrak{P}$ contiene questo ideale e ha altezza $2$, quindi è minimale sopra di esso. Lo stesso vale per $(y, z)$. Quindi $\mathfrak{P}$ è minimale sopra due elementi, ma non è il radicale dell'ideale che i due elementi generano.
:::

## Un anello noetheriano di dimensione infinita

Per il @cor:kpit-local-finite, ogni anello locale di un anello noetheriano ha dimensione finita. Per l'anello intero può non essere così. Nagata diede il seguente esempio [@nagata1962].

Sia $k$ un campo e $A = k[x_1, x_2, x_3, \dots]$, con una quantità numerabile di variabili. Dividiamo le variabili in blocchi di dimensioni $1, 2, 3, \dots$, e sia $\mathfrak{p}_i$ l'ideale generato dall'$i$-esimo blocco:
$$ \mathfrak{p}_1 = (x_1) , \quad \mathfrak{p}_2 = (x_2, x_3) , \quad \mathfrak{p}_3 = (x_4, x_5, x_6) , \quad \dots $$
Ogni $\mathfrak{p}_i$ è primo, e $S = A \setminus \bigcup_i \mathfrak{p}_i$ è un insieme moltiplicativo. L'anello $S^{-1}A$ è noetheriano. I suoi ideali massimali sono gli ideali $\mathfrak{p}_i S^{-1}A$, e $\mathfrak{p}_i S^{-1}A$ ha altezza $i$. Quindi $\dim S^{-1}A = \infty$ (@fig:kpit-nagata). L'@exr:kpit-nagata dimostra questi fatti.

::: figure fig:kpit-nagata {fig=a7-kpit-nagata width=0.9}
L'esempio di Nagata. Le variabili si dividono in blocchi di dimensioni $1, 2, 3, 4$ e così via. Sopra l'$i$-esimo blocco c'è una catena di primi di lunghezza $i$, che termina nell'ideale massimale generato dal blocco. Ogni catena è finita, e le loro lunghezze non sono limitate.
:::

::: check chk:kpit-examples
1. Riduci il monomio $x y^2 w$ modulo i minori come nella dimostrazione, e confronta le immagini tramite $\varphi$.
2. Nell'anello di Nagata, dai una catena di primi di lunghezza $3$ che termina in $\mathfrak{p}_3 S^{-1}A$.
:::
