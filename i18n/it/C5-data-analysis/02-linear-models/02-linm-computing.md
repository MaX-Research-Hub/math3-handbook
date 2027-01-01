---
title: Calcolo dell'adattamento
source: content/C5-data-analysis/02-linear-models/02-linm-computing.md
source_hash: "7e7cde9f"
translator: agent
reviewed_by: ""
---

A1 ha dato due modi per calcolare $\hat\beta$. Il primo forma $X^{\mathsf T} X$ e $X^{\mathsf T} y$ e risolve le equazioni normali con la fattorizzazione di Cholesky. Il secondo fattorizza $X = QR$, con $Q \in \mathbb{R}^{n \times p}$ a colonne ortonormali e $R$ triangolare superiore, e risolve il sistema triangolare $R \hat\beta = Q^{\mathsf T} y$ (@thm:least-squares-qr). In aritmetica esatta i due coincidono. In virgola mobile non è così, e il [[condition-number|numero di condizionamento]] $\kappa_2(X) = \sigma_1/\sigma_p$ della matrice del disegno di esperimento ci dice di quanto si discostano.

## Perché QR

La matrice $X^{\mathsf T} X$ ha valori singolari $\sigma_j^2$, quindi $\kappa_2(X^{\mathsf T} X) = \kappa_2(X)^2$ (@prop:dls-normal-equations-condition). Formarla in virgola mobile introduce un errore di grandezza relativa vicina all'[[unit-roundoff|arrotondamento unitario]] $u = 2^{-53}$. In una matrice di condizionamento $\kappa^2$ questo errore può modificare la soluzione di una quantità relativa vicina a $u \kappa^2$. Il QR di Householder non forma $X^{\mathsf T} X$. C3 ha dimostrato che la sua soluzione è la soluzione esatta dei minimi quadrati per dati modificati di poche unità di arrotondamento (@thm:qrl-ls-backward-stable). Con la sensibilità del problema (@thm:qrl-ls-perturbation), il suo errore è al massimo un multiplo modesto di
$$ u \Bigl( \frac{\kappa}{\cos\theta} + \kappa^2 \tan\theta \Bigr) , $$ {#eq:linm-qr-error}
dove $\theta$ è l'angolo tra $y$ e lo spazio delle colonne di $X$. Quando l'adattamento è buono, $\theta$ è piccolo e il QR perde circa $\log_{10} \kappa$ cifre, la metà di quelle che perdono le equazioni normali.

Per le automobili con matrice del disegno $[\mathbf{1} \ \text{weight} \ \text{hp}]$, con il peso in libbre, $\kappa_2(X) = 11474$. L'adattamento non è buono: $\sin\theta = \lVert r \rVert / \lVert y \rVert = 0.171$. Allora $u \kappa / \cos\theta = 1.3 \cdot 10^{-12}$ e $u \kappa^2 \tan\theta = 2.5 \cdot 10^{-9}$, per cui è il secondo termine dell'@eq:linm-qr-error a dominare, ed entrambi i metodi hanno una stima vicina a $u\kappa^2$. Nel programma Go i due adattamenti coincidono entro $6.6 \cdot 10^{-16}$.

La @sec:linm-basis incontra matrici del disegno con $\kappa > 10^{10}$, dove le equazioni normali non lasciano nessuna cifra corretta, quindi il pacchetto adatta con il QR.

::: algorithm alg:linm-qr-fit (Minimi quadrati con QR di Householder)
**Input:** $X \in \mathbb{R}^{n \times p}$ di rango $p$, con $n \ge p$, e $y \in \mathbb{R}^n$.

1. Fattorizza $X = QR$ con riflessioni di Householder (@alg:qrl-householder-qr) e conserva le riflessioni.
2. Applica le riflessioni a $y$ per ottenere $c = Q^{\mathsf T} y$.
3. Risolvi $R \hat\beta = c$ con le prime $p$ righe di $R$ e di $c$, con la sostituzione all'indietro.
4. Restituisci $\hat\beta$, i residui $r = y - X\hat\beta$, $\mathrm{RSS} = \lVert r \rVert^2$ e i valori di leva $h_{ii} = \lVert q_i \rVert^2$, con $q_i^{\mathsf T}$ la riga $i$ del fattore $n \times p$ $Q$.

**Output:** l'adattamento. Il costo è di circa $2np^2 - \frac23 p^3$ flop per la fattorizzazione e $O(np)$ per il resto.
:::

I valori di leva si ottengono gratis, poiché $H = Q Q^{\mathsf T}$. La funzione Go chiama `examples/C3/qr`.

```go file=examples/C5/linmodel/linmodel.go region=qr-fit
h := qr.HouseholderQR(X)
c := h.QTVec(y) // Qᵀy; its last n - p entries are the residual in the rotated basis
p := X.Cols
beta := make([]float64, p)
for i := p - 1; i >= 0; i-- { // back substitution with R
    s := c[i]
    for j := i + 1; j < p; j++ {
        s -= h.R.At(i, j) * beta[j]
    }
    beta[i] = s / h.R.At(i, i)
}
```

## Centratura

Il numero di condizionamento 11474 dipende dalle unità e dalla collocazione dei dati. Il peso varia tra 1613 e 5140 libbre, lontano da 0, per cui la sua colonna è quasi un multiplo della colonna di uni.

::: theorem thm:linm-centring (Centratura e numero di condizionamento)
Sia $x \in \mathbb{R}^n$ non costante, con media $m = \frac1n \sum_i x_i$ e $v = \frac1n \sum_i (x_i - m)^2$, e sia $X = [\mathbf{1} \ x]$. Allora
$$ \kappa_2(X) + \frac{1}{\kappa_2(X)} = \frac{1 + v + m^2}{\sqrt{v}} . $$ {#eq:linm-centring}
Tra le colonne traslate $x - c \mathbf{1}$, il numero di condizionamento è minimo per $c = m$, e allora $\kappa_2(X) = \max(\sqrt{v}, 1/\sqrt{v})$. Se si scala anche la colonna in modo che $v = 1$, allora $\kappa_2(X) = 1$.
:::

::: proof
La matrice $X^{\mathsf T} X$ ha elementi $n$, $\sum_i x_i = nm$ e $\sum_i x_i^2 = n(v + m^2)$, per cui
$$ X^{\mathsf T} X = n \begin{bmatrix} 1 & m \\ m & v + m^2 \end{bmatrix} . $$
La sua traccia è $T = n(1 + v + m^2)$ e il suo determinante è $D = n^2 (v + m^2 - m^2) = n^2 v > 0$. I suoi autovalori $\lambda_1 \ge \lambda_2 > 0$ sono $\sigma_1^2$ e $\sigma_2^2$, quindi $\kappa^2 = \lambda_1/\lambda_2$ con $\kappa = \kappa_2(X)$. Allora
$$ \Bigl( \kappa + \frac1\kappa \Bigr)^2 = \frac{\lambda_1}{\lambda_2} + 2 + \frac{\lambda_2}{\lambda_1} = \frac{(\lambda_1 + \lambda_2)^2}{\lambda_1 \lambda_2} = \frac{T^2}{D} = \frac{(1 + v + m^2)^2}{v} . $$
Entrambi i membri dell'@eq:linm-centring sono positivi, quindi vale l'@eq:linm-centring.

Una traslazione $x - c\mathbf{1}$ lascia invariato $v$ e porta $m$ in $m - c$, per cui il secondo membro è minimo per $c = m$. Poiché $t \mapsto t + 1/t$ cresce su $[1, \infty)$ e $\kappa \ge 1$, anche $\kappa$ è minimo lì. Per $m = 0$ l'equazione $\kappa + 1/\kappa = \sqrt{v} + 1/\sqrt{v}$ dà $\kappa = \max(\sqrt{v}, 1/\sqrt{v})$.
:::

::: lean thm:linm-centring
:::

Per il peso in libbre, $m = 2977.6$ e $\sqrt{v} = 848.3$, e l'@eq:linm-centring dà $\kappa_2([\mathbf{1} \ x]) = 11299.6$. Dopo il centratura, $\kappa_2 = 848.3$: le unità contano ancora. In unità di 1000 libbre, $\kappa_2 = 12.40$, e dopo il centratura $\kappa_2 = 1/0.8483 = 1.179$. L'@exr:linm-centring dà una seconda dimostrazione.

Una traslazione di $x$ cambia solo l'intercetta, che dopo il centratura è il consumo medio 23.446.

Per $[\mathbf{1} \ \text{weight} \ \text{hp}]$, $\kappa_2$ scende da 11474 a 849.0 quando si centrano entrambe le colonne, e a 3.71 quando si scala anche la varianza a 1. Il resto non sparisce. Per due colonne standardizzate con correlazione $\rho$, la matrice $X^{\mathsf T} X$ è $n$ volte la matrice a blocchi diagonali con i blocchi $1$ e $\begin{bmatrix} 1 & \rho \\ \rho & 1 \end{bmatrix}$. I suoi autovalori sono $n$, $n(1 + \rho)$ e $n(1 - \rho)$, per cui
$$ \kappa_2(X) = \sqrt{\frac{1 + \rho}{1 - \rho}} = \sqrt{\frac{1.8645}{0.1355}} = 3.71 $$
con $\rho = 0.8645$, la correlazione tra il peso e la potenza. Nessuna variazione di unità o di origine la elimina, e il Capitolo 4 tratta questi matrici del disegno.

::: check chk:linm-computing
1. Perché la matrice $X^{\mathsf T} X$ ha numero di condizionamento $\kappa_2(X)^2$?
2. Usa l'@eq:linm-centring per trovare $\kappa_2([\mathbf{1} \ x])$ con $x = (0, 2)$.
3. Quali tra $\hat\beta_0$, $\hat\beta_1$ e i residui cambiano quando centriamo il peso?
:::
