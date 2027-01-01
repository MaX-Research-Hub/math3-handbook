---
title: Centratura, standardizzazione e correlazione
source: content/C5-data-analysis/01-data-as-matrices/03-dmx-scaling.md
source_hash: "6ba8d22f"
translator: agent
reviewed_by: ""
---

Le quattro colonne dei pinguini hanno unità diverse. Nella @sec:dmx-opening la varianza della massa era 643131 g² e la varianza della profondità del becco era 3.90 mm². Questi numeri non si possono confrontare, e un metodo che li somma, come fa l'analisi delle componenti principali, dà un risultato che dipende dalle unità.

## Dati standardizzati

Sia $s_j = \sqrt{s_{jj}}$ la [[standard-deviation|deviazione standard]] della colonna $j$, e sia $D_s = \operatorname{diag}(s_1, \ldots, s_p)$.

::: definition def:dmx-standardized (Dati standardizzati)
Sia $X \in \mathbb{R}^{n \times p}$ con media $\bar{x}$ e deviazioni standard delle colonne $s_1, \ldots, s_p$, tutte positive. I **dati standardizzati** sono la matrice
$$ Z = X_c D_s^{-1} , \qquad z_{ij} = \frac{x_{ij} - \bar{x}_j}{s_j} . $$
L'elemento $z_{ij}$ è lo z-score dell'elemento $i$ nella variabile $j$.
:::

::: lean def:dmx-standardized
:::

Ogni colonna di $Z$ ha media 0 e varianza 1, ed è priva di unità. Il primo pinguino del file ha un'pinna di 181 mm e una massa di 3750 g, quindi i suoi z-score sono $(181 - 200.92)/14.06 = -1.42$ e $(3750 - 4201.75)/801.95 = -0.56$.

::: definition def:dmx-correlation-matrix (Matrice di correlazione campionaria)
Sia $S$ la matrice di covarianza campionaria di $X$, con diagonale positiva. La **matrice di correlazione campionaria** di $X$ è
$$ R = D_s^{-1} S D_s^{-1} , \qquad r_{jk} = \frac{s_{jk}}{s_j s_k} . $$
:::

::: lean def:dmx-correlation-matrix
:::

Il suo elemento $r_{jk}$ è la versione campionaria della [[correlation]] di P1, e appartiene a $[-1, 1]$ per la disuguaglianza di Cauchy-Schwarz applicata alle colonne di $X_c$. La diagonale di $R$ è fatta di soli 1. Per i pinguini, con le colonne nell'ordine lunghezza del becco, profondità del becco, lunghezza dell'pinna e massa corporea,
$$ R = \begin{bmatrix} 1 & -0.235 & 0.656 & 0.595 \\ -0.235 & 1 & -0.584 & -0.472 \\ 0.656 & -0.584 & 1 & 0.871 \\ 0.595 & -0.472 & 0.871 & 1 \end{bmatrix} . $$
La coppia più forte è quella tra pinna e massa, con $r_{34} = 0.871$.

::: proposition prop:dmx-correlation-scaling (La correlazione non vede le unità)
Sia $X \in \mathbb{R}^{n \times p}$ con deviazioni standard delle colonne positive.

1. La matrice di covarianza campionaria di $Z$ è la matrice di correlazione campionaria $R$ di $X$.
2. Sia $A$ una matrice diagonale con diagonale positiva, sia $c \in \mathbb{R}^p$ e sia $Y = XA + \mathbf{1} c^{\mathsf T}$. Allora $S_Y = A S_X A$ e $R_Y = R_X$.
:::

::: proof
Le colonne di $Z$ hanno media 0, quindi $Z$ è la propria matrice centrata. La sua covarianza è
$$ \frac{1}{n - 1} Z^{\mathsf T} Z = D_s^{-1} \Big( \frac{1}{n - 1} X_c^{\mathsf T} X_c \Big) D_s^{-1} = D_s^{-1} S D_s^{-1} = R . $$
Per la seconda parte, la media di $Y$ è $A \bar{x} + c$, quindi $Y_c = Y - \mathbf{1}(A\bar{x} + c)^{\mathsf T} = X_c A$, perché $A$ è simmetrica. Allora $S_Y = \frac{1}{n - 1} A X_c^{\mathsf T} X_c A = A S_X A$. La diagonale di $S_Y$ è $a_j^2 s_{jj}$, quindi le deviazioni standard di $Y$ sono $a_j s_j$ e $D_{s,Y} = A D_s$. Le matrici diagonali commutano, quindi
$$ R_Y = (A D_s)^{-1} A S_X A (A D_s)^{-1} = D_s^{-1} A^{-1} A S_X A A^{-1} D_s^{-1} = R_X . $$
:::

::: lean prop:dmx-correlation-scaling
:::

La proposizione richiede che $A$ sia positiva. Un $a_j$ negativo cambia il segno della riga e della colonna $j$ di $R$, e una matrice $A$ non diagonale mescola le variabili. L'@exr:dmx-rescaled-copy esamina il segno.

## La standardizzazione cambia le componenti principali

La covarianza vede le unità, e così tutto ciò che si costruisce con i suoi autovettori. A1 aveva avvertito a questo proposito (@pit:pca-units). La @fig:dmx-scaling traccia la prima [[principal-direction|direzione principale]] dei dati grezzi e dei dati standardizzati.

::: figure fig:dmx-scaling {fig=c5-dmx-scaling width=0.85}
I quattro elementi della prima direzione principale dei pinguini. Nel primo riquadro, dalla covarianza dei dati grezzi, dove la massa corporea in grammi occupa il 99.99 per cento della varianza. Nel secondo riquadro, dalla covarianza dei dati standardizzati, che è la matrice di correlazione, dove tutte e quattro le misure partecipano e la prima componente ha il 68.84 per cento della varianza.
:::

Per i dati grezzi la prima direzione è $(0.0040, -0.0012, 0.0153, 0.9999)$. È quasi l'asse della massa, e il suo autovalore è il 99.99 per cento della traccia di $S$. Scrivi la massa in chilogrammi invece che in grammi, e la prima direzione diventa $(0.265, -0.078, 0.960, 0.048)$, con il 91.97 per cento della varianza. Ora domina la lunghezza della pinna, perché la sua varianza di 197.7 mm² è il numero più grande nella nuova $S$.

I dati standardizzati hanno covarianza $R$. I loro autovalori sono 2.7538, 0.7725, 0.3652 e 0.1085, e la loro somma è 4. Le quote sono 68.84, 19.31, 9.13 e 2.71 per cento. La prima direzione è $(0.455, -0.400, 0.576, 0.548)$: un uccello grande ha un becco lungo, una pinna lunga e una massa elevata, e un becco poco profondo. Questa risposta non cambia se misuriamo in pollici o in libbre, per la @prop:dmx-correlation-scaling.

La standardizzazione è una scelta e non una regola. Se tutte le colonne condividono un'unità e le loro dispersioni hanno un significato, come avviene per le 64 intensità di pixel di un'immagine di una cifra, allora standardizzare una colonna con poca varianza fino a varianza 1 amplifica il rumore. Nelle 1797 immagini di cifre, il pixel 56 in un angolo è 0 in tutte le immagini tranne una. Standardizzandolo si dà a questo unico puntino lo stesso peso di un pixel sui tratti, e altri tre pixel sono 0 in ogni immagine, quindi l'algoritmo qui sotto si ferma su di essi.

## L'algoritmo di standardizzazione

::: algorithm alg:dmx-standardize (Standardizza le colonne)
**Input:** una matrice $X \in \mathbb{R}^{n \times p}$ con $n \ge 2$.

1. Per ogni colonna $j$, calcola la media $\bar{x}_j$.
2. Per ogni colonna $j$, calcola $s_j$ come radice quadrata di $\frac{1}{n - 1} \sum_i (x_{ij} - \bar{x}_j)^2$. Se $s_j = 0$, fermati: la colonna è costante.
3. Restituisci $z_{ij} = (x_{ij} - \bar{x}_j)/s_j$, con $\bar{x}$ e $s$.

**Output:** $Z$, $\bar{x}$ e $s$. Il costo è $O(np)$.
:::

La funzione Go calcola gli scarti dalla media in un secondo passaggio. Non usa la formula a un passaggio $\sum x^2 - n \bar{x}^2$, che perde cifre quando la media è grande rispetto alla dispersione.

```go file=examples/C5/describe/describe.go region=standardize
n, p := len(X), len(X[0])
m = Mean(X)
s = make([]float64, p)
for _, x := range X {
    for j := range x {
        s[j] += (x[j] - m[j]) * (x[j] - m[j])
    }
}
for j := range s {
    s[j] = math.Sqrt(s[j] / float64(n-1)) // the sample standard deviation
    if s[j] == 0 {
        return nil, nil, nil, errors.New("describe: a constant column")
    }
}
Z = make([][]float64, n)
for i, x := range X {
    Z[i] = make([]float64, p)
    for j := range x {
        Z[i][j] = (x[j] - m[j]) / s[j]
    }
}
```

Il programma conserva $\bar{x}$ e $s$, perché un nuovo elemento deve essere standardizzato con i numeri dei dati di addestramento e non con i propri.

## Standardizzazione robusta

La media e la deviazione standard si spostano anche per un solo valore anomalo. Supponi che la massa del primo pinguino sia stata scritta come 37500 g invece di 3750 g. La deviazione standard della massa sale da 802 g a 1971 g, e la correlazione tra pinna e massa scende da 0.871 a 0.283.

La [[median-absolute-deviation|deviazione mediana assoluta]] di P2 (@def:desc-mad) resiste a questi valori anomali. La standardizzazione robusta sostituisce la media con la mediana $m_j$ della colonna $j$ e la deviazione standard con $1.4826 \cdot \operatorname{MAD}_j$:
$$ z_{ij} = \frac{x_{ij} - m_j}{1.4826 \cdot \operatorname{MAD}_j} . $$
Il fattore rende $1.4826 \cdot \operatorname{MAD}$ una stima di $\sigma$ per dati normali. Per i pinguini le mediane sono 44.45 mm, 17.3 mm, 197 mm e 4050 g, e le MAD sono 4.75 mm, 1.5 mm, 11 mm e 600 g. La massa è divisa per $1.4826 \cdot 600 = 889.6$ g, vicino alla deviazione standard di 802 g. Dopo l'errore la mediana e la MAD della massa non cambiano affatto. Il valore anomalo riceve uno z-score robusto di 37.6, contro uno z-score ordinario di 16.8, quindi è più facile da individuare.

::: check chk:dmx-scaling
1. Una colonna ha media 10 e deviazione standard 4. Quali sono gli z-score dei valori 2 e 16?
2. Perché la traccia della matrice di correlazione è uguale a $p$?
3. Misuriamo l'pinna in centimetri invece che in millimetri. Quali tra $S$, $R$ e la prima direzione principale di $S$ cambiano?
:::
