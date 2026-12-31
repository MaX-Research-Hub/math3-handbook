---
title: Integrazione di Monte Carlo
source: content/P1-probability/10-laws-of-large-numbers/05-lln-monte-carlo.md
source_hash: "ddcc92f4"
translator: agent
reviewed_by: ""
---

Come si calcola $\int_0^2 e^{-x^2} \, dx$? La funzione non ha una primitiva elementare. Le regole numeriche del Capitolo 13 di N1 la calcolano su una griglia di punti e funzionano bene in una dimensione. Ora considera un integrale su un ipercubo in 10 dimensioni. Una griglia con soli 10 punti per lato ha $10^{10}$ punti, troppi per qualsiasi computer. Le leggi dei grandi numeri danno un metodo che non dipende dalla dimensione: calcola la funzione in punti casuali e prendi la media.

## Il metodo

Sia $U$ uniforme su $[a, b]$. La sua densità è $\frac{1}{b-a}$ su $[a, b]$, quindi per una funzione $g$ integrabile su $[a, b]$,
$$ \mathbb{E}\big[(b - a) \, g(U)\big] = \int_a^b (b - a) \, g(x) \, \frac{1}{b - a} \, dx = \int_a^b g(x) \, dx . $$
Quindi l'integrale è la media della variabile aleatoria $Y = (b - a) \, g(U)$; estrai copie i.i.d. $U_1, \ldots, U_n$ e prendi la media dei valori $Y_i = (b-a) \, g(U_i)$. Per la legge forte (@thm:strong-law), la media converge all'integrale quasi certamente. Per la disuguaglianza di Hoeffding (@thm:hoeffding), se $m \le g \le M$ su $[a, b]$, allora $Y_i$ appartiene a un intervallo di lunghezza $(b - a)(M - m)$ e l'errore è al più
$$ \varepsilon_n = (b - a)(M - m) \sqrt{\frac{\ln(2/\delta)}{2n}} $$
con probabilità almeno $1 - \delta$. Questo è il metodo dell'**integrazione di Monte Carlo**. Nicholas Metropolis e Stanisław Ulam gli diedero nel 1949 il nome del casinò, e fu usato per la prima volta sui primi computer elettronici, per problemi di fisica nucleare [@metropolis1949].

::: algorithm alg:monte-carlo (Integrazione di Monte Carlo con una barra d'errore)
1. data $g$ su $[a, b]$ con $m \le g \le M$, un numero $n$ e un rischio $\delta$
2. poni $\overline{y} = 0$
3. per $i = 1, 2, \ldots, n$
4. | estrai $u$ uniforme in $[a, b]$ e poni $y = (b - a) \, g(u)$
5. | poni $\overline{y} = \overline{y} + (y - \overline{y}) / i$
6. poni $\varepsilon = (b - a)(M - m) \sqrt{\ln(2/\delta) / (2n)}$
7. restituisci la stima $\overline{y}$ e la barra d'errore $\varepsilon$
:::

::: lean alg:monte-carlo
:::

Il passo 5 aggiorna la media dei primi $i$ valori senza calcolare una somma grande. La funzione Go `Mean` in `examples/P1/montecarlo` esegue il ciclo per una variabile aleatoria limitata qualsiasi, data come funzione `draw` che restituisce un campione. Mantiene anche la somma dei quadrati degli scarti, per l'errore standard del Capitolo 11.

```go file=examples/P1/montecarlo/montecarlo.go region=mean
mean, m2 := 0.0, 0.0
for i := 1; i <= n; i++ {
    y := draw(rng)
    d := y - mean
    mean += d / float64(i) // the mean of the first i samples
    m2 += d * (y - mean)   // the sum of squared deviations from it
}
half := HoeffdingHalfWidth(lo, hi, n, delta)
```

Per integrare, `draw` restituisce $(b - a) \, g(U)$:

```go file=examples/P1/montecarlo/montecarlo.go region=integrate
w := b - a
draw := func(r *rand.Rand) float64 {
    return w * g(a+w*r.Float64()) // (b - a) g(U) with U uniform on [a, b]
}
return Mean(rng, n, draw, w*glo, w*ghi, delta)
```

Per $\int_0^2 e^{-x^2} \, dx$, con $0 \le g \le 1$, $10^5$ punti e $\delta = 0.001$, il programma dà $0.8853 \pm 0.0123$. Il valore esatto è $\frac{\sqrt\pi}{2} \operatorname{erf}(2) \approx 0.8821$, che cade nell'intervallo.

## Stimare $\pi$

Un punto $(U, V)$ uniforme nel quadrato unitario cade nel quarto di disco $x^2 + y^2 \le 1$ con probabilità $\frac\pi4$, cioè l'area del quarto di disco. Quindi $Y = 4 \cdot \mathbf{1}\{U^2 + V^2 \le 1\}$ ha media $\pi$ e i suoi valori appartengono a $[0, 4]$. Questo è un integrale di Monte Carlo in due dimensioni. La @fig:lln-monte-carlo-pi mostra i punti e le stime.

```go file=examples/P1/montecarlo/montecarlo.go region=pi
draw := func(r *rand.Rand) float64 {
    x, y := r.Float64(), r.Float64()
    if x*x+y*y <= 1 {
        return 4
    }
    return 0
}
return Mean(rng, n, draw, 0, 4, delta)
```

::: figure fig:lln-monte-carlo-pi {fig=p1-monte-carlo-pi width=1}
Stima di $\pi$ con Monte Carlo. (a) 1000 punti uniformi nel quadrato unitario. I punti dentro il quarto di disco sono in colore, e 4 volte la loro frazione stima $\pi$. (b) La stima in funzione del numero di punti $n$, su scala logaritmica, con l'intervallo di Hoeffding per $\delta = 0.05$ come banda colorata. La banda si stringe come $\frac{1}{\sqrt n}$ e in questa esecuzione contiene sempre $\pi$ (la linea orizzontale).
:::

Con un seme fisso e $\delta = 0.05$, il programma ha stampato le stime seguenti. L'ultima colonna è l'errore standard, cioè la deviazione standard campionaria divisa per $\sqrt n$, come spiega il Capitolo 11.

| punti $n$ | stima | errore | Hoeffding $\pm \varepsilon_n$ | errore standard |
|---:|---:|---:|---:|---:|
| 100 | 3.44000 | 0.29841 | 0.54324 | 0.13949 |
| 1000 | 3.15600 | 0.01441 | 0.17179 | 0.05164 |
| 10000 | 3.13000 | $-0.01159$ | 0.05432 | 0.01650 |
| 100000 | 3.14016 | $-0.00143$ | 0.01718 | 0.00520 |
| 1000000 | 3.14061 | $-0.00098$ | 0.00543 | 0.00164 |
| 10000000 | 3.14126 | $-0.00033$ | 0.00172 | 0.00052 |

Con 100 volte più punti si guadagna circa una cifra decimale esatta, poiché l'errore si riduce come $\frac{1}{\sqrt n}$. È lento. Per una funzione regolare di una variabile, la formula dei trapezi con $n$ punti ha un errore dell'ordine di $\frac{1}{n^2}$, molto meglio. Ma il tasso $\frac{1}{\sqrt n}$ di Monte Carlo è lo stesso in ogni dimensione, perché la disuguaglianza di Hoeffding non dipende dalla dimensione. La formula dei trapezi in $d$ dimensioni con $n$ punti ha un errore dell'ordine di $n^{-2/d}$, peggiore di $\frac{1}{\sqrt n}$ per $d > 4$. Ecco perché Monte Carlo è il metodo scelto per gli integrali in molte dimensioni, in fisica, in finanza e in statistica.

Per verificare le barre d'errore, i test hanno eseguito 2000 esecuzioni da 1000 punti ognuna. L'intervallo di Hoeffding con $\delta = 0.05$ conteneva $\pi$ in 1998 esecuzioni. La garanzia è «almeno il 95%» e la copertura effettiva è più alta, perché la disuguaglianza di Hoeffding vale per tutte le leggi su $[0, 4]$ e non è precisa per questa. Il Capitolo 11 dà intervalli più corti la cui copertura è vicina al valore nominale, e il Capitolo 13 riduce direttamente la varianza.

::: pitfall pit:lln-mc-unbounded (Le barre d'errore richiedono una funzione limitata)
La barra d'errore di Hoeffding richiede gli estremi $m \le g \le M$. Per una funzione non limitata, come $g(x) = x^{-3/4}$ su $(0, 1]$, la legge forte dà comunque la convergenza a $\int_0^1 g = 4$, ma non esiste una barra d'errore di questo tipo. Qui $\int_0^1 g^2 = \infty$, quindi $Y$ non ha varianza: le stime si muovono con salti grandi e rari, e anche l'errore standard inganna.
:::

::: check chk:lln-monte-carlo
1. Scrivi $\int_0^1 \sqrt{1 - x^2} \, dx$ come una media e trova la barra d'errore di Hoeffding per $n = 10^4$ e $\delta = 0.05$.
2. Quanti punti servono all'@alg:monte-carlo per stimare $\pi$ con errore $\pm 0.001$ e rischio $0.05$, per la disuguaglianza di Hoeffding?
3. Perché la barra d'errore di Monte Carlo non dipende dalla dimensione, mentre quella di una regola su griglia sì?
:::
