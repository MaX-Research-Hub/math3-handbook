---
title: "Quanti valori stanno lontano dalla media?"
source: content/S22-statistics/03-standard-deviation/04-sdv-chebyshev.md
source_hash: "d8d1c869"
translator: agent
reviewed_by: ""
---

La deviazione standard è utile perché ci dice quanta parte di una lista si trova vicino alla media. Per una lista il cui istogramma segue una curva normale, circa il 68% dei valori cade entro una deviazione standard dalla media e circa il 95% entro due deviazioni standard (@cor:nor-rule). Molte liste non seguono una curva normale. Le attese del geyser hanno due picchi, e le letture dell'ozono sono asimmetriche. C'è un limite che vale per ogni lista?

## La disuguaglianza di Čebyšëv

::: theorem thm:sdv-chebyshev (La disuguaglianza di Čebyšëv per una lista)
Sia data una lista di $n$ valori con media $\bar{x}$ e deviazione standard $\sigma > 0$, e sia $k > 0$. Allora la frazione dei valori che soddisfano $|x_i - \bar{x}| \geq k\sigma$ è al massimo $\frac{1}{k^2}$.
:::

::: proof
Sia $m$ il numero di valori con $|x_i - \bar{x}| \geq k\sigma$. Chiamiamoli valori lontani. Per la definizione di $\sigma$,
$$ n\sigma^2 = \sum_{i=1}^{n} (x_i - \bar{x})^2 \geq \sum_{\text{lontani } i} (x_i - \bar{x})^2 \geq m \cdot k^2 \sigma^2 . $$
Nella prima disuguaglianza togliamo i termini dei valori che non sono lontani, e questi termini non sono negativi. La seconda vale perché ogni valore lontano ha $(x_i - \bar{x})^2 \geq k^2 \sigma^2$. Dividiamo per $n k^2 \sigma^2 > 0$: $\frac{m}{n} \leq \frac{1}{k^2}$.
:::

Con $k = 2$, al massimo $\frac14$ di una lista qualsiasi si trova a 2 o più deviazioni standard dalla media. Quindi almeno il 75% rientra entro 2 deviazioni standard. Con $k = 3$, almeno $1 - \frac19 \approx 88.9$% rientra entro 3 deviazioni standard. Per $k \leq 1$ il limite è 1 o più e non dice nulla.

::: example ex:sdv-ozone (Le letture dell'ozono)
Le 116 letture dell'ozono hanno media 42.1 ppb e deviazione standard 32.8 ppb. La media meno 2 deviazioni standard è negativa, e nessuna lettura è negativa. La media più 2 deviazioni standard è 107.8 ppb. Solo 7 giorni, cioè il 6.0%, hanno 107.8 ppb o più (@fig:sdv-chebyshev). Il teorema ammette fino al 25%.
:::

::: figure fig:sdv-chebyshev {fig=s22-sdv-chebyshev width=1}
Le letture dell'ozono di 116 giorni a New York nel 1973 [@chambers1983]. Le barre più scure si trovano oltre la media più 2 deviazioni standard. Rappresentano il 6.0% dei giorni.
:::

La @fig:sdv-bound confronta il limite con le due liste reali per diversi valori di $k$. Le percentuali reali si trovano ben al di sotto del limite. Il limite deve valere per ogni lista, anche per quelle strane, quindi è prudente.

::: figure fig:sdv-bound {fig=s22-sdv-bound width=0.85}
La percentuale di valori ad almeno $k$ deviazioni standard dalla media, per le attese del geyser e le letture dell'ozono, e il limite $\frac{100}{k^2}$ di Čebyšëv.
:::

## Il limite non si può migliorare

Alcune liste raggiungono esattamente il limite. Prendi gli 8 valori $-2$, 0, 0, 0, 0, 0, 0, 2. La media è 0 e la varianza è $\frac{4 + 4}{8} = 1$, quindi $\sigma = 1$. I due valori $\pm 2$ si trovano esattamente a 2 deviazioni standard dalla media, e costituiscono $\frac28 = \frac14$ della lista. Quindi nessun limite migliore di $\frac{1}{k^2}$ vale per ogni lista con $k = 2$.

::: pitfall pit:sdv-normal-rule (La regola 68-95 non è un teorema valido per ogni lista)
Le percentuali 68% e 95% valgono per liste che seguono una curva normale. Per altre liste usa il teorema di Čebyšëv. Per esempio, solo il 59.5% delle attese del geyser cade entro una deviazione standard dalla media, perché l'istogramma ha due picchi.
:::

::: check chk:sdv-chebyshev
1. Una lista ha media 50 e deviazione standard 10. Quale percentuale, almeno, cade strettamente tra 30 e 70?
2. Dai una lista di 18 valori che raggiunge il limite di Čebyšëv con $k = 3$.
3. Può il 30% di una lista trovarsi a 2 o più deviazioni standard dalla sua media?
:::
