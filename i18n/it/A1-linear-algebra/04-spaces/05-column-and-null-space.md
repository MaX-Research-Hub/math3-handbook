---
title: Spazio delle colonne e spazio nullo
source: content/A1-linear-algebra/04-spaces/05-column-and-null-space.md
source_hash: "3a649d7d"
translator: agent
reviewed_by: ""
---

Ogni matrice porta con sé due sottospazi. Uno vive nello spazio dei termini noti $\mathbf{b}$ e stabilisce quali sistemi $A\mathbf{x} = \mathbf{b}$ ammettono soluzione. L'altro vive nello spazio delle incognite $\mathbf{x}$ e stabilisce quante soluzioni ci sono. Nel Capitolo 2 li abbiamo incontrati entrambi senza dare loro un nome. Questa sezione dà loro un nome e li calcola per eliminazione.

::: definition def:column-space (Spazio delle colonne)
Sia $A$ una matrice $m \times n$ con colonne $\mathbf{a}_1, \dots, \mathbf{a}_n$. Lo **spazio delle colonne** di $A$ è il sottospazio generato dalle sue colonne,
$$ C(A) = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_n), $$
un sottoinsieme di $\mathbb{R}^m$.
:::

::: definition def:null-space (Spazio nullo)
Sia $A$ una matrice $m \times n$. Lo **spazio nullo** di $A$ è l'insieme delle soluzioni di $A\mathbf{x} = \mathbf{0}$,
$$ N(A) = \{\, \mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \mathbf{0} \,\}, $$
un sottoinsieme di $\mathbb{R}^n$.
:::

Per l'@eq:matrix-vector, $A\mathbf{x} = x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n$ è la combinazione lineare delle colonne con le componenti di $\mathbf{x}$ come pesi. Al variare di $\mathbf{x}$ in $\mathbb{R}^n$, i pesi percorrono tutte le liste di $n$ numeri, quindi
$$ C(A) = \{\, A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n \,\}. $$ {#eq:column-space-image}
A parole, lo spazio delle colonne è l'insieme di tutte le uscite di $A$. Un sistema $A\mathbf{x} = \mathbf{b}$ ha soluzione esattamente quando $\mathbf{b}$ è una di queste uscite:
$$ A\mathbf{x} = \mathbf{b} \text{ ha soluzione} \iff \mathbf{b} \in C(A). $$ {#eq:solvable-column-space}

::: theorem thm:null-space-subspace (Due sottospazi di una matrice)
Sia $A$ una matrice $m \times n$. Lo spazio nullo $N(A)$ è un sottospazio di $\mathbb{R}^n$ e lo spazio delle colonne $C(A) = \{A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n\}$ è un sottospazio di $\mathbb{R}^m$.
:::

::: proof
Lo spazio nullo contiene $\mathbf{0}$, poiché $A\mathbf{0} = \mathbf{0}$, ed è chiuso rispetto alle somme e ai multipli per la @prop:homogeneous-closed. Quindi è un sottospazio per il @thm:subspace-test. Lo spazio delle colonne è un sottospazio generato, quindi è un sottospazio per il @thm:span-smallest. Direttamente: $\mathbf{0} = A\mathbf{0}$ vi appartiene, e $A\mathbf{x} + A\mathbf{y} = A(\mathbf{x} + \mathbf{y})$ e $c(A\mathbf{x}) = A(c\mathbf{x})$ per la @prop:mulvec-linear.
:::

I due sottospazi rispondono alle due domande su un sistema. Per l'@eq:solvable-column-space, $C(A)$ stabilisce per quali termini noti $\mathbf{b}$ c'è una soluzione. Per il @thm:solution-structure, se $\mathbf{x}_p$ è una soluzione di $A\mathbf{x} = \mathbf{b}$, allora tutte le soluzioni sono $\mathbf{x}_p + \mathbf{x}_h$ con $\mathbf{x}_h$ in $N(A)$. Quindi $N(A)$ misura quanto le soluzioni sono lontane dall'essere una sola: la soluzione è unica esattamente quando $N(A) = \{\mathbf{0}\}$.

## Calcolo dei due sottospazi

L'eliminazione trova entrambi i sottospazi in una volta sola. Riprendiamo la matrice $A$ dell'@eq:free-example,
$$ A = \begin{bmatrix} 1 & 3 & 0 & 2 \\ 2 & 6 & 1 & 7 \\ 1 & 3 & 2 & 8 \end{bmatrix}. $$

::: example ex:four-columns (I due sottospazi di una matrice 3 per 4)
Lo spazio nullo è un sottospazio di $\mathbb{R}^4$. La @sec:row-reduction ha trovato le soluzioni speciali $\mathbf{s}_1 = (-3, 1, 0, 0)$ e $\mathbf{s}_2 = (-2, 0, -3, 1)$, e per il @thm:rank-nullity ogni soluzione di $A\mathbf{x} = \mathbf{0}$ è una combinazione di queste. Quindi
$$ N(A) = \operatorname{span}(\mathbf{s}_1, \mathbf{s}_2). $$
Lo spazio delle colonne è un sottospazio di $\mathbb{R}^3$. La @sec:homogeneous ha letto le soluzioni speciali come $\mathbf{a}_2 = 3\mathbf{a}_1$ e $\mathbf{a}_4 = 2\mathbf{a}_1 + 3\mathbf{a}_3$. Per l'@eq:span-extra, usato due volte, possiamo eliminare $\mathbf{a}_2$ e $\mathbf{a}_4$ dalla lista:
$$ C(A) = \operatorname{span}(\mathbf{a}_1, \mathbf{a}_2, \mathbf{a}_3, \mathbf{a}_4) = \operatorname{span}(\mathbf{a}_1, \mathbf{a}_3), \qquad \mathbf{a}_1 = (1, 2, 1), \ \mathbf{a}_3 = (0, 1, 2). $$
Per trovare un'equazione di questo piano, riduciamo per righe $[A \mid \mathbf{b}]$ con un $\mathbf{b} = (b_1, b_2, b_3)$ generico. I passi $R_2 \to R_2 - 2R_1$, $R_3 \to R_3 - R_1$ e $R_3 \to R_3 - 2R_2$ danno
$$ \left[\begin{array}{rrrr|c} 1 & 3 & 0 & 2 & b_1 \\ 0 & 0 & 1 & 3 & b_2 - 2b_1 \\ 0 & 0 & 0 & 0 & 3b_1 - 2b_2 + b_3 \end{array}\right]. $$
L'ultima riga dice $0 = 3b_1 - 2b_2 + b_3$. Quindi $\mathbf{b}$ appartiene a $C(A)$ esattamente quando $3b_1 - 2b_2 + b_3 = 0$. Il vettore $(1, 4, 5)$ passa il controllo, poiché $3 - 8 + 5 = 0$, mentre $(1, 4, 6)$ non lo passa, poiché $3 - 8 + 6 = 1$. Sono i due termini noti della @sec:general-solution.
:::

L'esempio dà due descrizioni di ciascun sottospazio. Lo spazio nullo è l'insieme delle soluzioni di un sistema di equazioni, e le soluzioni speciali lo generano. Lo spazio delle colonne è un sottospazio generato, e le righe nulle di $[A \mid \mathbf{b}]$ ridotto danno le sue equazioni. Il Capitolo 5 mostra che le soluzioni speciali e le colonne con pivot sono le liste generatrici più corte possibili. Per stabilire se un dato $\mathbf{b}$ appartiene a $C(A)$ non c'è bisogno di far passare un $\mathbf{b}$ generico attraverso l'eliminazione.

::: algorithm alg:column-space-test (Appartenenza allo spazio delle colonne)
1. scrivi la matrice completa $[A \mid \mathbf{b}]$ con $n + 1$ colonne
2. calcola $R = \operatorname{rref}([A \mid \mathbf{b}])$ e le sue colonne con pivot $p_1, \dots, p_r$ con l'@alg:gauss-jordan
3. se la colonna $n + 1$ è una colonna con pivot
4. | restituisci "$\mathbf{b}$ non appartiene a $C(A)$"
5. poni $\mathbf{x} = \mathbf{0}$ in $\mathbb{R}^n$
6. per $i = 1, \dots, r$, poni $x_{p_i} = r_{i, n+1}$
7. restituisci "$\mathbf{b}$ appartiene a $C(A)$" e $\mathbf{x}$
:::

Un pivot nell'ultima colonna corrisponde a una riga $0 = 1$, come nel @cor:consistency. Altrimenti i passi 5 e 6 danno la soluzione con tutte le variabili libere nulle, e $A\mathbf{x} = \mathbf{b}$ scrive $\mathbf{b}$ come combinazione delle colonne con pesi $x_1, \dots, x_n$. La funzione Go `InColumnSpace` fa lo stesso con la funzione `RREF` della @sec:row-reduction. Una tolleranza stabilisce quali elementi contano come 0, come nel Capitolo 2. Il suo test prende la matrice dell'@ex:four-columns con entrambi i termini noti.

```go file=examples/A1/rref/colspace.go region=member
aug := make(Matrix, m) // the m by (n+1) matrix [a | b]
for i := range a {
    aug[i] = append(append([]float64(nil), a[i]...), b[i])
}
r, pivots := RREF(aug, tol)
if len(pivots) > 0 && pivots[len(pivots)-1] == n {
    return false, nil // a pivot in the last column: 0 = 1
}
x := make([]float64, n) // free variables 0
for i, p := range pivots {
    x[p] = r[i][n] // row i reads x_p + (free terms) = r[i][n]
}
return true, x
```

La @fig:column-space mostra uno spazio delle colonne che è un piano in $\mathbb{R}^3$. La matrice ha le due colonne $\mathbf{a}_1 = (1, 1, 0)$ e $\mathbf{a}_2 = (0, 1, 1)$, e il piano che generano è $x - y + z = 0$. Il vettore $\mathbf{b} = (1, 2, 1)$ è $\mathbf{a}_1 + \mathbf{a}_2$, quindi $A\mathbf{x} = \mathbf{b}$ ha soluzione $\mathbf{x} = (1, 1)$. Il vettore $\mathbf{c} = (1, 0, 0)$ dà $1 - 0 + 0 = 1$, quindi non sta sul piano e $A\mathbf{x} = \mathbf{c}$ non ha soluzione. Il Capitolo 11 trova l'$\mathbf{x}$ che ci va più vicino.

::: figure fig:column-space {fig=a1-column-space width=0.7}
Lo spazio delle colonne di $A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{bmatrix}$ è il piano $x - y + z = 0$ generato dalle sue colonne. Il punto $\mathbf{b} = \mathbf{a}_1 + \mathbf{a}_2$ vi appartiene. Il punto $\mathbf{c}$, il pallino vuoto, sta sopra di esso, e il segmento tratteggiato unisce $\mathbf{c}$ al punto del piano più vicino.
:::

## Lo spazio nullo e le righe

Lo spazio nullo ha una sua rappresentazione grafica. L'elemento $i$ di $A\mathbf{x}$ è il prodotto scalare della riga $i$ di $A$ con $\mathbf{x}$. Quindi $A\mathbf{x} = \mathbf{0}$ afferma che $\mathbf{x}$ è ortogonale (@def:orthogonal) a ogni riga di $A$:
$$ N(A) = \{\, \mathbf{x} \in \mathbb{R}^n : \mathbf{x} \text{ is orthogonal to each row of } A \,\}. $$
Per la matrice $1 \times 3$ $A = \begin{bmatrix} 1 & 2 & -1 \end{bmatrix}$ lo spazio nullo è il piano $x + 2y - z = 0$ della @fig:null-plane, e la riga $\mathbf{r} = (1, 2, -1)$ è un vettore normale del piano. La @fig:null-space-plane disegna il piano con la riga che vi sta sopra.

::: figure fig:null-space-plane {fig=a1-null-space-plane width=0.6}
Lo spazio nullo di $A = \begin{bmatrix} 1 & 2 & -1 \end{bmatrix}$ è il piano per l'origine ortogonale alla riga $\mathbf{r} = (1, 2, -1)$. Le soluzioni speciali $\mathbf{s}_1 = (-2, 1, 0)$ e $\mathbf{s}_2 = (1, 0, 1)$ lo generano.
:::

::: example ex:rank-one-spaces (Una matrice di rango uno)
Sia $A = \begin{bmatrix} 1 & 2 & -1 \\ 2 & 4 & -2 \end{bmatrix}$. La sua seconda riga è il doppio della prima, quindi un vettore ortogonale alla prima riga è ortogonale anche alla seconda, e $N(A)$ è lo stesso piano $x + 2y - z = 0$ di prima. Le colonne $(1, 2)$, $(2, 4)$ e $(-1, -2)$ sono tutte multipli di $(1, 2)$, quindi $C(A)$ è la retta per $(1, 2)$ in $\mathbb{R}^2$. Lo spazio nullo è un piano in $\mathbb{R}^3$ e lo spazio delle colonne è una retta in $\mathbb{R}^2$. I due sottospazi vivono in spazi diversi e qui hanno dimensioni diverse.
:::

::: pitfall pit:row-ops-column-space
Le operazioni per righe non cambiano lo spazio nullo, ma cambiano lo spazio delle colonne. Per il @thm:row-operations-preserve, $A$ e $\operatorname{rref}(A)$ hanno le stesse soluzioni di $A\mathbf{x} = \mathbf{0}$, quindi $N(A) = N(\operatorname{rref}(A))$. Gli spazi delle colonne in generale sono diversi. Per $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$, la matrice della @fig:singular-collapse, il passo $R_2 \to R_2 - 2R_1$ dà $R = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$. Qui $C(A)$ è la retta per $(1, 2)$ e $C(R)$ è la retta per $(1, 0)$. Le colonne con pivot di $R$ indicano quali colonne di $A$ generano $C(A)$, ma le colonne di $R$ in generale non appartengono a $C(A)$.
:::

La libreria Lean di questo libro definisce $C(A)$ come il sottospazio generato dalle colonne di `A` in Mathlib e $N(A)$ come l'insieme degli `x` tali che `A *ᵥ x = 0`. Dimostra l'@eq:column-space-image e l'@eq:solvable-column-space come teoremi senza etichetta, insieme al teorema etichettato qui sotto.

::: lean thm:null-space-subspace
:::

::: check chk:column-null
1. Trova $N(A)$ e $C(A)$ per $A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$. Disegna entrambi nel piano.
2. Per una matrice $A$ invertibile $n \times n$, quanto valgono $N(A)$ e $C(A)$?
3. $(2, 3, 4)$ appartiene allo spazio delle colonne della matrice della @fig:column-space? Usa l'equazione del piano.
:::
