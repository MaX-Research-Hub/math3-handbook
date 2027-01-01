---
title: L'equazione di prova e le regioni di stabilità
source: content/C1-numerical-analysis/12-stiffness/02-stf-regions.md
source_hash: "4bc58474"
translator: agent
reviewed_by: ""
---

La linearizzazione @eq:stf-linearized riduce il problema della stabilità ai sistemi lineari $e' = J e$. Se $J$ è diagonalizzabile, un cambio di variabili scompone un tale sistema in equazioni scalari $w' = \lambda w$, una per ogni autovalore. Studiamo quindi prima un metodo su una singola equazione scalare.

::: definition def:stf-test-equation (Equazione di prova)
L'**equazione di prova** di Dahlquist è
$$ y' = \lambda y , \qquad y(0) = 1 , \qquad \lambda \in \mathbb{C} , $$ {#eq:stf-test}
con soluzione $y(t) = e^{\lambda t}$. Decade quando $\operatorname{Re} \lambda < 0$.
:::

::: lean def:stf-test-equation
:::

Il numero $\lambda$ è complesso, poiché matrici reali possono avere autovalori complessi, come $\pm i \omega$ per un oscillatore. Un metodo applicato all'@eq:stf-test con passo $h$ dipende da $h$ e $\lambda$ solo attraverso il prodotto $z = h \lambda$. Vogliamo che i valori calcolati decadano, o almeno che restino limitati, quando la soluzione esatta decade.

## La funzione di stabilità

::: theorem thm:stf-stability-function (Funzione di stabilità di un metodo di Runge-Kutta)
Sia dato un metodo di Runge-Kutta con tableau $A$, $b$, $c$ con $s$ stadi, e sia $\mathbb{1} = (1, \dots, 1)^{T} \in \mathbb{R}^{s}$. Un passo del metodo sull'@eq:stf-test da $y_0$ dà $y_1 = R(z) \, y_0$, con $z = h \lambda$, purché $I - z A$ sia invertibile, dove
$$ R(z) = 1 + z \, b^{T} (I - z A)^{-1} \mathbb{1} = \frac{\det (I - z A + z \mathbb{1} b^{T})}{\det (I - z A)} . $$ {#eq:stf-stability-function}
Quindi $R$ è una funzione razionale in cui numeratore e denominatore hanno grado al più $s$. Per un metodo esplicito $R$ è un polinomio di grado al più $s$. Se il metodo ha ordine $p$, allora $R(z) = e^{z} + O(z^{p + 1})$ per $z \to 0$.
:::

::: proof
Scrivi $K_i = h k_i$ per gli stadi dell'@eq:osm-runge-kutta. Su $f(t, y) = \lambda y$ soddisfano $K_i = z (y_0 + \sum_j a_{ij} K_j)$, cioè $(I - z A) K = z y_0 \mathbb{1}$. Allora $y_1 = y_0 + b^{T} K = (1 + z b^{T} (I - z A)^{-1} \mathbb{1}) \, y_0$. Per la seconda forma, il lemma sul determinante di una matrice $\det (M + u v^{T}) = \det M \, (1 + v^{T} M^{-1} u)$ con $M = I - z A$, $u = z \mathbb{1}$ e $v = b$ dà il quoziente. Ogni determinante è un polinomio di grado al più $s$ in $z$, poiché ogni elemento ha grado al più 1. Per un metodo esplicito $A$ è strettamente triangolare inferiore, quindi $\det (I - z A) = 1$. Un metodo di ordine $p$ ha errore locale $O(h^{p + 1})$ sul problema regolare @eq:stf-test con $\lambda$ fisso. Poiché $y(h) = e^{z}$, questo dà $R(z) - e^{z} = O(z^{p + 1})$.
:::

::: lean thm:stf-stability-function
:::

::: definition def:stf-stability-function (Funzione di stabilità)
La funzione razionale $R$ dell'@eq:stf-stability-function è la **funzione di stabilità** del metodo di Runge-Kutta.
:::

::: lean def:stf-stability-function
:::

Per il metodo di Eulero esplicito, $R(z) = 1 + z$, che è l'@eq:stf-euler-factor con $z = -50 h$. Per il metodo di Eulero implicito, $R(z) = 1/(1 - z)$, e per il metodo dei trapezi $R(z) = (1 + z/2)/(1 - z/2)$. Per un metodo esplicito con $s$ stadi e ordine $p = s \le 4$, il polinomio $R$ coincide con $e^{z}$ fino al termine in $z^{s}$, quindi è il polinomio di Taylor $1 + z + \dots + z^{s}/s!$. Per il RK4 si ha
$$ R(z) = 1 + z + \frac{z^{2}}{2} + \frac{z^{3}}{6} + \frac{z^{4}}{24} . $$ {#eq:stf-rk4}
Il programma calcola $R(z)$ per un tableau. Risolve il sistema lineare complesso $(I - z A) k = \mathbb{1}$ con l'eliminazione di Gauss e forma $1 + z \, b^{T} k$.

```go file=examples/C1/stiff/stiff.go region=stability-function
s := len(m.B)
M := make([][]complex128, s) // I - zA
one := make([]complex128, s)
for i := range M {
    M[i] = make([]complex128, s)
    for j := range M[i] {
        M[i][j] = -z * complex(m.A[i][j], 0)
    }
    M[i][i]++
    one[i] = 1
}
k := csolve(M, one) // the stages: (I - zA) k = 1
r := complex(1, 0)
for i := range k {
    r += z * complex(m.B[i], 0) * k[i]
}
return r
```

## La regione di stabilità assoluta

::: definition def:stf-region (Regione di stabilità assoluta)
La **regione di stabilità assoluta** di un metodo di Runge-Kutta con funzione di stabilità $R$ è
$$ \mathcal{S} = \{ z \in \mathbb{C} : \lvert R(z) \rvert \le 1 \} . $$ {#eq:stf-region}
Per un metodo a più passi @eq:lmm-method, $\mathcal{S}$ è l'insieme dei $z$ con $\alpha_k - z \beta_k \ne 0$ per cui il polinomio $\rho(\zeta) - z \sigma(\zeta)$ soddisfa la condizione sulle radici della @def:lmm-root-condition.
:::

::: lean def:stf-region
:::

Per $z \in \mathcal{S}$ i valori $y_n = R(z)^{n}$ restano limitati. Quando $\lvert R(z) \rvert > 1$ crescono come $\lvert R(z) \rvert^{n}$, mentre la soluzione esatta può decrescere. La @sec:stf-multistep-regions spiega il caso a più passi. Le figure di questo capitolo calcolano $\mathcal{S}$ su una griglia: il programma valuta un test in ogni punto della griglia, e il bordo della regione è disegnato come curva di livello $\lvert R \rvert = 1$.

```go file=examples/C1/stiff/stiff.go region=region-grid
g := make([][]bool, ny)
for j := range g {
    g[j] = make([]bool, nx)
    y := y0 + float64(j)*(y1-y0)/float64(ny-1)
    for i := range g[j] {
        x := x0 + float64(i)*(x1-x0)/float64(nx-1)
        g[j][i] = stable(complex(x, y))
    }
}
return g
```

La @fig:stf-rk-regions mostra le regioni di cinque metodi espliciti. La regione del metodo di Eulero esplicito è il disco $\lvert 1 + z \rvert \le 1$, di centro $-1$ e raggio 1. Tutte e cinque le regioni sono limitate, come deve essere per i polinomi, e crescono lentamente con il numero di stadi: sull'asse reale negativo raggiungono $-2$, $-2$, $-2.51$, $-2.79$ e $-3.31$. Il RK3 e il RK4 contengono un segmento dell'asse immaginario, fino a $\sqrt{3}$ e $2 \sqrt{2}$ rispettivamente, e questo conta per le oscillazioni senza smorzamento. Il metodo di Eulero esplicito e il metodo di Heun non contengono alcun punto dell'asse immaginario tranne 0, poiché $\lvert 1 + i y \rvert^{2} = 1 + y^{2}$ e $\lvert 1 + i y - y^{2}/2 \rvert^{2} = 1 + y^{4}/4$.

::: figure fig:stf-rk-regions {fig=c1-stf-rk-regions width=0.8}
Le regioni di stabilità assoluta del metodo di Eulero esplicito, del metodo di Heun, del RK3, del RK4 e del metodo di Dormand-Prince di ordine 5 (in colore). Sull'asse reale negativo terminano in $-2$, $-2$, $-2.51$, $-2.79$ e $-3.31$. La regione di Dormand-Prince ha due piccole isole vicino a $0.95 \pm 3.6 i$ e non contiene la regione del RK4.
:::

## Sistemi lineari

Le regioni scalari decidono la stabilità dei sistemi lineari con matrice diagonalizzabile. Qui $\kappa(V) = \lVert V \rVert_2 \lVert V^{-1} \rVert_2$ è il [[condition-number|numero di condizionamento]] di $V$.

::: proposition prop:stf-linear-system (Stabilità per un sistema lineare) {lean="none: the proof needs the spectral norm of the matrix V and its condition number, and it is long"}
Sia $J = V \Lambda V^{-1}$ con $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_m)$ e applica un metodo di Runge-Kutta con passo $h$ a $y' = J y$. Allora
$$ \lVert y_n \rVert_2 \le \kappa(V) \, \max_i \lvert R(h \lambda_i) \rvert^{n} \, \lVert y_0 \rVert_2 . $$ {#eq:stf-system-bound}
In particolare, se $h \lambda_i \in \mathcal{S}$ per ogni $i$, allora $\lVert y_n \rVert_2 \le \kappa(V) \lVert y_0 \rVert_2$ per ogni $n$.
:::

::: proof
Sia $w = V^{-1} y$. Il metodo commuta con il cambio lineare di variabili: se $k_1, \dots, k_s$ sono gli stadi per $y' = J y$ da $y_n$, allora $V^{-1} k_i$ sono gli stadi per $w' = \Lambda w$ da $V^{-1} y_n$. Questo vale poiché ogni equazione di stadio dell'@eq:osm-runge-kutta è lineare negli stadi e nei valori. Il sistema $w' = \Lambda w$ è composto da $m$ equazioni di prova, una per ogni componente. Quindi $w_{n, i} = R(h \lambda_i)^{n} w_{0, i}$ e $\lVert w_n \rVert_2 \le \max_i \lvert R(h \lambda_i) \rvert^{n} \lVert w_0 \rVert_2$. Allora $\lVert y_n \rVert_2 = \lVert V w_n \rVert_2 \le \lVert V \rVert_2 \lVert w_n \rVert_2$ e $\lVert w_0 \rVert_2 \le \lVert V^{-1} \rVert_2 \lVert y_0 \rVert_2$.
:::

Per una matrice normale $V$ è unitaria e $\kappa(V) = 1$. Per una matrice lontana dalla normalità il fattore $\kappa(V)$ può essere grande, e gli autovalori descrivono il comportamento per $n$ grande ma non la crescita transitoria. Una fonte tipica di sistemi rigidi di grandi dimensioni è il metodo delle linee. Sostituisci $u_t = u_{xx}$ su $[0, 1]$, con $u = 0$ a entrambi gli estremi, con i valori $u_i(t) \approx u(i \Delta x, t)$ su una griglia con $\Delta x = 1/(N + 1)$ e la seconda differenza in $x$:
$$ u_i' = \frac{u_{i - 1} - 2 u_i + u_{i + 1}}{\Delta x^{2}} \qquad (i = 1, \dots, N) , $$ {#eq:stf-heat}
con $u_0 = u_{N + 1} = 0$. La matrice di questo sistema è simmetrica, con autovalori
$$ \lambda_k = -\frac{4}{\Delta x^{2}} \sin^{2} \frac{k \pi \Delta x}{2} \qquad (k = 1, \dots, N) , $$
che vanno da $-\pi^{2}$ a circa $-4/\Delta x^{2}$. Per $N = 20$ stanno in $[-1754, -9.85]$. Per la @prop:stf-linear-system, il RK4 è stabile per $h \le 2.79/1754 \approx 1.59 \cdot 10^{-3}$, e la @fig:stf-eigenvalues mostra i due lati di questo limite. Dimezzando $\Delta x$ il passo stabile si divide per 4, mentre il modo più lento, che è quello che ci interessa, non cambia.

::: figure fig:stf-eigenvalues {fig=c1-stf-eigenvalues width=0.95}
Il sistema @eq:stf-heat con $N = 20$ e RK4. (a) I punti $h \lambda_k$ rispetto alla regione del RK4 (grigia): per $h = 1.5 \cdot 10^{-3}$ (disegnato sopra l'asse) tutti stanno all'interno; per $h = 2 \cdot 10^{-3}$ (sotto) i sei più grandi in valore assoluto sono all'esterno, l'ultimo in $-3.51$. (b) Il valore massimo $\lvert u_i \rvert$ per $u_i(0) = 1$ fino a $t = 0.1$, in scala logaritmica. Il passo più piccolo termina a $0.47$; con il passo più grande $\lvert R(-3.51) \rvert = 2.76$ e i valori crescono fino a circa $10^{18}$.
:::

::: check chk:stf-regions
1. Calcola $R(z)$ per il metodo di Heun dal suo tableau con l'@eq:stf-stability-function.
2. $z = -1 + i$ appartiene alla regione del metodo di Eulero esplicito? $z = -2.5$ appartiene alla regione del RK4?
3. Con $N = 40$ nell'@eq:stf-heat, qual è il passo massimo stabile del RK4?
:::
