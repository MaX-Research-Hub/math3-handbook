---
title: Calcolo
source: content/G12-lie-groups/03-closed-subgroups/09-gsub-computing.md
source_hash: "40fdaec2"
translator: agent
reviewed_by: ""
---

Questa sezione calcola la dimensione di un'orbita e i due fattori della decomposizione polare.

## La dimensione di un'orbita

Supponi che $G$ agisca linearmente su $\mathbb{R}^n$, e che gli elementi di una base di $\mathfrak{g}$ agiscano con le matrici $X_1, \dots, X_d$ di tipo $n \times n$. Per la parte 1 della @prop:gsub-orbit la dimensione dell'orbita di $v$ è la dimensione dello spazio generato da $X_1v, \dots, X_dv$. Quindi è il rango di una matrice.

::: algorithm alg:gsub-orbit-dimension (Dimensione di un'orbita)
In ingresso: matrici razionali $X_1, \dots, X_d$ di tipo $n \times n$, l'azione di una base di $\mathfrak{g}$, e $v \in \mathbb{Q}^n$.
In uscita: $\dim Gv$.

1. Calcola i vettori $X_1v, \dots, X_dv$.
2. Scrivili come righe di una matrice $d \times n$ e trova il suo rango con la riduzione a scalini su $\mathbb{Q}$.
3. Restituisci il rango.
:::

Il pacchetto del Capitolo 1 contiene la riduzione a scalini. Il rango è $n$ meno la dimensione del nucleo.

```go file=examples/G12/subgroups/orbit.go region=orbit
func OrbitDimension(xs []Matrix, v []*big.Rat) int {
    rows := liealgebra.New(len(xs), len(v))
    for i, x := range xs {
        for r := range v {
            for c := range v {
                p := new(big.Rat).Mul(x[r][c], v[c])
                rows[i][r].Add(rows[i][r], p)
            }
        }
    }
    return len(v) - len(liealgebra.NullSpace(rows, len(v)))
}
```

::: example ex:gsub-binary-cubics (Forme cubiche binarie)
$SL(2, \mathbb{R})$ agisce sullo spazio delle forme $ax^3 + bx^2y + cxy^2 + dy^3$, di dimensione $4$, con cambiamenti lineari delle variabili. A meno di segno l'algebra di Lie agisce con $y\partial_x$, $x\partial_y$ e $x\partial_x - y\partial_y$. Per $f = x^3$ si ottengono $3x^2y$, $0$ e $3x^3$, quindi l'orbita ha dimensione $2$. Per $x^2y$ si ottengono $2xy^2$, $x^3$ e $x^2y$, e la dimensione è $3$. Per $x^3 + y^3$ è ancora $3$. Nessuna orbita ha dimensione $4$, perché $\dim SL(2, \mathbb{R}) = 3$.
:::

## Il fattore polare

A2 calcola il fattore unitario di una matrice invertibile $A$ con l'iterazione di Newton
$$ X_0 = A , \qquad X_{k+1} = \tfrac12\big( X_k + (X_k^*)^{-1} \big) , $$ {#eq:gsub-newton}
e spiega perché converge (@alg:spec-polar-newton). Qui troviamo l'errore esatto e un criterio di arresto. Siano $s_1, \dots, s_n > 0$ i [[singular-value|valori singolari]] di $A$. Per una matrice $M$ indichiamo con $\lVert M \rVert$ la norma operatore.

::: proposition prop:gsub-newton (L'errore dell'iterazione di Newton) {lean="none: the statement uses the polar decomposition of a matrix, which Mathlib does not have"}
Sia $A$ una matrice complessa invertibile $n \times n$ con $A = UP$, dove $U$ è unitaria e $P$ è definita positiva. Allora tutte le $X_k$ dell'@eq:gsub-newton sono invertibili e $X_k \to U$. Con $\tau = \max_i |s_i - 1|/(s_i + 1) < 1$,
$$ \lVert X_k - U \rVert = \frac{2\tau^{2^k}}{1 - \tau^{2^k}} \quad (k \ge 1) , \qquad \lVert X_{k+1} - U \rVert \le \lVert X_{k+1} - X_k \rVert^2 \quad (k \ge 0) . $$ {#eq:gsub-newton-error}
:::

::: proof
Scrivi $P = V\operatorname{diag}(s_1, \dots, s_n)V^{-1}$ con $V$ unitaria. Se $X_k = UV\operatorname{diag}(s_i^{(k)})V^{-1}$ con $s_i^{(k)} > 0$, allora $(X_k^*)^{-1} = UV\operatorname{diag}(1/s_i^{(k)})V^{-1}$. Quindi $X_{k+1}$ ha la stessa forma con
$$ s_i^{(k+1)} = \frac12\Big( s_i^{(k)} + \frac{1}{s_i^{(k)}} \Big) > 0 . $$
Quindi tutte le $X_k$ sono invertibili. Poni $t_i^{(k)} = (s_i^{(k)} - 1)/(s_i^{(k)} + 1)$. Allora $|t_i^{(k)}| < 1$ e la formula per $s_i^{(k+1)}$ dà $t_i^{(k+1)} = (t_i^{(k)})^2$. Quindi $t_i^{(k)} = (t_i^{(0)})^{2^k} \to 0$. Poiché $U$ e $V$ sono unitarie, $\lVert X_k - U \rVert = \max_i |s_i^{(k)} - 1|$, e $s - 1 = 2t/(1 - t)$. Per $k \ge 1$ tutti i $t_i^{(k)}$ sono almeno $0$. La funzione $2t/(1 - t)$ è crescente su $[0, 1)$, e questo dà la prima formula.

Per la seconda, sia $s > 0$ uno dei $s_i^{(k)}$ e $s' = \frac12(s + 1/s)$. Allora $s' - 1 = (s - 1)^2/(2s)$ e $s - s' = (s - 1)(s + 1)/(2s)$. Quindi
$$ s' - 1 = (s - s')^2 \, \frac{2s}{(s + 1)^2} \le \tfrac12(s - s')^2 , $$
perché $4s \le (s + 1)^2$. Prendi il massimo su $i$.
:::

Il numero di cifre esatte raddoppia a ogni passo, quando $\tau^{2^k}$ diventa piccolo. Se un passo cambia la matrice di $10^{-8}$, in aritmetica esatta il nuovo errore è minore di $10^{-16}$. Se $A$ non è invertibile, $X_1$ non esiste. Il programma restituisce un errore se incontra un pivot $0$, ma l'arrotondamento può nascondere una matrice singolare.

::: algorithm alg:gsub-polar (Decomposizione polare in un gruppo)
In ingresso: un elemento $A$ di un gruppo $G$ come nel @thm:gsub-polar, e una tolleranza $\delta > 0$.
In uscita: approssimazioni di $k \in K$ e $P = e^X$ con $A = ke^X$.

1. Poni $Y = A$.
2. Calcola $Y' = \frac12(Y + (Y^*)^{-1})$ e sia $c$ la norma di Frobenius di $Y' - Y$. Poni $Y = Y'$.
3. Se $c > \delta$, ripeti il passo 2.
4. Restituisci $k = Y$ e $P = k^*A$.
:::

La norma di Frobenius è almeno la norma operatore, quindi il criterio è prudente. La matrice $X$ è il logaritmo di $P$, ricavato dagli autovalori di $P$. Per il @thm:gsub-polar il limite $k$ sta in $K$. Le iterate $X_1, X_2, \dots$ non stanno per forza in $G$.

```go file=examples/G12/subgroups/polar.go region=polar
func Polar(a Mat, tol float64) (Mat, int, error) {
    x := a
    for k := 1; k <= 100; k++ {
        y, err := step(x)
        if err != nil {
            return nil, k, err
        }
        if y.Dist(x) <= tol {
            return y, k, nil
        }
        x = y
    }
    return nil, 100, ErrSlow
}

func step(x Mat) (Mat, error) {
    inv, err := x.Inverse()
    if err != nil {
        return nil, err
    }
    y := inv.Star()
    for i := range y {
        for j := range y {
            y[i][j] = (x[i][j] + y[i][j]) / 2
        }
    }
    return y, nil
}
```

::: example ex:gsub-polar-shear (Cinque passi)
Sia $A = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}$. La matrice $\begin{pmatrix} 3 & 1 \\ -1 & 3 \end{pmatrix}/\sqrt{10}$ è una rotazione $k$, e $P = k^{\mathsf{T}}A = \begin{pmatrix} 6 & 2 \\ 2 & 4 \end{pmatrix}/\sqrt{10}$ è definita positiva. Quindi questi sono i due fattori, e
$$ k \approx \begin{pmatrix} 0.9487 & 0.3162 \\ -0.3162 & 0.9487 \end{pmatrix} . $$
I valori singolari sono $(\sqrt{10} \pm \sqrt 2)/2$, cioè $2.2882$ e $0.8740$. Quindi $\tau = 0.39177$ e l'@eq:gsub-newton-error dà gli errori

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $\lVert X_k - U \rVert$ | $0.3626$ | $0.0483$ | $1.11 \cdot 10^{-3}$ | $6.16 \cdot 10^{-7}$ | $1.90 \cdot 10^{-13}$ |

Cinque passi danno il fattore con un errore inferiore a $10^{-12}$.
:::

I test confrontano il programma con la decomposizione in valori singolari per 1000 matrici reali e complesse casuali di dimensione da $1$ a $6$, con $s_{\max} \le 100 \, s_{\min}$. I due fattori unitari coincidono a $10^{-12}$.

::: check chk:gsub-computing
1. Trova $\dim Gv$ per $G = SO(3)$ che agisce su $\mathbb{R}^3$ e $v \ne 0$ a partire dai vettori $X_iv$.
2. Che cosa fa l'iterazione se $A$ è unitaria?
3. Sia $A = aI$ con $a > 0$. Trova $X_1$ e verifica la prima formula dell'@eq:gsub-newton-error per $k = 1$.
:::
