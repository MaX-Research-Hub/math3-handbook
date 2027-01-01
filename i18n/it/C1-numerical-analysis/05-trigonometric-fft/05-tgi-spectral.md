---
title: Derivazione spettrale
source: content/C1-numerical-analysis/05-trigonometric-fft/05-tgi-spectral.md
source_hash: "c9183d6b"
translator: agent
reviewed_by: ""
---

Un satellite riporta la propria posizione in $N$ istanti equispaziati di un'orbita, e noi vogliamo la sua velocità negli stessi istanti. La differenza centrale $(f_{j + 1} - f_{j - 1})/(2h)$ con $h = 2\pi/N$ ha un errore dell'ordine di $h^{2}$. Con 64 campioni di $e^{\sin x}$ è ancora sbagliata alla terza cifra. L'interpolante trigonometrico suggerisce un altro metodo: derivare l'interpolante e valutare la derivata nei punti.

## La derivata dell'interpolante

Sia $N = 2n$ pari. Differenziando @eq:tgi-interpolant termine per termine si ottiene
$$ p'(x) = \sum_{k = -n + 1}^{n - 1} ik \, \tilde{c}_k \, e^{ikx} - n \tilde{c}_n \sin nx . $$
Nei punti $\sin nx_j = \sin \pi j = 0$, quindi l'ultimo termine si annulla. Calcolare i valori $p'(x_j)$ a partire dai campioni in questo modo è la **derivazione spettrale**, e il risultato è la derivata spettrale dei campioni.

::: proposition prop:tgi-spectral-derivative (Derivata spettrale)
Sia $N = 2n$ e $h = 2\pi/N$. I valori $w_j = p'(x_j)$ della derivata dell'interpolante trigonometrico sono
$$ w_j = \sum_{k = 0}^{N - 1} d_k \, \tilde{c}_k \, \omega^{jk}, \qquad d_k = \begin{cases} ik & 0 \le k < n , \\ 0 & k = n , \\ i(k - N) & n < k < N . \end{cases} $$ {#eq:tgi-spectral-transform}
In forma matriciale, $w = D f$ con
$$ D_{jl} = \frac{1}{2} (-1)^{j - l} \cot \frac{(j - l) h}{2} \quad (j \ne l), \qquad D_{jj} = 0 . $$ {#eq:tgi-spectral-matrix}
:::

::: proof
La prima formula è la derivata qui sopra, con l'indice $k < 0$ memorizzato in $k + N$ come nella @prop:tgi-inverse. Per la matrice, prendi come campioni il versore $e_l$. Per linearità $p = \sum_l f_l S(x - x_l)$, dove $S$ è l'interpolante di $(1, 0, \dots, 0)$. I suoi coefficienti sono tutti $\tilde{c}_k = 1/N$, quindi
$$ S(x) = \frac{1}{N} \Bigl( \sum_{k = -n + 1}^{n - 1} e^{ikx} + \cos nx \Bigr) = \frac{1}{N} \Bigl( \frac{\sin (n - \frac{1}{2}) x}{\sin \frac{x}{2}} + \cos nx \Bigr) = \frac{1}{N} \sin nx \cot \frac{x}{2} , $$
dove il passaggio intermedio somma una serie geometrica e l'ultimo usa $\sin (n - \frac{1}{2}) x = \sin nx \cos \frac{x}{2} - \cos nx \sin \frac{x}{2}$. Allora $D_{jl} = S'(x_j - x_l)$. Per $x = mh$ con $m \ne 0$, $\sin nx = \sin \pi m = 0$ e $\cos nx = (-1)^{m}$, quindi resta solo il termine con $\frac{d}{dx} \sin nx$: $S'(mh) = \frac{1}{N} n (-1)^{m} \cot \frac{mh}{2} = \frac{1}{2} (-1)^{m} \cot \frac{mh}{2}$. Per $m = 0$, $S$ è pari, quindi $S'(0) = 0$.
:::

::: lean prop:tgi-spectral-derivative
:::

Per $N = 4$, $h = \pi/2$, e l'@eq:tgi-spectral-matrix dà le righe $D_{0,\cdot} = (0, \frac{1}{2}, 0, -\frac{1}{2})$ e le loro traslazioni cicliche. Quindi la derivata spettrale è $(f_{j + 1} - f_{j - 1})/2$, mentre la differenza centrale divide per $2h = \pi$. Per $\sin x$, con campioni $(0, 1, 0, -1)$, la formula spettrale dà $(1, 0, -1, 0)$, i valori esatti di $\cos x$. La differenza centrale dà $2/\pi$ volte questi.

La matrice è densa e ogni riga usa tutti i campioni. Applicarla costa $N^{2}$ operazioni, mentre l'@eq:tgi-spectral-transform costa due FFT e $N$ prodotti. La funzione Go usa le trasformate:

```go file=examples/C1/fourier/fourier.go region=spectral-derivative
n := len(v)
F := make([]complex128, n)
for j := range v {
    F[j] = complex(v[j], 0)
}
FFT(F)
for k := 0; k < n; k++ {
    switch {
    case k < n/2:
        F[k] *= complex(0, float64(k)) // multiply c_k by ik
    case k == n/2:
        F[k] = 0 // the halved top term cos(Nx/2) has derivative 0 at the points
    default:
        F[k] *= complex(0, float64(k-n)) // index k stands for k - N
    }
}
IFFT(F)
d := make([]float64, n)
for j := range d {
    d[j] = real(F[j])
}
return d
```

## Accuratezza

Lo stesso ragionamento che ha portato all'@eq:tgi-alias-bound mostra che l'errore della derivata è al più $2 \sum_{\lvert k \rvert \ge N/2} \lvert k \rvert \lvert c_k \rvert$. Se $f$ è analitica in una striscia, il fattore aggiuntivo $\lvert k \rvert$ non cambia la velocità geometrica di convergenza. L'esempio Go del pacchetto stampa l'errore massimo di entrambi i metodi per $f(x) = e^{\sin x}$:

```text
N    spectral  central
8    4.3e-03   3.4e-01
16   1.8e-07   9.4e-02
32   4.7e-15   2.6e-02
64   1.2e-14   6.5e-03
```

Raddoppiando $N$ la differenza centrale divide l'errore per 4, come prevede $h^{2}$. L'errore spettrale a ogni raddoppio si eleva all'incirca al quadrato, finché non raggiunge il livello di arrotondamento per $N = 32$. La @fig:tgi-spectral mostra l'intero intervallo e aggiunge la differenza di ordine 4, $(-f_{j + 2} + 8 f_{j + 1} - 8 f_{j - 1} + f_{j - 2})/(12h)$.

::: figure fig:tgi-spectral {fig=c1-tgi-spectral width=0.95}
L'errore massimo della derivata di $e^{\sin x}$ su $N$ punti, $N = 4, 6, \dots, 64$, in scala logaritmica sui due assi. Le curve sono la differenza centrale di ordine 2 (in nero), la differenza di ordine 4 (linea tratteggiata, cerchi vuoti) e la derivata spettrale (in colore). Le differenze seguono rette di pendenza $-2$ e $-4$. L'errore spettrale decresce più in fretta e raggiunge $10^{-14}$ a $N = 32$.
:::

## Il rumore e il taglio delle frequenze

Il fattore $ik$ nell'@eq:tgi-spectral-transform rende più grandi le alte frequenze. Se i campioni contengono rumore di ampiezza $\varepsilon$, il rumore nella derivata cresce come $\varepsilon N$. Un caso contrario: aggiungi rumore casuale di ampiezza $10^{-6}$ ai campioni di $e^{\sin x}$. Con $N = 256$ la derivata spettrale ha allora un errore di $2.3 \cdot 10^{-4}$, peggiore di quello per $N = 64$, dove è $4.1 \cdot 10^{-5}$. Più dati hanno dato un risultato peggiore.

Il rimedio è tagliare le alte frequenze prima di derivare: poni $\tilde{c}_k = 0$ per $\lvert k \rvert > K$. I coefficienti di $e^{\sin x}$ scendono sotto $10^{-15}$ intorno a $k = 16$, e con $K = 16$ l'errore per $N = 256$ scende a $9.8 \cdot 10^{-6}$. La scelta di $K$ è un compromesso tra l'errore del taglio e l'amplificazione del rumore.

::: pitfall pit:tgi-second-derivative
Per la derivata prima il coefficiente $\tilde{c}_{N/2}$ viene moltiplicato per 0. Per la derivata seconda non deve accadere: $\frac{d^2}{dx^2} \cos nx = -n^{2} \cos nx$, e $\cos nx_j = (-1)^{j} \ne 0$. Quindi la derivata seconda moltiplica $\tilde{c}_k$ per $-k^{2}$ per ogni $k$, con $-n^{2}$ per $k = n$. Applicare due volte la derivata prima produce una matrice diversa, $D^{2}$, che perde la frequenza più alta.
:::

::: check chk:tgi-spectral
1. Usa l'@eq:tgi-spectral-transform per trovare la derivata spettrale dei campioni di $\cos 2x$ su $N = 8$ punti.
2. Scrivi la seconda riga di $D$ per $N = 4$.
3. Con rumore di ampiezza $10^{-8}$ e $N = 1024$, quanto vale all'incirca il rumore nella derivata spettrale?
:::
