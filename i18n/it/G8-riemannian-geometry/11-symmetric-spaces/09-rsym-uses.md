---
title: Usi e calcolo
source: content/G8-riemannian-geometry/11-symmetric-spaces/09-rsym-uses.md
source_hash: "588b5a2e"
translator: agent
reviewed_by: ""
---

Lo spazio $\mathcal{P}_n^1$ è una varietà di Hadamard su cui agisce $\mathrm{SL}(n, \mathbb{R})$. Quindi i fatti sulle varietà di Hadamard danno fatti sulle matrici.

## Sottogruppi compatti massimali

::: corollary cor:rsym-maximal-compact (Gruppi compatti di matrici)
Sia $n \ge 2$ e sia $C \subseteq \mathrm{SL}(n, \mathbb{R})$ un sottogruppo compatto. Esiste un $h \in \mathrm{SL}(n, \mathbb{R})$ tale che $h^{-1}Ch \subseteq \mathrm{SO}(n)$. Nessun sottogruppo compatto di $\mathrm{SL}(n, \mathbb{R})$ contiene propriamente $\mathrm{SO}(n)$.
:::

::: proof
Il gruppo $C$ agisce su $\mathcal{P}_n^1$ con le isometrie $A \mapsto gAg^{\mathsf{T}}$. Per il @thm:chad-cartan-fixed-point esiste un $P \in \mathcal{P}_n^1$ tale che $gPg^{\mathsf{T}} = P$ per ogni $g \in C$. Sia $h = P^{1/2}$, quindi $\det h = 1$. Con $k = h^{-1}gh$ ottieni $kk^{\mathsf{T}} = h^{-1}gPg^{\mathsf{T}}h^{-1} = 1$.

Ora supponi che $\mathrm{SO}(n) \subseteq C$. Allora $kPk^{-1} = P$ per ogni $k \in \mathrm{SO}(n)$. Quindi ogni autospazio di $P$ è invariante per tutte le rotazioni, e $P$ è un multiplo di $1$. Poiché $\det P = 1$, vale $P = 1$. Quindi $gg^{\mathsf{T}} = 1$ per ogni $g \in C$.
:::

La prima parte segue anche dalla media di un prodotto scalare su $C$. La dimostrazione geometrica funziona in ogni spazio simmetrico di tipo non compatto.

## Il centro di massa

La media di numeri è il punto che rende minima la somma dei quadrati delle distanze. Questo ha senso in ogni spazio metrico.

::: definition def:rsym-mean (Centro di massa)
Sia $H$ una varietà di Hadamard, $a_1, \dots, a_m \in H$, e siano $w_i > 0$ con $\sum w_i = 1$. Il **centro di massa riemanniano** dei punti $a_i$ con pesi $w_i$ è il punto che rende minima $f(x) = \frac{1}{2} \sum_i w_i \, d(x, a_i)^2$.
:::

::: proposition prop:rsym-mean (Esistenza ed errore)
1. La funzione $f$ ha esattamente un punto minimo $c$. È l'unico zero di $\operatorname{grad} f(x) = -\sum_i w_i \exp_x^{-1}(a_i)$.
2. $d(x, c) \le |\operatorname{grad} f(x)|$ per ogni $x \in H$.
3. Per ogni isometria $\varphi$ di $H$, il centro di massa dei punti $\varphi(a_i)$ è $\varphi(c)$.
:::

::: proof
Per la @prop:chad-convex la funzione $f$ è liscia e $\operatorname{Hess} f \ge g$. La formula del gradiente è la variazione prima del @thm:rgeo-first-variation. Poiché $f(x) \to \infty$ per $d(x, a_1) \to \infty$ e le palle chiuse sono compatte, esiste un punto minimo $c$ e $\operatorname{grad} f(c) = 0$. Sia $c$ uno zero del gradiente e sia $x \ne c$. Sia $\gamma \colon [0, 1] \to H$ la geodetica da $c$ a $x$, di lunghezza $L$. Allora $h = f \circ \gamma$ soddisfa $h'' \ge L^2$ e $h'(0) = 0$, quindi
$$ L^2 \le h'(1) = \langle \operatorname{grad} f(x), \gamma'(1) \rangle \le |\operatorname{grad} f(x)| \, L . $$
Questo dimostra la parte 2 e mostra che non esiste un secondo zero. La parte 3 vale perché $\varphi$ conserva $d$.
:::

Questo punto in generale non è il centro della palla minima della Sezione 8.5: per $0, \frac{1}{4}, 1$ in $\mathbb{R}$ i punti sono $\frac{5}{12}$ e $\frac{1}{2}$.

In $\mathcal{P}_n$ scrivi un vettore tangente $V$ in $X$ come $S = X^{-1/2}VX^{-1/2}$. Allora $|V|_X^2 = \operatorname{tr} S^2$, e per il @thm:rsym-spd $\exp_X^{-1}(A)$ diventa $\log(X^{-1/2}AX^{-1/2})$. Quindi il centro di massa $X$ di $A_1, \dots, A_m$ è la soluzione di
$$ \sum_{i=1}^m w_i \log \big( X^{-1/2} A_i X^{-1/2} \big) = 0 . $$ {#eq:rsym-karcher}
La traccia dà $\log\det X = \sum w_i \log\det A_i$. Per la media aritmetica il determinante può essere molto più grande.

::: example ex:rsym-means (Medie con una formula)
Per due matrici con pesi uguali il centro di massa è il punto medio $\gamma(\frac{1}{2})$ della geodetica. Per $1$ e $\operatorname{diag}(4, 9)$ è $\operatorname{diag}(2, 3)$, mentre la media aritmetica è $\operatorname{diag}(2.5, 5)$. Se tutte le $A_i$ commutano, $X = \exp(\sum w_i \log A_i)$ risolve l'@eq:rsym-karcher. È la media geometrica degli autovalori in una base di autovettori comune.
:::

## Calcolo

::: algorithm alg:rsym-spd (Distanza e geodetica)
In ingresso: $A, B \in \mathcal{P}_n$ e $t \in \mathbb{R}$.

1. Calcola $A^{\pm 1/2}$ dagli autovalori e da una base ortogonale di autovettori di $A$.
2. Allo stesso modo calcola $S = \log(A^{-1/2}BA^{-1/2})$.
3. Restituisci $d(A, B) = (\operatorname{tr} S^2)^{1/2}$ e $\gamma(t) = A^{1/2}e^{tS}A^{1/2}$.
:::

```go file=examples/G8/symmetric/symmetric.go region=spd
// Fn returns f(A) for a symmetric matrix A: it applies f to the eigenvalues.
func Fn(A Mat, f func(float64) float64) Mat {
    x, U := Eigen(A)
    for i := range x {
        x[i] = f(x[i])
    }
    return Mul(U, Diag(x...), U.T())
}

func invRoot(x float64) float64 { return 1 / math.Sqrt(x) }

// Log returns S = log(A^(-1/2) B A^(-1/2)), the velocity at A of the geodesic [0, 1] from A to B.
func Log(A, B Mat) Mat {
    r := Fn(A, invRoot)
    return Fn(Mul(r, B, r), math.Log)
}

// Exp returns the end A^(1/2) exp(S) A^(1/2) of the geodesic [0, 1] from A with the velocity S.
func Exp(A, S Mat) Mat {
    r := Fn(A, math.Sqrt)
    return Mul(r, Fn(S, math.Exp), r)
}

// Dist returns the distance from A to B.
func Dist(A, B Mat) float64 { return Norm(Log(A, B)) }

// Geodesic returns the point at the time t of the geodesic from A at the time 0 to B at the time 1.
func Geodesic(A, B Mat, t float64) Mat {
    return Exp(A, Fn(Log(A, B), func(x float64) float64 { return t * x }))
}
```

::: algorithm alg:rsym-mean (Centro di massa)
In ingresso: $A_1, \dots, A_m \in \mathcal{P}_n$, pesi $w_i$, un punto iniziale $X$, un errore $\varepsilon > 0$ e un numero massimo di passi.

1. Calcola $S = \sum w_i \log(X^{-1/2}A_iX^{-1/2})$ e $r = (\operatorname{tr} S^2)^{1/2}$.
2. Se $r \le \varepsilon$ oppure il numero di passi è raggiunto, restituisci $X$ e $r$.
3. Sostituisci $X$ con $X^{1/2}e^SX^{1/2}$ e torna al punto 1.
:::

```go file=examples/G8/symmetric/symmetric.go region=mean
// Pull returns the sum of w_i Log(X, A_i). This is minus the gradient at X of the function whose least point is the mean.
func Pull(X Mat, A []Mat, w []float64) Mat {
    S := Zero(len(X))
    for i := range A {
        S = Add(S, w[i], Log(X, A[i]))
    }
    return S
}

// Mean goes from X in the direction Pull, until this vector has length at most eps, or for at most limit steps. It returns
// the last point, the length there, which bounds the distance to the mean, and the number of steps.
func Mean(X Mat, A []Mat, w []float64, eps float64, limit int) (Mat, float64, int) {
    for n := 0; ; n++ {
        S := Pull(X, A, w)
        if r := Norm(S); r <= eps || n == limit {
            return X, r, n
        }
        X = Exp(X, S)
    }
}
```

Per la @prop:rsym-mean il valore $r$ restituito è un limite dimostrato per la distanza dal centro di massa, qualunque cosa abbiano fatto i passi. Non dimostriamo che $r$ tenda a $0$. Per le matrici della @fig:rsym-mean il programma richiede $13$ passi per $\varepsilon = 10^{-10}$, partendo da $A_1$. L'@exr:rsym-newton usa l'hessiana di $f$ e richiede meno passi.

::: figure fig:rsym-mean {fig=g8-rsym-mean width=0.95}
Cinque matrici definite positive come ellissi (chiare), con lo stesso centro, e le loro medie con pesi uguali. (a) Il centro di massa. La sua ellisse ha area $0.884\pi$, la media geometrica delle cinque aree. (b) La media aritmetica, con area $1.327\pi$.
:::

::: check chk:rsym-uses
1. $\mathrm{O}(n)$ è un sottogruppo compatto massimale di $\mathrm{GL}(n, \mathbb{R})$?
2. La parte 1 della @prop:rsym-mean vale su $S^1$ per due punti antipodali?
3. Trova il centro di massa di $1$, $1$ e $\operatorname{diag}(8, 27)$ con pesi uguali.
:::
