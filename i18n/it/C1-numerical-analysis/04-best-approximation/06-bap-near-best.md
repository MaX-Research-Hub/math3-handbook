---
title: Approssimazione quasi ottima in pratica
source: content/C1-numerical-analysis/04-best-approximation/06-bap-near-best.md
source_hash: "f7b7b099"
translator: agent
reviewed_by: ""
---

L'algoritmo di Remez fornisce il polinomio migliore, ma non è lineare, e ogni passo risolve un sistema denso e cerca punti estremi. L'interpolazione nei punti di Chebyshev costa una somma, oppure una FFT. Quanta accuratezza perde il metodo economico? La @fig:bap-near-best risponde per due funzioni: quasi nessuna.

::: figure fig:bap-near-best {fig=c1-bap-near-best width=0.95}
L'errore migliore $E_n(f)$ (punti pieni) e l'errore massimo dell'interpolante nei punti di Chebyshev (punti vuoti, collegati), in scala logaritmica. Le funzioni sono $e^{x}$ con $n = 1, \dots, 12$ (in nero) e la funzione di Runge con $n$ pari fino a $40$ (in colore). In entrambi i casi gli errori differiscono di un fattore di circa 2 o meno.
:::

## Il limite quasi ottimo

::: proposition prop:bap-near-best (L'interpolazione di Chebyshev è quasi ottima)
Sia $p_n$ l'interpolante di $f \in C[-1, 1]$ nei punti di Chebyshev $\cos(j\pi/n)$, $j = 0, \dots, n$. Allora
$$ \lVert f - p_n \rVert_\infty \le \Bigl( 2 + \frac{2}{\pi} \log(n + 1) \Bigr) E_n(f) . $$ {#eq:bap-near-best}
:::

::: proof
Per la disuguaglianza di Lebesgue (@thm:itp-lebesgue), applicata con l'approssimazione minimax $p^*$, si ha $\lVert f - p_n \rVert_\infty \le (1 + \Lambda_n) E_n(f)$. Per i punti di Chebyshev vale $\Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1$, limite citato nella @sec:itp-runge da [@trefethen2019, Capitolo 15].
:::

::: lean prop:bap-near-best
:::

Il fattore è $4.9$ per $n = 100$, $6.4$ per $n = 1000$ e inferiore a $10$ per $n \le 10^{5}$. Quindi l'interpolazione di Chebyshev perde meno di una cifra decimale rispetto al polinomio migliore dello stesso grado, per ogni $f$ continua. In pratica la perdita è ancora minore. L'esempio Go del pacchetto stampa $E_n(e^{x})$, l'errore dell'interpolante e il loro rapporto:

```text
1  2.7880e-01  5.5760e-01  2.000
2  4.5017e-02  7.8526e-02  1.744
3  5.5284e-03  1.0880e-02  1.968
4  5.4667e-04  1.0660e-03  1.950
5  4.5206e-05  8.9592e-05  1.982
6  3.2109e-06  6.3634e-06  1.982
7  1.9983e-07  3.9737e-07  1.989
8  1.1064e-08  2.2030e-08  1.991
```

Il rapporto tende a 2. Il motivo sta nella dimostrazione del @thm:bap-analytic-decay. Quando i coefficienti decrescono rapidamente, $f - f_n$ è vicino a $a_{n + 1} T_{n + 1}$, che equioscilla, quindi $E_n(f) \approx \lvert a_{n + 1} \rvert$. Nei nodi $T_{n + 1}$ assume i valori di $T_{n - 1}$, quindi $f - p_n$ è vicino a $a_{n + 1} (T_{n + 1} - T_{n - 1})$, il cui valore massimo è vicino a $2 \lvert a_{n + 1} \rvert$. Un caso contrario: per punti equispaziati lo stesso ragionamento dà il fattore $1 + \Lambda_n$ con $\Lambda_n$ che cresce come $2^{n}$, quindi la stima è inutile oltre $n \approx 20$.

## Quanti punti servono?

Il @thm:bap-analytic-decay si traduce in una regola per il grado. Se $f$ è analitica dentro $E_\rho$, l'errore di $p_n$ è circa $\rho^{-n}$, quindi un'accuratezza relativa $\varepsilon$ richiede
$$ n \approx \frac{\log(1/\varepsilon)}{\log \rho} . $$ {#eq:bap-degree}
Per la funzione di Runge con $\varepsilon = 10^{-16}$ questo dà $n \approx 185$, e l'interpolante di grado 182 è il primo con errore inferiore a $10^{-15}$. Per $e^{x}$ l'interpolante di grado 14 ha già errore $8.9 \cdot 10^{-16}$. Per $\lvert x \rvert$ l'errore decresce come $1/n$, e 16 cifre richiederebbero circa $10^{15}$ punti. Funzioni di questo tipo si dividono nel punto che dà problemi, e ogni pezzo è regolare.

## Calcolare con gli interpolanti di Chebyshev

Una volta che $f$ è sostituita da $p_n = \sum_{k = 0}^{n} c_k T_k$ su $[-1, 1]$, molte operazioni diventano operazioni sui coefficienti.

*Valori.* L'algoritmo di Clenshaw valuta la somma senza calcolare le $T_k$. Poni $b_{n + 1} = b_{n + 2} = 0$ e $b_k = c_k + 2x \, b_{k + 1} - b_{k + 2}$ per $k = n, \dots, 1$; allora $p_n(x) = c_0 + x \, b_1 - b_2$. Per vederlo, scrivi $c_k = b_k - 2x b_{k + 1} + b_{k + 2}$ nella somma e usa l'@eq:bap-chebyshev-rec: la somma si cancella a catena e restano solo i termini con $T_0$ e $T_1$ [@clenshaw1955].

```go file=examples/C1/approx/approx.go region=clenshaw
var b1, b2 float64
for k := len(c) - 1; k >= 1; k-- {
    b1, b2 = c[k]+2*x*b1-b2, b1
}
return c[0] + x*b1 - b2
```

*Integrali.* Da $T_k(\cos \theta) = \cos k\theta$ si ricava $\int_{-1}^{1} T_k \, dx = 2/(1 - k^2)$ per $k$ pari e $0$ per $k$ dispari. Quindi $\int_{-1}^{1} p_n \, dx = \sum_{k \text{ pari}} 2 c_k/(1 - k^2)$. Per $e^{x}$ con $n = 14$ ottieni $2.350402387287603$, con errore $4.4 \cdot 10^{-16}$. Questa è la quadratura di Clenshaw-Curtis, l'oggetto di una sezione del Capitolo 6.

*Zeri.* Gli zeri reali di $f$ in $[-1, 1]$ sono approssimati da quelli di $p_n$. Sono gli autovalori di una matrice $n \times n$ costruita con i $c_k$, la matrice colleague, che giacciono in $[-1, 1]$; il Capitolo 9 calcola gli autovalori.

*Remez contro interpolazione.* L'algoritmo di Remez costa $O(n^3)$ operazioni a ogni passo per il sistema denso, e ancora di più per la ricerca dei punti estremi; l'interpolante costa $O(n \log n)$ con la FFT del Capitolo 5. La migliore approssimazione vale il suo costo quando un polinomio viene calcolato una volta e valutato miliardi di volte. Un esempio è la libreria matematica di un computer, dove un limite uniforme sull'errore fa parte della specifica. Per calcolare con le funzioni, l'interpolante è lo strumento migliore.

::: pitfall pit:bap-near-best-factor
«Quasi ottimo» è un enunciato relativo a $E_n(f)$, non una promessa di errori piccoli. Per $\lvert x \rvert$ sia $E_n$ sia l'errore dell'interpolante decrescono come $1/n$. Stima prima la grandezza di $E_n(f)$, dal decadimento dei coefficienti $c_k$, e poi scegli $n$.
:::

::: check chk:bap-near-best
1. Valuta $p(x) = 1 + 2T_1(x) + 3T_2(x)$ in $x = \frac{1}{2}$ con l'algoritmo di Clenshaw e verifica il risultato con $T_2 = 2x^2 - 1$.
2. Una funzione è analitica all'interno di $E_2$. Quale grado dà 12 cifre esatte?
3. Calcola $\int_{-1}^{1} T_2 \, dx$ dalla formula qui sopra e direttamente.
:::
