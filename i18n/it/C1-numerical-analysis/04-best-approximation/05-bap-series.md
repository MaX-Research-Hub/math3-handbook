---
title: Serie di Chebyshev
source: content/C1-numerical-analysis/04-best-approximation/05-bap-series.md
source_hash: "8a126d02"
translator: agent
reviewed_by: ""
---

Quanto rapidamente decresce $E_n(f)$? Per $e^{x}$ l'esempio Go della @sec:bap-near-best dà $E_8 = 1.1 \cdot 10^{-8}$; per $\lvert x \rvert$ abbiamo trovato $E_{10} = 0.028$. La funzione di Runge $1/(1 + 25 x^2)$ è analitica su tutta la retta reale, eppure i suoi errori decrescono molto più lentamente di quelli di $e^{x}$. I coefficienti di uno sviluppo in polinomi di Chebyshev mostrano a colpo d'occhio tutte e tre le velocità, come mostra la @fig:bap-coefficients.

::: figure fig:bap-coefficients (Coefficienti di Chebyshev) {fig=c1-bap-coefficients width=0.95}
I coefficienti di Chebyshev $\lvert a_k \rvert$ in funzione di $k$, in scala logaritmica, per $e^{x}$ (punti neri), la funzione di Runge $1/(1 + 25 x^2)$ (in colore) e $\lvert x \rvert$ (cerchi vuoti). I coefficienti dispari delle due funzioni pari sono $0$ e non sono disegnati. I coefficienti di $e^{x}$ raggiungono $10^{-15}$ per $k = 14$, quelli della funzione di Runge seguono la retta tratteggiata $\rho^{-k}$ con $\rho = 1.2198$, e quelli di $\lvert x \rvert$ decrescono come $k^{-2}$.
:::

## La serie

Con $x = \cos \theta$ una funzione $f \in C[-1, 1]$ diventa $F(\theta) = f(\cos \theta)$, che è pari e $2\pi$-periodica. La sua serie di Fourier contiene solo coseni, e $\cos k\theta = T_k(x)$.

::: definition def:bap-chebyshev-series (Serie di Chebyshev)
I coefficienti di Chebyshev di $f \in C[-1, 1]$ sono
$$ a_k = \frac{2}{\pi} \int_{-1}^{1} \frac{f(x) T_k(x)}{\sqrt{1 - x^2}} \, dx = \frac{2}{\pi} \int_0^{\pi} f(\cos \theta) \cos k\theta \, d\theta \qquad (k \ge 1) , $$ {#eq:bap-cheb-coeff}
e $a_0$ è la metà di questa espressione con $k = 0$. La **serie di Chebyshev** di $f$ è $\sum_{k \ge 0} a_k T_k(x)$, e $f_n = \sum_{k = 0}^{n} a_k T_k$ è la sua troncatura di grado $n$.
:::

::: lean def:bap-chebyshev-series
:::

Gli $a_k$ sono i [[fourier-coefficient|coefficienti di Fourier]] di $F$, la forma continua di quelli discreti di A1 (@def:fourier-coefficient). Per l'@eq:bap-chebyshev-orth sono anche i coefficienti dell'@eq:bap-ls-orth per la base ortogonale $T_k$, quindi $f_n$ è la migliore approssimazione di grado $n$ nella norma 2 con peso $(1 - x^2)^{-1/2}$. Per esempio, $a_k = 2 I_k(1)$ per $e^{x}$, con la funzione di Bessel $I_k$:
$$ e^{x} = 1.2661 + 1.1303 \, T_1(x) + 0.2715 \, T_2(x) + 0.0443 \, T_3(x) + 0.0055 \, T_4(x) + \cdots . $$
Un caso contrario: i coefficienti di Taylor di $e^{x}$, $1, 1, \frac{1}{2}, \frac{1}{6}, \frac{1}{24}$, decrescono più lentamente. La serie di Taylor è lo sviluppo migliore vicino a un punto, mentre la serie di Chebyshev distribuisce l'accuratezza su tutto l'intervallo.

In pratica calcoliamo i coefficienti da campioni. La regola dei trapezi in $\theta$ con gli $n + 1$ punti $\theta_j = j\pi/n$ dà
$$ c_k = \frac{2}{n} \sum_{j = 0}^{n}{}'' f(\cos \theta_j) \cos k\theta_j , $$ {#eq:bap-coeff-sum}
dove i due apici indicano che si dimezzano i termini con $j = 0$ e $j = n$; anche $c_0$ e $c_n$ vanno dimezzati. Per l'ortogonalità discreta dei coseni nei punti $\theta_j$, questi sono esattamente i coefficienti dell'interpolante di $f$ nei punti di Chebyshev: $\sum_k c_k T_k$ assume i valori $f(\cos \theta_j)$. La funzione Go esegue la somma direttamente, con $O(n^2)$ operazioni; il Capitolo 5 la esegue in $O(n \log n)$ con la FFT.

```go file=examples/C1/approx/approx.go region=chebyshev-coeffs
fx := make([]float64, n+1)
for j := range fx {
    fx[j] = f(math.Cos(float64(j) * math.Pi / float64(n)))
}
c := make([]float64, n+1)
for k := 0; k <= n; k++ {
    s := 0.0
    for j := 0; j <= n; j++ {
        term := fx[j] * math.Cos(float64(j*k)*math.Pi/float64(n))
        if j == 0 || j == n {
            term /= 2 // the end points count half
        }
        s += term
    }
    c[k] = 2 * s / float64(n)
}
c[0] /= 2
c[n] /= 2
return c
```

## Decadimento e regolarità

La prima velocità riguarda le funzioni con un numero finito di derivate. Per una funzione $g$ continua e derivabile su $[-1, 1]$ tranne in un numero finito di punti, dove può presentare salti, indichiamo con $V(g)$ la quantità $\int_{-1}^{1} \lvert g' \rvert \, dx$ aumentata della somma delle entità dei salti. Questa è la variazione totale di $g$.

::: proposition prop:bap-bv-decay (Decadimento per regolarità limitata) {lean="none: Mathlib has no Chebyshev series, and the proof needs integration by parts against a function of bounded variation"}
Sia $\nu \ge 0$, siano $f, f', \dots, f^{(\nu - 1)}$ continue su $[-1, 1]$, e sia $f^{(\nu)}$ del tipo descritto sopra con variazione totale $V$. Allora per $k > \nu$
$$ \lvert a_k \rvert \le \frac{2V}{\pi \, k (k - 1) \cdots (k - \nu)} . $$
:::

::: proof
Dimostriamo il caso $\nu = 0$; il caso $\nu = 1$ è un esercizio e il caso generale è [@trefethen2019, Teorema 7.1]. Sia $G(\theta) = f(\cos \theta)$ e siano $0 < \theta_1 < \dots < \theta_m < \pi$ le immagini dei punti in cui $f$ salta o in cui $f'$ non esiste. Su ogni tratto tra loro integriamo per parti:
$$ \int G(\theta) \cos k\theta \, d\theta = \Bigl[ G(\theta) \frac{\sin k\theta}{k} \Bigr] - \frac{1}{k} \int G'(\theta) \sin k\theta \, d\theta . $$
In $\theta = 0$ e $\theta = \pi$ il seno vale $0$, quindi i termini di bordo danno in somma $-\frac{1}{k} \sum_i J_i \sin k\theta_i$, dove $J_i$ è il salto di $G$ in $\theta_i$. Poiché $\lvert \sin \rvert \le 1$,
$$ \lvert a_k \rvert \le \frac{2}{\pi k} \Bigl( \sum_i \lvert J_i \rvert + \int_0^{\pi} \lvert G'(\theta) \rvert \, d\theta \Bigr) = \frac{2V}{\pi k} . $$
L'ultimo passaggio vale perché $x = \cos \theta$ è monotona: i salti sono gli stessi, e $\int_0^{\pi} \lvert G' \rvert \, d\theta = \int_{-1}^{1} \lvert f' \rvert \, dx$.
:::

Per $\lvert x \rvert$ possiamo prendere $\nu = 1$: la derivata è $\operatorname{sign} x$, con un salto di entità $2$ e $V = 2$. La stima è $4/(\pi k (k - 1))$, e i veri coefficienti pari hanno entità $4/(\pi (k^2 - 1))$. Con $\nu = 0$ la stima darebbe soltanto $4/(\pi k)$.

## Funzioni analitiche

La funzione di Runge è regolare su $[-1, 1]$, ma i suoi coefficienti decrescono soltanto alla velocità geometrica $\rho^{-k}$. La velocità è determinata dai poli $\pm i/5$ nel piano complesso, attraverso le curve seguenti.

::: definition def:bap-bernstein-ellipse (Ellisse di Bernstein)
Per $\rho > 1$ l'**ellisse di Bernstein** $E_\rho$ è l'immagine della circonferenza $\lvert z \rvert = \rho$ con l'applicazione $x = \frac{1}{2}(z + z^{-1})$. È un'ellisse con fuochi $\pm 1$ e semiassi $\frac{1}{2}(\rho + \rho^{-1})$ e $\frac{1}{2}(\rho - \rho^{-1})$.
:::

::: lean def:bap-bernstein-ellipse
:::

L'applicazione manda la circonferenza goniometrica su $[-1, 1]$, percorso due volte, e la corona circolare $1 < \lvert z \rvert < \rho$ sulla regione interna a $E_\rho$ meno l'intervallo. Un punto $x_0$ appartiene a $E_\rho$ per $\rho = \lvert x_0 + \sqrt{x_0^2 - 1} \rvert$, scegliendo la radice in modo che questa sia almeno $1$. Per $x_0 = i/5$ questo dà $\rho = \frac{1}{5} + \sqrt{1.04} = 1.2198$, come mostra la @fig:bap-bernstein-ellipses.

::: figure fig:bap-bernstein-ellipses (Ellissi di Bernstein) {fig=c1-bap-bernstein-ellipses width=0.7}
Ellissi di Bernstein $E_\rho$ per $\rho = 1.22$, $1.5$ e $2$ attorno all'intervallo $[-1, 1]$ (linea spessa). I poli $\pm i/5$ della funzione di Runge (punti) appartengono all'ellisse con $\rho = 1.2198$ (in colore).
:::

::: theorem thm:bap-analytic-decay (Decadimento per funzioni analitiche) {lean="none: the proof needs Chebyshev series and a contour integral on the Bernstein ellipse, which Mathlib does not have"}
Sia $f$ analitica nella regione aperta limitata da $E_\rho$, con $\lvert f \rvert \le M$ in quella regione. Allora
1. $\lvert a_k \rvert \le 2M \rho^{-k}$ per $k \ge 1$;
2. $\lVert f - f_n \rVert_\infty \le \dfrac{2M \rho^{-n}}{\rho - 1}$ per la troncatura $f_n$;
3. $\lVert f - p_n \rVert_\infty \le \dfrac{4M \rho^{-n}}{\rho - 1}$ per l'interpolante $p_n$ nei punti di Chebyshev $\cos(j\pi/n)$.
:::

::: proof
1. La funzione $\Phi(z) = f\bigl( \frac{1}{2}(z + z^{-1}) \bigr)$ è analitica nella corona circolare $\rho^{-1} < \lvert z \rvert < \rho$, con $\lvert \Phi \rvert \le M$ e $\Phi(z) = \Phi(1/z)$. Sulla circonferenza goniometrica $\Phi(e^{i\theta}) = f(\cos \theta)$ è pari in $\theta$, quindi
$$ a_k = \frac{1}{\pi} \int_{-\pi}^{\pi} \Phi(e^{i\theta}) e^{-ik\theta} \, d\theta = \frac{1}{\pi i} \oint_{\lvert z \rvert = 1} \Phi(z) \, z^{-k - 1} \, dz . $$
Per il teorema di Cauchy l'integrale non cambia se si sostituisce la circonferenza $\lvert z \rvert = 1$ con $\lvert z \rvert = s$ con $1 < s < \rho$. Su quella circonferenza la funzione integranda è al più $M s^{-k - 1}$ e la lunghezza è $2\pi s$, quindi $\lvert a_k \rvert \le 2M s^{-k}$. Fai tendere $s$ a $\rho$.
2. La parte 1 mostra che la serie converge uniformemente, e la sua somma è $f$, poiché $F$ è la somma della sua serie di Fourier. Poiché $\lvert T_k \rvert \le 1$, $\lVert f - f_n \rVert_\infty \le \sum_{k > n} 2M \rho^{-k} = 2M \rho^{-n}/(\rho - 1)$.
3. Nei punti $x_j = \cos(j\pi/n)$, per $k = 2mn \pm r$ con $0 \le r \le n$, si ha $T_k(x_j) = \cos(k j\pi/n) = \cos(r j\pi/n) = T_r(x_j)$. Quindi per $k > n$ l'interpolante di $T_k$ è uno dei $T_r$ con $r \le n$; questo è l'aliasing. L'interpolazione è lineare e la serie converge nei nodi, quindi $p_n = f_n + \sum_{k > n} a_k T_{r(k)}$ e $f - p_n = \sum_{k > n} a_k (T_k - T_{r(k)})$. Ciascun termine è al più $2 \lvert a_k \rvert$, e la parte 1 dà la stima.
:::

Il teorema spiega i punti in colore della @fig:bap-coefficients e la convergenza dell'interpolazione di Chebyshev nella @fig:itp-convergence. Per la funzione di Runge $M$ cresce senza limite per $\rho \to 1.2198$, ma ogni $\rho$ più piccolo funziona, e l'errore osservato di $p_n$ è vicino a $\rho^{-n}$: $2.26 \cdot 10^{-9}$ per $n = 100$ contro $1.2198^{-100} = 2.35 \cdot 10^{-9}$. Per una funzione intera come $e^{x}$ ogni $\rho$ funziona, quindi i coefficienti decrescono più in fretta di qualsiasi successione geometrica. Un caso contrario: $\lvert x \rvert$ non è analitica in $0$, che appartiene a ogni $E_\rho$, quindi il teorema non si applica e i coefficienti decrescono solo come una potenza di $k$.

::: pitfall pit:bap-complex-poles
La regolarità sull'intervallo non determina la velocità. La funzione di Runge e $1/(1 + x^2)$ sono entrambe analitiche sulla retta reale, ma i poli $\pm i$ della seconda danno $\rho = 1 + \sqrt{2}$, quindi circa $0.38$ cifre per grado contro $0.086$ per la funzione di Runge. Cerca nel piano complesso la singolarità più vicina, ma misurala con le ellissi $E_\rho$, non con la distanza dall'intervallo.
:::

::: check chk:bap-series
1. Trova i coefficienti di Chebyshev di $x^3$ a partire da $T_3 = 4x^3 - 3x$.
2. Quanto vale $\rho$ per $f(x) = 1/(x - 2)$ su $[-1, 1]$, e quante cifre aggiunge circa ogni grado in più?
3. Usa la @prop:bap-bv-decay con $\nu = 0$ per stimare i coefficienti di $\operatorname{sign} x$, e confronta con $\lvert x \rvert$.
:::
