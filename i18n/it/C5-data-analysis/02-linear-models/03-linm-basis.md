---
title: Espansioni in una base
source: content/C5-data-analysis/02-linear-models/03-linm-basis.md
source_hash: "17fff7df"
translator: agent
reviewed_by: ""
---

La percorrenza diminuisce rapidamente con la potenza per i motori piccoli e lentamente per quelli grandi. Una retta non può seguire questa tendenza, ma molte curve sono modelli lineari.

::: definition def:linm-basis-expansion (Espansione in una base)
Siano $h_1, \ldots, h_M$ funzioni fissate delle variabili predittive. Un'**espansione in una base** modella la risposta come $f(x) = \sum_{j=1}^{M} \beta_j h_j(x)$. La sua matrice del disegno ha l'elemento $h_j(x_i)$ nella riga $i$ e nella colonna $j$, e il modello è un modello di regressione lineare in $\beta$.
:::

::: lean def:linm-basis-expansion
:::

## Polinomi

La base più semplice è $1, x, x^2, \ldots, x^d$. La sua matrice del disegno è la [[vandermonde-matrix|matrice di Vandermonde]] di C1 (@def:itp-vandermonde), con $n$ righe e $d + 1$ colonne. La @fig:linm-polynomial adatta la percorrenza alla potenza con polinomi di grado 1, 2, 5 e 10.

::: figure fig:linm-polynomial {fig=c5-linm-polynomial width=0.85}
Adattamenti polinomiali della percorrenza alla potenza, di grado 1, 2, 5 e 10. La retta non segue la curvatura: sta sotto le auto a entrambe le estremità e sopra di esse nel mezzo. Le altre tre curve rimangono entro 1.5 miglia al gallone l'una dall'altra da 80 a 180 cavalli. Agli estremi, dove ci sono poche auto, si separano: a 46 cavalli danno 38.1, 35.0 e 32.7 miglia al gallone.
:::

La tabella dà l'adattamento e il numero di condizionamento di ciascuna matrice del disegno. La colonna grezza usa la potenza, da 46 a 230. La colonna «trasformato» usa $t = (2\,\text{hp} - 276)/184$, che porta $[46, 230]$ su $[-1, 1]$ e dà gli stessi valori adattati.

| grado | RSS | $R^2$ | $\kappa_2$, grezzo | $\kappa_2$, trasformato |
| --- | --- | --- | --- | --- |
| 1 | 9385.9 | 0.6059 | $3.22 \cdot 10^{2}$ | 2.77 |
| 2 | 7442.0 | 0.6876 | $1.29 \cdot 10^{5}$ | 5.60 |
| 3 | 7426.4 | 0.6882 | $5.53 \cdot 10^{7}$ | 10.9 |
| 4 | 7399.5 | 0.6893 | $2.73 \cdot 10^{10}$ | 27.4 |
| 5 | 7223.4 | 0.6967 | $1.32 \cdot 10^{13}$ | 56.7 |
| 6 | 7150.3 | 0.6998 | $6.86 \cdot 10^{15}$ | 140 |
| 7 | 7086.6 | 0.7025 | $3.88 \cdot 10^{18}$ | 311 |
| 8 | 7081.9 | 0.7027 | $2.30 \cdot 10^{21}$ | 783 |
| 9 | 7066.6 | 0.7033 | $1.26 \cdot 10^{24}$ | 1660 |
| 10 | 7059.7 | 0.7036 | $7.01 \cdot 10^{26}$ | 4098 |

Il passo al grado 2 elimina un quinto della somma dei quadrati dei residui, e i passi successivi eliminano poco. Oltre $1/u$ il più piccolo valore singolare calcolato è rumore, quindi i numeri di condizionamento grezzi sono calcolati dalla matrice di Gram esatta in aritmetica razionale (@fig:linm-condition).

::: figure fig:linm-condition {fig=c5-linm-condition width=0.85}
Il numero di condizionamento della matrice del disegno polinomiale rispetto al grado $d$, su una scala di potenze di dieci. Con i cavalli non trasformati il numero cresce lungo una retta, da 322 a $d = 1$ fino a $7.0 \cdot 10^{26}$ a $d = 10$, e superano $1/u = 2^{53} \approx 9.0 \cdot 10^{15}$ (linea tratteggiata) tra $d = 6$ e $d = 7$. Con la potenza portata su $[-1, 1]$, il numero di condizionamento cresce lentamente, da 2.77 a circa 4100.
:::

::: proposition prop:linm-vandermonde (Il condizionamento di una matrice del disegno di Vandermonde) {lean="none: Mathlib has the Vandermonde determinant, but not the singular values or the condition number kappa_2 of a rectangular matrix"}
Sia $V \in \mathbb{R}^{n \times (d + 1)}$ con elementi $v_{ij} = x_i^{\,j}$ per $j = 0, \ldots, d$, in $n \ge d + 1$ punti distinti $x_i$.

1. Se $\lvert x_i \rvert \ge m \ge 1$ per ogni $i$, allora $\kappa_2(V) \ge m^d$.
2. Se $x_i \in [-1, 1]$ per ogni $i$ e $d \ge 1$, allora $\kappa_2(V) \ge 2^{d - 1}$.
:::

::: proof
La matrice $V$ ha rango $d + 1$, e $\sigma_{\min} \le \lVert Vz \rVert/\lVert z \rVert \le \sigma_{\max}$ per ogni $z \ne 0$.

1. L'ultima colonna $V e_d$ ha gli elementi $x_i^{\,d}$, quindi $\sigma_{\max} \ge \lVert V e_d \rVert \ge \sqrt{n}\, m^d$. La prima colonna è $\mathbf{1}$, quindi $\sigma_{\min} \le \lVert V e_0 \rVert = \sqrt{n}$. Dividi.
2. Sia $z$ il vettore dei coefficienti del [[chebyshev-polynomial|polinomio di Chebyshev]] $T_d(t) = \sum_j z_j t^j$. Il suo coefficiente direttivo è $z_d = 2^{d - 1}$, quindi $\lVert z \rVert \ge 2^{d - 1}$, e $\lvert T_d(t) \rvert \le 1$ su $[-1, 1]$. Il vettore $Vz$ ha gli elementi $T_d(x_i)$, quindi $\lVert V z \rVert \le \sqrt{n}$. Quindi $\sigma_{\min} \le \sqrt{n}/2^{d - 1}$, e $\sigma_{\max} \ge \lVert V e_0 \rVert = \sqrt{n}$. Dividi.
:::

Per le auto, $\kappa_2 \ge 46^d$, che è $4.2 \cdot 10^{16}$ a $d = 10$. Passare a $[-1, 1]$ centra e scala, come suggerisce il @thm:linm-centring, ma la parte 2 dice che i monomi peggiorano comunque come $2^{d - 1}$.

Un polinomio è anche un'unica formula su tutto l'intervallo, quindi un'auto a un estremo cambia la curva all'altro estremo. Solo 20 auto hanno 60 cavalli o meno, e lì le curve della @fig:linm-polynomial divergono fino a 5.4 miglia al gallone.

## Spline

Una base migliore è locale. Un approssimante lineare a tratti con un punto angoloso in ogni nodo $\xi_j$ utilizza le funzioni $1$, $x$ e le cerniere $(x - \xi_j)_+$, dove $(t)_+ = \max(t, 0)$. I pezzi polinomiali danno le spline.

::: definition def:linm-regression-spline (Spline di regressione)
Siano $a < \xi_1 < \cdots < \xi_K < b$ dei nodi, poni $\xi_0 = a$ e $\xi_{K+1} = b$, e sia $k \ge 1$. Una spline di grado $k$ con questi nodi è una funzione su $[a, b]$ che è un polinomio di grado al più $k$ su ogni intervallo $[\xi_j, \xi_{j+1}]$ e ha $k - 1$ derivate continue in ogni nodo. Una **spline di regressione** è uno spline adattato ai dati per minimi quadrati, con i nodi fissati in anticipo.
:::

::: lean def:linm-regression-spline
:::

Per $k = 3$ questi sono gli [[cubic-spline|spline cubiche]] di C1 (@def:itp-spline), che pongono un nodo in ogni punto dati. Una spline di regressione ha pochi nodi.

::: proposition prop:linm-spline-dimension (La dimensione di uno spazio di spline) {lean="none: Mathlib has no splines, the piecewise polynomials with k - 1 continuous derivatives at the knots, and no truncated power basis"}
Le spline di grado $k$ con i nodi $\xi_1 < \cdots < \xi_K$ in $(a, b)$ formano uno spazio vettoriale di dimensione $k + 1 + K$. Le funzioni
$$ 1, \ x, \ \ldots, \ x^k, \ (x - \xi_1)_+^k, \ \ldots, \ (x - \xi_K)_+^k $$ {#eq:linm-truncated-power}
formano una base, la base delle potenze troncate.
:::

::: proof
Ogni funzione dell'@eq:linm-truncated-power è uno spline: entrambi i pezzi di $(x - \xi_j)_+^k$ hanno derivate $0$ di ordine $0, \ldots, k - 1$ in $\xi_j$.

Sia $s$ uno spline, e sia $p_j$ il suo polinomio su $[\xi_j, \xi_{j+1}]$. Il polinomio $q = p_j - p_{j-1}$ ha grado al più $k$, e $q$ e le sue prime $k - 1$ derivate si annullano in $\xi_j$. Per la formula di Taylor in $\xi_j$, $q = c_j (x - \xi_j)^k$ con $c_j = q^{(k)}(\xi_j)/k!$. Su $[\xi_j, \xi_{j+1}]$ la funzione $p_0 + \sum_{l=1}^{K} c_l (x - \xi_l)_+^k$ è uguale a $p_0 + \sum_{l \le j} (p_l - p_{l-1}) = p_j$. Quindi $s$ sta nello spazio generato.

Se $\sum_{i=0}^{k} a_i x^i + \sum_{j=1}^{K} c_j (x - \xi_j)_+^k = 0$ su $[a, b]$, allora su $[a, \xi_1]$ tutti gli $a_i = 0$, su $[\xi_1, \xi_2]$ anche $c_1 = 0$, e così via da nodo a nodo.
:::

Ma la base delle potenze troncate è mal condizionata quanto i monomi.

## La base B-spline

La **base B-spline** genera lo stesso spazio con funzioni che sono locali, non negative e ben condizionate. Ripeti ciascun estremo $k + 1$ volte per ottenere la sequenza di nodi
$$ t_0 = \cdots = t_k = a < t_{k+1} = \xi_1 < \cdots < t_{k+K} = \xi_K < b = t_{k+K+1} = \cdots = t_{2k+K+1} . $$
Le B-spline di grado 0 sono le indicatrici $B_{j,0}(x) = 1$ per $t_j \le x < t_{j+1}$ e $0$ altrimenti. Poi per $d = 1, \ldots, k$,
$$ B_{j,d}(x) = \frac{x - t_j}{t_{j+d} - t_j}\, B_{j,d-1}(x) + \frac{t_{j+d+1} - x}{t_{j+d+1} - t_{j+1}}\, B_{j+1,d-1}(x) , $$ {#eq:linm-cox-de-boor}
dove un termine con denominatore nullo viene omesso. Questa ricorsione di Cox e de Boor dà $K + k + 1$ funzioni $B_{0,k}, \ldots, B_{K+k,k}$ con queste proprietà [@deboor1978]:

- ogni $B_{j,k}$ è uno spline di grado $k$ con i nodi $\xi_1, \ldots, \xi_K$;
- $B_{j,k} \ge 0$, e $B_{j,k}$ si annulla fuori da $[t_j, t_{j+k+1}]$, al più $k + 1$ intervalli tra i nodi;
- $\sum_j B_{j,k}(x) = 1$ per ogni $x$ in $[a, b]$.

Quindi appartengono allo spazio della @prop:linm-spline-dimension, della stessa dimensione, e l'@exr:linm-bases-same mostra che sono una base. La @fig:linm-spline-basis mostra le B-spline cubiche per le auto.

::: figure fig:linm-spline-basis {fig=c5-linm-spline-basis width=0.85}
Le sette B-spline cubiche su $[46, 230]$ con i nodi interni 75, 93 e 125, i quartili campionari della potenza. Le linee tratteggiate indicano i cinque nodi distinti. La prima funzione è 1 all'estremo sinistro e l'ultima è 1 all'estremo destro. Ciascuna delle altre sale da 0 e torna a 0 su al più quattro intervalli tra i nodi. In ogni punto i sette valori sommano a 1.
:::

::: algorithm alg:linm-bspline (B-spline con la ricorsione di Cox e de Boor)
**Input:** il grado $k$, una sequenza di nodi $t_0 \le \cdots \le t_N$ con ciascun estremo ripetuto $k + 1$ volte, e un punto $x$ in $[t_0, t_N]$.

1. Per ogni $j < N$, poni $B_j = 1$ se $t_j \le x < t_{j+1}$ e $B_j = 0$ altrimenti. Se $x = t_N$, poni $B_j = 1$ per l'ultimo intervallo di lunghezza positiva invece.
2. Per $d = 1, \ldots, k$ e $j = 0, \ldots, N - d - 1$, sostituisci $B_j$ con il secondo membro dell'@eq:linm-cox-de-boor.
3. Restituisci $B_0, \ldots, B_{N-k-1}$.

**Output:** i valori $B_{j,k}(x)$ dei $N - k$ B-spline. Il costo è $O(Nk)$.
:::

```go file=examples/C5/linmodel/linmodel.go region=bspline
for d := 1; d <= k; d++ { // B_(j,d) = w_(j,d) B_(j,d-1) + (1 - w_(j+1,d)) B_(j+1,d-1)
    for j := 0; j < nb-d; j++ {
        v := 0.0
        if t[j+d] > t[j] {
            v += (x - t[j]) / (t[j+d] - t[j]) * B[j]
        }
        if t[j+d+1] > t[j+1] {
            v += (t[j+d+1] - x) / (t[j+d+1] - t[j+1]) * B[j+1]
        }
        B[j] = v
    }
}
```

## Una spline per le auto

Metti i nodi interni nei quartili campionari 75, 93 e 125 della potenza (@def:desc-sample-quantile), con $a = 46$ e $b = 230$. La matrice del disegno delle sette B-spline cubiche ha $\kappa_2 = 9.16$, contro $1.0 \cdot 10^{9}$ per la base delle potenze troncate. Nel programma Go i due adattamenti coincidono a $3.5 \cdot 10^{-13}$. La @fig:linm-spline-fit mostra l'adattamento.

::: figure fig:linm-spline-fit {fig=c5-linm-spline-fit width=0.85}
La spline di regressione cubica della percorrenza rispetto alla potenza, con i nodi 75, 93 e 125 (linee tratteggiate). Ha un massimo di 35.2 miglia al gallone vicino a 55 cavalli e scende rapidamente a 21.8 a 100. Poi scende lentamente a un minimo di 12.3 vicino a 198, e termina a 14.4 a 230. La retta tratteggiata sta sopra la curva da 80 a 165 cavalli e sotto di essa da 47 a 80 e da 165 a 230.
:::

La spline ha $\mathrm{RSS} = 7096.9$ e $R^2 = 0.702$, contro 7150.3 per il polinomio di grado 6 con tanti coefficienti. Il test F di P2 (@thm:nlm-f-test) lo confronta con la retta:
$$ F = \frac{(9385.9 - 7096.9)/5}{7096.9/385} = 24.8 $$
con $(5, 385)$ gradi di libertà, ben oltre il punto al 5 per cento 2.24. Per il polinomio di secondo grado, $F = 4.68$ con $(4, 385)$, contro 2.40. Quindi i dati richiedono più di una parabola. Ma l'aumento dopo 198 cavalli si basa su 11 auto.

::: check chk:linm-basis
1. Quanti coefficienti ha uno spline di regressione cubica con 4 nodi interni?
2. Perché una spline di regressione è un modello lineare, anche se la sua curva non è una retta?
3. Quali B-spline di grado 3 possono essere non nulle in un punto $x$ con $t_5 < x < t_6$?
:::
