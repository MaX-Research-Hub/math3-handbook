---
title: Calcolo
source: content/G12-lie-groups/05-haar-measure/08-lhaa-computing.md
source_hash: "9967e9cc"
translator: agent
reviewed_by: ""
---

## Una rotazione casuale

::: algorithm alg:lhaa-random-rotation (Rotazione casuale)
In uscita: un elemento casuale di $SO(3)$ con legge $\mu_{SO(3)}$.

1. Prendi quattro numeri normali standard indipendenti $x = (x_0, x_1, x_2, x_3)$. Se $x = 0$, ripeti questo passo.
2. Poni $q = x/|x|$, un quaternione unitario.
3. Restituisci la matrice di $\rho(q)$, l'applicazione $v \mapsto qv\bar q$.
:::

Il punto $q$ è uniforme su $S^3$ (@ex:lhaa-moments). Quindi la sua legge è $\mu_{SU(2)}$, e la legge di $\rho(q)$ è invariante perché $\rho$ è un omomorfismo su $SO(3)$. Per l'unicità è $\mu_{SO(3)}$.

```go file=examples/G12/haar/rotation.go region=rotation
func RandomRotation(r *rand.Rand) Rotation {
    a, b, c, d := r.NormFloat64(), r.NormFloat64(), r.NormFloat64(), r.NormFloat64()
    n := a*a + b*b + c*c + d*d
    if n == 0 {
        return RandomRotation(r)
    }
    s := 2 / n // the matrix of v -> qv/q for q = a + bi + cj + dk
    return Rotation{
        {1 - s*(c*c+d*d), s * (b*c - a*d), s * (b*d + a*c)},
        {s * (b*c + a*d), 1 - s*(b*b+d*d), s * (c*d - a*b)},
        {s * (b*d - a*c), s * (c*d + a*b), 1 - s*(b*b+c*c)},
    }
}
```

## Una catena di sottogruppi

Per $O(n)$ possiamo costruire la matrice a partire da quelle piccole, con un vettore casuale per ogni dimensione. Sia $H \cong O(n - 1)$ il gruppo delle matrici $\begin{pmatrix} 1 & 0 \\ 0 & h \end{pmatrix}$ in $O(n)$. Per $v \in S^{n-1}$ sia $A(v)$ la [[householder-reflection|riflessione]] $I - \frac{2}{|w|^2} \, ww^{\mathsf{T}}$ con $w = \mathbf{e}_1 - v$. Scambia $\mathbf{e}_1$ e $v$. Poni $A(\mathbf{e}_1) = I$.

::: algorithm alg:lhaa-subgroup (Matrice ortogonale casuale)
In ingresso: $n \ge 1$. In uscita: un elemento casuale di $O(n)$ con legge $\mu_{O(n)}$.

1. Sia $Q = (\varepsilon)$, una matrice $1 \times 1$, dove $\varepsilon$ vale $1$ o $-1$ con probabilità $\frac12$ ognuna.
2. Per $k = 2, \dots, n$ prendi $x \in \mathbb{R}^k$ con elementi normali standard indipendenti. Se $x = 0$, prendi un altro $x$. Poni $v = x/|x|$ e sostituisci $Q$ con $A(v)\begin{pmatrix} 1 & 0 \\ 0 & Q \end{pmatrix}$.
3. Restituisci $Q$.
:::

*Perché funziona.* Per $n = 1$ il segno ha legge $\mu_{O(1)}$. Sia $n \ge 2$ e per induzione sia $Q$ con legge $\mu_H$ e indipendente dal punto uniforme $v$. La classe laterale in $O(n)/H = S^{n-1}$ del punto $v$ è $A(v)H$, perché $A(v)\mathbf{e}_1 = v$. L'applicazione $A$ è continua tranne in $\mathbf{e}_1$. Quindi per l'@eq:lhaa-weil la media di $f(A(v)Q)$ è $\int_{S^{n-1}}\int_H f(A(v)h) \, d\mu_H(h) \, d\lambda(v) = \int_{O(n)} f \, d\mu_{O(n)}$ per ogni funzione di Borel $f \ge 0$ su $O(n)$. Qui $\lambda$ è $\sigma$ divisa per la sua massa totale.

Il segno casuale è necessario. Con probabilità $1$ ogni $A(v)$ è una riflessione, quindi il risultato ha determinante $\varepsilon(-1)^{n-1}$. Con $\varepsilon = 1$ otterremmo solo una componente di $O(n)$. Con $\varepsilon = (-1)^{n-1}$ al posto del segno casuale si ottiene la legge di $Q$ sotto la condizione $\det Q = 1$. È invariante rispetto a $SO(n)$, quindi è $\mu_{SO(n)}$.

```go file=examples/G12/haar/orthogonal.go region=orthogonal
func RandomOrthogonal(r *rand.Rand, n int) [][]float64 {
    q := identity(n)
    if r.Intn(2) == 0 {
        q[n-1][n-1] = -1
    }
    for s := n - 2; s >= 0; s-- { // the size is k = n - s
        w, l := make([]float64, n), 0.0
        for l == 0 { // a zero vector has no direction
            for i := s; i < n; i++ {
                w[i] = r.NormFloat64()
            }
            l = norm(w)
        }
        for i := range w {
            w[i] = -w[i] / l
        }
        w[s]++ // now w = e - v
        reflect(q, w, s)
    }
    return q
}
```

::: example ex:lhaa-tests (Tre test)
Un test con numeri casuali deve tener conto del caso. La media di $N$ risultati indipendenti ha errore standard $s/\sqrt N$, dove $s^2$ è la varianza di un risultato. I test del pacchetto usano semi fissi. Per 100 000 rotazioni casuali l'angolo medio è $126.57^\circ$, con errore standard $0.12^\circ$. La media esatta è $126.48^\circ$. Per i momenti dell'@eq:lhaa-moments prendiamo 20 000 matrici per ogni $n$:

| $n$ | media di $g_{11}^2$ | esatto | media di $g_{11}^4$ | esatto |
| --- | --- | --- | --- | --- |
| $3$ | $0.3356$ | $0.3333$ | $0.2020$ | $0.2000$ |
| $4$ | $0.2493$ | $0.2500$ | $0.1240$ | $0.1250$ |
| $5$ | $0.2010$ | $0.2000$ | $0.0858$ | $0.0857$ |

Tutti e sei i valori differiscono dai numeri esatti per meno di $2$ errori standard. Gli elementi di $Q^{\mathsf{T}}Q - I$ sono in valore assoluto al più $10^{-12}$, e circa la metà dei determinanti è $1$.
:::

::: check chk:lhaa-computing
1. Per quali $n$ l'@alg:lhaa-subgroup con $\varepsilon = 1$ dà una matrice di determinante $1$ con probabilità $1$?
2. Quanti numeri normali usa l'@alg:lhaa-subgroup, e quanti ne usa la @prop:lhaa-qr?
3. Modifica il passo 1 dell'@alg:lhaa-random-rotation: scegli $x$ uniformemente nel cubo $[-1, 1]^4$. Quali punti devi scartare per ottenere la legge corretta?
:::
