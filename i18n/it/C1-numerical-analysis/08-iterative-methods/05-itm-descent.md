---
title: Minimizzazione e discesa più ripida
source: content/C1-numerical-analysis/08-iterative-methods/05-itm-descent.md
source_hash: "93b0a058"
translator: agent
reviewed_by: ""
---

Per una matrice simmetrica definita positiva esiste una superficie il cui punto più basso è la soluzione di $Ax = b$. Possiamo risolvere il sistema scendendo lungo la superficie, usando solo prodotti con $A$. Questa visione porta al gradiente coniugato; la sua forma più semplice è la discesa più ripida.

## La forma quadratica

Sia $A$ simmetrica definita positiva, $x^{*} = A^{-1} b$, e
$$ f(x) = \frac{1}{2} x^{\mathsf T} A x - b^{\mathsf T} x . $$ {#eq:itm-quadratic}
La [norma $A$]{.idx}, o norma dell'energia, è $\lVert v \rVert_A = (v^{\mathsf T} A v)^{1/2}$. È una norma perché $A$ è definita positiva.

::: proposition prop:itm-quadratic (La forma quadratica di un sistema definito positivo)
Per ogni $y$,
$$ f(y) - f(x^{*}) = \frac{1}{2} \lVert y - x^{*} \rVert_A^{2} , \qquad \nabla f(y) = A y - b = -r(y) , $$
dove $r(y) = b - Ay$ è il residuo. Quindi $x^{*}$ è l'unico minimo di $f$, e rendere $f$ più piccola significa rendere più piccola la norma $A$ dell'errore.
:::

::: proof
Poni $y = x^{*} + e$ e usa $A x^{*} = b$ e $A^{\mathsf T} = A$:
$$ f(x^{*} + e) = \tfrac{1}{2} x^{*\mathsf T} A x^{*} + e^{\mathsf T} A x^{*} + \tfrac{1}{2} e^{\mathsf T} A e - b^{\mathsf T} x^{*} - b^{\mathsf T} e = f(x^{*}) + \tfrac{1}{2} e^{\mathsf T} A e . $$
Il gradiente di $\frac{1}{2} x^{\mathsf T} A x$ è $Ax$ per $A$ simmetrica, e il gradiente di $b^{\mathsf T} x$ è $b$.
:::

::: lean prop:itm-quadratic
:::

Gli insiemi di livello di $f$ sono ellissoidi attorno a $x^{*}$, con assi lungo gli autovettori di $A$. L'asse relativo all'autovalore $\lambda$ ha una lunghezza proporzionale a $\lambda^{-1/2}$. Quindi il rapporto tra l'asse più lungo e quello più corto è $\sqrt{\kappa}$, dove $\kappa = \lambda_n/\lambda_1$ è il numero di condizionamento.

Supponi di trovarti in $x$ con il residuo $r$ e di camminare lungo una direzione $p$. La funzione $\alpha \mapsto f(x + \alpha p)$ è una parabola, $f(x) - \alpha p^{\mathsf T} r + \frac{1}{2} \alpha^{2} p^{\mathsf T} A p$. Il suo minimo, la [ricerca esatta lungo la retta]{.idx}, si trova in
$$ \alpha = \frac{p^{\mathsf T} r}{p^{\mathsf T} A p} , $$ {#eq:itm-line-search}
e il nuovo residuo $r - \alpha A p$ è ortogonale a $p$. La direzione abbassa $f$ esattamente quando $p^{\mathsf T} r \ne 0$.

## Discesa più ripida

La funzione cala più in fretta lungo il gradiente opposto, che è il residuo. Questo è il [[gradient-descent|metodo della discesa più ripida]] dell'analisi in più variabili, con un passo che possiamo calcolare esattamente.

::: definition def:itm-steepest-descent (Discesa più ripida per un sistema lineare)
Sia $A$ simmetrica definita positiva. Il metodo della [discesa più ripida]{.idx} per $Ax = b$ parte da $x_0$ e calcola, per $k = 0, 1, 2, \dots$,
$$ r_k = b - A x_k , \qquad \alpha_k = \frac{r_k^{\mathsf T} r_k}{r_k^{\mathsf T} A r_k} , \qquad x_{k + 1} = x_k + \alpha_k r_k . $$ {#eq:itm-steepest}
:::

::: lean def:itm-steepest-descent
:::

Un prodotto con $A$ per passo è sufficiente, poiché $r_{k + 1} = r_k - \alpha_k A r_k$ riutilizza il prodotto:

```go file=examples/C1/iterative/iterative.go region=steepest
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(r, ar)
    alpha := dot(r, r) / dot(r, ar) // the minimum of the quadratic along r
    for i := range x {
        x[i] += alpha * r[i]
        r[i] -= alpha * ar[i] // the new residual b - Ax
    }
    res = append(res, norm(r)/nb)
}
```

Esempio: per $A = \operatorname{diag}(1, 2)$, $b = (1, 2)$ e $x_0 = 0$, il residuo è $r_0 = (1, 2)$, quindi $r_0^{\mathsf T} r_0 = 5$, $r_0^{\mathsf T} A r_0 = 9$, e $x_1 = \frac{5}{9}(1, 2)$. La risposta è $(1, 1)$, quindi l'errore è passato da $(1, 1)$ a $(\frac{4}{9}, -\frac{1}{9})$.

Un caso contrario: l'iterazione $x_{k + 1} = x_k + \tau r_k$ con un $\tau$ fisso si muove anch'essa lungo il residuo, ma non è la discesa più ripida. È l'iterazione di Richardson, e diverge quando $\tau > 2/\lambda_n$, mentre la discesa più ripida non rende mai $f$ più grande.

## Il tasso

::: theorem thm:itm-descent-rate (Tasso della discesa più ripida) {lean="none: the proof needs the Kantorovich inequality, which Mathlib does not have"}
Sia $A$ simmetrica definita positiva con numero di condizionamento $\kappa$, e $e_k = x^{*} - x_k$. La discesa più ripida soddisfa
$$ \lVert e_{k + 1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A . $$
:::

::: proof
Vale $r_k = A e_k$ e $e_{k + 1} = e_k - \alpha_k r_k$. Sviluppa, con $r = r_k$:
$$ \lVert e_{k + 1} \rVert_A^{2} = e_k^{\mathsf T} A e_k - 2\alpha_k r^{\mathsf T} A e_k + \alpha_k^{2} r^{\mathsf T} A r = \lVert e_k \rVert_A^{2} - \frac{(r^{\mathsf T} r)^{2}}{r^{\mathsf T} A r} . $$
Poiché $\lVert e_k \rVert_A^{2} = e_k^{\mathsf T} A e_k = r^{\mathsf T} A^{-1} r$, si ha
$$ \lVert e_{k + 1} \rVert_A^{2} = \lVert e_k \rVert_A^{2} \left( 1 - \frac{(r^{\mathsf T} r)^{2}}{(r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r)} \right) . $$
La frazione non cambia quando $r$ viene scalato, quindi poni $\lVert r \rVert_2 = 1$. Serve la [disuguaglianza di Kantorovich]{.idx} [@kantorovich1948]
$$ (r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r) \le \frac{(\lambda_1 + \lambda_n)^{2}}{4 \lambda_1 \lambda_n} \qquad \text{per } \lVert r \rVert_2 = 1 . $$
Per ogni autovalore $\lambda$ di $A$, $(\lambda - \lambda_1)(\lambda - \lambda_n) \le 0$, e dividendo per $\lambda$ ottieni $\lambda + \lambda_1 \lambda_n / \lambda \le \lambda_1 + \lambda_n$. Scrivi $r = \sum_i c_i q_i$ in autovettori ortonormali, con $\sum_i c_i^{2} = 1$. Allora
$$ r^{\mathsf T} A r + \lambda_1 \lambda_n \, r^{\mathsf T} A^{-1} r = \sum_i c_i^{2} \Bigl( \lambda_i + \frac{\lambda_1 \lambda_n}{\lambda_i} \Bigr) \le \lambda_1 + \lambda_n . $$
Per la disuguaglianza tra media aritmetica e media geometrica, il primo membro è almeno $2 \bigl( \lambda_1 \lambda_n (r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r) \bigr)^{1/2}$. Eleva al quadrato e dividi per ottenere la disuguaglianza di Kantorovich. Quindi
$$ 1 - \frac{4 \lambda_1 \lambda_n}{(\lambda_1 + \lambda_n)^{2}} = \frac{(\lambda_n - \lambda_1)^{2}}{(\lambda_n + \lambda_1)^{2}} = \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{2} . $$
:::

Il tasso è lo stesso dell'iterazione di Richardson con il passo fisso ottimale (@ex:itm-richardson). La discesa più ripida non richiede $\lambda_1$ e $\lambda_n$, ma non è più veloce: il divario $1 - \rho$ è ancora circa $2/\kappa$. Sul problema modello con $m = 16$ il codice Go richiede 1044 passi di discesa più ripida, circa quanti Jacobi.

Perché così lento? La ricerca esatta lungo la retta rende il nuovo residuo ortogonale a quello vecchio, quindi il cammino piega di un angolo retto a ogni passo. In una valle lunga e stretta la attraversa tante volte e avanza poco nel senso della lunghezza. La @fig:itm-zigzag mostra questo per $\kappa = 8$, con un punto di partenza per cui la disuguaglianza del @thm:itm-descent-rate vale con uguaglianza a ogni passo.

::: figure fig:itm-zigzag {fig=c1-itm-zigzag width=0.8}
Insiemi di livello di $f$ per una matrice $2 \times 2$ con autovalori 1 e 8, ruotata di $30^\circ$. La discesa più ripida (in nero) parte in basso a sinistra e piega di un angolo retto a ogni passo; la norma $A$ dell'errore diminuisce esattamente di $7/9$ per passo. Il gradiente coniugato (in colore) parte dallo stesso punto e raggiunge il centro $x^{*}$ in due passi.
:::

::: pitfall pit:itm-descent-residual
La discesa più ripida rende $f$, e quindi la norma $A$ dell'errore, più piccola a ogni passo. Non sempre rende più piccolo il residuo. Per $A = \operatorname{diag}(1, 100)$ e $e_0 = (1, 0.001)$, il primo passo moltiplica $\lVert e \rVert_A$ per 0.70 ma $\lVert r \rVert_2$ per circa 4.9 (@exr:itm-cg-monotone).
:::

::: check chk:itm-descent
1. Trova $f$, $x^{*}$ e $f(x^{*})$ per $A = \operatorname{diag}(2, 4)$ e $b = (2, 4)$.
2. Dimostra che $r_{k + 1}^{\mathsf T} r_k = 0$ nella discesa più ripida.
3. Una matrice ha $\kappa = 10^{4}$. Quanti passi circa di discesa più ripida riducono la norma $A$ dell'errore di un fattore $10^{6}$?
:::
