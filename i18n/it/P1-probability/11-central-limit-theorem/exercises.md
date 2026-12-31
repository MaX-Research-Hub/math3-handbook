---
title: Esercizi
source: content/P1-probability/11-central-limit-theorem/exercises.md
source_hash: "3bed82bc"
translator: agent
reviewed_by: ""
---

::: exercise exr:clt-normal-binomial {level=1}
Lancia una moneta equilibrata 100 volte e sia $S$ il numero di teste. Approssima $\mathbb{P}(S \ge 60)$ con la legge normale, una volta senza e una volta con la correzione di continuità. Il valore esatto è $0.02844$. Quale approssimazione è migliore e di quanto?
:::

::: exercise exr:clt-normal-poisson {level=1}
Il numero di chiamate a un servizio di assistenza in un giorno è una variabile di Poisson con media 100. Approssima la probabilità di al più 90 chiamate, con e senza la correzione di continuità. Spiega perché l'approssimazione normale si può usare, con l'@ex:clt-poisson-normal o con il @thm:clt.
:::

::: exercise exr:clt-standardize {level=1}
Siano $U_1, \ldots, U_{50}$ indipendenti e uniformi su $[0, 1]$, e sia $\overline{U}$ la loro media.

1. Determina la media e la deviazione standard di $\overline{U}$.
2. Scrivi la somma standardizzata $Z_{50}$ in termini di $\overline{U}$.
3. Approssima $\mathbb{P}(\overline{U} > 0.55)$.
:::

::: exercise exr:clt-dice-sum {level=2}
Lancia 100 dadi equilibrati. Approssima la probabilità che la somma sia al più 330, con la correzione di continuità. Il valore esatto è $0.12695$. Poi trova il numero $c$ tale che la somma superi $c$ con probabilità di circa l'1%.
:::

::: exercise exr:clt-uniform-twelve {level=2}
Siano $U_1, \ldots, U_{12}$ indipendenti e uniformi su $[0, 1]$, e sia $W = U_1 + \cdots + U_{12} - 6$.

1. Dimostra che $\mathbb{E}[W] = 0$ e $\operatorname{Var}(W) = 1$.
2. Calcola $\mathbb{E}[W^4]$ e confrontalo con il valore 3 della legge normale standard. Usa $\mathbb{E}[Y^4] = \frac95$ per $Y = \sqrt{12}(U_1 - \frac12)$.
3. Quanto vale $\mathbb{P}(|W| > 6)$? Confrontalo con il valore normale $2 \cdot 10^{-9}$. $W$ è una buona fonte di variabili normali per le code?
:::

::: exercise exr:clt-monte-carlo-samples {level=2}
Stima $\int_0^1 e^x \, dx = e - 1$ con il metodo di Monte Carlo usando $n$ punti uniformi.

1. Calcola la varianza di $e^U$ per $U$ uniforme su $[0, 1]$.
2. Quanti punti servono per avere un errore al più $0.001$ con probabilità di circa il 95%, per il teorema del limite centrale?
3. Quanti punti richiede la disuguaglianza di Hoeffding (@thm:hoeffding), con $1 \le e^U \le e$?
:::

::: exercise exr:clt-poll-small-p {level=2}
Un sondaggio stima la frazione $p$ di persone mancine. Si sa che la frazione è al più $0.1$. Quante persone deve interrogare il sondaggio per avere un errore di al più 3 punti percentuali con probabilità di circa il 95%? Confronta con l'@ex:clt-poll, che non supponeva niente su $p$.
:::

::: exercise exr:clt-sample-sd {level=2}
Siano $X_1, X_2, \ldots$ i.i.d. con media $\mu$ e varianza $\sigma^2 < \infty$, e sia $s_n$ la deviazione standard campionaria della @sec:clt-uses. Dimostra che
$$ s_n^2 = \frac{n}{n - 1}\Big(\frac1n \sum_{i=1}^n X_i^2 - \overline{X}_n^2\Big) , $$
e usa la legge forte (@thm:strong-law) due volte per dimostrare che $s_n \to \sigma$ quasi certamente.
:::

::: exercise exr:clt-maximum-uniform {level=2}
Siano $U_1, U_2, \ldots$ indipendenti e uniformi su $[0, 1]$, e sia $M_n = \max(U_1, \ldots, U_n)$. Dimostra che $n(1 - M_n)$ converge in distribuzione a una variabile esponenziale con media 1. Qual è la probabilità approssimata che il massimo di 1000 numeri casuali sia inferiore a $0.999$?
:::

::: exercise exr:clt-galton {level=2 compute=true}
Usa `Board` di `examples/P1/galton` per far cadere 100000 palline attraverso 100 file.

1. Confronta il conteggio del contenitore 50 con la sua media $100000\binom{100}{50}2^{-100}$ e con la forma locale del @thm:de-moivre-laplace.
2. Calcola la statistica chi-quadrato sui contenitori con un conteggio atteso di almeno 5. Quanti sono?
3. Quali contenitori hanno un conteggio atteso minore di 1? Quante palline servono in media perché una cada nel contenitore 0?
:::

::: exercise exr:clt-sup-distance {level=2 compute=true}
Siano le $X_i$ di Bernoulli con $p = 0.1$. Usa `StandardizedSums` e `SupDistance` di `examples/P1/galton` con 100000 copie per stimare $D_n$ per $n = 10, 100, 1000$. Confronta $\sqrt n \, D_n$ con la costante di Berry-Esseen $0.4748 \cdot 2.733 = 1.298$ e con il valore esatto $0.841$ della @fig:clt-berry-esseen a $n = 1000$. Perché la simulazione stima la distanza un po' in eccesso?
:::

::: exercise exr:clt-lean {level=2 lean=true}
In Mathlib, `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub` è il teorema del limite centrale per variabili i.i.d. reali con secondo momento finito. Il suo limite è una variabile `Y` con legge normale di media 0 e varianza $\sigma^2$, su un secondo spazio di probabilità. Completa la dimostrazione.

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    (X : ℕ → Ω → ℝ) (Y : Ω' → ℝ)
    (hY : HasLaw Y (gaussianReal 0 Var[X 0; P].toNNReal) P')
    (hX : MemLp (X 0) 2 P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun n ω ↦ (√n)⁻¹ * (∑ k ∈ Finset.range n, X k ω - n * P[X 0]))
      atTop Y (fun _ ↦ P) P' := by
  sorry
```

Poi spiega perché l'enunciato divide per $\sqrt n$ e non per $\sigma\sqrt n$, e come la @prop:clt-affine lo collega con il @thm:clt.
:::

::: lean exr:clt-lean
:::

::: exercise exr:clt-berry-esseen-n {level=2}
Quanto deve essere grande $n$ perché la maggiorazione di Berry-Esseen @eq:clt-berry-esseen sia inferiore a $0.01$, per un dado equilibrato e per una legge di Bernoulli con $p = 0.1$? Per la moneta equilibrata, la distanza effettiva è circa $\frac{0.399}{\sqrt n}$. Quanto deve essere grande $n$ perché sia inferiore a $0.01$?
:::

::: exercise exr:clt-fixed-point {level=3}
Sia $W$ di media 0, varianza 1 e con una funzione generatrice dei momenti $M$ finita in un intorno di 0. Sia $W'$ una copia indipendente, e supponi che $\frac{W + W'}{\sqrt 2}$ abbia la stessa legge di $W$.

1. Dimostra che $M(t) = M(\frac{t}{\sqrt 2})^2$, e poi che $M(t) = M(2^{-k/2} t)^{2^k}$ per ogni $k \ge 1$.
2. Usa il metodo del @thm:clt-mgf con $n = 2^k$ per dimostrare che $M(t) = e^{t^2/2}$. Concludi che $W$ è normale standard.
:::

::: exercise exr:clt-de-moivre-full {level=3 source=demoivre1738}
De Moivre lavorò con $p = \frac12$ e un $n = 2m$ pari, e confrontò ogni probabilità con quella centrale.

1. Dimostra che $\frac{\mathbb{P}(S_n = m + d)}{\mathbb{P}(S_n = m)} = \prod_{j=1}^{d} \frac{m - j + 1}{m + j}$.
2. Prendi i logaritmi e dimostra che il rapporto tende a $e^{-2d^2/n}$ per $n \to \infty$ e $\frac{d}{\sqrt n}$ resta limitato.
3. Con la formula di Stirling, dimostra che $\mathbb{P}(S_n = m) \sim \sqrt{\frac{2}{\pi n}}$. Concludi la forma locale del @thm:de-moivre-laplace per $p = \frac12$ senza usare la funzione $g$ della dimostrazione.
:::

::: exercise exr:clt-gamma {level=3}
Sia $S_n$ una somma di $n$ variabili esponenziali indipendenti con media 1, con densità gamma $g_n(x) = \frac{x^{n-1}e^{-x}}{(n-1)!}$, e sia $f_n(z) = \sqrt n \, g_n(n + \sqrt n z)$ la densità di $Z_n = \frac{S_n - n}{\sqrt n}$. Usa la formula di Stirling e lo sviluppo di $\ln(1 + u)$ per dimostrare che $f_n(z) \to \varphi(z)$ per ogni reale $z$. Questo è un teorema limite locale per le densità. Poi dimostra che il picco di $f_n$ è in $z = -\frac{1}{\sqrt n}$.
:::

::: exercise exr:clt-cauchy {level=3}
Siano $X_1, X_2, \ldots$ i.i.d. di Cauchy standard. Dai per noto dal @pit:clt-infinite-variance che $\overline{X}_n$ è di Cauchy standard per ogni $n$.

1. Dimostra che $\mathbb{P}(|\overline{X}_n| > 1) = \frac12$ per ogni $n$, quindi la legge debole non vale.
2. Dimostra che $\frac{S_n}{\sqrt n} = \sqrt n \, \overline{X}_n$ non converge in distribuzione a nessuna variabile aleatoria. Usa il fatto che $\mathbb{P}(|\sqrt n \, \overline{X}_n| \le a) \to 0$ per ogni $a$.
3. Quale scala $a_n$ rende $\frac{S_n}{a_n}$ convergente in distribuzione, e a quale legge?
:::

::: exercise exr:clt-lindeberg {level=4 source=lindeberg1922}
Siano $X_1, X_2, \ldots$ indipendenti con medie $\mu_k$, varianze $\sigma_k^2$ e $s_n^2 = \sigma_1^2 + \cdots + \sigma_n^2$.

1. Dimostra che la condizione di Lyapunov implica la condizione di Lindeberg @eq:clt-lindeberg. Sull'evento $|X_k - \mu_k| > \varepsilon s_n$, confronta $(X_k - \mu_k)^2$ con $\frac{|X_k - \mu_k|^{2+\delta}}{(\varepsilon s_n)^\delta}$.
2. Dimostra che la condizione di Lindeberg implica $\max_{k \le n} \frac{\sigma_k^2}{s_n^2} \to 0$: nessun singolo termine ha una parte fissa della varianza.
3. Sia $X_k$ uniforme su $[-k^a, k^a]$ con $a \ge 0$. Verifica la condizione di Lindeberg ed enuncia la conclusione.
4. Sia $X_k = \pm 2^k$ con probabilità $\frac12$. Dimostra che la condizione della parte 2 non vale. $\frac{S_n}{s_n}$ è approssimativamente normale?
:::

## Parliamone

- Spiega a qualcuno perché le altezze degli adulti sono vicine a una legge normale, mentre i loro redditi no. Quali condizioni del teorema valgono nel primo caso e non nel secondo?
- Discuti con un compagno: un servizio di notizie dice che un sondaggio su 1000 persone ha «un margine di errore di 3 punti». Che cosa significa e che cosa non significa? Chi ha scelto la probabilità del 95%?
- Costruisci una tavola di Galton con un'asse di legno, chiodi e palline piccole, oppure simula uno. Spiega a qualcuno che non conosce la probabilità perché la pila ha una forma a campana, senza formule.
- La regola «30 osservazioni bastano per la legge normale» appare in molti corsi. Trova una legge per cui è molto lontana dal vero, e spiega il perché con l'asimmetria.
- Confronta le tre barre d'errore di una stima di Monte Carlo: Chebyshev, Hoeffding e il teorema del limite centrale. Quale sceglieresti e perché?
