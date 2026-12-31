---
title: Formule per la derivata di Lie
source: content/G4-manifolds/07-tensors-lie-derivative/06-tlie-formulas.md
source_hash: "38a8dab9"
translator: agent
reviewed_by: ""
---

La definizione di derivata di Lie richiede il flusso, e i flussi sono difficili da calcolare. Questa sezione dà regole che calcolano $\mathcal{L}_X$ a partire dal solo campo $X$, con derivate e parentesi. Si conclude con la proprietà che rende la derivata di Lie utile: un campo tensoriale non cambia lungo il flusso esattamente quando la sua derivata di Lie è $0$.

## La regola del prodotto

::: proposition prop:tlie-product-rule (La regola del prodotto) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Sia $X$ un campo vettoriale liscio su $M$, sia $f$ una funzione liscia e siano $A$ e $B$ campi tensoriali covarianti lisci, con $A$ di ordine $k$.

1. $\mathcal{L}_X(fA) = (Xf) \, A + f \, \mathcal{L}_X A$.
2. $\mathcal{L}_X(A \otimes B) = (\mathcal{L}_X A) \otimes B + A \otimes (\mathcal{L}_X B)$.
3. Per campi vettoriali lisci $Y_1, \dots, Y_k$,
$$ X\big( A(Y_1, \dots, Y_k) \big) = (\mathcal{L}_X A)(Y_1, \dots, Y_k) + \sum_{i=1}^k A(Y_1, \dots, [X, Y_i], \dots, Y_k) . $$ {#eq:tlie-lie-formula}
:::

::: proof
Fissa $p$. Tutti i pullback seguenti sono valutati in $p$, per $t$ piccolo, e sono lisci in $t$. La derivata di un prodotto bilineare o multilineare segue la regola del prodotto dell'analisi, in ogni spazio di dimensione finita.

1. $(\theta_t^*(fA))_p = f(\theta_t(p)) \, (\theta_t^*A)_p$. La derivata in $t = 0$ è $(Xf)(p) A_p + f(p) (\mathcal{L}_X A)_p$, per l'@eq:tlie-lie-function.
2. $(\theta_t^*(A \otimes B))_p = (\theta_t^*A)_p \otimes (\theta_t^*B)_p$, per l'@eq:tlie-pullback-tensor, e $\otimes$ è bilineare.
3. Poni $q = \theta_t(p)$. Per la definizione di $\theta_t^*Y_i$, $d(\theta_t)_p \, (\theta_t^*Y_i)_p = Y_{i, q}$. Quindi
$$ A(Y_1, \dots, Y_k)(\theta_t(p)) = A_q\big( d(\theta_t)_p (\theta_t^*Y_1)_p, \dots \big) = (\theta_t^*A)_p\big( (\theta_t^*Y_1)_p, \dots, (\theta_t^*Y_k)_p \big) . $$
Il primo membro ha derivata $X_p(A(Y_1, \dots, Y_k))$ in $t = 0$. Il secondo membro è multilineare in $k + 1$ argomenti che dipendono da $t$. La sua derivata è $(\mathcal{L}_X A)_p(Y_1, \dots, Y_k) + \sum_i A_p(\dots, (\mathcal{L}_X Y_i)_p, \dots)$. Per il @thm:tlie-lie-bracket, $\mathcal{L}_X Y_i = [X, Y_i]$.
:::

Leggendo da destra a sinistra, @eq:tlie-lie-formula calcola $\mathcal{L}_X A$ usando solo parentesi:
$$ (\mathcal{L}_X A)(Y_1, \dots, Y_k) = X\big( A(Y_1, \dots, Y_k) \big) - \sum_{i=1}^k A(Y_1, \dots, [X, Y_i], \dots, Y_k) . $$
Ogni vettore in $p$ è il valore di un campo vettoriale liscio, per una funzione a gobba come nella @sec:tlie-tensor-bundles. Quindi questa formula determina $(\mathcal{L}_X A)_p$, e molti libri la prendono come definizione. Per un campo di covettori si legge $(\mathcal{L}_X \omega)(Y) = X(\omega(Y)) - \omega([X, Y])$.

::: proposition prop:tlie-lie-d (La derivata di Lie commuta con d) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Per una funzione liscia $f$ e un campo vettoriale liscio $X$, $\mathcal{L}_X(df) = d(\mathcal{L}_X f) = d(Xf)$. In particolare, in una carta, $\mathcal{L}_X(dx^i) = dX^i$.
:::

::: proof
Per ogni campo liscio $Y$, l'@eq:tlie-lie-formula dà
$$ (\mathcal{L}_X df)(Y) = X(df(Y)) - df([X, Y]) = X(Yf) - \big( X(Yf) - Y(Xf) \big) = Y(Xf) = d(Xf)(Y) . $$
Quindi $\mathcal{L}_X df$ e $d(Xf)$ coincidono su ogni campo, e quindi su ogni vettore. Per $f = x^i$ sulla carta, $Xx^i = X^i$.
:::

Esiste una seconda dimostrazione. Per l'@eq:tlie-pullback-rules, $\theta_t^*(df) = d(f \circ \theta_t)$, e la derivata in $t$ in $0$ commuta con le derivate nella carta.

La regola del prodotto e la @prop:tlie-lie-d danno di nuovo la formula @eq:tlie-lie-2-tensor, ora senza sviluppo del flusso. Scrivi $A = \sum_{i, j} A_{ij} \, dx^i \otimes dx^j$. Per le parti 1 e 2,
$$ \mathcal{L}_X A = \sum_{i, j} \Big( (XA_{ij}) \, dx^i \otimes dx^j + A_{ij} \, dX^i \otimes dx^j + A_{ij} \, dx^i \otimes dX^j \Big) . $$
Poni $dX^i = \sum_k (\partial X^i/\partial x^k) \, dx^k$ e raccogli il coefficiente di $dx^k \otimes dx^l$. Il risultato è $XA_{kl} + \sum_i A_{il} \, \partial_k X^i + \sum_j A_{kj} \, \partial_l X^j$, cioè l'@eq:tlie-lie-2-tensor.

## Calcolare la derivata di Lie di una metrica

La formula e il flusso forniscono due modi per calcolare $\mathcal{L}_X g$, e un programma può confrontarli.

::: algorithm alg:tlie-lie-derivative (La derivata di Lie di una metrica)
In ingresso: le componenti $g_{ij}$ di una metrica e un campo $X$ in una carta, come funzioni di $\mathbf{x}$. Inoltre un punto $\mathbf{x}$, un passo $h$ per le differenze e un tempo $t$ con un numero $m$ di passi per il flusso.

1. Formula. Calcola $\partial_k g_{ij}(\mathbf{x})$ e $\partial_i X^k(\mathbf{x})$ con differenze centrali di passo $h$ e sostituiscile nell'@eq:tlie-lie-2-tensor.
2. Flusso. Per $s = t$ e $s = -t$: calcola $\theta_s(\mathbf{x})$ e $\theta_s(\mathbf{x} \pm h\mathbf{e}_i)$ con l'@alg:vff-flow usando $m$ passi; forma la matrice $J$ con colonne $(\theta_s(\mathbf{x} + h\mathbf{e}_i) - \theta_s(\mathbf{x} - h\mathbf{e}_i))/(2h)$; poni $P_s = J^{\mathsf T} G(\theta_s(\mathbf{x})) J$. Restituisci $(P_t - P_{-t})/(2t)$.

In uscita: due approssimazioni della matrice di $(\mathcal{L}_X g)(\mathbf{x})$. La prima ha errore $O(h^2)$, la seconda ha errore $O(t^2 + h^2/t)$, con l'errore del flusso.
:::

```go file=examples/G4/metric/metric.go region=lie
// partial returns the derivative of the function f along the i-th coordinate at x, by a central difference with the
// step h.
func partial(f func(x []float64) float64, x []float64, i int, h float64) float64 {
    xp := append([]float64(nil), x...)
    xm := append([]float64(nil), x...)
    xp[i] += h
    xm[i] -= h
    return (f(xp) - f(xm)) / (2 * h)
}

// LieFormula returns the matrix of L_X g at x from the formula
// (L_X g)_ij = X^k d_k g_ij + g_kj d_i X^k + g_ik d_j X^k,
// with the derivatives of g and X by central differences with the step h.
func LieFormula(g Metric, X flow.Field, x []float64, h float64) [][]float64 {
    n := len(x)
    G, V := g(x), X(x)
    dX := make([][]float64, n) // dX[k][i] = d_i X^k
    for k := 0; k < n; k++ {
        dX[k] = make([]float64, n)
        for i := 0; i < n; i++ {
            dX[k][i] = partial(func(y []float64) float64 { return X(y)[k] }, x, i, h)
        }
    }
    L := make([][]float64, n)
    for i := 0; i < n; i++ {
        L[i] = make([]float64, n)
        for j := 0; j < n; j++ {
            s := 0.0
            for k := 0; k < n; k++ {
                s += V[k] * partial(func(y []float64) float64 { return g(y)[i][j] }, x, k, h)
                s += G[k][j]*dX[k][i] + G[i][k]*dX[k][j]
            }
            L[i][j] = s
        }
    }
    return L
}

// Pullback returns the matrix of (theta_t^* g)_x = J^T g(theta_t(x)) J, where theta_t is the flow of X computed by
// flow.Flow with m steps and J is its Jacobian matrix at x by central differences with the step h.
func Pullback(g Metric, X flow.Field, x []float64, t, h float64, m int) [][]float64 {
    n := len(x)
    J := make([][]float64, n) // J[k][i] = d_i theta^k
    for k := range J {
        J[k] = make([]float64, n)
    }
    for i := 0; i < n; i++ {
        xp := append([]float64(nil), x...)
        xm := append([]float64(nil), x...)
        xp[i] += h
        xm[i] -= h
        p, q := flow.Flow(X, xp, t, m), flow.Flow(X, xm, t, m)
        for k := 0; k < n; k++ {
            J[k][i] = (p[k] - q[k]) / (2 * h)
        }
    }
    G := g(flow.Flow(X, x, t, m))
    P := make([][]float64, n)
    for i := 0; i < n; i++ {
        P[i] = make([]float64, n)
        for j := 0; j < n; j++ {
            s := 0.0
            for k := 0; k < n; k++ {
                for l := 0; l < n; l++ {
                    s += J[k][i] * G[k][l] * J[l][j]
                }
            }
            P[i][j] = s
        }
    }
    return P
}

// LieFlow returns the matrix of L_X g at x from the flow: the central difference
// (theta_t^* g - theta_{-t}^* g) / (2t), which differs from L_X g by O(t^2).
func LieFlow(g Metric, X flow.Field, x []float64, t, h float64, m int) [][]float64 {
    P, Q := Pullback(g, X, x, t, h, m), Pullback(g, X, x, -t, h, m)
    L := make([][]float64, len(x))
    for i := range L {
        L[i] = make([]float64, len(x))
        for j := range L {
            L[i][j] = (P[i][j] - Q[i][j]) / (2 * t)
        }
    }
    return L
}
```

Il pacchetto `examples/G4/flow` del Capitolo 5 fornisce il flusso. I test verificano i campi di rotazione $L_x$, $L_y$ e $L_z$ di $S^2$ nella carta stereografica, che sono $uv \, \partial_u + \frac{1}{2}(1 - u^2 + v^2) \, \partial_v$, $\frac{1}{2}(v^2 - u^2 - 1) \, \partial_u - uv \, \partial_v$ e $-v \, \partial_u + u \, \partial_v$. Su una griglia di $[-2, 2]^2$ l'elemento massimo di $\mathcal{L}_X g$ è circa $3 \times 10^{-10}$ con la formula e $2 \times 10^{-8}$ con il flusso, per $X = L_x$. Per il campo di dilatazione tutti e due danno il valore $8(1 - u^2 - v^2)/D^3$ della @sec:tlie-lie-derivative, entro questi errori. Sul toro di rotazione, $\partial_u$ dà $0$ e $\partial_v$ dà $\mathcal{L}_{\partial_v} g = -2b\sin v \, (a + b\cos v) \, du^2$. Un test mostra anche l'ordine del metodo del flusso: per $t = 0.1$, $0.05$ e $0.025$ gli errori sono circa $0.13$, $0.034$ e $0.0085$, quindi diminuiscono del fattore $4$.

## Campi tensoriali invarianti

La derivata di Lie è la derivata di $\theta_t^*A$ in $t = 0$. La legge di gruppo del flusso dà la derivata a ogni istante.

::: lemma lem:tlie-flow-derivative (La derivata lungo il flusso) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Sia $A$ un campo tensoriale covariante liscio e $X$ un campo vettoriale liscio con flusso $\theta \colon \mathcal{D} \to M$. Per $(t, p) \in \mathcal{D}$,
$$ \frac{d}{dt} (\theta_t^* A)_p = \big( \theta_t^* (\mathcal{L}_X A) \big)_p . $$ {#eq:tlie-flow-derivative}
:::

::: proof
Sia $q = \theta_t(p)$. Per $s$ piccolo, $\theta_{t + s} = \theta_s \circ \theta_t$ vicino a $p$ per la legge di gruppo, quindi $\theta_{t + s}^* = \theta_t^* \theta_s^*$, e
$$ (\theta_{t + s}^* A)_p(v_1, \dots, v_k) = (\theta_s^* A)_q\big( d(\theta_t)_p v_1, \dots, d(\theta_t)_p v_k \big) . $$
L'applicazione $B \mapsto B(d(\theta_t)_p \, \cdot, \dots)$ da $T^k(T_q^*M)$ a $T^k(T_p^*M)$ è lineare e non dipende da $s$. Quindi la derivata in $s$ in $0$ è $(\mathcal{L}_X A)_q(d(\theta_t)_p v_1, \dots) = (\theta_t^*(\mathcal{L}_X A))_p(v_1, \dots, v_k)$.
:::

Un campo tensoriale $A$ è invariante per il flusso di $X$ quando $\theta_t^* A = A$ sul dominio di $\theta_t$, per ogni $t$.

::: theorem thm:tlie-invariance (Campi tensoriali invarianti) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Sia $X$ un campo vettoriale liscio e $A$ un campo tensoriale covariante liscio su $M$. Allora $A$ è invariante per il flusso di $X$ se e solo se $\mathcal{L}_X A = 0$.
:::

::: proof
Se $\theta_t^*A = A$ per ogni $t$, la derivata in $t = 0$ è $0$. Viceversa, supponi $\mathcal{L}_X A = 0$ e fissa $p$. Gli istanti $t$ con $(t, p) \in \mathcal{D}$ formano un intervallo aperto $J$ che contiene $0$. Per l'@eq:tlie-flow-derivative, la curva $t \mapsto (\theta_t^* A)_p$ nello spazio vettoriale $T^k(T_p^*M)$ ha derivata $0$ su $J$. Quindi è costante, e $(\theta_t^* A)_p = (\theta_0^* A)_p = A_p$.
:::

La stessa dimostrazione funziona per i campi vettoriali, con $\mathcal{L}_X Y = [X, Y]$. Un campo $Y$ è invariante per il flusso di $X$ esattamente quando $[X, Y] = 0$, cioè il @thm:vff-commuting-flows in un'altra forma. Per una funzione, il teorema dice che $f$ è costante lungo le curve integrali di $X$ esattamente quando $Xf = 0$. Per una metrica $g$, dice che il flusso è composto di isometrie esattamente quando $\mathcal{L}_X g = 0$. Questi campi sono l'argomento della prossima sezione.

::: check chk:tlie-formulas
1. Usa la regola del prodotto per calcolare $\mathcal{L}_X(x \, dy)$ per il campo di rotazione $X = -y \, \partial_x + x \, \partial_y$ su $\mathbb{R}^2$.
2. Supponi $Xf = 0$. Dimostra che $\mathcal{L}_X(df) = 0$. Vale il viceversa?
3. Usa l'@eq:tlie-lie-2-tensor per calcolare $\mathcal{L}_X(dx^2 + dy^2)$ per $X = x \, \partial_x$ su $\mathbb{R}^2$. Il flusso di $X$ è composto di isometrie?
:::
