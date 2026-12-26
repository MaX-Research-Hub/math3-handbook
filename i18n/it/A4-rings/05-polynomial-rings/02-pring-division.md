---
title: Divisione con resto
source: content/A4-rings/05-polynomial-rings/02-pring-division.md
source_hash: "4b59d4b7"
translator: agent
reviewed_by: ""
---

I libri scolastici dividono polinomi a coefficienti reali, e A2 divide polinomi su un campo qualsiasi. Su $\mathbb{Z}$ la divisione può non funzionare: nessun polinomio $q$ a coefficienti interi rende $x^2 - 2xq$ di grado minore di $1$, poiché il coefficiente direttore di $2xq$ è pari. Il problema è il coefficiente direttore $2$ del divisore, che non è un elemento invertibile. Questa sezione mostra che un divisore monico funziona sempre, su ogni anello commutativo.

## Divisione per un polinomio monico

::: theorem thm:pring-division (Divisione per un polinomio monico)
Sia $R$ un anello commutativo e sia $g \in R[x]$ un polinomio monico di grado $n \geq 0$. Per ogni $f$ in $R[x]$ esistono e sono unici due polinomi $q$ e $r$ in $R[x]$ tali che
$$ f = qg + r , \qquad r = 0 \text{ oppure } \deg r < n . $$
Lo stesso vale quando il coefficiente direttore di $g$ è un elemento invertibile di $R$.
:::

::: proof
Esistenza, per induzione sul grado di $f$. Se $f = 0$ oppure $\deg f < n$, prendiamo $q = 0$ e $r = f$. Sia $\deg f = m \geq n$, con coefficiente direttore $a$. Allora $f_1 = f - a x^{m - n} g$ non ha termini di grado $m$, poiché $g$ è monico. Quindi $f_1 = 0$ oppure $\deg f_1 < m$. Per induzione $f_1 = q_1 g + r$ con $r = 0$ oppure $\deg r < n$, e $f = (a x^{m-n} + q_1) g + r$.

Unicità. Sia $qg + r = q'g + r'$, con entrambi i resti del tipo richiesto. Allora $(q - q')g = r' - r$. Se $q \neq q'$, il coefficiente direttore di $(q - q')g$ è quello di $q - q'$, moltiplicato per $1$, quindi non è nullo. Per la @prop:pring-degree il membro di sinistra ha grado almeno $n$, mentre quello di destra è $0$ oppure ha grado minore di $n$. Quindi $q = q'$, e allora $r = r'$. Se il coefficiente direttore $u$ di $g$ è un elemento invertibile, applichiamo il risultato al polinomio monico $u^{-1}g$.
:::

::: lean thm:pring-division
:::

La dimostrazione è la divisione tra polinomi, come nei libri scolastici. Ogni passo elimina il termine direttore del resto. La @fig:pring-long-division illustra i passi per $x^4 + 3x + 1$ diviso per $x^2 - x + 2$.

::: figure fig:pring-long-division {fig=a4-pring-long-division width=0.85}
Divisione tra polinomi di $x^4 + 3x + 1$ per $x^2 - x + 2$ in $\mathbb{Z}[x]$. Ogni riga di caselle rappresenta un polinomio, con una colonna per ogni potenza di $x$. I termini $x^2$, $x$ e $-1$ del quoziente eliminano ciascuno un termine direttore. Il quoziente è $x^2 + x - 1$ e il resto è $3$.
:::

::: example ex:pring-long-division (Una divisione sugli interi)
Dividi $f = x^4 + 3x + 1$ per $g = x^2 - x + 2$ in $\mathbb{Z}[x]$. I passi sono
$$ \begin{aligned} f - x^2 g &= x^3 - 2x^2 + 3x + 1 , \\ (x^3 - 2x^2 + 3x + 1) - x g &= -x^2 + x + 1 , \\ (-x^2 + x + 1) + g &= 3 . \end{aligned} $$
Quindi $f = (x^2 + x - 1) g + 3$. Ciascun coefficiente del quoziente è un intero, poiché non si divide mai per altro che il coefficiente direttore $1$.
:::

Il pacchetto `zpoly` divide nello stesso modo. Ammette un divisore con coefficiente direttore $1$ oppure $-1$, gli elementi invertibili di $\mathbb{Z}$, e restituisce un errore per qualsiasi altro divisore:

```go file=examples/A4/zpoly/zpoly.go region=divmonic
// DivModMonic returns q and r with f = q g + r and deg r < deg g. The
// leading coefficient u of g must be 1 or -1. Each step removes the leading
// term of r with the multiple (lead r / u) x^(deg r - deg g) of g, and the
// quotient lead r / u is an integer because u is a unit of Z.
func DivModMonic(f, g Poly) (q, r Poly, err error) {
    if g.IsZero() || g.Lead().CmpAbs(big.NewInt(1)) != 0 {
        return Zero(), Zero(), ErrNotMonic
    }
    u := g.Lead()
    q, r = Zero(), f
    for !r.IsZero() && r.Deg() >= g.Deg() {
        a := new(big.Int).Mul(r.Lead(), u) // lead r / u, since u = 1/u
        t := Monomial(1, r.Deg()-g.Deg()).Scale(a)
        q = q.Add(t)
        r = r.Sub(t.Mul(g))
    }
    return q, r, nil
}
```

Su un campo $F$ ogni polinomio non nullo ha un elemento invertibile come coefficiente direttore. Quindi $F[x]$ ammette la divisione con resto per ogni $g$ non nullo, e il grado è una funzione euclidea (@def:ufd-euclidean). È così che il Capitolo 4 ha dimostrato che $F[x]$ è un dominio a ideali principali (@cor:ufd-polynomial-field). L'anello $\mathbb{Z}[x]$ non è un dominio a ideali principali (@exr:ufd-zx-not-pid), quindi su di esso non esiste alcuna funzione euclidea.

## Il teorema del fattore in un anello

Dividiamo per il polinomio monico $x - c$. Il resto è una costante, e nei libri scolastici se ne calcola il valore (@thm:rft-remainder, @thm:rft-factor). La stessa dimostrazione funziona su ogni anello commutativo.

::: proposition prop:pring-factor-theorem (Il teorema del resto e il teorema del fattore)
Sia $R$ un anello commutativo, $f \in R[x]$ e $c \in R$.

1. $f = (x - c)q + f(c)$ per un polinomio $q$ in $R[x]$.
2. $x - c$ divide $f$ esattamente quando $f(c) = 0$.
3. Il nucleo della valutazione in $c$ è l'ideale $(x - c)$, e $R[x]/(x - c) \cong R$.
:::

::: proof
Per il @thm:pring-division, $f = (x - c)q + r$ con $r$ costante. La valutazione in $c$ è un omomorfismo (@prop:pring-universal), quindi $f(c) = 0 \cdot q(c) + r = r$. Questo è il punto 1, e il punto 2 ne consegue. Il nucleo della valutazione è formato dagli $f$ con $f(c) = 0$, che sono i multipli di $x - c$ per il punto 2. L'applicazione è suriettiva, poiché una costante $a$ va in $a$. Il primo teorema di isomorfismo (@thm:rquo-first-isomorphism) dà il punto 3.
:::

::: lean prop:pring-factor-theorem
:::

## Quante radici

Il Capitolo 3 ha dimostrato che un polinomio non nullo su un dominio d'integrità ha al più tante radici quanto il suo grado (@prop:idom-roots). Il teorema del fattore dà una forma più precisa.

::: theorem thm:pring-roots (Radici e fattori lineari)
Sia $R$ un dominio d'integrità e sia $f \in R[x]$ non nullo di grado $n$. Se $c_1, \dots, c_k$ sono radici distinte di $f$ in $R$, allora
$$ (x - c_1)(x - c_2) \cdots (x - c_k) \text{ divide }  f . $$
Quindi $f$ ha al più $n$ radici in $R$.
:::

::: proof
Per induzione su $k$. Per $k = 1$ è la @prop:pring-factor-theorem. Sia $k \geq 2$. Scriviamo $f = (x - c_1)q$. Per $j \geq 2$,
$$ 0 = f(c_j) = (c_j - c_1) q(c_j) , $$
e $c_j - c_1 \neq 0$. Poiché $R$ è un dominio d'integrità, $q(c_j) = 0$. Quindi $c_2, \dots, c_k$ sono $k - 1$ radici distinte di $q$, e per induzione $(x - c_2) \cdots (x - c_k)$ divide $q$. Allora il prodotto di tutti i $k$ fattori divide $f$. Questo prodotto è monico di grado $k$, quindi i suoi multipli non nulli hanno grado almeno $k$ per la @prop:pring-degree. Quindi $k \leq n$.
:::

::: lean thm:pring-roots
:::

Il dominio d'integrità è necessario. In $\mathbb{Z}/8$, il polinomio $x^2 - 1$ ha le quattro radici $1, 3, 5, 7$ (@fig:pring-roots-z8). Ha anche due scomposizioni diverse in fattori di primo grado monici,
$$ x^2 - 1 = (x - 1)(x + 1) = (x - 3)(x + 3) , $$
poiché $9 = 1$ in $\mathbb{Z}/8$. Inoltre $(x - 1)(x - 3) = x^2 + 4x + 3$ non divide $x^2 - 1$: entrambi sono monici di grado $2$, ma sono diversi.

::: figure fig:pring-roots-z8 {fig=a4-pring-roots-z8 width=0.8}
I valori di $x^2 - 1$ negli otto elementi di $\mathbb{Z}/8$, come barre di altezza da $0$ a $7$. I quattro punti contrassegnati $1, 3, 5, 7$ sono radici. Un polinomio di grado $2$ su un dominio d'integrità ha al più due radici.
:::

Su $\mathbb{F}_p$ il teorema dà una formula con un prodotto. Ogni $a$ in $\mathbb{F}_p$ è una radice di $x^p - x$ per il piccolo teorema di Fermat. Quindi il prodotto dei $p$ fattori $x - a$ divide $x^p - x$. Entrambi sono monici di grado $p$, quindi
$$ x^p - x = \prod_{a \in \mathbb{F}_p} (x - a) . $$ {#eq:pring-fermat-product}
Questa è un'identità tra polinomi, non solo un'identità tra funzioni. L'@exr:pring-lagrange ricava da essa il teorema di Wilson.

::: pitfall pit:pring-function (Un polinomio non è la sua funzione)
Su $\mathbb{F}_2$ i polinomi $x^2 + x$ e $0$ danno la stessa funzione, poiché entrambi valgono $0$ in $0$ e in $1$. Sono polinomi diversi. Su un dominio d'integrità infinito ciò non può accadere: se $f$ e $g$ coincidono in infiniti punti, allora $f - g$ ha infinite radici, quindi $f - g = 0$ per il @thm:pring-roots.
:::

::: check chk:pring-division
1. Dividi $x^3 + 2x + 5$ per $x - 2$ in $\mathbb{Z}[x]$, e verifica il resto con la @prop:pring-factor-theorem.
2. Dividi $3x^3 + x$ per $x^2 + 1$ in $(\mathbb{Z}/4)[x]$.
3. Trova le radici di $x^2 - 4$ in $\mathbb{Z}/12$, e scrivi $x^2 - 4$ come prodotto di fattori di primo grado monici in due modi diversi.
:::
