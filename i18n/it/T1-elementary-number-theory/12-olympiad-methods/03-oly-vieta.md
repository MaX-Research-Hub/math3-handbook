---
title: Il salto di Viète
source: content/T1-elementary-number-theory/12-olympiad-methods/03-oly-vieta.md
source_hash: "4eabb34e"
translator: agent
reviewed_by: ""
---

L'apertura del capitolo ha trasformato una soluzione di un'equazione in un'altra più piccola scambiando una radice di un'equazione di secondo grado con l'altra. Le due radici di $x^2 - sx + q = 0$ hanno somma $s$ e prodotto $q$, quindi una radice determina l'altra senza risolvere l'equazione.

::: definition def:oly-vieta-jump (Salto di Viète)
Sia $F(x, y) = x^2 - B(y) x + C(y)$, dove $B$ e $C$ sono polinomi a coefficienti interi. Se $(x, y)$ è una soluzione intera di $F(x, y) = 0$, allora
$$
x' = B(y) - x, \qquad \text{e} \qquad x' = C(y)/x \ \text{ se } x \neq 0 ,
$$
è l'altra radice, e $(x', y)$ è di nuovo una soluzione intera. Il passo da $(x, y)$ a $(x', y)$, oppure lo stesso passo in $y$, è un salto di Viète. Una discesa (@prop:dio-descent) che usa questi salti è detta metodo del **salto di Viète**.
:::

La prima espressione di $x'$ mostra che è un intero. La seconda ne controlla la grandezza e il segno. Ecco il problema dell'apertura.

::: proposition prop:oly-imo1988 (Olimpiade 1988, Problema 6)
Se $a$ e $b$ sono interi positivi e $k = (a^2 + b^2)/(ab + 1)$ è un intero, allora $k$ è un quadrato perfetto.
:::

::: proof
Supponi che $k$ non sia un quadrato perfetto. Tra le soluzioni di $x^2 + y^2 = k(xy + 1)$ in interi positivi, tra le quali c'è $(a, b)$, scegli quella con $x + y$ minima, e supponi $x \geq y$ per simmetria. L'altra radice di $t^2 - ky \cdot t + (y^2 - k) = 0$ è
$$
x' = ky - x = \frac{y^2 - k}{x} .
$$
Non è 0, poiché $y^2 \neq k$. Se $x' < 0$, allora $x'^2 + y^2 = k(x'y + 1) \leq 0$, il che è falso. Quindi $x' \geq 1$, e $x' < y^2/x \leq x$. Allora $(x', y)$ è una soluzione in interi positivi con $x' + y < x + y$, contro la scelta di $(x, y)$.
:::

Engel racconta che nessuno dei sei membri del comitato australiano riuscì a risolvere questo problema, e che undici studenti diedero soluzioni perfette all'olimpiade [@engel1998]. La stessa discesa da una soluzione con quoziente $k = m^2$ termina in $(m, 0)$ oppure $(0, m)$, come mostra la @fig:oly-vieta-descent. Percorrendo i salti all'indietro, tutte le soluzioni si ottengono da $x_0 = 0$, $x_1 = m$ e $x_{i+1} = m^2 x_i - x_{i-1}$.

::: figure fig:oly-vieta-descent {fig=t1-oly-vieta-descent width=0.55}
La discesa per $x^2 - kxy + y^2 = k$ con $k = 4$ e $k = 9$, su scale logaritmiche. Ogni salto sostituisce l'elemento maggiore con l'altra radice, quindi il percorso attraversa la diagonale $x = y$ a ogni passo. Per $k = 4$ va da $(21728, 5822)$ fino a $(8, 2)$, e per $k = 9$ da $(18957, 2133)$ a $(3, 27)$. Un salto in più dà un elemento uguale a 0.
:::

## Terne di Markov

Nel 1879 Markov studiò l'equazione
$$
x^2 + y^2 + z^2 = 3xyz
$$
nel suo lavoro sulle forme quadratiche [@markov1879; @markov1880]. Una soluzione in interi positivi è una **terna di Markov**, e i suoi elementi sono numeri di Markov. Fissati $x$ e $y$, l'equazione è di secondo grado in $z$ con somma delle radici $3xy$, quindi $z \mapsto 3xy - z$ è un salto di Viète, e analogamente per $x$ e $y$. Da $(1, 1, 1)$ i salti danno $(1, 1, 2)$, poi $(1, 2, 5)$, poi $(1, 5, 13)$ e $(2, 5, 29)$.

::: theorem thm:oly-markov-tree (L'albero di Markov)
Scrivi una terna di Markov come $x \leq y \leq z$. Se non è $(1, 1, 1)$ né $(1, 1, 2)$, allora $x < y < z$, e il salto $z \mapsto 3xy - z$ produce una terna di Markov il cui elemento maggiore è $y < z$. Quindi ogni terna di Markov si ottiene da $(1, 1, 1)$ con una catena di salti di Viète.
:::

::: proof
Se $x = y$, allora $z^2 = x^2(3z - 2)$, quindi $x \mid z$. Ponendo $z = xw$ ottieni $w^2 = 3xw - 2$, quindi $w \mid 2$. Allora $w = 1$ dà $(1, 1, 1)$ e $w = 2$ dà $(1, 1, 2)$. Se $x < y = z$, allora $x^2 = y^2(3x - 2) \geq y^2$, il che è falso. Quindi $x < y < z$.

Le radici di $f(t) = t^2 - 3xy \cdot t + x^2 + y^2$ sono $z$ e $z' = 3xy - z = (x^2 + y^2)/z > 0$. Ora $f(y) = x^2 - y^2(3x - 2) \leq x^2 - y^2 < 0$, quindi $y$ sta strettamente tra le radici: $z' < y < z$. La nuova terna $x, z', y$ ha elemento maggiore $y$. Ripetendo, l'elemento maggiore diminuisce fino a raggiungere $(1, 1, 2)$ oppure $(1, 1, 1)$, e $(1, 1, 2)$ salta a $(1, 1, 1)$. Percorrendo la catena al contrario si dimostra l'ultima affermazione.
:::

Da $x < y < z$, i salti di $x$ e di $y$ danno $3yz - x > z$ e $3xz - y > z$. Quindi ogni terna diversa dalle prime tre ha una vicina minore e due maggiori, e le terne formano l'albero della @fig:oly-markov-tree. I numeri di Markov minori di 1000 sono 1, 2, 5, 13, 29, 34, 89, 169, 194, 233, 433, 610 e 985. Il ramo $(1, 5, 13), (1, 13, 34), \dots$ è composto da numeri di Fibonacci, e il ramo $(2, 5, 29), (2, 29, 169), \dots$ da numeri di Pell.

::: figure fig:oly-markov-tree {fig=t1-oly-markov-tree width=1.0}
L'albero di Markov fino a profondità 5. Dopo $(1, 1, 1)$, $(1, 1, 2)$ e $(1, 2, 5)$, ogni terna $(x, y, z)$ ha i due figli $(x, z, 3xz - y)$ e $(y, z, 3yz - x)$. Il ramo più basso ha sempre $x = 1$ e contiene i numeri di Fibonacci di indice dispari.
:::

Frobenius congetturò nel 1913 che ogni numero di Markov sia l'elemento maggiore di una sola terna. Questa congettura di unicità è ancora aperta [@aigner2013]. L'@alg:oly-markov percorre l'albero con i salti, e il test lo confronta con una ricerca di tutte le terne fino a 200.

::: algorithm alg:oly-markov (Le terne di Markov fino a un limite)
1. dato un limite $L$; avvia una coda con $(1, 1, 1)$
2. finché la coda non è vuota, togli dalla coda una terna $(x, y, z)$
3. | per ognuno dei salti a $(3yz - x, y, z)$, $(x, 3xz - y, z)$, $(x, y, 3xy - z)$
4. | | ordina la nuova terna; se il suo elemento maggiore è al più $L$ ed è nuova, aggiungila alla coda
5. restituisci le terne incontrate
:::

```go file=examples/T1/olympiad/olympiad.go region=markov
// Triple is a solution x <= y <= z of x^2 + y^2 + z^2 = 3xyz.
type Triple [3]int64

// Markov returns the Markov triples with largest entry at most limit. It
// starts at (1, 1, 1) and jumps each entry to its other root:
// z -> 3xy - z, and likewise for x and y. A jump that makes the largest
// entry larger leads to a child in the tree.
func Markov(limit int64) []Triple {
    sorted := func(x, y, z int64) Triple {
        t := Triple{x, y, z}
        slices.Sort(t[:])
        return t
    }
    seen := map[Triple]bool{{1, 1, 1}: true}
    queue := []Triple{{1, 1, 1}}
    for len(queue) > 0 {
        t := queue[0]
        queue = queue[1:]
        x, y, z := t[0], t[1], t[2]
        for _, u := range []Triple{
            sorted(3*y*z-x, y, z), sorted(x, 3*x*z-y, z), sorted(x, y, 3*x*y-z),
        } {
            if u[2] <= limit && !seen[u] {
                seen[u] = true
                queue = append(queue, u)
            }
        }
    }
    out := make([]Triple, 0, len(seen))
    for t := range seen {
        out = append(out, t)
    }
    slices.SortFunc(out, func(s, t Triple) int {
        return cmp.Or(cmp.Compare(s[2], t[2]), cmp.Compare(s[1], t[1]), cmp.Compare(s[0], t[0]))
    })
    return out
}
```

::: check chk:oly-vieta
1. Verifica che $(27, 240)$ soddisfi $x^2 + y^2 = k(xy + 1)$ per un intero $k$, e salta fino a un elemento uguale a 0.
2. Trova i figli di $(5, 29, 433)$ nell'albero di Markov.
3. Dimostra che una terna di Markov $(x, y, z)$ con $x \leq y \leq z$ ha $\gcd(x, y) = 1$.
:::
