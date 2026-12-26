---
title: Calcolare con la formula
source: content/N5-complex-analysis/04-integral-formula/08-cif-computing.md
source_hash: "48a0062c"
translator: agent
reviewed_by: ""
---

La formula @eq:cif-coefficients trasforma derivate in integrali. Le derivate sono difficili da calcolare a partire dai valori, poiché un rapporto incrementale divide una piccola differenza per un passo piccolo. Un integrale su una circonferenza fa la media dei valori e in questo modo non perde cifre. Questa sezione calcola i coefficienti di Taylor da valori di $f$ su una circonferenza e determina l'errore.

## La formula discreta

Poni $\zeta = a + r e^{it}$ nell'@eq:cif-coefficients. Allora $d\zeta = i r e^{it} \, dt$, e
$$ a_n = \frac{1}{2\pi r^n} \int_0^{2\pi} f(a + r e^{it}) \, e^{-int} \, dt . $$
La funzione integranda è periodica, e il Capitolo 3 ha mostrato che il metodo dei trapezi @eq:cint-trapezoid è la scelta naturale per questi integrali. Con $N$ passi uguali e $\omega = e^{2\pi i/N}$, dà
$$ \tilde a_n = \frac{1}{N r^n} \sum_{k = 0}^{N - 1} f(a + r \omega^k) \, \omega^{-kn} \quad (0 \le n < N) . $$ {#eq:cif-discrete}
La somma è una trasformata discreta di Fourier degli $N$ valori $f(a + r\omega^k)$. Dà tutti gli $N$ coefficienti in una volta.

::: algorithm alg:cif-coefficients (Coefficienti di Taylor da valori su una circonferenza)
Input: una funzione $f$, un centro $a$, un raggio $r > 0$, il numero $N$ di punti e un indice $m < N$.

1. Per $k = 0, \dots, N - 1$, calcola $v_k = f(a + r \omega^k)$.
2. Per $n = 0, \dots, m$, calcola $\tilde a_n = \frac{1}{N r^n} \sum_k v_k \omega^{-kn}$.
3. restituisci $\tilde a_0, \dots, \tilde a_m$. La derivata $f^{(n)}(a)$ è circa $n! \, \tilde a_n$.
:::

La funzione Go qui sotto esegue il passo 1 e il passo 2. Riduce l'esponente $jk$ modulo $N$ prima di calcolare $\omega^{-jk}$, così gli angoli restano piccoli.

```go file=examples/N5/cauchy/cauchy.go region=coefficients
vals := make([]complex128, n)
for k := 0; k < n; k++ {
    vals[k] = f(c + complex(r, 0)*cmplx.Rect(1, 2*math.Pi*float64(k)/float64(n)))
}
a := make([]complex128, m+1)
for j := 0; j <= m; j++ {
    var s complex128
    for k := 0; k < n; k++ {
        s += vals[k] * cmplx.Rect(1, -2*math.Pi*float64(j*k%n)/float64(n))
    }
    a[j] = s / complex(float64(n)*math.Pow(r, float64(j)), 0)
}
```

Le somme dirette richiedono circa $N (m + 1)$ operazioni. Una trasformata rapida di Fourier richiede circa $N \log N$ operazioni per tutti gli $N$ coefficienti, ma per $N$ piccolo le somme dirette bastano.

## L'errore di aliasing

L'errore dell'@eq:cif-discrete ha una forma esatta. Il coefficiente $a_n$ condivide gli $N$ punti di campionamento con i coefficienti $a_{n + N}, a_{n + 2N}, \dots$, e la somma non riesce a distinguerli. Questo è chiamato [aliasing]{.idx}.

::: proposition prop:cif-trapezoid-error (Errore della formula discreta) {lean="none: needs the exchange of a power series with the sums over the roots of unity; the proof is long"}
Sia $f$ olomorfa su $D(a, R)$, sia $0 < r < \rho < R$ e sia $M = \max_{C(a, \rho)} |f|$. Sia $f(z) = \sum_m a_m (z - a)^m$. Allora per $0 \le n < N$,
$$ \tilde a_n = \sum_{j = 0}^{\infty} a_{n + jN} \, r^{jN}, \qquad |\tilde a_n - a_n| \le \frac{M}{\rho^n} \, \frac{q^N}{1 - q^N}, \quad q = \frac{r}{\rho} . $$ {#eq:cif-aliasing}
:::

::: proof
Per il @thm:cif-analytic, $f(a + r\omega^k) = \sum_m a_m r^m \omega^{km}$, e la serie converge assolutamente. Sostituiscilo nell'@eq:cif-discrete e scambia l'ordine della somma finita e della serie:
$$ \tilde a_n = \frac{1}{r^n} \sum_{m = 0}^{\infty} a_m r^m \cdot \frac{1}{N} \sum_{k = 0}^{N - 1} \omega^{k(m - n)} . $$
Se $N$ divide $m - n$, ogni termine della media interna vale $1$, quindi la media vale $1$. Altrimenti $w = \omega^{m - n} \ne 1$ e $w^N = 1$, quindi la somma geometrica $\sum_k w^k = (w^N - 1)/(w - 1)$ vale $0$. Con $m \ge 0$ e $0 \le n < N$, i numeri $m$ tali che $N \mid m - n$ sono $m = n + jN$ per $j \ge 0$. Ciò dà la prima formula. Per il @thm:cif-estimates, $|a_{n + jN}| \le M \rho^{-n - jN}$, quindi
$$ |\tilde a_n - a_n| \le \sum_{j = 1}^{\infty} M \rho^{-n} \Big( \frac{r}{\rho} \Big)^{jN} = \frac{M}{\rho^n} \, \frac{q^N}{1 - q^N} . $$
:::

Quindi l'errore decresce geometricamente in $N$, con rapporto $q = r/\rho$, dove $\rho$ può essere qualsiasi raggio inferiore al raggio di convergenza. Per $f(z) = 1/(1 - z)$ e $a = 0$, ogni $a_m$ vale $1$, e la prima formula dell'@eq:cif-aliasing dà esattamente $\tilde a_n = 1/(1 - r^N)$. Con $r = 0.5$ e $N = 16$, l'errore è circa $1.5 \cdot 10^{-5}$.

::: example ex:cif-trapezoid (Una funzione con due poli)
Sia $f(z) = e^z/(1 + z^2)$. È olomorfa sul disco unitario e ha poli in $\pm i$, quindi il raggio di convergenza in $0$ è $1$. I coefficienti soddisfano $a_n + a_{n-2} = 1/n!$, da $(1 + z^2) f(z) = e^z$, e iniziano con
$$ 1, \quad 1, \quad -\tfrac12, \quad -\tfrac56, \quad \tfrac{13}{24}, \quad \tfrac{101}{120}, \quad -\tfrac{389}{720} . $$
Il programma Go con $r = 0.5$ dà l'errore $2.1 \cdot 10^{-3}$ in $a_2$ per $N = 8$, poi $8.2 \cdot 10^{-6}$ per $N = 16$ e $1.3 \cdot 10^{-10}$ per $N = 32$. Ogni raddoppio di $N$ eleva al quadrato il fattore $q^N$, come prevede l'@eq:cif-aliasing con $q$ vicino a $r$. Con $r = 0.8$, l'errore per $N = 64$ è ancora $3.4 \cdot 10^{-7}$. La @fig:cif-trapezoid-error mostra i due casi.
:::

::: figure fig:cif-trapezoid-error {fig=n5-cif-trapezoid-error width=0.7}
L'errore $e_N$ del coefficiente $a_2$ di $e^z/(1 + z^2)$, calcolato da $N$ valori sulla circonferenza $|z| = r$, per $r = 0.5$ e $r = 0.8$. Le linee tratteggiate hanno pendenza $\log_{10} r$, la rapidità di $r^N$ prevista dall'@eq:cif-aliasing con $\rho$ vicino a $1$. Per $r = 0.5$ l'errore si arresta vicino a $10^{-16}$, l'ordine dell'errore di arrotondamento.
:::

## L'errore di arrotondamento

La formula discreta ha anche un secondo errore. Ogni valore $f(a + r\omega^k)$ ha un errore di arrotondamento di circa $\varepsilon \max_{C(a, r)} |f|$, con $\varepsilon \approx 1.1 \cdot 10^{-16}$ in precisione doppia. La somma nell'@eq:cif-discrete è una media, quindi non ingrandisce questo errore, ma il fattore $1/r^n$ sì. L'errore di arrotondamento in $\tilde a_n$ è quindi circa
$$ \frac{\varepsilon}{r^n} \max_{C(a, r)} |f| . $$ {#eq:cif-rounding}
Questa è la stima di Cauchy @eq:cif-estimates con $\varepsilon$ al posto di $1$. Un raggio piccolo rende piccolo l'errore di aliasing ma grande l'errore di arrotondamento, e un raggio grande fa il contrario.

::: example ex:cif-best-radius (Il raggio migliore per $e^z$)
Sia $f = \exp$, $a = 0$, $n = 20$ e $N = 64$, così che $a_{20} = 1/20! \approx 4.1 \cdot 10^{-19}$. L'errore relativo di arrotondamento dall'@eq:cif-rounding è $\varepsilon \, e^r \, 20!/r^{20}$. Il suo logaritmo $r - 20 \ln r$ ha minimo in $r = 20$, dove la formula di Stirling dà $e^{20} \, 20!/20^{20} \approx \sqrt{40\pi} \approx 11$. Il programma Go trova questi errori relativi:

| $r$ | $0.1$ | $1$ | $5$ | $10$ | $20$ | $40$ |
|---|---|---|---|---|---|---|
| errore | $7.8 \cdot 10^{21}$ | $1.5 \cdot 10^{2}$ | $9.1 \cdot 10^{-11}$ | $4.3 \cdot 10^{-14}$ | $2.5 \cdot 10^{-15}$ | $2.5 \cdot 10^{-6}$ |

Per $r = 0.1$ il risultato è puro rumore. Vicino a $r = 20$ l'errore è vicino a $11 \varepsilon$. Per $r = 40$ riappare il termine di aliasing $a_{84} r^{64}$ dell'@eq:cif-aliasing, e $40^{64} \, 20!/84! \approx 2.5 \cdot 10^{-6}$.
:::

Quindi il raggio migliore per il coefficiente $n$-esimo è vicino al raggio dove $|f|$ sulla circonferenza e $r^n$ crescono alla stessa velocità. Per una funzione intera questo raggio cresce con $n$. Per una funzione con raggio di convergenza finito $R$, l'errore resta vicino a $\varepsilon \max |f| / r^n$ per $r$ vicino a $R$, e i coefficienti di ordine elevato perdono cifre quando $R < 1$. Una variabile riscalata $z = R w$ porta il problema al disco unitario.

::: pitfall
La formula di Cauchy non rende gratuita la derivazione numerica. Il raggio deve stare dentro il disco dove $f$ è olomorfa, e $N$ deve essere maggiore dell'indice più alto che vuoi calcolare. La funzione Go restituisce un errore per $m \ge N$, poiché la somma @eq:cif-discrete dà solo $N$ coefficienti distinti.
:::

::: check chk:cif-computing
1. Calcola $\tilde a_0$ e $\tilde a_1$ dall'@eq:cif-discrete per $f(z) = z^2$, $a = 0$, $r = 1$ e $N = 2$. Con quale coefficiente si confonde $a_2$?
2. Per $f(z) = 1/(2 - z)$, $a = 0$ e $r = 1$, quanto deve essere grande $N$ perché l'errore in $a_0$ sia inferiore a $10^{-10}$?
3. Perché il raggio $r = 0.1$ è una scelta pessima per $a_{20}$ di $e^z$, benché l'@eq:cif-aliasing dia un errore di aliasing minimo?
:::
