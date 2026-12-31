---
title: La legge normale
source: content/P1-probability/06-continuous-distributions/03-cl-normal.md
source_hash: "e27dfa8f"
translator: agent
reviewed_by: ""
---

Un topografo misura un angolo dieci volte e ottiene dieci numeri leggermente diversi. Gli errori derivano da molte piccole cause. La maggior parte degli errori è piccola, gli errori grandi sono rari, e gli errori positivi e negativi sono equiprobabili. Nel 1809 Carl Friedrich Gauss chiese quale legge degli errori faccia della media delle misure la stima migliore [@gauss1809]. La sua risposta fu una densità proporzionale a $e^{-x^2 / (2\sigma^2)}$, la curva a campana. Il Capitolo 11 spiega perché questa legge appare così spesso.

## La definizione

::: definition def:normal-law (Distribuzione normale)
Sia $\mu \in \mathbb{R}$ e $\sigma > 0$. Una variabile aleatoria $X$ ha la **distribuzione normale** con parametri $\mu$ e $\sigma^2$ se ha la densità
$$ f(x) = \frac{1}{\sigma \sqrt{2\pi}} \exp\Big( -\frac{(x - \mu)^2}{2 \sigma^2} \Big) , \qquad x \in \mathbb{R} . $$ {#eq:cl-normal-density}
Scrivi $X \sim \mathcal{N}(\mu, \sigma^2)$. La legge $\mathcal{N}(0, 1)$ è la **distribuzione normale standard**, e la sua densità è
$$ \varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2} . $$
:::

::: lean def:normal-law
:::

La legge normale è detta anche distribuzione gaussiana. La lettera $Z$ indica spesso una variabile normale standard. In N1 abbiamo incontrato $\varphi$ come esempio di integrale improprio (@ex:tech-normal-density).

::: theorem thm:normal-density-integrates (L'integrale della densità normale è 1)
Per ogni $\mu \in \mathbb{R}$ e $\sigma > 0$, la funzione $f$ dell'@eq:cl-normal-density soddisfa $\int_{-\infty}^{\infty} f(x) \, dx = 1$.
:::

::: proof
La funzione $f$ è positiva e continua. Sostituisci $x = \mu + \sigma \sqrt 2 \, u$ su un intervallo limitato (@cor:ftc-linear-substitution). Allora $(x - \mu)^2 / (2\sigma^2) = u^2$ e $dx = \sigma \sqrt 2 \, du$, quindi per $a < b$
$$ \int_a^b f(x) \, dx = \frac{\sigma \sqrt 2}{\sigma \sqrt{2\pi}} \int_{a'}^{b'} e^{-u^2} \, du = \frac{1}{\sqrt \pi} \int_{a'}^{b'} e^{-u^2} \, du , $$
con $a' = (a - \mu)/(\sigma\sqrt2)$ e $b' = (b - \mu)/(\sigma\sqrt2)$. Quando $a \to -\infty$ e $b \to \infty$, anche $a' \to -\infty$ e $b' \to \infty$. Il secondo membro tende a $\frac{1}{\sqrt\pi} \cdot \sqrt\pi = 1$ per l'integrale gaussiano @eq:tech-gaussian (@thm:gaussian-integral).
:::

::: lean thm:normal-density-integrates
:::

Quindi $f$ è una densità, e per il @thm:quantile-transform esiste una variabile aleatoria con questa densità. La densità è simmetrica rispetto a $\mu$, ha il suo valore massimo $1/(\sigma\sqrt{2\pi})$ in $\mu$, e decresce rapidamente su tutti e due i lati. La sua derivata seconda è $f''(x) = \sigma^{-4} \big( (x - \mu)^2 - \sigma^2 \big) f(x)$, quindi la curva passa da concava a convessa nei due punti $\mu \pm \sigma$. Nella @fig:cl-normal-family, $\mu$ sposta la campana, e $\sigma$ la rende più larga e più bassa.

::: figure fig:cl-normal-family {fig=p1-normal-family width=1}
Densità normali. (a) $\mathcal{N}(\mu, 1)$ con $\mu = -2$, 0 e 2: la stessa campana spostata lungo la retta. (b) $\mathcal{N}(0, \sigma^2)$ con $\sigma = \frac12$, 1 e 2. L'altezza al centro è $1/(\sigma\sqrt{2\pi})$, quindi un $\sigma$ piccolo dà una campana stretta e alta, e un $\sigma$ grande una campana larga e piatta.
:::

Esempi di variabili vicine alla normale:

- l'errore di una misurazione accurata;
- l'altezza di una donna adulta, scelta a caso in un paese grande;
- la somma dei numeri mostrati da 100 dadi (il Capitolo 11 spiega perché);
- la posizione di una piccola particella in un liquido dopo un certo tempo, lungo un asse.

Un controesempio: il reddito di una persona scelta a caso. La densità ha una coda lunga a destra e nessuna simmetria. La legge log-normale della @sec:cl-normal-functions è più adatta ai redditi.

## Media, varianza e funzioni affini

::: proposition prop:cl-standard-normal-moments (Media e varianza della legge normale standard)
Se $Z \sim \mathcal{N}(0, 1)$, allora $\mathbb{E}[Z] = 0$ e $\operatorname{Var}(Z) = 1$.
:::

::: proof
Prima di tutto, $\int_0^b z \varphi(z) \, dz = \frac{1}{\sqrt{2\pi}} \big( 1 - e^{-b^2/2} \big) \to \frac{1}{\sqrt{2\pi}}$, poiché $-\varphi$ ha derivata $z \varphi(z)$. Per simmetria $\int_{-\infty}^\infty |z| \varphi(z) \, dz = \frac{2}{\sqrt{2\pi}}$ è finito, quindi $Z$ ha una media. La funzione $z \varphi(z)$ è dispari, quindi i suoi integrali su $[-b, b]$ sono 0, e $\mathbb{E}[Z] = 0$.

Per il secondo momento, integra per parti su $[-b, b]$ con i fattori $z$ e $z \varphi(z) = (-\varphi)'(z)$:
$$ \int_{-b}^{b} z^2 \varphi(z) \, dz = \big[ -z \varphi(z) \big]_{-b}^{b} + \int_{-b}^{b} \varphi(z) \, dz = -2b \varphi(b) + \int_{-b}^{b} \varphi(z) \, dz . $$
Quando $b \to \infty$, $b \varphi(b) \to 0$, poiché $b e^{-b^2/2} \le b e^{-b} \to 0$ per $b \ge 2$ (@prop:exp-dominates-polynomials). L'ultimo integrale tende a 1 per il @thm:normal-density-integrates. Quindi $\mathbb{E}[Z^2] = 1$ per il @thm:lotus, e $\operatorname{Var}(Z) = 1 - 0^2 = 1$.
:::

::: lean prop:cl-standard-normal-moments
:::

Ogni legge normale è una legge normale standard, traslata e dilatata.

::: theorem thm:normal-affine (Funzioni affini di variabili normali)
Sia $X \sim \mathcal{N}(\mu, \sigma^2)$, e siano $a \neq 0$ e $b$ numeri reali. Allora
$$ aX + b \sim \mathcal{N}(a\mu + b, \, a^2 \sigma^2) . $$
In particolare, $Z = (X - \mu)/\sigma \sim \mathcal{N}(0, 1)$, e se $Z \sim \mathcal{N}(0, 1)$, allora $\mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$.
:::

::: proof
Applica il @thm:density-transform con $I = \mathbb{R}$, dove la densità $f$ di $X$ è continua, e $g(x) = ax + b$, con $g'(x) = a \neq 0$. Allora $J = \mathbb{R}$, $h(y) = (y - b)/a$ e $\lvert h'(y) \rvert = 1/\lvert a \rvert$. Quindi $Y = aX + b$ ha la densità
$$ f_Y(y) = \frac{1}{\lvert a \rvert \sigma \sqrt{2\pi}} \exp\Big( -\frac{\big( (y - b)/a - \mu \big)^2}{2\sigma^2} \Big) = \frac{1}{\lvert a \rvert \sigma \sqrt{2\pi}} \exp\Big( -\frac{(y - a\mu - b)^2}{2 a^2 \sigma^2} \Big) , $$
poiché $\big( (y - b)/a - \mu \big)^2 = (y - b - a\mu)^2 / a^2$. Questa è l'@eq:cl-normal-density con media $a\mu + b$ e deviazione standard $\lvert a \rvert \sigma$. I due casi particolari sono $a = 1/\sigma$, $b = -\mu/\sigma$ e $a = \sigma$, $b = \mu$.
:::

::: lean thm:normal-affine
:::

Con $X = \mu + \sigma Z$, la linearità e la @prop:variance-formula danno $\mathbb{E}[X] = \mu$ e $\operatorname{Var}(X) = \sigma^2$. Quindi i parametri di $\mathcal{N}(\mu, \sigma^2)$ sono la sua media e la sua varianza, e $\sigma$ è la sua deviazione standard.

## La funzione di ripartizione

::: definition def:standard-normal-cdf (La funzione di ripartizione della normale standard)
La funzione di ripartizione di $\mathcal{N}(0, 1)$ è
$$ \Phi(x) = \int_{-\infty}^{x} \varphi(t) \, dt = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{x} e^{-t^2/2} \, dt , \qquad x \in \mathbb{R} . $$
:::

::: lean def:standard-normal-cdf
:::

Per la simmetria di $\varphi$, $\Phi(0) = \frac12$ e $\Phi(-x) = 1 - \Phi(x)$. Per il @thm:normal-affine, ogni probabilità normale è un valore di $\Phi$: se $X \sim \mathcal{N}(\mu, \sigma^2)$, allora
$$ \mathbb{P}(a < X \le b) = \mathbb{P}\Big( \frac{a - \mu}{\sigma} < Z \le \frac{b - \mu}{\sigma} \Big) = \Phi\Big( \frac{b - \mu}{\sigma} \Big) - \Phi\Big( \frac{a - \mu}{\sigma} \Big) . $$ {#eq:cl-normal-standardize}
La funzione $\Phi$ non ha una formula in termini di funzioni elementari. Questo è un teorema dell'algebra differenziale, che non dimostriamo. Quindi $\Phi$ si ricava da una tabella o da un programma. Il software spesso dà la funzione errore $\operatorname{erf}(x) = \frac{2}{\sqrt\pi} \int_0^x e^{-t^2} \, dt$. La sostituzione $t = u/\sqrt2$ dà la relazione
$$ \Phi(x) = \frac12 \Big( 1 + \operatorname{erf}\Big( \frac{x}{\sqrt 2} \Big) \Big) . $$ {#eq:cl-phi-erf}
Ecco una breve tabella. Per $x$ negativo, usa $\Phi(-x) = 1 - \Phi(x)$.

| $x$ | 0 | 0.25 | 0.5 | 0.75 | 1 | 1.25 |
|---|---|---|---|---|---|---|
| $\Phi(x)$ | 0.5000 | 0.5987 | 0.6915 | 0.7734 | 0.8413 | 0.8944 |

| $x$ | 1.5 | 1.645 | 1.96 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|---|
| $\Phi(x)$ | 0.9332 | 0.9500 | 0.9750 | 0.9772 | 0.9938 | 0.9987 |

La tabella dà la regola del 68, 95 e 99.7. Per $X \sim \mathcal{N}(\mu, \sigma^2)$ e $k > 0$, l'@eq:cl-normal-standardize dà $\mathbb{P}(\lvert X - \mu \rvert \le k\sigma) = \Phi(k) - \Phi(-k) = 2\Phi(k) - 1$. Per $k = 1$, 2 e 3 questo vale circa 0.683, 0.954 e 0.997 (@fig:cl-normal-68-95). La disuguaglianza di Chebyshev (@thm:chebyshev-inequality) dà solo il limite $1 - \frac19 \approx 0.89$ per $k = 3$, perché vale per ogni legge con varianza.

::: figure fig:cl-normal-68-95 {fig=p1-normal-68-95 width=1}
La densità normale con le aree entro una, due e tre deviazioni standard dalla media evidenziate. (a) $\mathbb{P}(\lvert X - \mu \rvert \le \sigma) \approx 0.683$. (b) $\mathbb{P}(\lvert X - \mu \rvert \le 2\sigma) \approx 0.954$. (c) $\mathbb{P}(\lvert X - \mu \rvert \le 3\sigma) \approx 0.997$.
:::

## Calcolo della funzione di ripartizione

Come fa un programma a calcolare $\Phi(x)$? Per $x \ge 0$, $\Phi(x) = \frac12 + \int_0^x \varphi(t) \, dt$, e l'integrale è su un intervallo limitato con una funzione integranda regolare. La regola di Simpson (@def:simpson-rule) lo calcola. Il pacchetto `examples/P1/normalcdf` lo fa. La sua funzione `Simpson` usa i pesi $1, 4, 2, 4, \ldots, 2, 4, 1$.

```go file=examples/P1/normalcdf/normalcdf.go region=simpson
h := (b - a) / float64(n)
s := f(a) + f(b)
for k := 1; k < n; k++ {
    if k%2 == 1 {
        s += 4 * f(a+float64(k)*h) // the odd nodes
    } else {
        s += 2 * f(a+float64(k)*h) // the even nodes inside
    }
}
```

La funzione `Phi` integra la densità da 0 a $x$, e usa la simmetria per $x$ negativo.

```go file=examples/P1/normalcdf/normalcdf.go region=phi
if x < 0 {
    return 1 - Phi(-x, n) // the symmetry Phi(-x) = 1 - Phi(x)
}
return 0.5 + Simpson(Density, 0, x, n)
```

La libreria Go ha la funzione errore, e l'@eq:cl-phi-erf la trasforma in un valore di riferimento. La tabella dà la distanza tra `Phi(x, n)` e il valore di riferimento $\Phi(x)$, per $n$ riquadri su $[0, x]$.

| $n$ | $x = 1$ | $x = 2$ | $x = 3$ |
|---|---|---|---|
| 2 | $1.8 \cdot 10^{-4}$ | $3.6 \cdot 10^{-3}$ | $3.8 \cdot 10^{-2}$ |
| 4 | $1.1 \cdot 10^{-5}$ | $4.9 \cdot 10^{-5}$ | $1.7 \cdot 10^{-4}$ |
| 8 | $6.6 \cdot 10^{-7}$ | $2.5 \cdot 10^{-6}$ | $8.6 \cdot 10^{-6}$ |
| 16 | $4.1 \cdot 10^{-8}$ | $1.5 \cdot 10^{-7}$ | $5.5 \cdot 10^{-7}$ |
| 32 | $2.6 \cdot 10^{-9}$ | $9.2 \cdot 10^{-9}$ | $3.4 \cdot 10^{-8}$ |
| 64 | $1.6 \cdot 10^{-10}$ | $5.7 \cdot 10^{-10}$ | $2.1 \cdot 10^{-9}$ |

Da $n = 8$ in poi, ogni raddoppio di $n$ divide l'errore per circa 16. Questo è il fattore $2^4$ che la maggiorazione dell'errore della regola di Simpson prevede (@thm:simpson-error). Qui $\varphi''''(t) = (t^4 - 6t^2 + 3) \varphi(t)$, e il suo valore assoluto massimo è $3\varphi(0) \approx 1.20$. Per $x = 3$ e $n = 64$ la maggiorazione è $9.6 \cdot 10^{-8}$, mentre l'errore effettivo è $2.1 \cdot 10^{-9}$. L'@exr:cl-normalcdf-compute chiede di più.

::: example ex:cl-heights (Un esempio svolto: altezze)
Le altezze delle donne adulte in un paese sono vicine a $\mathcal{N}(165, 7^2)$ in centimetri. Calcola la frazione di donne più alte di 180 cm, e l'altezza che il 90% delle donne non supera.

Per l'@eq:cl-normal-standardize, $\mathbb{P}(X > 180) = 1 - \Phi\big( \frac{180 - 165}{7} \big) = 1 - \Phi(2.14) \approx 1 - 0.984 = 0.016$. Quindi circa l'1.6% delle donne è più alta di 180 cm. Per la seconda domanda serve $x$ tale che $\Phi\big( \frac{x - 165}{7} \big) = 0.9$. Un programma dà $\Phi(1.2816) \approx 0.9000$, quindi $x = 165 + 7 \cdot 1.2816 \approx 174.0$ cm. Una popolazione reale non è esattamente normale, e le code estreme del modello richiedono attenzione: il modello assegna una probabilità piccolissima ma positiva a un'altezza di $-10$ cm.
:::

::: pitfall pit:cl-variance-or-sd (Varianza o deviazione standard)
In $\mathcal{N}(\mu, \sigma^2)$ il secondo parametro è la varianza. Quindi $\mathcal{N}(0, 4)$ ha deviazione standard 2, non 4, e in questo caso $\mathbb{P}(X > 2) = 1 - \Phi(1) \approx 0.16$. Alcuni libri e programmi usano $\sigma$ come secondo parametro. Mathlib scrive `gaussianReal μ v` con la varianza `v`, che deve essere un numero reale non negativo.
:::

::: check chk:cl-normal
1. Sia $X \sim \mathcal{N}(10, 4)$. Calcola $\mathbb{P}(X \le 13)$, $\mathbb{P}(8 < X \le 12)$ e $\mathbb{P}(X > 6)$.
2. Sia $Z \sim \mathcal{N}(0, 1)$. Trova la legge di $3 - 2Z$, e trova $c$ tale che $\mathbb{P}(\lvert Z \rvert \le c) = 0.95$.
3. La regola di Simpson con $n = 16$ intervalli ha errore $5.5 \cdot 10^{-7}$ in $x = 3$. Prevedi l'errore per $n = 128$, e spiega perché.
:::
