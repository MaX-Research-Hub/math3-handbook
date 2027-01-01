---
title: Convoluzione
source: content/C1-numerical-analysis/05-trigonometric-fft/04-tgi-convolution.md
source_hash: "3a4c74da"
translator: agent
reviewed_by: ""
---

Moltiplica $a(x) = 1 + 2x + 3x^2$ per $b(x) = 4 + 5x$. Il coefficiente di $x^{j}$ nel prodotto è $\sum_m a_m b_{j - m}$, una somma su tutti i modi di scrivere $j$ come $m + (j - m)$:
$$ (1 + 2x + 3x^2)(4 + 5x) = 4 + 13x + 22x^2 + 15x^3 . $$
Con il filtro $b = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$ la stessa somma è una media mobile di un segnale $a$. È la convoluzione di $a$ e $b$. Per liste di lunghezze $L$ e $M$ essa ha lunghezza $L + M - 1$ e costa $LM$ moltiplicazioni. Questa sezione la calcola con tre FFT.

## Convoluzione circolare

La trasformata tratta il proprio ingresso come periodico, quindi le si adatta bene una forma periodica della somma.

::: definition def:tgi-circular-convolution (Convoluzione circolare)
La **convoluzione circolare** di $a, b \in \mathbb{C}^{N}$ è il vettore $a \circledast b \in \mathbb{C}^{N}$ con elementi
$$ (a \circledast b)_j = \sum_{m = 0}^{N - 1} a_m \, b_{(j - m) \bmod N}, \qquad j = 0, \dots, N - 1 . $$
:::

::: lean def:tgi-circular-convolution
:::

L'indice di $b$ riprende dall'inizio del vettore quando raggiunge la fine. Per $N = 4$, $(a \circledast b)_0 = a_0 b_0 + a_1 b_3 + a_2 b_2 + a_3 b_1$. Il prodotto è commutativo, poiché la sostituzione $m \mapsto j - m$ scambia i ruoli di $a$ e $b$. In forma matriciale $a \circledast b = C b$, dove $C$ è la matrice circolante la cui colonna $m$ è $a$ traslata ciclicamente verso il basso di $m$ posizioni.

Scrivi $\hat{a}$ per la trasformata non normalizzata di $a$, come nell'@eq:tgi-coefficients.

::: theorem thm:tgi-convolution (Teorema della convoluzione)
Per $a, b \in \mathbb{C}^{N}$, la trasformata della convoluzione circolare è il prodotto elemento per elemento delle trasformate:
$$ \widehat{a \circledast b}_k = \hat{a}_k \, \hat{b}_k, \qquad k = 0, \dots, N - 1 . $$ {#eq:tgi-convolution}
:::

::: proof
Poni $l = (j - m) \bmod N$. Al variare di $j$ su $0, \dots, N - 1$ a $m$ fissato, lo stesso vale per $l$, e $\omega^{-jk} = \omega^{-mk} \omega^{-lk}$ perché $j \equiv m + l \pmod N$. Quindi
$$ \widehat{a \circledast b}_k = \sum_{j} \sum_{m} a_m b_{(j - m) \bmod N} \, \omega^{-jk} = \sum_{m} a_m \omega^{-mk} \sum_{l} b_l \, \omega^{-lk} = \hat{a}_k \hat{b}_k . $$
:::

::: lean thm:tgi-convolution
:::

Questo risultato è il **teorema della convoluzione**. Con la @prop:tgi-inverse fornisce un algoritmo: trasforma $a$ e $b$, moltiplica le trasformate elemento per elemento e trasforma di nuovo. Per $N = 2^{p}$ sono tre FFT e $N$ prodotti, circa $\frac{3}{2} N \log_2 N + N$ moltiplicazioni complesse contro $N^{2}$ per la somma. Nel linguaggio delle matrici, la base di Fourier diagonalizza ogni matrice circolante, e $\hat{a}$ elenca i suoi autovalori.

## Convoluzione lineare con riempimento con zeri

Il prodotto tra polinomi è una convoluzione lineare, in cui gli indici non ricominciano. Quella circolare mescola la fine del risultato con l'inizio. La @fig:tgi-convolution mostra entrambe per un segnale di 16 campioni e la media mobile.

::: figure fig:tgi-convolution {fig=c1-tgi-convolution width=0.95}
(a) Un segnale $a$ di lunghezza 16, con $a_j = 1$ per $j = 10, \dots, 15$, e il filtro $b = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$ (in colore). (b) La convoluzione circolare di lunghezza 16: gli ultimi tre valori del segnale smussato, $\frac{3}{4}, \frac{1}{2}, \frac{1}{4}$, sono finiti in $j = 0, 1, 2$. (c) La convoluzione lineare di lunghezza 19, calcolata con riempimento con zeri a 32: gli stessi valori si trovano in $j = 16, 17, 18$.
:::

Il rimedio è allungare i vettori quanto basta perché niente arrivi alla fine.

::: proposition prop:tgi-zero-padding (Riempimento con zeri)
Sia $a$ di lunghezza $L$ e $b$ di lunghezza $M$, e sia $N \ge L + M - 1$. Estendi entrambi con zeri fino alla lunghezza $N$; questo è il **riempimento con zeri**. Allora le prime $L + M - 1$ componenti della convoluzione circolare dei vettori estesi sono la convoluzione lineare $\sum_m a_m b_{j - m}$ di $a$ e $b$, e le altre componenti sono nulle.
:::

::: proof
Fissa $j$ con $0 \le j \le N - 1$. Un termine $a_m b_{(j - m) \bmod N}$ con $m \ge L$ è nullo. Per $m < L$ e $m > j$ l'indice $(j - m) \bmod N = N + j - m$ è almeno $N - L + 1 \ge M$, e lì il vettore $b$ esteso è nullo. I termini rimanenti hanno $0 \le j - m$, senza ricominciare dall'inizio, e sono i termini della convoluzione lineare. Per $j \ge L + M - 1$ ciascuno di essi ha $j - m \ge M$, quindi tutti si annullano.
:::

::: lean prop:tgi-zero-padding
:::

La funzione Go estende alla minima potenza di 2 che è almeno $L + M - 1$ e chiama la convoluzione circolare:

```go file=examples/C1/fourier/fourier.go region=convolve
m := len(a) + len(b) - 1
n := 1
for n < m {
    n *= 2 // the padded length: a power of 2 that is at least m
}
pa, pb := make([]float64, n), make([]float64, n)
copy(pa, a)
copy(pb, b)
return Circular(pa, pb)[:m]
```

Per due liste di lunghezza 1000 la somma richiede $10^{6}$ moltiplicazioni, mentre la via FFT richiede circa $3.6 \cdot 10^{4}$. Per un filtro di 4 valori la somma diretta è più conveniente.

## Interi lunghi

Un intero è un polinomio valutato nella propria base: $123 = 3 + 2 \cdot 10 + 1 \cdot 10^{2}$. Per moltiplicare interi, calcola la convoluzione delle loro cifre, dalla meno significativa alla più significativa, e poi fai i riporti. Per $123 \times 45$, la convoluzione di $(3, 2, 1)$ e $(5, 4)$ è $(15, 22, 13, 4)$. Facendo i riporti da sinistra si ottengono le cifre $5$, $22 + 1 = 23 \to 3$, $13 + 2 = 15 \to 5$ e $4 + 1 = 5$, quindi $123 \times 45 = 5535$.

La funzione Go `Multiply` usa blocchi di 3 cifre decimali, base 1000, fa la convoluzione dei blocchi con la FFT, arrotonda ogni elemento all'intero più vicino e fa i riporti. Per numeri di $n$ cifre il metodo scolastico costa $O(n^{2})$ prodotti tra cifre, mentre il metodo FFT costa $O(n \log n)$ operazioni in virgola mobile. Il test del pacchetto lo confronta con il pacchetto `math/big` di Go per numeri fino a 10 000 cifre. Schönhage e Strassen [@schonhage1971] hanno reso esatto il metodo con l'aritmetica modulo $2^{K} + 1$ al posto dei numeri complessi, al costo di $O(n \log n \log \log n)$ operazioni sui bit. Harvey e van der Hoeven [@harvey2021] hanno raggiunto $O(n \log n)$.

::: pitfall pit:tgi-convolution-rounding
La FFT calcola la convoluzione di interi in virgola mobile, e il metodo è esatto solo se ogni elemento viene arrotondato all'intero corretto, cioè se il suo errore è inferiore a $\frac{1}{2}$. Gli elementi crescono come $n B^{2}$ per $n$ blocchi in base $B$, e i loro errori di arrotondamento crescono con loro. Per due numeri casuali di 10 000 cifre in base 1000, con $3334$ blocchi ciascuno, gli elementi raggiungono circa $8 \cdot 10^{8}$ e gli errori misurati sono circa $2 \cdot 10^{-7}$. In base $10^{6}$ gli stessi numeri danno elementi vicini a $4 \cdot 10^{14}$ ed errori di $0.14$, troppo vicini a $\frac{1}{2}$, e numeri un po' più lunghi fanno fallire l'arrotondamento. Controlla la grandezza dei numeri prima di scegliere la base.
:::

::: check chk:tgi-convolution
1. Calcola $(1, 0, 0, 0) \circledast b$ e $(0, 1, 0, 0) \circledast b$ per $b = (b_0, b_1, b_2, b_3)$.
2. Qual è la trasformata di $(1, 0, \dots, 0)$, e che cosa dice l'@eq:tgi-convolution al riguardo?
3. Quale $N$ sceglie la funzione Go per liste di lunghezze 100 e 29?
:::
