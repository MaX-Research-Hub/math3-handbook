---
title: La matrice di covarianza
source: content/A1-linear-algebra/14-data-pca/02-covariance.md
source_hash: "5f90a175"
translator: agent
reviewed_by: ""
---

La varianza dell'@eq:pca-variance descrive una sola caratteristica. Due caratteristiche possono anche variare insieme: nei dati iris, un fiore con un petalo lungo tende ad avere un sepalo lungo, come mostra la @fig:pca-opening. La [covarianza]{.idx} delle caratteristiche $j$ e $k$ misura questa tendenza. È
$$ s_{jk} = \frac{1}{N - 1}\sum_{i=1}^{N} (x_{ij} - m_j)(x_{ik} - m_k) , $$ {#eq:pca-covariance-entry}
il prodotto scalare delle colonne $j$ e $k$ di $X_c$, diviso per $N - 1$. Un termine della somma è positivo quando il campione sta dalla stessa parte delle due medie, e negativo quando sta da parti opposte. Quindi $s_{jk} > 0$ quando le due caratteristiche tendono a essere grandi insieme, e $s_{jk} < 0$ quando una tende a essere grande dove l'altra è piccola. Per $j = k$ la covarianza è la varianza $s_j^2$.

Tutti i prodotti scalari delle colonne di $X_c$ sono gli elementi di un unico prodotto tra matrici, $X_c^{\mathsf T}X_c$.

::: definition def:sample-covariance (Matrice di covarianza campionaria)
Sia $X$ una matrice dei dati $N \times d$ con $N \ge 2$, e sia $X_c$ la sua matrice dei dati centrati. La **matrice di covarianza campionaria** di $X$ è la matrice $d \times d$
$$ S = \frac{1}{N - 1}X_c^{\mathsf T}X_c . $$ {#eq:pca-covariance}
Il suo elemento $(j, k)$ è la covarianza $s_{jk}$, e i suoi elementi diagonali sono le varianze $s_1^2, \dots, s_d^2$.
:::

::: example ex:pca-five-covariance
Per i cinque punti dell'@ex:pca-five-points,
$$ X_c^{\mathsf T}X_c = \begin{bmatrix} -3 & -1 & 0 & 1 & 3 \\ -3 & -1 & 0 & 3 & 1 \end{bmatrix}\begin{bmatrix} -3 & -3 \\ -1 & -1 \\ 0 & 0 \\ 1 & 3 \\ 3 & 1 \end{bmatrix} = \begin{bmatrix} 20 & 16 \\ 16 & 20 \end{bmatrix} , \qquad S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix} . $$
La covarianza $4$ è positiva: i punti salgono da sinistra a destra.
:::

Per i dati iris, con le caratteristiche nell'ordine lunghezza del sepalo, larghezza del sepalo, lunghezza del petalo, larghezza del petalo,
$$ S = \begin{bmatrix} 0.686 & -0.042 & 1.274 & 0.516 \\ -0.042 & 0.190 & -0.330 & -0.122 \\ 1.274 & -0.330 & 3.116 & 1.296 \\ 0.516 & -0.122 & 1.296 & 0.581 \end{bmatrix} . $$ {#eq:pca-iris-covariance}
La lunghezza del sepalo, la lunghezza del petalo e la larghezza del petalo hanno covarianze positive tra loro. La larghezza del sepalo ha piccole covarianze negative con queste tre.

La funzione `Covariance` calcola $S$ da $X_c$ elemento per elemento, come nell'@eq:pca-covariance-entry:

```go file=examples/A1/pca/pca.go region=covariance
n, d := len(xc), len(xc[0])
s := make(Matrix, d)
for j := range s {
    s[j] = make([]float64, d)
    for k := range s[j] {
        for i := 0; i < n; i++ {
            s[j][k] += xc[i][j] * xc[i][k]
        }
        s[j][k] /= float64(n - 1)
    }
}
return s
```

Richiede circa $Nd^2$ moltiplicazioni. Metà di queste non serve, poiché $s_{kj} = s_{jk}$; un programma più veloce calcola solo gli elementi con $j \le k$.

## Correlazione

La grandezza di una covarianza dipende dalle unità di misura, come una varianza. Per eliminare le unità si divide per le due deviazioni standard. Il risultato è la [correlazione]{.idx}
$$ r_{jk} = \frac{s_{jk}}{s_js_k} = \frac{\mathbf{c}_j \cdot \mathbf{c}_k}{\lVert \mathbf{c}_j \rVert\,\lVert \mathbf{c}_k \rVert} , $$
dove $\mathbf{c}_j$ e $\mathbf{c}_k$ sono le colonne di $X_c$. È il coseno dell'angolo tra le due colonne centrate in $\mathbb{R}^N$. Per la disuguaglianza di Cauchy-Schwarz (@thm:orth-cauchy-schwarz) è compresa tra $-1$ e $1$. È uguale a $\pm1$ solo quando una colonna centrata è un multiplo dell'altra, cioè quando i punti $(x_{ij}, x_{ik})$ stanno su una retta. I cinque punti hanno $r_{12} = 4/(\sqrt5\sqrt5) = 0.8$. Le correlazioni dei dati iris sono nella @sec:iris.

La matrice di covarianza dei dati standardizzati è la matrice di tutte le correlazioni. Ha 1 sulla diagonale.

## Semidefinita positiva

La matrice di covarianza è simmetrica, poiché $(X_c^{\mathsf T}X_c)^{\mathsf T} = X_c^{\mathsf T}X_c$. Ha un'altra proprietà, dalla quale dipende il resto del capitolo.

::: theorem thm:covariance-psd (La matrice di covarianza è semidefinita positiva)
La matrice di covarianza campionaria $S$ di una matrice dei dati $N \times d$ è simmetrica e semidefinita positiva. È definita positiva se e solo se le colonne di $X_c$ sono linearmente indipendenti, il che richiede $N \ge d + 1$.
:::

::: proof
Per ogni $\mathbf{w}$ in $\mathbb{R}^d$,
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \frac{1}{N - 1}(X_c\mathbf{w})^{\mathsf T}(X_c\mathbf{w}) = \frac{\lVert X_c\mathbf{w} \rVert^2}{N - 1} \ge 0 . $$
Quindi $S$ è semidefinita positiva. Il valore è 0 esattamente quando $X_c\mathbf{w} = \mathbf{0}$. Quindi $\mathbf{w}^{\mathsf T}S\mathbf{w} > 0$ per ogni $\mathbf{w} \ne \mathbf{0}$ se e solo se lo spazio nullo di $X_c$ è $\{\mathbf{0}\}$, cioè se e solo se le colonne di $X_c$ sono indipendenti. Le colonne appartengono al sottospazio di $\mathbb{R}^N$ dei vettori con somma 0, che ha dimensione $N - 1$. Quindi $d$ colonne indipendenti richiedono $d \le N - 1$.
:::

::: lean thm:covariance-psd
:::

Il teorema è l'@exr:sym-ata del Capitolo 12 per la matrice $X_c/\sqrt{N - 1}$. La dimostrazione dà di più: il numero $\lVert X_c\mathbf{w} \rVert^2/(N - 1)$ ha un significato suo, che useremo nella @sec:principal-components.

Una $S$ definita positiva ha una rappresentazione grafica. Per il @cor:principal-axes, l'insieme dei $\mathbf{x}$ con $\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$ è un'ellisse (in più dimensioni, un ellissoide). I suoi assi sono diretti lungo gli autovettori di $S$, e le loro semilunghezze sono le radici quadrate degli autovalori di $S$. La chiamiamo [ellisse di covarianza]{.idx}. La @fig:covariance-ellipse la disegna per i cinque punti. La @sec:principal-components mostra perché i suoi assi descrivono la dispersione della nuvola.

::: figure fig:covariance-ellipse {fig=a1-covariance-ellipse width=0.6}
I cinque punti centrati e l'ellisse $\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$ per $S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$. Il suo asse maggiore è lungo la direzione $(1, 1)$ e ha semilunghezza $\sqrt9 = 3$; il suo asse minore è lungo la direzione $(-1, 1)$ e ha semilunghezza $\sqrt1 = 1$.
:::

La somma delle varianze di tutte le caratteristiche è la **varianza totale**. È la traccia di $S$:
$$ \operatorname{tr} S = s_1^2 + \dots + s_d^2 = \frac{1}{N - 1}\sum_{i,j} (x_{ij} - m_j)^2 = \frac{\lVert X_c \rVert_F^2}{N - 1} . $$ {#eq:pca-total-variance}
È la media dei quadrati delle distanze dei punti dalla loro media, con $N - 1$ al posto di $N$. I cinque punti hanno $\operatorname{tr} S = 10$, e i dati iris hanno $\operatorname{tr} S = 4.573$.

::: pitfall pit:pca-n-or-n-minus-one
I programmi non concordano sul fattore. La funzione `numpy.cov` divide per $N - 1$ se non le dici altro, ma `numpy.var` divide per $N$, e molti testi di apprendimento automatico usano $N$ per la matrice di covarianza. Le direzioni della PCA non cambiano. Le varianze cambiano di un fattore $N/(N - 1)$, e per $N$ piccolo la differenza si vede. Controlla il fattore prima di confrontare numeri provenienti da due programmi.
:::

::: check chk:pca-covariance
1. Calcola la matrice di covarianza dei tre punti $(2, 0)$, $(4, 1)$, $(6, 5)$ del @chk:pca-data-matrix, e la loro correlazione.
2. Un insieme di dati ha $N = 3$ campioni e $d = 3$ caratteristiche. La sua matrice di covarianza può essere definita positiva?
3. Due caratteristiche hanno le varianze 4 e 9. Quali sono il valore massimo e il valore minimo possibili della loro covarianza?
:::
