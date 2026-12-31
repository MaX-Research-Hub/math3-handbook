---
title: Riepilogo
source: content/P2-statistics/07-bayesian-inference/04-conj-summaries.md
source_hash: "3f479088"
translator: agent
reviewed_by: ""
---

La legge a posteriori è una legge completa, mentre una relazione ha bisogno di pochi numeri. Le sintesi puntuali abituali sono la **media a posteriori** $E(\theta \mid x) = \int \theta \, \pi(\theta \mid x) \, d\theta$, la mediana a posteriori e la moda a posteriori, il valore che massimizza $\pi(\theta \mid x)$. Con una legge a priori uniforme la moda coincide con lo stimatore di massima verosimiglianza. Per una legge simmetrica con un solo picco le tre coincidono. Per una legge a posteriori asimmetrica sono diverse, e la @sec:conj-decision spiega come una funzione di perdita scelga tra loro.

::: example ex:conj-point-summaries (Tre sintesi di un'unica legge a posteriori)
Per la legge a posteriori $\operatorname{Beta}(16, 8)$ di Minh, la media è $0.667$, la mediana è $0.671$ e la moda è $0.682$. Una legge a posteriori asimmetrica le separa di più. Kenji osserva 2 successi su 12 prove, e la legge a priori uniforme dà $\operatorname{Beta}(3, 11)$. La sua media è $\frac{3}{14} = 0.214$, la mediana è $0.200$ e la moda è $\frac{2}{12} = 0.167$.
:::

## Intervalli di credibilità

::: definition def:conj-credible (Insieme di credibilità)
Sia $0 < \alpha < 1$. Un insieme $C(x) \subseteq \Theta$ è un **intervallo di credibilità** $1 - \alpha$ (o insieme di credibilità) se $P(\theta \in C(x) \mid x) = \int_{C(x)} \pi(\theta \mid x) \, d\theta \ge 1 - \alpha$. Per un parametro reale con funzione quantile a posteriori $Q(\cdot \mid x)$, l'intervallo a code uguali è $[Q(\frac\alpha2 \mid x), Q(1 - \frac\alpha2 \mid x)]$.
:::

::: lean def:conj-credible
:::

L'intervallo a code uguali mette la probabilità $\frac\alpha2$ in ogni coda. Per le leggi a posteriori beta e gamma, i quantili si ricavano dalle funzioni beta e gamma incomplete, come nel pacchetto `dist` del Capitolo 2.

::: example ex:conj-equal-tailed (Intervalli a code uguali)
Per $\operatorname{Beta}(16, 8)$ l'intervallo a code uguali al 95% è $[0.471, 0.836]$. Minh può dire: dati i dati e la legge a priori, il tasso sta in questo intervallo con probabilità 0.95. Per i calci di cavallo dell'@ex:conj-horse-kicks, la legge a posteriori $\operatorname{Gamma}(124, 202)$ dà l'intervallo al 95% $[0.511, 0.727]$ morti per anno-corpo.
:::

Quando la legge a posteriori è asimmetrica, l'intervallo a code uguali non è quello più corto. L'insieme più corto con una data probabilità contiene i punti dove la densità è maggiore.

::: definition def:conj-hpd (Insieme della massima densità a posteriori)
Un **intervallo della massima densità a posteriori** $1 - \alpha$ (insieme HPD) è un insieme $C = \{\theta : \pi(\theta \mid x) \ge c\}$, dove $c$ è il più grande numero tale che $P(\theta \in C \mid x) \ge 1 - \alpha$.
:::

::: lean def:conj-hpd
:::

Ogni punto di un insieme HPD ha densità a posteriori maggiore di ogni punto fuori. Per una legge a posteriori continua, l'insieme HPD ha la lunghezza minima tra gli insiemi di probabilità $1 - \alpha$ (@exr:conj-compute-hpd). Se la densità ha un solo picco, l'insieme HPD è un intervallo $[l, u]$ con $\pi(l \mid x) = \pi(u \mid x)$. Per trovarlo, cerca tra gli intervalli di probabilità $1 - \alpha$ quello più corto.

::: algorithm alg:conj-hpd (Intervallo HPD di una legge a posteriori con un solo picco)
In ingresso: la funzione quantile a posteriori $Q$ e il livello $1 - \alpha$.

1. Per $u \in [0, \alpha]$, poni $w(u) = Q(u + 1 - \alpha) - Q(u)$, la lunghezza dell'intervallo di probabilità $1 - \alpha$ che inizia al quantile $u$.
2. Minimizza $w$ su $[0, \alpha]$ con la ricerca della sezione aurea: tieni due punti interni, confronta $w$ in essi e scarta la parte dell'intervallo di ricerca oltre il valore maggiore. Fermati quando l'intervallo di ricerca è più corto di una tolleranza.
3. Restituisci $[Q(u^*), Q(u^* + 1 - \alpha)]$ per l'ultimo $u^*$.
:::

Per una densità con un solo picco, $w$ ha un solo minimo su $[0, \alpha]$. Nel minimo, $w'(u) = \frac{1}{\pi(Q(u + 1 - \alpha))} - \frac{1}{\pi(Q(u))} = 0$, quindi i due estremi hanno densità uguale. Il codice Go segue l'algoritmo.

```go file=examples/P2/bayes/bayes.go region=hpd
// HPD returns the shortest interval [q(u), q(u+level)] with the posterior
// probability level, for a posterior with one peak and the quantile
// function q (alg:conj-hpd). It minimizes the length over u in
// [0, 1-level] by golden section search.
func HPD(q func(float64) float64, level float64) (lo, hi float64) {
    width := func(u float64) float64 { return q(u+level) - q(u) }
    g := (math.Sqrt(5) - 1) / 2
    a, b := 0.0, 1-level
    for b-a > 1e-12 {
        u1, u2 := b-g*(b-a), a+g*(b-a)
        if width(u1) < width(u2) {
            b = u2
        } else {
            a = u1
        }
    }
    u := (a + b) / 2
    return q(u), q(u + level)
}
```

::: example ex:conj-hpd (Una legge a posteriori asimmetrica)
Per la legge a posteriori $\operatorname{Beta}(3, 11)$ di Kenji, l'intervallo a code uguali al 95% è $[0.050, 0.454]$, con lunghezza $0.404$. L'intervallo HPD è $[0.032, 0.421]$, con lunghezza $0.389$. Si sposta a sinistra, verso il picco, ed elimina una parte della lunga coda destra (@fig:conj-credible). Per la $\operatorname{Beta}(16, 8)$ di Minh l'intervallo HPD è $[0.481, 0.845]$, e i due intervalli differiscono di 0.01.
:::

::: figure fig:conj-credible {fig=p2-conj-credible width=0.8}
Due intervalli al 95% per la legge a posteriori $\operatorname{Beta}(3, 11)$. L'intervallo a code uguali $[0.050, 0.454]$ lascia il 2.5% in ogni coda. L'intervallo HPD $[0.032, 0.421]$ è più corto, e i suoi due estremi hanno la stessa densità (la linea orizzontale).
:::

## Intervalli per una funzione del parametro

Spesso la domanda riguarda una funzione di $\theta$, come la quota $\frac{p}{1-p}$ o l'intervallo medio $\frac1\lambda$ dell'@ex:conj-bus. La legge a posteriori di $g(\theta)$ si ricava da quella di $\theta$, senza bisogno di nuovi dati o di una nuova legge a priori. Per una $g$ crescente, il quantile di ordine $u$ di $g(\theta)$ è $g$ applicato al quantile di ordine $u$ di $\theta$. Quindi l'intervallo a code uguali per $g(\theta)$ è l'immagine dell'intervallo a code uguali per $\theta$. Per una $g$ decrescente i due estremi si scambiano di posto.

L'intervallo HPD non ha questa proprietà. La densità di $g(\theta)$ contiene il fattore $|\frac{d}{dy} g^{-1}(y)|$, che cambia le altezze nei due estremi. Quindi l'immagine dell'intervallo HPD per $\theta$ in generale non è l'intervallo HPD per $g(\theta)$.

::: example ex:conj-odds (La quota di germinazione)
Per la legge a posteriori $\operatorname{Beta}(16, 8)$ di Minh, l'intervallo a code uguali al 95% per $p$ è $[0.471, 0.836]$. L'applicazione $p \mapsto \frac{p}{1-p}$ è crescente, quindi l'intervallo a code uguali per la quota è $[\frac{0.471}{0.529}, \frac{0.836}{0.164}] = [0.890, 5.11]$. L'intervallo HPD per $p$ è $[0.481, 0.845]$ e la sua immagine è $[0.927, 5.44]$. L'intervallo HPD della quota stessa, calcolato dai suoi quantili con l'@alg:conj-hpd, è $[0.671, 4.46]$. La quota ha una lunga coda destra, e l'intervallo più corto si sposta a sinistra.
:::

Un intervallo di confidenza costruito dallo stimatore di massima verosimiglianza richiede un nuovo errore standard per ogni $g$, con il metodo delta. La risposta bayesiana ha bisogno solo dei quantili della legge a posteriori.

## Intervalli di credibilità e intervalli di confidenza

Un intervallo di confidenza e un intervallo di credibilità rispondono a domande diverse. Il livello di confidenza del Capitolo 5 è una probabilità su campioni ripetuti con $\theta$ fisso (@def:cint-coverage). Un livello di credibilità è una probabilità su $\theta$ con i dati fissi. Con 14 semi germogliati su 20, la legge a priori uniforme dà l'intervallo di credibilità al 95% $[0.478, 0.854]$, mentre l'intervallo di Clopper-Pearson (@def:cint-clopper-pearson) è $[0.457, 0.881]$. Sono vicini ma non uguali.

Un intervallo di credibilità ha anch'esso una copertura. Per $n = 20$, l'intervallo a code uguali dalla legge a priori uniforme ha la [[coverage-probability|probabilità di copertura]] $0.975$ per $p = 0.3$ e $0.925$ per $p = 0.05$. Mediata sulla legge a priori, la sua copertura è esattamente $0.95$, poiché $P(\theta \in C(X)) = E\big(P(\theta \in C(X) \mid X)\big) = 0.95$ per la regola della torre. Per un singolo $\theta$ fisso non c'è questa garanzia. La @sec:conj-normal-gamma trova un caso in cui i due intervalli coincidono.

::: pitfall pit:conj-credible-confidence (Leggere un intervallo di confidenza come un intervallo di credibilità)
«La media vera sta in $[0.70, 2.46]$ con probabilità 0.95» è un'affermazione sulla legge a posteriori. Un intervallo di confidenza non lo dice, a meno di dare una legge a priori che trasformi l'intervallo in un intervallo di credibilità. Un intervallo di credibilità non dice niente sulla copertura a lungo termine per ogni $\theta$.
:::

::: check chk:conj-summaries
1. Perché l'intervallo HPD di una legge a posteriori simmetrica con un solo picco coincide con l'intervallo a code uguali?
2. Una legge a posteriori ha due picchi separati. Il suo insieme HPD è un intervallo?
:::
