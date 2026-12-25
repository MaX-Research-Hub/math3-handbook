---
title: I dati come matrice
source: content/A1-linear-algebra/14-data-pca/01-data-matrix.md
source_hash: "bef529f9"
translator: agent
reviewed_by: ""
---

Un insieme di dati in questo capitolo è una tabella. Ogni riga descrive un oggetto, un [campione]{.idx}, e ogni colonna dà una quantità misurata, una [caratteristica]{.idx}. Ecco tre righe della tabella iris, il primo fiore di ogni specie:

| fiore | lunghezza sepalo | larghezza sepalo | lunghezza petalo | larghezza petalo | specie |
| --- | --- | --- | --- | --- | --- |
| 1 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 51 | 7.0 | 3.2 | 4.7 | 1.4 | versicolor |
| 101 | 6.3 | 3.3 | 6.0 | 2.5 | virginica |

I quattro numeri di una riga formano un vettore $\mathbf{x}_i$ in $\mathbb{R}^4$, un punto in uno spazio di quattro dimensioni. I 150 punti formano una nuvola, e la @fig:pca-opening ne mostra l'ombra sul piano di due caratteristiche. La specie è un'etichetta, non un numero, e la PCA non la usa.

Con $N$ campioni e $d$ caratteristiche, la **matrice dei dati** è la matrice $X$, $N \times d$, la cui riga $i$ è $\mathbf{x}_i^{\mathsf T}$. Quindi l'elemento $x_{ij}$ è la caratteristica $j$ del campione $i$. Per i dati iris $N = 150$ e $d = 4$. Nelle applicazioni della PCA, $N$ è spesso molto più grande di $d$, ma non sempre: un insieme di 100 immagini di $64 \times 64$ pixel ha $N = 100$ e $d = 4096$.

## Centraggio

La [media]{.idx} dei dati è il punto $\mathbf{m} = (\mathbf{x}_1 + \dots + \mathbf{x}_N)/N$. La sua componente $m_j$ è la media della colonna $j$. Per i dati iris,
$$ \mathbf{m} = (5.843,\ 3.057,\ 3.758,\ 1.199) . $$
La PCA studia come i punti si disperdono attorno alla loro media, non dove si trova la media. Quindi il primo passo porta la media nell'origine.

::: definition def:centred-data (Dati centrati)
Sia $X$ una matrice dei dati $N \times d$ con righe $\mathbf{x}_1^{\mathsf T}, \dots, \mathbf{x}_N^{\mathsf T}$ e media $\mathbf{m}$. I **dati centrati** sono la matrice $X_c$, $N \times d$, la cui riga $i$ è $(\mathbf{x}_i - \mathbf{m})^{\mathsf T}$. In forma matriciale,
$$ X_c = X - \mathbf{1}\mathbf{m}^{\mathsf T} , $$ {#eq:pca-centre}
dove $\mathbf{1}$ è il vettore in $\mathbb{R}^N$ con tutti gli elementi uguali a 1.
:::

::: lean def:centred-data
:::

Ogni colonna di $X_c$ ha somma 0, perché gli scarti dalla media hanno somma 0. In simboli, $\mathbf{1}^{\mathsf T}X_c = \mathbf{0}^{\mathsf T}$.

::: example ex:pca-five-points (Cinque punti)
Useremo i cinque punti $(1, 2)$, $(3, 4)$, $(4, 5)$, $(5, 8)$, $(7, 6)$ nel piano per tutto il capitolo. La loro media è $\mathbf{m} = (20/5, 25/5) = (4, 5)$, e
$$ X = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 4 & 5 \\ 5 & 8 \\ 7 & 6 \end{bmatrix}, \qquad X_c = \begin{bmatrix} -3 & -3 \\ -1 & -1 \\ 0 & 0 \\ 1 & 3 \\ 3 & 1 \end{bmatrix} . $$
Ogni colonna di $X_c$ ha somma 0. Il terzo punto è la media, quindi finisce nell'origine.
:::

La @fig:centring mostra il centraggio dei dati iris nel piano di due caratteristiche. La nuvola si sposta, ma la sua forma non cambia.

::: figure fig:centring {fig=a1-centring width=0.95}
(a) I 150 fiori con la lunghezza del petalo e la lunghezza del sepalo in cm, e la loro media $(3.758, 5.843)$ come punto vuoto. (b) Gli stessi fiori dopo il centraggio: la media è nell'origine e la nuvola ha la stessa forma.
:::

Il centraggio è una proiezione. Da ogni colonna $\mathbf{c}$ di $X$ si toglie la sua media per $\mathbf{1}$, e la media di $\mathbf{c}$ è $(\mathbf{1} \cdot \mathbf{c})/N$. Quindi la nuova colonna è $\mathbf{c} - \frac{\mathbf{1} \cdot \mathbf{c}}{\mathbf{1} \cdot \mathbf{1}}\mathbf{1}$, la parte di $\mathbf{c}$ perpendicolare a $\mathbf{1}$. Con la matrice di proiezione della @prop:orth-projection-matrix,
$$ X_c = \Bigl(I - \tfrac1N\mathbf{1}\mathbf{1}^{\mathsf T}\Bigr)X . $$
La matrice tra parentesi è la [matrice di centraggio]{.idx}. Proietta $\mathbb{R}^N$ sul sottospazio dei vettori con somma 0, quindi centrare due volte dà lo stesso risultato di centrare una volta.

In Go, la funzione `Centre` del pacchetto `examples/A1/pca` calcola la media e i dati centrati in due giri sulle righe:

```go file=examples/A1/pca/pca.go region=centre
n, d := len(x), len(x[0])
mean = make([]float64, d)
for _, row := range x {
    for j, v := range row {
        mean[j] += v
    }
}
for j := range mean {
    mean[j] /= float64(n)
}
xc = make(Matrix, n)
for i, row := range x {
    xc[i] = make([]float64, d)
    for j, v := range row {
        xc[i][j] = v - mean[j]
    }
}
return mean, xc
```

## Dispersione e scala

La dispersione di una caratteristica è la sua varianza. La [varianza]{.idx} della colonna $j$ è
$$ s_j^2 = \frac{1}{N - 1}\sum_{i=1}^{N} (x_{ij} - m_j)^2 = \frac{\lVert \text{colonna } j \text{ di } X_c \rVert^2}{N - 1} , $$ {#eq:pca-variance}
e la sua radice quadrata $s_j$ è la [deviazione standard]{.idx}. Per i cinque punti entrambe le colonne di $X_c$ hanno quadrato della lunghezza $9 + 1 + 0 + 1 + 9 = 20$, quindi $s_1^2 = s_2^2 = 20/4 = 5$. Le deviazioni standard delle quattro caratteristiche iris sono $0.828$, $0.436$, $1.765$ e $0.762$ cm. La lunghezza del petalo è quella che varia di più.

La divisione per $N - 1$ e non per $N$ ha un motivo statistico. Gli scarti $x_{ij} - m_j$ sono misurati rispetto alla media degli stessi dati, che è un po' più vicina a loro di quanto lo sia il vero centro della popolazione. Dividere per $N - 1$ corregge, in media, questo effetto. Per l'algebra lineare il fattore non conta: moltiplica tutte le varianze per lo stesso numero e non cambia nessuna direzione.

La varianza dipende dall'unità. Una lunghezza in millimetri è un numero 10 volte più grande della stessa lunghezza in centimetri, e la varianza è 100 volte più grande. Quando le caratteristiche hanno unità diverse, o unità di grandezza diversa, spesso [standardizziamo]{.idx} i dati: dividiamo ogni colonna di $X_c$ per la sua deviazione standard. Ogni colonna dei dati standardizzati ha media 0 e varianza 1, e non ha unità. La @sec:iris mostra quanto questa scelta cambi il risultato della PCA.

::: pitfall pit:pca-units
Il risultato della PCA dipende dalle unità delle caratteristiche. Se una colonna è in grammi e un'altra in chilogrammi, la prima ha $10^6$ volte la varianza della seconda, e la PCA dirà che la prima caratteristica è la più importante. Prima di eseguire la PCA, decidi se le unità sono confrontabili. Se non lo sono, standardizza.
:::

::: check chk:pca-data-matrix
1. Centra i dati $(2, 0)$, $(4, 1)$, $(6, 5)$ e verifica che ogni colonna di $X_c$ ha somma 0.
2. Calcola le varianze delle due caratteristiche di questi tre punti.
3. Una caratteristica ha varianza $4\ \text{cm}^2$. Qual è la sua varianza in millimetri?
:::
