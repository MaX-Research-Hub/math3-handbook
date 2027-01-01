---
title: Radici e nodi di quadratura come autovalori
source: content/C1-numerical-analysis/09-eigenvalue-computation/06-evc-uses.md
source_hash: "58e403da"
translator: agent
reviewed_by: ""
---

Due capitoli precedenti hanno lasciato un problema a questo capitolo. Il Capitolo 2 trova tutte le radici di un polinomio come autovalori di una matrice, e il Capitolo 6 trova i nodi di una regola di Gauss nello stesso modo. Con l'algoritmo QR a disposizione, possiamo ora vedere perché entrambi funzionano e quanto sono accurati.

## La matrice compagna

Sia $p(x) = x^{n} + c_{n - 1} x^{n - 1} + \dots + c_1 x + c_0$. La sua matrice compagna $C$ (@def:rcf-companion) ha degli 1 sotto la diagonale, gli elementi $-c_0, \dots, -c_{n - 1}$ nell'ultima colonna e degli zeri altrove. In Go:

```go file=examples/C1/eigen/eigen.go region=companion
for i := range a {
    a[i] = make([]float64, n)
    if i > 0 {
        a[i][i-1] = 1 // ones below the diagonal
    }
    a[i][n-1] = -c[i] // -c_0, ..., -c_{n-1} in the last column
}
```

::: proposition prop:evc-companion (Radici come autovalori)
Il polinomio caratteristico di $C$ è $p$. Per ogni radice $r$ di $p$, il vettore riga $w_r = (1, r, r^{2}, \dots, r^{n - 1})$ è un autovettore sinistro: $w_r C = r \, w_r$.
:::

::: proof
La prima affermazione è il @thm:rcf-cyclic-companion. Per la seconda, la colonna $j < n$ di $C$ è $e_{j + 1}$, quindi l'elemento $j$ di $w_r C$ è $r^{j} = r \cdot r^{j - 1}$. La colonna $n$ è $(-c_0, \dots, -c_{n - 1})^{\mathsf T}$, quindi l'elemento $n$ di $w_r C$ è $-(c_0 + c_1 r + \dots + c_{n - 1} r^{n - 1}) = r^{n} - p(r) = r \cdot r^{n - 1}$.
:::

::: lean prop:evc-companion
:::

Quindi `Roots` chiama `Eig` su $C$. Il metodo non richiede valori iniziali e trova le radici complesse, al costo di $O(n^{3})$ flop e $O(n^{2})$ di memoria per un problema con $n$ numeri. Il bilanciamento preliminare (una similarità diagonale che rende vicine le norme di riga e di colonna) migliora l'accuratezza quando i coefficienti variano molto in grandezza.

L'algoritmo QR è stabile all'indietro per $C$: le radici calcolate sono gli autovalori esatti di $C + E$ con $\lVert E \rVert$ dell'ordine di $u \lVert C \rVert$. Una $E$ generale distrugge la forma compagna, quindi questa non è ancora un'affermazione su $p$. Edelman e Murakami hanno dimostrato che, al primo ordine, le radici calcolate sono le radici esatte di un polinomio vicino [@edelmanmurakami1995]. I suoi coefficienti hanno errori dell'ordine di $u$ volte la grandezza dei coefficienti, quando $C$ è stata bilanciata. Quindi il metodo è accurato quanto consente il condizionamento delle radici. Per il polinomio di Wilkinson (@eq:flp-wilkinson) l'accuratezza è scarsa, come nel Capitolo 1 (@exr:evc-roots-compute).

Per un polinomio dato nella base di Chebyshev, $p = \sum_k a_k T_k$, la conversione alla base monomiale è mal condizionata. La matrice colleague di Good svolge lo stesso ruolo nella base di Chebyshev: è la matrice di Jacobi dei polinomi di Chebyshev, con una modifica di rango uno in una riga [@good1961]. I suoi autovalori sono le radici di $p$, ed è così che si trovano le radici reali di una funzione su $[-1, 1]$ a partire dal suo interpolante di Chebyshev (Capitolo 4) [@trefethen2019, Capitolo 18].

## Nodi di Gauss

Il metodo di Golub-Welsch (@prop:qdr-golub-welsch) prende i polinomi ortogonali monici con la ricorrenza (@eq:bap-three-term) e costruisce la matrice tridiagonale simmetrica $J_n$ con diagonale $\alpha_0, \dots, \alpha_{n - 1}$ e fuori diagonale $\sqrt{\beta_1}, \dots, \sqrt{\beta_{n - 1}}$. I nodi di Gauss sono i suoi autovalori, e ogni peso è $\mu_0 \, v_1^{2}$ per la prima componente $v_1$ dell'autovettore unitario, dove $\mu_0$ è l'integrale della funzione peso. Per i polinomi di Legendre $\alpha_k = 0$ e $\beta_k = k^{2}/(4k^{2} - 1)$:

```go file=examples/C1/eigen/eigen.go region=golub-welsch
for k := 1; k < n; k++ {
    b := float64(k) / math.Sqrt(4*float64(k*k)-1) // sqrt(beta_k) for the Legendre polynomials
    J[k-1][k], J[k][k-1] = b, b
}
lam, V, _ := JacobiEig(J, 1e-15)
for j := range lam {
    x[j] = lam[j]                // the nodes are the eigenvalues
    w[j] = 2 * V[0][j] * V[0][j] // the integral of the weight 1 over [-1, 1] is 2
}
```

La successione di Sturm di $J_n$ spiega il legame. Per l'@eq:evc-sturm con $a_i = \alpha_{i - 1}$ e $b_i^{2} = \beta_i$, i determinanti sono $q_i(x) = (-1)^{i} p_i(x)$, che è di nuovo la ricorrenza @eq:bap-three-term. Quindi i blocchi principali di $J_n$ hanno come polinomi caratteristici i polinomi ortogonali, e gli zeri di $p_{n - 1}$ e $p_n$ si alternano per il @cor:man-interlacing. Il conteggio di Sturm $\nu(x)$ è il numero di zeri di $p_n$ minori di $x$. La @fig:evc-gauss-nodes mostra i nodi calcolati in questo modo.

::: figure fig:evc-gauss-nodes {fig=c1-evc-gauss-nodes width=0.8}
I nodi di Gauss-Legendre per $n = 2, \dots, 12$, una riga per ogni $n$, calcolati come autovalori di $J_n$ con il metodo di Jacobi. La dimensione di un punto cresce con il suo peso. I nodi di righe consecutive si alternano e si addensano verso $\pm 1$.
:::

Gli autovalori sono ben condizionati, poiché $J_n$ è simmetrica. Golub e Welsch hanno usato l'algoritmo QR sulla tridiagonale $J_n$, che trova tutti i nodi in $O(n^{2})$ flop. Hanno aggiornato solo la prima riga della matrice degli autovettori, il che dà i pesi con altri $O(n^{2})$ flop [@golub1969].

::: check chk:evc-uses
1. Scrivi la matrice compagna di $x^{2} - 3x + 2$ e verifica che $(1, 2)$ sia un autovettore sinistro.
2. Perché una $\lVert E \rVert$ piccola per $C + E$ non dà subito una piccola variazione nei coefficienti di $p$?
3. La matrice di Jacobi per la regola di Legendre con $n = 2$ è $\begin{pmatrix} 0 & b \\ b & 0 \end{pmatrix}$ con $b = 1/\sqrt{3}$. Trova i nodi e i pesi.
:::
