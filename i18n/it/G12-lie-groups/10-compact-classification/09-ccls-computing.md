---
title: Con il calcolatore
source: content/G12-lie-groups/10-compact-classification/09-ccls-computing.md
source_hash: "a9082fc7"
translator: agent
reviewed_by: ""
---

Un dato radicale è un elenco finito di interi. Quindi un programma può trovare il gruppo fondamentale e il centro senza nessun gruppo di matrici. Scegli una base di $X$ e la base duale di $X^\vee$. Allora radici e coradici sono vettori in $\mathbb{Z}^r$, e l'accoppiamento è il prodotto scalare standard.

::: algorithm alg:ccls-lattice-invariants (Gruppo fondamentale e centro da un dato radicale)
In ingresso: il rango $r$, le radici semplici $\alpha_1, \dots, \alpha_\ell$ e le loro coradici, come vettori in $\mathbb{Z}^r$. In uscita: $\pi_1(G)$, $Z(G)$ e il dato duale.

1. Scrivi le coradici nelle righe di una matrice $\ell \times r$. Trova gli elementi diagonali $d_1 \mid d_2 \mid \dots \mid d_\ell$ della sua [[smith-normal-form|forma normale di Smith]].
2. Allora $\pi_1(G) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_\ell \times \mathbb{Z}^{r - \ell}$.
3. Esegui il passo 1 con le radici semplici. Se gli elementi diagonali sono $c_1, \dots, c_\ell$, allora $Z(G) \cong \mathbb{Z}/c_1 \times \dots \times \mathbb{Z}/c_\ell \times U(1)^{r - \ell}$.
4. Per il dato duale scambia le due matrici.
:::

Il metodo è corretto, perché le coradici semplici generano $\mathbb{Z}\Phi^\vee$ (@lem:ccls-simply-connected-lattice), e la forma normale di Smith dà il quoziente di $\mathbb{Z}^r$ per lo spazio generato dalle righe (@cor:snf-quotient-of-stacked). Il passo 3 è il @thm:ccls-center.

```go file=examples/G12/rootdata/datum.go region=invariants
// Quotient describes Z^rank modulo the span of the rows: the orders of its
// finite cyclic parts, and the rank of its free part.
func Quotient(rank int, rows [][]int) (finite []int, free int) {
    diagonal := Smith(rows)
    for _, d := range diagonal {
        if d > 1 {
            finite = append(finite, d)
        }
    }
    return finite, rank - len(diagonal)
}

// Pi1 gives the fundamental group. Center gives the orders of the finite
// cyclic parts of the center, and the dimension of its torus part.
func (d Datum) Pi1() ([]int, int)    { return Quotient(d.Rank, d.Coroots) }
func (d Datum) Center() ([]int, int) { return Quotient(d.Rank, d.Roots) }
func (d Datum) Dual() Datum          { return Datum{d.Rank, d.Coroots, d.Roots} }
```

Per il gruppo semplicemente connesso di un tipo usiamo la base $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ di $X^\vee$. Allora la matrice delle coradici è la matrice identità, e la matrice delle radici è la matrice di Cartan. Il programma ha trovato i centri di tutti i tipi semplici fino al rango $8$ in questo modo, e coincidono con la @prop:ccls-centers. Trova anche tutti i reticoli compresi tra $\mathbb{Z}\Phi$ e $P$. Alcuni risultati:

| Dato | Radici semplici | Coradici semplici | $\pi_1$ | Centro |
|---|---|---|---|---|
| $SU(2) \times U(1)$ | $(2, 0)$ | $(1, 0)$ | $\mathbb{Z}$ | $\mathbb{Z}/2 \times U(1)$ |
| $U(2)$ | $(1, -1)$ | $(1, -1)$ | $\mathbb{Z}$ | $U(1)$ |
| $SO(5)$ | $(1, -1)$, $(0, 1)$ | $(1, -1)$, $(0, 2)$ | $\mathbb{Z}/2$ | $0$ |
| $Sp(2)$ | $(1, -1)$, $(0, 2)$ | $(1, -1)$, $(0, 1)$ | $0$ | $\mathbb{Z}/2$ |

## Gli ottonioni

Il passo da $\mathbb{H}$ a $\mathbb{O}$ è lo stesso di quello da $\mathbb{R}$ a $\mathbb{C}$ e da $\mathbb{C}$ a $\mathbb{H}$. Quindi una breve funzione moltiplica in tutte e quattro le algebre.

::: algorithm alg:ccls-octonion (Ottonioni e le loro derivazioni)
In ingresso: $x, y \in \mathbb{R}^n$ con $n = 1, 2, 4$ oppure $8$. In uscita: il prodotto $xy$, e la dimensione dell'algebra di Lie di $\operatorname{Aut}(\mathbb{R}^n)$.

1. Se $n = 1$, moltiplica i numeri. Altrimenti spezza $x = (a, b)$ e $y = (c, d)$ in metà, e calcola $(ac - \bar db, da + b\bar c)$ con la stessa regola per $n/2$.
2. Prendi gli $n^2$ elementi di una matrice $D$ come incognite. Per tutte le coppie di unità scrivi le $n$ equazioni lineari in $D(e_ie_j) = D(e_i)e_j + e_iD(e_j)$.
3. Calcola il rango $\rho$ di questo sistema con frazioni esatte. La dimensione è $n^2 - \rho$.
:::

```go file=examples/G12/rootdata/octonion.go region=octonion
// Mul multiplies two vectors of length 1, 2, 4 or 8 as real numbers, complex
// numbers, quaternions or octonions.
func Mul(x, y []int) []int {
    n := len(x) / 2
    if n == 0 {
        return []int{x[0] * y[0]}
    }
    a, b, c, d := x[:n], x[n:], y[:n], y[n:]
    first := add(Mul(a, c), Mul(Conj(d), b), -1)
    second := add(Mul(d, a), Mul(b, Conj(c)), 1)
    return append(first, second...)
}
```

Per $n = 8$ ci sono $512$ equazioni in $64$ incognite. Il loro rango è $50$, quindi le derivazioni hanno dimensione $14$, come afferma il @thm:ccls-g2. Con la condizione $D(e_4) = 0$ la dimensione è $8 = \dim SU(3)$. Per $n = 4$ è $3 = \dim SO(3)$, e per $n = 2$ è $0$.

::: check chk:ccls-computing
1. Usa l'@alg:ccls-lattice-invariants per il dato con la radice semplice $(1, 1)$ e la coradice semplice $(2, 0)$. Quale gruppo della @prop:ccls-one-root è?
2. Che cosa restituisce l'algoritmo per un toro di dimensione $r$?
3. Quale dimensione ti aspetti per le derivazioni $D$ con $D(e_1) = D(e_2) = 0$?
:::
