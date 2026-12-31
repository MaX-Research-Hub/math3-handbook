---
title: "Il modello normale con media e varianza incognite"
source: content/P2-statistics/07-bayesian-inference/08-conj-normal-gamma.md
source_hash: "7946efa5"
translator: agent
reviewed_by: ""
---

In pratica la varianza dei dati normali è raramente nota. Con due parametri incogniti, la legge a priori è una legge sul semipiano $\{(\mu, \sigma^2)\}$. L'algebra è più semplice nella precisione $\tau = \frac{1}{\sigma^2}$.

## La legge a priori normale-gamma

Diremo che $(\mu, \tau)$ ha la legge normale-gamma $\operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$, con $\kappa_0, a_0, b_0 > 0$, se $\tau \sim \operatorname{Gamma}(a_0, b_0)$ e, dato $\tau$, $\mu \sim \operatorname{N}(\mu_0, \frac{1}{\kappa_0 \tau})$. Quindi la varianza a priori di $\mu$ è un multiplo della varianza dei dati: $\kappa_0$ agisce come il numero di osservazioni precedenti alla base di $\mu_0$. La densità congiunta è
$$ \pi(\mu, \tau) \propto \tau^{a_0 - 1} e^{-b_0 \tau} \cdot \tau^{1/2} \exp\Big( -\frac{\kappa_0 \tau (\mu - \mu_0)^2}{2} \Big) . $$

::: theorem thm:conj-normal-gamma (La legge a posteriori normale-gamma) {lean="none: needs a posterior law in two variables and the Student law as a mixture of normal laws; the proof is long"}
Sia $(\mu, \tau) \sim \operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$ e siano $X_1, \dots, X_n$ indipendenti $\operatorname{N}(\mu, \frac1\tau)$ dato $(\mu, \tau)$. Scrivi $q = \sum_i (x_i - \bar x)^2$. Allora:

1. Dati i dati, $(\mu, \tau) \sim \operatorname{NG}(\mu_n, \kappa_n, a_n, b_n)$ con
$$ \kappa_n = \kappa_0 + n , \quad \mu_n = \frac{\kappa_0 \mu_0 + n \bar x}{\kappa_n} , \quad a_n = a_0 + \frac n2 , \quad b_n = b_0 + \frac q2 + \frac{\kappa_0 n (\bar x - \mu_0)^2}{2 \kappa_n} . $$
2. La legge a posteriori marginale di $\mu$ è una legge $t$ traslata e riscalata: $\frac{\mu - \mu_n}{\sqrt{b_n / (a_n \kappa_n)}} \sim t(2a_n)$ dati i dati.
:::

La dimostrazione della parte 1 è nell'@exr:conj-normal-gamma-proof. Moltiplica la legge a priori per la verosimiglianza $\tau^{n/2}\exp\big(-\frac\tau2 (q + n(\bar x - \mu)^2)\big)$ e completa il quadrato in $\mu$, come nella dimostrazione del @thm:conj-normal-normal.

::: proof
Parte 2. Dati i dati, sia $(\mu, \tau)$ con legge a posteriori. Allora $Z = \sqrt{\kappa_n \tau}(\mu - \mu_n)$ è $\operatorname{N}(0, 1)$ dato $\tau$. La sua legge condizionata non dipende da $\tau$, quindi $Z$ è $\operatorname{N}(0, 1)$ e indipendente da $\tau$. Poiché $\tau \sim \operatorname{Gamma}(a_n, b_n)$, la variabile $V = 2b_n\tau$ ha legge $\operatorname{Gamma}(a_n, \frac12)$, che è $\chi^2(2a_n)$ per ogni $a_n > 0$, per la regola di riscalamento delle leggi gamma. Per la @def:sdist-t,
$$ \frac{Z}{\sqrt{V / (2a_n)}} = \frac{\sqrt{\kappa_n \tau}(\mu - \mu_n)}{\sqrt{b_n \tau / a_n}} = \frac{\mu - \mu_n}{\sqrt{b_n/(a_n\kappa_n)}} $$
ha legge $t(2a_n)$. Qui $2a_n$ può essere qualsiasi numero reale positivo, e la @def:sdist-t si estende a esso con $\chi^2(k) = \operatorname{Gamma}(\frac k2, \frac12)$.
:::

L'aggiornamento ha lo stesso schema di prima. Il peso di precisione $\kappa$ conta le osservazioni, la media a posteriori $\mu_n$ è una media pesata di $\mu_0$ e $\bar x$, e $b_n$ raccoglie i quadrati degli scarti dentro il campione e la distanza tra $\bar x$ e $\mu_0$. La legge $t$ ha code più pesanti della legge normale, perché $\sigma$ è incerta.

Il pacchetto `examples/P2/bayes` esegue l'aggiornamento in poche righe. `Update` segue la parte 1 del teorema, e `CredibleMu` usa la parte 2 con il quantile $t$ del pacchetto `examples/P2/dist`.

```go file=examples/P2/bayes/bayes.go region=normal-gamma
// Update returns the posterior after the data xs (thm:conj-normal-gamma).
func (d NormalGamma) Update(xs []float64) NormalGamma {
    n := float64(len(xs))
    xbar := mean(xs)
    q := 0.0
    for _, x := range xs {
        q += (x - xbar) * (x - xbar)
    }
    k := d.Kappa + n
    return NormalGamma{
        Mu:    (d.Kappa*d.Mu + n*xbar) / k,
        Kappa: k,
        A:     d.A + n/2,
        B:     d.B + q/2 + d.Kappa*n*(xbar-d.Mu)*(xbar-d.Mu)/(2*k),
    }
}

// MarginalMu returns the location, the scale and the degrees of freedom of
// the t law of mu: (mu - loc)/scale ~ t(df).
func (d NormalGamma) MarginalMu() (loc, scale, df float64) {
    return d.Mu, math.Sqrt(d.B / (d.A * d.Kappa)), 2 * d.A
}

// CredibleMu returns the equal-tailed credible interval for mu.
func (d NormalGamma) CredibleMu(level float64) (lo, hi float64) {
    loc, scale, df := d.MarginalMu()
    t := dist.UpperT((1-level)/2, df)
    return loc - t*scale, loc + t*scale
}
```

## La legge a priori piatta e l'intervallo $t$

Prendi la legge a priori impropria $\pi(\mu, \sigma^2) \propto \frac{1}{\sigma^2}$, piatto in $\mu$ e in $\ln \sigma$. In $\tau$ è $\pi(\mu, \tau) \propto \frac1\tau$, poiché $d\sigma^2 = \tau^{-2} d\tau$ in valore assoluto.

::: corollary cor:conj-flat-t (L'intervallo di credibilità è l'intervallo $t$) {lean="none: rests on thm:conj-normal-gamma"}
Con la legge a priori $\pi(\mu, \tau) \propto \frac1\tau$ e $n \ge 2$, dati i dati,
$$ \frac{\mu - \bar x}{s / \sqrt n} \sim t(n - 1) , \qquad s^2 = \frac{q}{n - 1} . $$
Quindi l'intervallo di credibilità a code uguali $1 - \alpha$ per $\mu$ è $\bar x \pm t_{n-1, \alpha/2} \frac{s}{\sqrt n}$, l'intervallo $t$ del @thm:cint-t-interval.
:::

::: proof
La legge a posteriori è proporzionale a $\tau^{-1} \cdot \tau^{n/2} \exp\big(-\frac\tau2(q + n(\mu - \bar x)^2)\big)$. Questa è della forma normale-gamma con $\kappa_n = n$, $\mu_n = \bar x$, $a_n = \frac{n-1}{2}$ e $b_n = \frac q2$, poiché $\tau^{n/2 - 1} = \tau^{a_n - 1} \cdot \tau^{1/2}$. È propria quando $a_n > 0$ e $b_n > 0$, quindi per $n \ge 2$ e dati non tutti uguali. Allora $2a_n = n - 1$ e $\frac{b_n}{a_n \kappa_n} = \frac{q}{(n-1) n} = \frac{s^2}{n}$, e la parte 2 del @thm:conj-normal-gamma dà la tesi.
:::

::: example ex:conj-sleep (Dati sul sonno di Student)
Per le dieci differenze dei dati sul sonno (@ex:desc-sleep-pairs), $\bar x = 1.58$ ore e $s = 1.230$, quindi $\frac{s}{\sqrt{10}} = 0.389$. Con $t_{9, 0.025} = 2.262$, l'intervallo di credibilità al 95% è $[0.70, 2.46]$ ore, gli stessi numeri dell'[[t-interval|intervallo $t$]] del Capitolo 5. Qui, con il metodo bayesiano, si può dire che $\mu$ appartiene a $[0.70, 2.46]$ con probabilità 0.95. La probabilità a posteriori che il secondo farmaco sia efficace è $P(\mu > 0 \mid x) = P(T_9 > -\frac{1.58}{0.389}) = P(T_9 < 4.06) = 0.9986$.
:::

I due metodi raggiungono lo stesso intervallo con ragionamenti diversi. L'intervallo di confidenza tratta $\mu$ come fisso e l'intervallo come aleatorio. L'intervallo di credibilità tratta l'intervallo come fisso e $\mu$ come aleatorio. Per questo singolo a priori, tutte e due le interpretazioni sono correcte contemporaneamente. Una legge a priori con questa proprietà si dice legge a priori di corrispondenza (in inglese *probability matching prior*).

::: check chk:conj-normal-gamma
1. Nel @thm:conj-normal-gamma, che cosa succede a $\mu_n$ e $\kappa_n$ per $\kappa_0 \to 0$?
2. Perché la legge a posteriori marginale di $\mu$ è una legge $t$ e non una legge normale?
:::
