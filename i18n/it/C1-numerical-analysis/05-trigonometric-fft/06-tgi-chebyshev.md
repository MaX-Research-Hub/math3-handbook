---
title: I coefficienti di Chebyshev con la FFT
source: content/C1-numerical-analysis/05-trigonometric-fft/06-tgi-chebyshev.md
source_hash: "eb459137"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha calcolato i coefficienti $c_0, \dots, c_n$ dell'interpolante di Chebyshev con la somma dell'@eq:bap-coeff-sum, al costo di $O(n^{2})$ operazioni. Per $n = 10^{4}$, un grado che si incontra per funzioni con molti dettagli, questo significa $10^{8}$ coseni e prodotti. La sostituzione $x = \cos \theta$ trasforma il problema nell'interpolazione trigonometrica di questo capitolo, e la FFT svolge il lavoro in $O(n \log n)$.

## Dall'intervallo alla circonferenza

Sia $f$ continua su $[-1, 1]$ e poni $F(\theta) = f(\cos \theta)$. Allora $F$ è periodica di periodo $2\pi$ e pari, $F(-\theta) = F(\theta)$. I punti di Chebyshev $x_j = \cos(j\pi/n)$ della @def:itp-chebyshev-points sono le immagini degli angoli equispaziati $\theta_j = j\pi/n$, come mostra la @fig:tgi-chebyshev.

::: figure fig:tgi-chebyshev {fig=c1-tgi-chebyshev width=0.85}
L'applicazione $x = \cos \theta$. I 9 angoli $\theta_j = j\pi/8$, equispaziati sulla semicirconferenza superiore della circonferenza goniometrica, si proiettano sui punti di Chebyshev $x_j = \cos \theta_j$ su $[-1, 1]$ (in colore). La distanza tra i punti è $1 - \cos \frac{\pi}{8} = 0.076$ agli estremi e $0.38$ al centro.
:::

Estendi gli angoli all'intera circonferenza: $\theta_j = j\pi/n$ per $j = 0, \dots, 2n - 1$, che sono gli $N = 2n$ punti equispaziati dell'@eq:tgi-points. I campioni $g_j = F(\theta_j)$ soddisfano $g_{2n - j} = g_j$, poiché $\cos(2\pi - \theta) = \cos \theta$. Quindi gli $n + 1$ valori di $f$ nei punti di Chebyshev forniscono i $2n$ campioni di $F$ sulla circonferenza. L'interpolante trigonometrico di questi campioni contiene solo coseni, e $\cos k\theta = T_k(\cos \theta)$. È quindi un polinomio in $x = \cos \theta$ di grado $n$, che assume i valori $f(x_j)$. Per l'unicità del Capitolo 3 coincide con l'interpolante di Chebyshev. In altre parole, l'interpolazione di Chebyshev su $[-1, 1]$ è l'interpolazione trigonometrica di $F$ sulla circonferenza. Il fenomeno di Runge non si presenta, per la stessa ragione per cui i punti equispaziati vanno bene per le funzioni periodiche.

## La trasformata dei coseni

La trasformata di una successione pari è una somma di coseni.

::: definition def:tgi-dct (Trasformata discreta dei coseni)
La **trasformata discreta dei coseni** dei numeri reali $y_0, \dots, y_n$ è l'elenco
$$ Y_k = \sum_{j = 0}^{n}{}'' \, y_j \cos \frac{jk\pi}{n}, \qquad k = 0, \dots, n , $$
dove i due apici indicano che si dimezzano i termini con $j = 0$ e $j = n$.
:::

::: lean def:tgi-dct
:::

Altre trasformate dei coseni collocano i campioni nei punti intermedi $(j + \frac{1}{2})\pi/n$; il formato JPEG per le immagini ne usa una di queste.

::: proposition prop:tgi-chebyshev-dct (I coefficienti di Chebyshev mediante una FFT)
Sia $g_j = f(\cos(j\pi/n))$ per $j = 0, \dots, n$, esteso con $g_{2n - j} = g_j$ a $j = 0, \dots, 2n - 1$, e sia $G$ la trasformata non normalizzata di lunghezza $2n$ di $g$. Allora $G_k = 2 Y_k$ è reale, dove $Y$ è la trasformata discreta dei coseni di $g_0, \dots, g_n$. I coefficienti dell'@eq:bap-coeff-sum sono $c_k = G_k/n$ per $0 < k < n$, e $c_0 = G_0/(2n)$, $c_n = G_n/(2n)$.
:::

::: proof
Qui $\omega_{2n}^{-jk} = e^{-ijk\pi/n}$. Nella somma $G_k = \sum_{j = 0}^{2n - 1} g_j e^{-ijk\pi/n}$ accoppia il termine $j$ con il termine $2n - j$ per $1 \le j \le n - 1$. Poiché $g_{2n - j} = g_j$ ed $e^{-i(2n - j)k\pi/n} = e^{ijk\pi/n}$, la coppia dà $2 g_j \cos(jk\pi/n)$. I termini non accoppiati sono $j = 0$, che dà $g_0$, e $j = n$, che dà $g_n \cos k\pi$. Quindi $G_k = 2 \sum''_{j} g_j \cos(jk\pi/n) = 2 Y_k$. Confrontando con l'@eq:bap-coeff-sum, che è $c_k = \frac{2}{n} Y_k$ con $c_0$ e $c_n$ dimezzati, si ottiene l'enunciato.
:::

::: lean prop:tgi-chebyshev-dct
:::

La funzione Go costruisce la successione pari, chiama la FFT e legge le parti reali:

```go file=examples/C1/fourier/fourier.go region=chebyshev-coeffs-fft
g := make([]complex128, 2*n) // g_j = f(cos(j pi/n)), an even sequence of period 2n
for j := 0; j <= n; j++ {
    g[j] = complex(f(math.Cos(float64(j)*math.Pi/float64(n))), 0)
}
for j := n + 1; j < 2*n; j++ {
    g[j] = g[2*n-j]
}
FFT(g)
a := make([]float64, n+1)
for k := 0; k <= n; k++ {
    a[k] = real(g[k]) / float64(n)
}
a[0] /= 2
a[n] /= 2
return a
```

Il test del pacchetto lo verifica in due modi. Per un polinomio di grado $n$ restituisce i coefficienti esatti. Per $e^{x}$ con $n = 16$ i coefficienti coincidono con $2 I_k(1)$ della @sec:bap-series entro $10^{-15}$.

## Costo

La FFT di lunghezza $2n$ costa $n \log_2 (2n)$ moltiplicazioni, contro $(n + 1)^{2}$ per la somma diretta: per $n = 2^{14}$, circa $2.5 \cdot 10^{5}$ contro $2.7 \cdot 10^{8}$. La FFT complessa di una successione reale pari fa lavoro inutile: le trasformate apposite, reali e dei coseni, risparmiano un fattore circa 4; l'@exr:tgi-dct-half-length ne costruisce una. Il percorso inverso, dai $c_k$ ai valori $f(x_j)$, è la stessa somma dei coseni con $j$ e $k$ scambiati.

Un caso contrario: i valori in punti equispaziati $x_j = -1 + 2j/n$ danno campioni di $F$ in angoli $\arccos x_j$ che non sono equispaziati, e nessuna FFT si applica. Inoltre il Capitolo 3 ha mostrato che in questi punti il polinomio interpolatore è instabile.

::: pitfall pit:tgi-chebyshev-kind
I punti di Chebyshev del Capitolo 3 includono gli estremi $\pm 1$. Alcuni programmi usano invece gli zeri di $T_{n + 1}$, $\cos((2j + 1)\pi/(2n + 2))$, che corrispondono ad angoli nei punti intermedi. I loro coefficienti si ottengono dall'altro tipo di trasformata dei coseni, senza termini dimezzati. Mescolare i punti di un tipo con la formula dell'altro produce coefficienti errati senza alcun avviso, quindi verifica un programma su un polinomio a coefficienti noti.
:::

::: check chk:tgi-chebyshev
1. Per $n = 2$, scrivi la successione pari $g$ di lunghezza 4 per $f(x) = x^2$ e calcola la sua trasformata.
2. Ricava i coefficienti di $x^2 = \frac{1}{2} T_0 + \frac{1}{2} T_2$ dalla tua risposta con la @prop:tgi-chebyshev-dct.
3. Perché la trasformata $G$ di una successione reale pari è reale?
:::
