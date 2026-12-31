---
title: "Il teorema di Cochran"
source: content/P2-statistics/12-normal-linear-model/06-nlm-cochran.md
source_hash: "577adc0a"
translator: agent
reviewed_by: ""
---

La somma totale dei quadrati $\lVert\mathbf{Z}\rVert^2 = \mathbf{Z}^{\mathsf T}I\mathbf{Z}$ di un vettore normale standard si divide spesso in più parti, una per ogni fonte di variazione nei dati. Il **teorema di Cochran** dà un criterio che si controlla contando: se la somma dei ranghi delle parti è $n$, le parti sono indipendenti e chi-quadrato. Non serve controllare nessun prodotto di matrici.

## Il teorema

::: theorem thm:nlm-cochran (Teorema di Cochran)
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e siano $A_1, \dots, A_k$ matrici simmetriche $n \times n$ tali che
$$ A_1 + A_2 + \dots + A_k = I_n , \qquad r_i = \operatorname{rank} A_i . $$
Se $r_1 + r_2 + \dots + r_k = n$, allora:

1. ogni $A_i$ soddisfa $A_i^2 = A_i$, e $A_iA_j = 0$ per $i \ne j$;
2. le forme $Q_i = \mathbf{Z}^{\mathsf T}A_i\mathbf{Z}$ sono indipendenti, e $Q_i \sim \chi^2(r_i)$.

Viceversa, se ogni $A_i$ soddisfa $A_i^2 = A_i$, allora $r_1 + \dots + r_k = n$.
:::

::: proof
Sia $L_i$ lo spazio delle colonne di $A_i$, un sottospazio di dimensione $r_i$. Per ogni $\mathbf{x} \in \mathbb{R}^n$,
$$ \mathbf{x} = I_n\mathbf{x} = A_1\mathbf{x} + \dots + A_k\mathbf{x} , \qquad A_i\mathbf{x} \in L_i , $$ {#eq:nlm-cochran-split}
quindi $\mathbb{R}^n = L_1 + \dots + L_k$. La somma delle dimensioni è $n = \dim\mathbb{R}^n$, quindi la somma è diretta per il @thm:inv-direct-sum-many: ogni vettore ha un'unica decomposizione $\mathbf{x} = \mathbf{x}_1 + \dots + \mathbf{x}_k$ con $\mathbf{x}_i \in L_i$.

Fissa $j$ e un vettore $\mathbf{x} \in L_j$. Una decomposizione di $\mathbf{x}$ ha $\mathbf{x}$ nella posizione $j$ e $\mathbf{0}$ nelle altre. Un'altra è l'@eq:nlm-cochran-split. Per l'unicità, $A_j\mathbf{x} = \mathbf{x}$ e $A_i\mathbf{x} = \mathbf{0}$ per $i \ne j$. Ora sia $\mathbf{y}$ un vettore qualsiasi e applica il risultato a $\mathbf{x} = A_j\mathbf{y} \in L_j$: si ha $A_jA_j\mathbf{y} = A_j\mathbf{y}$ e $A_iA_j\mathbf{y} = \mathbf{0}$. Questo vale per ogni $\mathbf{y}$, e dimostra la parte 1.

Per la parte 1, ogni $A_i$ è una matrice simmetrica con $A_i^2 = A_i$, quindi $Q_i \sim \chi^2(r_i)$ per il @thm:nlm-idempotent-chi-squared. Inoltre è la matrice di proiezione su $L_i$ (@prop:orth-projection-matrix), e $A_iA_j = 0$ rende $L_j$ ortogonale a $L_i$, come nella dimostrazione della @prop:nlm-craig. I vettori $A_1\mathbf{Z}, \dots, A_k\mathbf{Z}$ sono quindi indipendenti per il @cor:sdist-independent-projections, e lo sono anche i quadrati delle loro lunghezze $Q_i = \lVert A_i\mathbf{Z}\rVert^2$. Questo dimostra la parte 2.

Per il viceversa, il rango di una matrice di proiezione è uguale alla sua [[trace|traccia]] (@thm:sdist-projection-chi-squared). Quindi $\sum_i r_i = \sum_i \operatorname{tr}A_i = \operatorname{tr}I_n = n$.
:::

::: lean thm:nlm-cochran
:::

La dimostrazione usa solo algebra lineare fino all'ultimo passaggio. L'additività dei ranghi obbliga le parti a stare in sottospazi mutuamente ortogonali, e poi la legge normale rende indipendenti le parti ortogonali. La @fig:nlm-cochran illustra la suddivisione.

::: figure fig:nlm-cochran {fig=p2-nlm-cochran width=1}
Suddivisione di Cochran per uno schema a una via con $k = 3$ gruppi di 4, quindi $n = 12$. Lo spazio $\mathbb{R}^{12}$ è la somma diretta ortogonale della retta generata da $\mathbf{1}$ (dimensione 1), dello spazio degli effetti di gruppo ortogonali a $\mathbf{1}$ (dimensione 2) e dello spazio delle deviazioni entro i gruppi (dimensione 9). Il quadrato della lunghezza del vettore dei dati si suddivide nello stesso modo in tre somme dei quadrati indipendenti.
:::

## La condizione sui ranghi

La condizione $\sum_i r_i = n$ non si può eliminare. Prendi $k = 2$ e $A_1 = A_2 = \frac12 I_n$. La somma delle due matrici è $I_n$, ma ognuna ha rango $n$, quindi la somma dei ranghi è $2n$. Le forme $Q_1 = Q_2 = \frac12\lVert\mathbf{Z}\rVert^2$ sono uguali, quindi non sono indipendenti, e $\frac12\chi^2(n)$ non è una legge chi-quadrato.

La somma dei ranghi di matrici simmetriche con somma $I_n$ è sempre almeno $n$, perché gli spazi delle colonne devono generare $\mathbb{R}^n$. Il teorema dice che il totale più piccolo possibile obbliga alla struttura migliore possibile.

## La forma non centrale

Quasi sempre nelle applicazioni si hanno dati $\mathbf{Y} \sim \mathcal{N}_n(\boldsymbol{\mu}, \sigma^2 I_n)$ e non un vettore normale standard. Poni $\mathbf{Y} = \boldsymbol{\mu} + \sigma\mathbf{Z}$. Nelle condizioni del @thm:nlm-cochran, i vettori $A_i\mathbf{Y} = A_i\boldsymbol{\mu} + \sigma A_i\mathbf{Z}$ sono comunque indipendenti, poiché sono funzioni dei vettori indipendenti $A_i\mathbf{Z}$. Per la parte 4 della @prop:nlm-noncentral-mean,
$$ \frac{\mathbf{Y}^{\mathsf T}A_i\mathbf{Y}}{\sigma^2} \sim \chi^2\Big(r_i, \frac{\boldsymbol{\mu}^{\mathsf T}A_i\boldsymbol{\mu}}{\sigma^2}\Big) , \qquad i = 1, \dots, k , $$ {#eq:nlm-cochran-noncentral}
e queste forme sono indipendenti. Una parte è centrale esattamente quando $A_i\boldsymbol{\mu} = \mathbf{0}$, cioè quando la media non ha componente in $L_i$.

## Due suddivisioni

Per due modelli lineari annidati con spazi delle colonne $L_0 \subset L$, di dimensioni $p_0 < p$, siano $P_0$ e $H$ le matrici cappello. Allora
$$ I_n = P_0 + (H - P_0) + (I_n - H) , $$ {#eq:nlm-three-pieces}
con ranghi $p_0$, $p - p_0$ e $n - p$, di somma $n$. La matrice di mezzo proietta sulla parte di $L$ ortogonale a $L_0$, e $\mathbf{Y}^{\mathsf T}(H - P_0)\mathbf{Y} = \lVert\hat{\mathbf{y}} - \hat{\mathbf{y}}_0\rVert^2$ è il lato del triangolo della @fig:nlm-opening. La @sec:nlm-f-test costruisce il test $F$ a partire da questa suddivisione.

::: example ex:nlm-one-way-cochran (Lo schema a una via)
Prendi $k$ gruppi con $n_i$ osservazioni ognuno, $n = \sum_i n_i$, e $Y_{ij} = \mu_i + \varepsilon_{ij}$ con errori $\mathcal{N}(0, \sigma^2)$ indipendenti. Sia $L_0$ la retta generata da $\mathbf{1}$ e $L$ lo spazio generato dagli indicatori dei $k$ gruppi. Allora l'@eq:nlm-three-pieces è la suddivisione
$$ \sum_{i,j} Y_{ij}^2 = n\bar{Y}^2 + \sum_i n_i(\bar{Y}_i - \bar{Y})^2 + \sum_{i,j}(Y_{ij} - \bar{Y}_i)^2 , $$
con ranghi $1$, $k - 1$ e $n - k$. L'ultima parte è sempre centrale: $\frac{1}{\sigma^2}\sum_{i,j}(Y_{ij} - \bar Y_i)^2 \sim \chi^2(n - k)$. La parte di mezzo è centrale quando tutti i $\mu_i$ sono uguali. Altrimenti, per l'@eq:nlm-cochran-noncentral, ha noncentralità $\frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2$, dove $\bar\mu = \frac1n\sum_i n_i\mu_i$. Il rapporto tra le due parti, ognuna divisa per il proprio rango, è la statistica $F$ dell'[[one-way-anova|analisi della varianza a una via]], e la suddivisione delle ultime due parti è il @thm:anova-decomposition. Il Capitolo 11 ne ha dimostrato le leggi direttamente (@thm:anova-f-null).
:::

William Cochran pubblicò il teorema nel 1934, in un articolo sulle leggi delle forme quadratiche in variabili normali con applicazioni all'analisi della covarianza [@cochran1934]. Fisher aveva già usato suddivisioni di questo tipo nell'analisi della varianza, che occupava due capitoli del suo libro del 1925 [@fisher1925]. Cochran diede il motivo generale per cui funzionano.

::: check chk:nlm-cochran
1. Una suddivisione di $\mathbb{R}^{20}$ ha tre parti simmetriche con ranghi 1, 4 e 15. Quali leggi hanno le tre forme sotto un vettore normale standard $\mathbf{Z}$?
2. Tre matrici simmetriche con ranghi 2, 2 e 2 possono avere somma $I_5$? Possono soddisfare la conclusione del teorema?
3. Nell'@ex:nlm-one-way-cochran con $k = 4$ gruppi di 6, trova i tre ranghi.
:::
