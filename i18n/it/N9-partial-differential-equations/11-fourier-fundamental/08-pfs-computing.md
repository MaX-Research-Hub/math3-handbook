---
title: Calcolare con la trasformata rapida
source: content/N9-partial-differential-equations/11-fourier-fundamental/08-pfs-computing.md
source_hash: "6d47089e"
translator: agent
reviewed_by: ""
---

## Un risolutore senza passi di tempo

Siano $g$ e $h$ periodiche di periodo $\ell$ sulla retta. La trasformata è allora un elenco di coefficienti per i numeri d'onda $k = \frac{2\pi j}{\ell}$. Ognuna delle nostre equazioni moltiplica il coefficiente per fattori noti: $e^{-k^2 t}$ per il calore, $\cos kt$ e $\frac{\sin kt}{k}$ per le onde, e $\cos \omega t$ e $\frac{\sin \omega t}{\omega}$ con $\omega = \sqrt{k^2 + \mu^2}$ per Klein-Gordon.

::: algorithm alg:pfs-spectral (Risolutore periodico)
In ingresso: i valori di $g$ e $h$ in $N$ punti equidistanti di un periodo $\ell$, $N$ potenza di $2$, un istante $t$, e i due fattori $\alpha(k, t)$ e $\beta(k, t)$ dell'equazione. In uscita: i valori di $u(\cdot, t)$ nei punti.

1. $c \leftarrow$ la trasformata rapida di $g$, e $d \leftarrow$ la trasformata rapida di $h$.
2. Per ogni indice con il suo numero d'onda $k$: $c_k \leftarrow \alpha(k, t) \, c_k + \beta(k, t) \, d_k$.
3. Restituisci la trasformata rapida inversa di $c$.
:::

```go file=examples/N9/fourier/fourier.go region=spectral
// Solve returns the samples of u at the time t for the samples g and h
// of the data over one period.
func Solve(g, h []complex128, period, t float64, f Factors) []complex128 {
    c, d := pde.Forward(g), pde.Forward(h)
    for j := range c {
        k := 2 * math.Pi * pde.Freq(j, len(c), period)
        a, b := f(k, t)
        c[j] = complex(a, 0)*c[j] + complex(b, 0)*d[j]
    }
    return pde.Backward(c)
}

// KleinGordon returns the factors of u_tt = u_xx - mu^2 u, mu > 0.
func KleinGordon(mu float64) Factors {
    return func(k, t float64) (float64, float64) {
        w := math.Hypot(k, mu)
        return math.Cos(w * t), math.Sin(w*t) / w
    }
}
```

Il programma prende la trasformata rapida dal pacchetto di N8 (@alg:fpde-heat).

*Esatto nel tempo.* Siano $g$ e $h$ polinomi trigonometrici con $|j| < \frac N2$. La trasformata discreta trova i loro coefficienti senza errore, poiché le $N$ onde sono ortogonali sulla griglia. Quindi il risultato è la soluzione esatta nei punti della griglia, a meno degli arrotondamenti, per ogni $t$. Non c'è passo di tempo e non c'è numero di Courant come nella @sec:pwv-leapfrog. Nel nostro test con $N = 64$ e $t = 7.3$ l'errore maggiore è inferiore a $10^{-12}$ per tutte e tre le equazioni. In un secondo test con $N = 256$ calcoliamo l'energia di Klein-Gordon dai valori in uscita, con un rapporto incrementale in $t$. Coincide con il valore esatto a $10^{-6}$.

*L'errore da campionamento.* Un coefficiente con $|j| \ge \frac N2$ viene contato a un altro indice. Per dati regolari è minore di qualsiasi potenza di $\frac1N$, quindi basta un $N$ non troppo grande.

*L'errore dovuto al periodo.* Per dati su tutta la retta scegli $\ell$ abbastanza grande che $g$ e $h$ siano piccoli fuori da $[-\frac\ell2, \frac\ell2]$. La funzione calcolata è allora quasi la soluzione per i dati periodici $\sum_j g(x + j\ell)$. Per linearità è $\sum_j u(x + j\ell, t)$, la somma di $u$ e delle sue copie traslate. Per l'equazione del calore con $g = e^{-x^2}$ sappiamo dall'@eq:pht-gaussian-solution che $u = (1 + 4t)^{-1/2} e^{-x^2/(1 + 4t)}$. L'errore è massimo agli estremi $x = \pm\frac\ell2$, dove la copia più vicina è grande quanto $u$ stessa:
$$ \text{errore} \approx \frac{1}{\sqrt{1 + 4t}} \, e^{-\ell^2/(4(1 + 4t))} . $$ {#eq:pfs-period-error}
Per $t = 1$ e $\ell = 16$ questo dà $1.2 \cdot 10^{-6}$. Per le onde le copie arrivano dopo un tempo finito. Se i dati sono $0$ per $|x| > a$, allora l'errore per $|x| \le b$ è $0$ purché $|t| \le \ell - a - b$.

::: check chk:pfs-computing
1. Trova i fattori $\alpha$ e $\beta$ per $u_t + cu_x = 0$. Perché per questi fattori bisogna cambiare il programma?
2. I dati sono $0$ per $|x| > 1$ e ti serve l'onda per $|x| \le 3$ fino a $t = 20$. Quale periodo basta?
3. Perché l'@alg:pfs-spectral non richiede una condizione del tipo $\tau \le \delta$?
:::
