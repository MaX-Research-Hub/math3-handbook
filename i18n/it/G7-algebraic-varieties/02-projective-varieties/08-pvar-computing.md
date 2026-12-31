---
title: Contare i punti
source: content/G7-algebraic-varieties/02-projective-varieties/08-pvar-computing.md
source_hash: "ed3fdf42"
translator: agent
reviewed_by: ""
---

## Punti su un campo finito

Su un campo finito possiamo contare i punti di ogni varietà. Sia $\mathbb{F}_q$ il campo con $q$ elementi. Non è algebricamente chiuso, quindi i teoremi che richiedono zeri, come il @thm:pvar-nullstellensatz, non valgono su di esso. La definizione di spazio proiettivo e l'algebra lineare invece valgono.

::: proposition prop:pvar-count-space (Punti dello spazio proiettivo)
$\mathbb{P}^n(\mathbb{F}_q)$ ha
$$ 1 + q + q^2 + \dots + q^n = \frac{q^{n + 1} - 1}{q - 1} $$ {#eq:pvar-count-space}
punti. In particolare una retta ha $q + 1$ punti e il piano ne ha $q^2 + q + 1$.
:::

::: proof
Contiamo in due modi. Prima di tutto ci sono $q^{n + 1} - 1$ vettori non nulli in $\mathbb{F}_q^{n + 1}$. Ogni punto $[a]$ ha i $q - 1$ vettori di coordinate $\lambda a$ con $\lambda \ne 0$. Questo dà il quoziente a destra.

In secondo luogo, come nell'@eq:pvar-cells, lo spazio proiettivo è unione disgiunta di spazi affini di dimensioni $n, n - 1, \dots, 0$. I punti del pezzo di dimensione $m$ sono $[0 : \dots : 0 : 1 : a_1 : \dots : a_m]$ con $a_i$ in $\mathbb{F}_q$, e sono $q^m$. Questo dà la somma a sinistra.
:::

::: lean prop:pvar-count-space
:::

Per $q = 2$ il piano ha $7$ punti. Ha anche $7$ rette, perché una retta è data dai coefficienti $[a : b : c]$ della sua equazione, a meno di un fattore. Ogni retta ha $3$ punti, e tre rette passano per ogni punto (@fig:pvar-fano).

::: figure fig:pvar-fano {fig=g7-pvar-fano width=0.5}
I sette punti e le sette rette di $\mathbb{P}^2(\mathbb{F}_2)$. L'etichetta $110$ significa $[1 : 1 : 0]$. I tre vettori su ogni retta hanno somma $0$. Una delle rette è disegnata come una circonferenza.
:::

La figura si chiama *piano di Fano*. La circonferenza è la retta $x + y + z = 0$.

## Punti di una conica

Quanti punti ha una conica su $\mathbb{F}_q$? La conica $xz = y^2$ ne ha $q + 1$, poiché la @prop:pvar-conic-line vale su ogni campo. Il @thm:pvar-quadrics non trasporta questo numero alle altre coniche di rango $3$ su $\mathbb{F}_q$, perché la sua dimostrazione usa radici quadrate.

::: proposition prop:pvar-count-conic (Punti di una conica di rango 3) {lean="none: Mathlib has the number of solutions of quadratic equations over finite fields only through Gauss sums, not the q + 1 points of a conic in P^2"}
Sia $q$ dispari e sia $Q(x, y, z)$ una forma di grado $2$ e rango $3$ su $\mathbb{F}_q$. Allora la conica $Q = 0$ ha esattamente $q + 1$ punti in $\mathbb{P}^2(\mathbb{F}_q)$.
:::

::: proof
*C'è un punto.* La forma diagonale di una matrice simmetrica esiste su ogni campo di caratteristica diversa da $2$ (A2, @thm:form-orthogonal-basis). Quindi sia $Q = ax^2 + by^2 + cz^2$ con $a, b, c \ne 0$. Cerchiamo uno zero con $z = 1$, cioè $ax^2 = -c - by^2$. I quadrati in $\mathbb{F}_q$ sono $0$ e metà dei $q - 1$ elementi non nulli, quindi sono $(q + 1)/2$. Allora $ax^2$ assume $(q + 1)/2$ valori, e anche $-c - by^2$ ne assume $(q + 1)/2$. In tutto sono $q + 1$ valori in un insieme di $q$ elementi. Quindi i due membri hanno un valore comune.

*Le rette per questo punto.* Cambiamo coordinate in modo che il punto sia $p = [1 : 0 : 0]$. Allora $Q$ non ha il termine $x^2$, e
$$ Q = x\,\ell(y, z) + g(y, z) $$ {#eq:pvar-through-point}
con una forma lineare $\ell$ e una forma $g$ di grado $2$. Se $\ell = 0$, allora $Q$ non contiene $x$ e il suo rango è al più $2$. Quindi $\ell \ne 0$. Per ogni $[b : c] \in \mathbb{P}^1(\mathbb{F}_q)$ prendiamo la retta per $p$ e $[0 : b : c]$. Sono le $q + 1$ rette per $p$. I punti della retta diversi da $p$ sono $[t : b : c]$ con $t \in \mathbb{F}_q$. Se $\ell(b, c) \ne 0$, esattamente un $t$ soddisfa $t\,\ell(b, c) + g(b, c) = 0$. Questo accade per $q$ rette.

Per l'ultima retta $\ell(b, c) = 0$, e contiene un secondo punto della conica solo se $g(b, c) = 0$. Ma allora $\ell$ e $g$ hanno lo zero comune $[b : c]$, quindi $\ell$ divide $g$. Quindi $Q = \ell \cdot (x + m)$ con una forma lineare $m$, e il rango è al più $2$. Quindi l'ultima retta non contiene un secondo punto, e la conica ha $1 + q$ punti.
:::

L'ultima retta nella dimostrazione è la tangente in $p$. Le forme di rango inferiore hanno altri conti.

- Rango $1$: una retta doppia, con $q + 1$ punti.
- Rango $2$, con una fattorizzazione su $\mathbb{F}_q$: due rette con un punto comune, quindi $2(q + 1) - 1 = 2q + 1$ punti.
- Rango $2$, senza fattorizzazione su $\mathbb{F}_q$: in coordinate adatte $Q = a(y^2 - ez^2)$, dove $e$ non è un quadrato. L'unico punto è $[1 : 0 : 0]$.

L'@exr:pvar-conics-f5 trova quante volte si presenta ogni caso per $q = 5$.

## Due programmi

Il primo programma trova la conica della @prop:pvar-five-points dalle cinque equazioni lineari nei suoi sei coefficienti. Per la regola di Cramer i minori di ordine $5$ della matrice, con segni alterni, sono una soluzione. Non sono tutti $0$ esattamente quando le cinque equazioni sono indipendenti.

::: algorithm alg:pvar-conic (La conica per cinque punti)
Input: cinque punti di $\mathbb{P}^2$ con coordinate intere. Output: i coefficienti di $x^2, xy, y^2, xz, yz, z^2$ nella forma $Q$ che si annulla nei punti, oppure l'informazione che $Q$ non è unica.

1. Scrivi la matrice con la riga $(x^2, xy, y^2, xz, yz, z^2)$ per ogni punto.
2. Per $j = 0, \dots, 5$ sia $q_j$ uguale a $(-1)^j$ volte il determinante senza la colonna $j$. Conta le colonne da $0$.
3. Se tutti i $q_j$ sono $0$, allora la forma non è unica. Altrimenti dividi per il massimo comune divisore.
:::

```go file=examples/G7/projective/projective.go region=conic
g := 0
for j := range q { // the minor without the column j, with its sign
    var rows [][]int
    for _, p := range pts {
        rows = append(rows, without(monomials(p), j))
    }
    q[j] = det(rows)
    if j%2 == 1 {
        q[j] = -q[j]
    }
    g = gcd(g, q[j])
}
if g == 0 {
    return q, false // the five conditions are dependent
}
for j := range q {
    q[j] /= g
}
```

Per i punti dell'@ex:pvar-five-points il programma restituisce $3xy + yz - 4xz$, a meno del segno. Per la @prop:pvar-five-points la forma non è unica, per cinque punti distinti, solo se quattro di essi stanno su una retta.

Il secondo programma conta i punti. Prende ogni punto una sola volta, con il vettore di coordinate in cui il primo elemento non nullo è $1$, come nel secondo conto della @prop:pvar-count-space.

::: algorithm alg:pvar-count (Punti su $\mathbb{F}_p$)
Input: un numero $n$, un primo $p$ e una forma $f$ in $n + 1$ variabili a coefficienti interi. Output: il numero di zeri di $f$ in $\mathbb{P}^n(\mathbb{F}_p)$.

1. Per ogni posto $i = 0, \dots, n$ prendi i vettori $(0, \dots, 0, 1, *, \dots, *)$ con $1$ al posto $i$.
2. Esamina le $p^{n - i}$ scelte degli elementi dopo il posto $i$, e conta quelle con $f \equiv 0 \pmod p$.
:::

Con $f = 0$ l'algoritmo conta tutto lo spazio. Le prime due righe della tabella concordano con le due proposizioni.

| $p$ | $3$ | $5$ | $7$ | $11$ |
|---|---|---|---|---|
| punti di $\mathbb{P}^2(\mathbb{F}_p)$ | $13$ | $31$ | $57$ | $133$ |
| punti di $xz = y^2$ | $4$ | $6$ | $8$ | $12$ |
| punti di $3xy + yz - 4xz = 0$ | $7$ | $6$ | $8$ | $12$ |

Nell'ultima riga un numero è diverso: per $p = 3$ la conica ha $7$ punti e non $4$. Qui il rango è $2$: $3xy + yz - 4xz \equiv z(y - x) \pmod 3$ è una coppia di rette, con $2 \cdot 3 + 1 = 7$ punti.

::: check chk:pvar-computing
1. Quanti punti ha $\mathbb{P}^3(\mathbb{F}_2)$, e quanti punti ha un piano in esso?
2. Quanti punti di $xz = y^2$ su $\mathbb{F}_7$ stanno nel pezzo $x \ne 0$?
3. Su $\mathbb{F}_3$, quanti punti ha $x^2 + y^2 = 0$ nel piano, e quanti ne ha $x^2 - y^2 = 0$?
:::
