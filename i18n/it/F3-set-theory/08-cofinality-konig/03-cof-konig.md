---
title: Teorema di König
source: content/F3-set-theory/08-cofinality-konig/03-cof-konig.md
source_hash: "9c14bbb2"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha definito la somma e il prodotto di una famiglia di cardinali (@def:crd-family-sum). Per una famiglia $(\kappa_i)_{i \in I}$ con $|K_i| = \kappa_i$, la somma $\sum_i \kappa_i$ è la cardinalità dell'unione disgiunta $\bigcup_i \{i\} \times K_i$, e il prodotto $\prod_i \kappa_i$ è la cardinalità del prodotto $\prod_i K_i$. Il teorema di König confronta una somma con un prodotto.

::: theorem thm:cof-konig (Teorema di König)
Siano $(\kappa_i)_{i \in I}$ e $(\lambda_i)_{i \in I}$ famiglie di cardinali con $\kappa_i < \lambda_i$ per ogni $i \in I$. Allora
$$\sum_{i \in I} \kappa_i < \prod_{i \in I} \lambda_i.$$
:::

::: proof
Scegliamo gli insiemi $K_i$ e $L_i$ con $|K_i| = \kappa_i$ e $|L_i| = \lambda_i$. Sia $S = \bigcup_i \{i\} \times K_i$ e $P = \prod_i L_i$.

Per prima cosa, nessuna funzione $F : S \to P$ è suriettiva. Sia $F : S \to P$. Per ogni $i$, l'insieme $D_i = \{F(i, k)(i) : k \in K_i\} \subseteq L_i$ è un'immagine di $K_i$. Quindi $|D_i| \le \kappa_i < \lambda_i$ e $L_i \setminus D_i$ non è vuoto. Per scelta, prendiamo $d(i) \in L_i \setminus D_i$ per ogni $i$. Allora $d \in P$. Per ogni $(i, k) \in S$, $d(i) \ne F(i, k)(i)$, quindi $d \ne F(i, k)$. Quindi $d$ non è nell'immagine di $F$.

Ora supponiamo che $g : P \to S$ sia iniettiva. Ogni $L_i$ è non vuoto, quindi per scelta $P$ è non vuoto. Allora $g$ ha un'inversa sinistra (@def:left-inverse), una funzione da $S$ su $P$. Questo è falso per la prima parte. Quindi $|P| \le |S|$ è falso. Per scelta, due cardinali qualsiasi sono confrontabili (@thm:cho-equivalence), quindi $|S| < |P|$.
:::

::: lean thm:cof-konig
:::

Questo è il **teorema di König**. La dimostrazione è un ragionamento diagonale: il punto $d$ differisce da $F(i, k)$ nella coordinata $i$, come l'insieme di Cantor differisce da $f(x)$ in $x$. La @fig:cof-konig-diagonal mostra il ragionamento per una famiglia finita.

::: figure fig:cof-konig-diagonal {fig=f3-cof-konig-diagonal width=0.6}
La diagonale di König per $\kappa = (1, 2, 2)$ e $\lambda = (2, 3, 3)$. Ogni riga è l'immagine di un elemento della somma, una $n$-upla del prodotto. Le righe del pezzo $i$ usano al più $\kappa_i$ valori nella colonna $i$, in ombra. La nuova $n$-upla $d$ prende nella colonna $i$ un valore che il pezzo $i$ non vi usa, quindi $d$ differisce da ogni riga.
:::

Il teorema di Cantor è un caso particolare.

::: proposition prop:cof-cantor-special (Il teorema di Cantor dal teorema di König)
Per ogni cardinale $\kappa$, $\kappa < 2^\kappa$.
:::

::: proof
Sia $I$ un insieme di cardinalità $\kappa$, e siano $\kappa_i = 1$ e $\lambda_i = 2$ per ogni $i \in I$. La somma $\sum_{i \in I} 1$ è la cardinalità di $I \times \{0\}$, che è $\kappa$. Il prodotto $\prod_{i \in I} 2$ è la cardinalità dell'insieme delle funzioni da $I$ a $2$, che è $2^\kappa$ (@def:crd-power). Il teorema di König dà $\kappa < 2^\kappa$.
:::

::: lean prop:cof-cantor-special
:::

Questa dimostrazione usa la scelta, e la dimostrazione di Cantor in F1 no (@cor:card-power-larger). L'ipotesi $\kappa_i < \lambda_i$ non si può indebolire in $\kappa_i \le \lambda_i$. Per $\kappa = \lambda = (2, 2)$, la somma e il prodotto sono entrambi $4$. Per $\kappa_n = \lambda_n = 1$ con $n < \omega$, la somma è $\aleph_0$ e il prodotto è $1$.

## Famiglie finite

Per una famiglia finita di numeri naturali, la dimostrazione del teorema di König è un calcolo. Non richiede la scelta, perché ogni $L_i$ è un insieme di numeri con un elemento minimo.

::: algorithm alg:cof-konig-finite (Il punto diagonale di una famiglia finita)
Dati: numeri naturali $\kappa_i < \lambda_i$ per $i < n$, e un'applicazione $F$ dalla somma al prodotto: per $j < \kappa_i$, $F(i, j)$ è una $n$-upla la cui coordinata $k$ è minore di $\lambda_k$. Risultato: una $n$-upla $d$ del prodotto fuori dall'immagine di $F$.

Per ogni $i < n$, segna i valori $F(i, j)(i)$ per $j < \kappa_i$, e sia $d(i)$ il più piccolo valore minore di $\lambda_i$ che non è segnato.
:::

Al più $\kappa_i$ valori sono segnati, quindi $d(i) \le \kappa_i < \lambda_i$.

```go file=examples/F3/cof/cof.go region=konig
// Diagonal takes sizes kappa[i] < lambda[i] and a map f from the disjoint sum of the kappa[i] to the product of
// the lambda[i]: for j < kappa[i], f(i, j) is a tuple whose entry k is below lambda[k]. It returns a tuple of the
// product that f misses: entry i avoids entry i of each of the kappa[i] tuples f(i, j).
func Diagonal(kappa, lambda []int, f func(i, j int) []int) []int {
    d := make([]int, len(kappa))
    for i := range kappa {
        used := make([]bool, lambda[i])
        for j := 0; j < kappa[i]; j++ {
            used[f(i, j)[i]] = true
        }
        v := 0
        for used[v] { // stops below lambda[i], since at most kappa[i] values are used
            v++
        }
        d[i] = v
    }
    return d
}
```

I test eseguono l'algoritmo su ogni applicazione per quattro piccole famiglie. Per $\kappa = (1, 2)$ e $\lambda = (2, 3)$, la somma ha $3$ elementi e il prodotto ne ha $6$, quindi ci sono $6^3 = 216$ applicazioni. In ogni caso la $n$-upla $d$ è fuori dall'immagine dell'applicazione. I test controllano anche 2000 famiglie e applicazioni casuali.

::: check chk:cof-konig
1. Siano $\kappa = (1, 1)$ e $\lambda = (2, 2)$, con $F(0, 0) = (0, 1)$ e $F(1, 0) = (0, 0)$. Trova la $n$-upla $d$ dell'@alg:cof-konig-finite.
2. Trova la somma e il prodotto per $\kappa = (1, 2, 3)$ e $\lambda = (2, 3, 4)$.
3. Indica i tre punti in cui la dimostrazione del @thm:cof-konig usa la scelta.
:::
