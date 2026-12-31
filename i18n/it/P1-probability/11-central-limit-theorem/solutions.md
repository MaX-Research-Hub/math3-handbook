---
title: Soluzioni
source: content/P1-probability/11-central-limit-theorem/solutions.md
source_hash: "83561ae1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:clt-statement
1. Qui $\mu = p$ e $\sigma^2 = p(1 - p)$, quindi $Z_n = \frac{S_n - np}{\sqrt{np(1 - p)}}$.
2. Il totale ha media 200 e deviazione standard $2\sqrt{100} = 20$. Il valore 230 dista $1.5$ deviazioni standard dalla media, quindi la probabilità è circa $1 - \Phi(1.5) \approx 0.067$.
3. Se $\sigma^2 = 0$, ogni $X_i$ vale $\mu$ con probabilità 1, quindi $S_n - n\mu = 0$ e la divisione per $\sigma\sqrt n$ non è definita. Non c'è casualità da descrivere.
:::

::: answer chk:clt-distribution
1. Per $0 \le x < 1$, $F_n(x) = \frac{\lfloor nx \rfloor}{n}$ e $|F_n(x) - x| \le \frac1n$. Per $x < 0$ tutte e due le funzioni valgono 0 e per $x \ge 1$ valgono tutte e due 1. Quindi $F_n(x) \to x$ in ogni $x$, la funzione di ripartizione di $U$.
2. Sì. Il limite è continuo, quindi si applica la @prop:clt-polya. Direttamente, la maggiorazione $|F_n(x) - F(x)| \le \frac1n$ vale per tutti gli $x$ insieme.
3. Intanto $-Z_n \xrightarrow{d} Z$. Infatti $\Phi$ è continua, quindi anche $\mathbb{P}(Z_n < x) \to \Phi(x)$, e $\mathbb{P}(-Z_n \le y) = 1 - \mathbb{P}(Z_n < -y) \to 1 - \Phi(-y) = \Phi(y)$. Poi la @prop:clt-affine con $a = 2$ e $b = 3$ dà $3 - 2Z_n \xrightarrow{d} 3 + 2Z$, che è normale con media 3 e varianza 4.
:::

::: answer chk:clt-de-moivre
1. Qui $np = 50$ e $\sqrt{npq} = 5$, quindi $\mathbb{P}(S = 50) \approx \frac15 \varphi(0) = \frac{1}{5\sqrt{2\pi}} \approx 0.0798$. Il valore esatto è $\binom{100}{50}2^{-100} \approx 0.0796$.
2. Per $p = \frac12$. Il resto è $\frac{x^3(q - p)}{6\sqrt{npq}}$ a questo ordine, e $q - p = 0$. La legge binomiale con $p = \frac12$ è simmetrica rispetto alla media, come la legge normale.
3. Il contenitore ha distribuzione binomiale con media 10 e deviazione standard $\sqrt5 \approx 2.24$. L'intervallo $10 \pm 1.96 \cdot 2.24 = 10 \pm 4.4$ dà i contenitori da 6 a 14. La probabilità esatta di questi contenitori è $0.959$.
:::

::: answer chk:clt-mgf-continuity
1. $M_{Z_n}(t) = \frac{n}{2}\int_{-1/n}^{1/n} e^{tx} \, dx = \frac{\sinh(t/n)}{t/n}$ per $t \ne 0$, e questa tende a 1, la funzione generatrice dei momenti della costante 0. Quindi $Z_n \xrightarrow{d} 0$.
2. La base è $1 + \frac{c_n}{n}$ con $c_n = -2 + \frac1n \to -2$, quindi il limite è $e^{-2}$.
3. $\mathbb{E}[X^2] = \int_1^\infty 3x^{-2} \, dx = 3$ è finito. Per ogni $t > 0$, $e^{tx} x^{-4} \to \infty$ per $x \to \infty$, quindi $\mathbb{E}[e^{tX}] = \infty$. La funzione generatrice dei momenti è finita solo per $t \le 0$ e non su un intorno di 0.
:::

::: answer chk:clt-mgf-proof
1. L'indipendenza si usa nel passo 2: la funzione generatrice dei momenti della somma è il prodotto delle funzioni generatrici dei momenti. Si usa la stessa legge per scrivere il prodotto come potenza di un'unica funzione $M_Y$.
2. $\cosh s = 1 + \frac{s^2}{2} + \frac{s^4}{24} + \cdots$. Con $s = \frac{t}{\sqrt n}$, $\cosh\frac{t}{\sqrt n} = 1 + \frac{c_n}{n}$ con $c_n = \frac{t^2}{2} + \frac{t^4}{24n} + \cdots \to \frac{t^2}{2}$. Il @lem:clt-exp-limit dà il limite $e^{t^2/2}$.
3. Il @lem:clt-exp-limit richiede $c_n \to \frac{t^2}{2}$. Se $\rho$ è solo limitata, $c_n$ può tendere a un altro numero o non avere limite, e il limite della potenza può essere diverso da $e^{t^2/2}$.
:::

::: answer chk:clt-general
1. Si applica il @thm:clt, poiché la varianza è $3 - \frac94 = \frac34$, che è finita. Il @thm:clt-mgf non si applica, perché la legge non ha funzione generatrice dei momenti in un intorno di 0.
2. $s_n^2 = \sum_{k=1}^n k^2 \approx \frac{n^3}{3}$ e $\sum_{k=1}^n \mathbb{E}|X_k|^3 = \sum k^3 \approx \frac{n^4}{4}$. Il rapporto nella condizione di Lyapunov con $\delta = 1$ è circa $\frac{n^4/4}{(n^3/3)^{3/2}} = \frac{3^{3/2}}{4\sqrt n} \to 0$, quindi la condizione è soddisfatta.
3. Qui $s_n = 1$, e la somma nell'@eq:clt-lindeberg è $\mathbb{E}[X_1^2 \, \mathbf{1}\{|X_1| > \varepsilon\}]$, un numero positivo fisso. La condizione non è soddisfatta. Ma $\frac{S_n}{s_n} = X_1$ è esattamente normale. La condizione di Lindeberg è sufficiente per il teorema; non è necessaria.
:::

::: answer chk:clt-uses
1. La media è 50 e la deviazione standard è 5. Senza la correzione, $\Phi(\frac{40 - 50}{5}) = \Phi(-2) \approx 0.0228$. Con la correzione, $\Phi(\frac{40.5 - 50}{5}) = \Phi(-1.9) \approx 0.0287$. Il valore esatto è $0.0284$.
2. $12.3 \pm 1.96 \cdot \frac{2.0}{\sqrt{400}} = 12.3 \pm 0.196$, quindi l'intervallo è $[12.10, 12.50]$.
3. $1.96 \cdot \frac{1}{2\sqrt n} \le 0.01$ dà $n \ge 98^2 = 9604$.
:::

::: answer chk:clt-berry-esseen
1. $\rho = \mathbb{E}|U - \frac12|^3 = 2\int_0^{1/2} x^3 \, dx = \frac{1}{32}$ e $\sigma^3 = 12^{-3/2}$. Quindi $\frac{\rho}{\sigma^3} = \frac{12^{3/2}}{32} \approx 1.299$.
2. La maggiorazione $\frac{0.4748}{\sqrt n} < 0.01$ vale quando $n > 47.48^2 \approx 2254.4$, quindi $n \ge 2255$.
3. Sia la funzione di ripartizione di $Z_n$ con un salto $J$ in un punto $x_0$. Nei punti poco a sinistra di $x_0$ questa funzione è vicina a $F_n(x_0-)$, e in $x_0$ vale $F_n(x_0-) + J$. La funzione $\Phi$ è continua, quindi in un intorno di $x_0$ è vicina a un unico numero $\Phi(x_0)$. Questo numero differisce da $F_n(x_0-)$ oppure da $F_n(x_0-) + J$ di almeno $\frac J2$.
:::

## Esercizi

::: solution exr:clt-normal-binomial
La media è 50 e la deviazione standard è 5. Senza la correzione, $\mathbb{P}(S \ge 60) \approx 1 - \Phi(2) = 0.02275$. Con la correzione, $1 - \Phi\big(\frac{59.5 - 50}{5}\big) = 1 - \Phi(1.9) = 0.02872$. Gli errori sono $0.0057$ e $0.0003$, quindi la correzione riduce l'errore di un fattore 20.
:::

::: solution exr:clt-normal-poisson
La media è 100 e la deviazione standard è 10. Con la correzione, $\mathbb{P}(X \le 90) \approx \Phi\big(\frac{90.5 - 100}{10}\big) = \Phi(-0.95) = 0.1711$. Senza, $\Phi(-1) = 0.1587$. Il valore esatto è $0.1714$. Una variabile di Poisson con media 100 ha la legge della somma di 100 variabili di Poisson indipendenti con media 1, che hanno varianza finita, quindi si applica il @thm:clt. L'@ex:clt-poisson-normal dà lo stesso risultato con la funzione generatrice dei momenti.
:::

::: solution exr:clt-standardize
1. $\mathbb{E}[\overline{U}] = \frac12$ e $\operatorname{Var}(\overline{U}) = \frac{1}{12 \cdot 50} = \frac{1}{600}$, quindi la deviazione standard è $\frac{1}{\sqrt{600}} \approx 0.0408$.
2. $Z_{50} = \sqrt{600}\,(\overline{U} - \frac12)$.
3. $\mathbb{P}(\overline{U} > 0.55) = \mathbb{P}(Z_{50} > 0.05\sqrt{600}) \approx 1 - \Phi(1.225) \approx 0.110$.
:::

::: solution exr:clt-dice-sum
La somma ha media 350 e deviazione standard $\sqrt{100 \cdot 35/12} \approx 17.08$. Con la correzione, $\mathbb{P}(S \le 330) \approx \Phi\big(\frac{330.5 - 350}{17.08}\big) = \Phi(-1.142) \approx 0.1268$, contro il valore esatto $0.12695$. Per l'1% più alto, $1 - \Phi(z) = 0.01$ dà $z = 2.326$. Poi $\mathbb{P}(S \ge c + 1) \approx 1 - \Phi\big(\frac{c + 0.5 - 350}{17.08}\big) = 0.01$ dà $c + 0.5 \approx 389.7$, quindi $c \approx 389$.
:::

::: solution exr:clt-uniform-twelve
1. $\mathbb{E}[W] = 12 \cdot \frac12 - 6 = 0$, e $\operatorname{Var}(W) = 12 \cdot \frac{1}{12} = 1$ per il @thm:variance-of-sum.
2. $W = \frac{1}{\sqrt{12}}(Y_1 + \cdots + Y_{12})$ con le $Y_i$ indipendenti, di media 0 e varianza 1. In $\mathbb{E}[(Y_1 + \cdots + Y_{12})^4]$ solo i termini $Y_i^4$ e $Y_i^2 Y_j^2$ hanno media diversa da 0. Quelli del primo tipo sono 12, uno per ogni $i$, e quelli del secondo sono $3 \cdot 12 \cdot 11$, contati con i coefficienti. Quindi $\mathbb{E}[W^4] = \frac{12 \cdot \frac95 + 396}{144} = 2.9$, un po' meno di 3. Le code di $W$ sono più leggere di quelle normali.
3. $|W| \le 6$ sempre, quindi $\mathbb{P}(|W| > 6) = 0$. La legge normale dà $2 \cdot 10^{-9}$. Intorno al centro $W$ è buona, ma non ha code lontane. Una simulazione di eventi rari con $W$ non li vedrebbe mai. Il Capitolo 13 dà metodi esatti.
:::

::: solution exr:clt-monte-carlo-samples
1. $\mathbb{E}[e^U] = e - 1$ e $\mathbb{E}[e^{2U}] = \frac{e^2 - 1}{2}$, quindi $\operatorname{Var}(e^U) = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.2420$ e $\sigma \approx 0.492$.
2. $1.96 \cdot \frac{0.492}{\sqrt n} \le 0.001$ dà circa $n \ge 930{,}000$.
3. Hoeffding richiede $2e^{-2n\varepsilon^2/(e - 1)^2} \le 0.05$, quindi $n \ge \frac{(e - 1)^2 \ln 40}{2 \cdot 10^{-6}} \approx 5.45$ milioni, quasi 6 volte tanti.
:::

::: solution exr:clt-poll-small-p
La funzione $p(1 - p)$ cresce su $[0, \frac12]$, quindi $p(1 - p) \le 0.09$ per $p \le 0.1$. La condizione $1.96\sqrt{0.09/n} \le 0.03$ dà $n \ge \frac{1.96^2 \cdot 0.09}{0.0009} = 384.2$, quindi bastano 385 persone. Senza sapere che $p \le 0.1$, il sondaggio dell'@ex:clt-poll ne aveva richiesti 1068. Conoscere qualcosa su $p$ fa risparmiare quasi due terzi del campione.
:::

::: solution exr:clt-sample-sd
Sviluppa il quadrato: $\sum_i (X_i - \overline{X}_n)^2 = \sum_i X_i^2 - 2\overline{X}_n \sum_i X_i + n\overline{X}_n^2 = \sum_i X_i^2 - n\overline{X}_n^2$. Dividi per $n - 1$ per ottenere la formula. Le variabili $X_i^2$ sono indipendenti e identicamente distribuite con media finita $\sigma^2 + \mu^2$, quindi $\frac1n\sum X_i^2 \to \sigma^2 + \mu^2$ quasi certamente per la legge forte. Inoltre $\overline{X}_n \to \mu$ quasi certamente. Tutti e due i limiti valgono fuori da un evento di probabilità 0, poiché l'unione di due eventi di questo tipo ha probabilità 0. Lì $s_n^2 \to 1 \cdot (\sigma^2 + \mu^2 - \mu^2) = \sigma^2$, e $s_n \to \sigma$ perché la radice quadrata è continua.
:::

::: solution exr:clt-maximum-uniform
Per $x \ge 0$ e $n > x$, $\mathbb{P}(n(1 - M_n) > x) = \mathbb{P}(M_n < 1 - \frac xn) = (1 - \frac xn)^n \to e^{-x}$ per la @prop:elem-exp-limit. Quindi $\mathbb{P}(n(1 - M_n) \le x) \to 1 - e^{-x}$ per $x \ge 0$, e tutti e due i membri valgono 0 per $x < 0$. Questa è la legge esponenziale con media 1. Per $n = 1000$, $\mathbb{P}(M_{1000} < 0.999) = \mathbb{P}(1000(1 - M_{1000}) > 1) \approx e^{-1} \approx 0.368$. Il valore esatto è $0.999^{1000} \approx 0.3677$.
:::

::: solution exr:clt-galton
Il test `TestBoardHundredRows` del pacchetto fa questo con il seme $(2026, 2)$.

1. Il contenitore 50 ha 7975 palline. La sua media è $7958.9$, e la forma locale dà $100000 \cdot \frac{\varphi(0)}{5} = 7978.8$. La deviazione standard del conteggio è circa $\sqrt{7958.9 \cdot 0.92} \approx 86$, quindi la differenza sta dentro il rumore.
2. I contenitori da 31 a 69 hanno un conteggio atteso almeno 5; ce ne sono 39. La statistica vale $32.23$. La sua media per una tavola corretta è circa 38, quindi il valore è normale.
3. I contenitori $k \le 29$ e $k \ge 71$, 60 in tutto, hanno un conteggio atteso inferiore a 1. Il contenitore 0 ha probabilità $2^{-100} \approx 7.9 \cdot 10^{-31}$, quindi in media servono $2^{100} \approx 1.3 \cdot 10^{30}$ palline.
:::

::: solution exr:clt-sup-distance
Il test `TestBernoulliTenth` del pacchetto fa questo, con i semi $(2026, 300)$, $(2026, 301)$ e $(2026, 302)$. Ha trovato $D_n = 0.2353$, $0.0822$ e $0.0284$, quindi $\sqrt n \, D_n = 0.744$, $0.822$ e $0.897$. Tutti e tre sono sotto il valore di Berry-Esseen $1.298$. La distanza esatta a $n = 1000$ è $\frac{0.841}{\sqrt{1000}} = 0.0266$. La funzione di ripartizione empirica di 100000 copie differisce da quella vera fino a circa $0.003$, e l'estremo superiore raccoglie questo rumore nel suo punto peggiore. Quindi la stima è un po' troppo grande.
:::

::: solution exr:clt-lean
Le condizioni dell'esercizio sono quelle del teorema di Mathlib, quindi la dimostrazione è una riga:

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    (X : ℕ → Ω → ℝ) (Y : Ω' → ℝ)
    (hY : HasLaw Y (gaussianReal 0 Var[X 0; P].toNNReal) P')
    (hX : MemLp (X 0) 2 P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun n ω ↦ (√n)⁻¹ * (∑ k ∈ Finset.range n, X k ω - n * P[X 0]))
      atTop Y (fun _ ↦ P) P' :=
  tendstoInDistribution_inv_sqrt_mul_sum_sub hY hX hindep hident
```

Il limite `Y` ha varianza $\sigma^2$, non 1, quindi non c'è divisione per $\sigma$. La somma standardizzata del @thm:clt è $\frac1\sigma$ volte la successione dell'enunciato. Per la @prop:clt-affine con $a_n = \frac1\sigma$ e $b_n = 0$, converge in distribuzione a $\frac{Y}{\sigma}$, che è normale standard. La condizione `MemLp (X 0) 2 P` dice che $\mathbb{E}[X_0^2] < \infty$, cioè la varianza è finita.
:::

::: solution exr:clt-berry-esseen-n
Per un dado, $\frac{\rho}{\sigma^3} = 1.280$, e $\frac{0.4748 \cdot 1.280}{\sqrt n} < 0.01$ dà $n \ge 3693$. Per la legge di Bernoulli con $p = 0.1$, il rapporto è $2.733$ e $n \ge 16{,}843$. Per la moneta equilibrata, $\frac{0.399}{\sqrt n} < 0.01$ dà $n \ge 1592$, mentre la maggiorazione richiede $n \ge 2255$. Per la moneta la maggiorazione è in eccesso solo di un fattore $1.4$ in $n$.
:::

::: hint exr:clt-fixed-point
1. La funzione generatrice dei momenti di $\frac{W + W'}{\sqrt2}$ è $M(\frac{t}{\sqrt2})^2$ per il @thm:mgf-sum-independent. Applica l'identità $k$ volte.
2. Come nell'@eq:clt-mgf-taylor, $M(s) = 1 + \frac{s^2}{2} + o(s^2)$. Con $n = 2^k$, $M(\frac{t}{\sqrt n})^n \to e^{t^2/2}$ per il @lem:clt-exp-limit, ma il primo membro è $M(t)$ per ogni $k$. Concludi con il @thm:mgf-uniqueness e la @prop:mgf-normal.
:::

::: hint exr:clt-de-moivre-full
1. Scrivi $\binom{2m}{m + d} / \binom{2m}{m}$ come rapporto di fattoriali e semplifica.
2. $\ln\frac{m - j + 1}{m + j} = \ln\big(1 - \frac{2j - 1}{m + j}\big)$, che vale $-\frac{2j - 1}{m} + O\big(\frac{d^2}{m^2}\big)$ per $j \le d$. La somma di $2j - 1$ per $j = 1, \ldots, d$ è $d^2$, e $\frac{d^2}{m} = \frac{2d^2}{n}$. Gli errori si sommano in $O(\frac{d^3}{m^2})$, che tende a 0.
3. $\binom{2m}{m} 4^{-m} \sim \frac{1}{\sqrt{\pi m}}$ per il @thm:stirling. Metti insieme le due parti e confronta con $\frac{2}{\sqrt n}\varphi\big(\frac{2d}{\sqrt n}\big)$.
:::

::: hint exr:clt-gamma
Scrivi $(n - 1)! = \frac{n!}{n}$ e usa la formula di Stirling per $n!$. Con $x = n + \sqrt n z$, $\ln(x^{n-1}e^{-x}) = (n - 1)\ln n + (n - 1)\ln(1 + \frac{z}{\sqrt n}) - n - \sqrt n z$. Sviluppa $\ln(1 + u) = u - \frac{u^2}{2} + O(u^3)$; i termini dell'ordine $\sqrt n$ si cancellano e resta $-\frac{z^2}{2}$. Per il picco, poni a 0 la derivata di $(n - 1)\ln x - x$.
:::

::: hint exr:clt-cauchy
1. La legge di Cauchy standard ha $\mathbb{P}(|X| \le 1) = \frac{2}{\pi}\arctan 1 = \frac12$.
2. $\mathbb{P}(|\sqrt n \, \overline{X}_n| \le a) = \frac2\pi \arctan\frac{a}{\sqrt n} \to 0$. Se il limite $W$ esistesse, allora $\mathbb{P}(-a < W \le a) = 0$ nei punti di continuità $\pm a$, per ogni $a$ di questo tipo, il che è impossibile.
3. $a_n = n$: $\frac{S_n}{n} = \overline{X}_n$ è di Cauchy standard per ogni $n$.
:::

::: hint exr:clt-lindeberg
1. Sull'evento, $\frac{|X_k - \mu_k|}{\varepsilon s_n} > 1$, quindi $(X_k - \mu_k)^2 \le \frac{|X_k - \mu_k|^{2+\delta}}{(\varepsilon s_n)^{\delta}}$. Somma su $k$ e dividi per $s_n^2$.
2. Separa $\sigma_k^2 = \mathbb{E}[(X_k - \mu_k)^2]$ sugli eventi $|X_k - \mu_k| \le \varepsilon s_n$ e $|X_k - \mu_k| > \varepsilon s_n$. La prima parte è al più $\varepsilon^2 s_n^2$.
3. $|X_k| \le n^a$ per $k \le n$, e $s_n^2 = \frac13 \sum_{k \le n} k^{2a} \ge c \, n^{2a+1}$. Quindi $\frac{n^a}{s_n} \to 0$, e le indicatrici si annullano per $n$ grande.
4. $\frac{\sigma_n^2}{s_n^2} \to \frac34$. La somma $S_n$ prende i $2^n$ valori $\pm 2 \pm 4 \pm \cdots \pm 2^n$ con probabilità uguali, e questi sono equidistanti. Il limite di $\frac{S_n}{s_n}$ è uniforme su $[-\sqrt3, \sqrt3]$, non normale.
:::
