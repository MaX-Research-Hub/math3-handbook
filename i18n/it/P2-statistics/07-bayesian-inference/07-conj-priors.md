---
title: "Scegliere una legge a priori"
source: content/P2-statistics/07-bayesian-inference/07-conj-priors.md
source_hash: "367ca968"
translator: agent
reviewed_by: ""
---

La legge a posteriori dipende dalla legge a priori, e due persone con leggi a priori diverse arrivano a conclusioni diverse a partire dagli stessi dati. Questa sezione discute da dove vengono le leggi a priori, le leggi a priori che non sono vere leggi di probabilità e una regola che non dipende dal modo in cui scriviamo il parametro.

## Leggi a priori informative e piatte

Una legge a priori informativa riassume le conoscenze già disponibili: prove precedenti sulla stessa varietà di semi, le specifiche di una macchina riempitrice, o l'opinione di un esperto. Una legge a priori coniugata rende tutto facile, poiché i suoi parametri fanno da dati precedenti. La $\operatorname{Beta}(2, 2)$ di Minh vale 4 semi. Se 200 semi precedenti di una varietà simile avessero avuto un tasso vicino a 0.6, la legge a priori $\operatorname{Beta}(60, 40)$ li riassumerebbe, con il peso di 100 semi dopo uno sconto per la differenza tra le varietà.

Quando si sa poco, una legge a priori piatta sembra naturale. Per $p \in [0, 1]$ questa è $\operatorname{Beta}(1, 1)$. Per un parametro che varia in un insieme illimitato, come una media normale, una legge a priori piatta non è una legge di probabilità.

::: definition def:conj-improper (Legge a priori impropria)
Una **legge a priori impropria** è una funzione $\pi(\theta) \ge 0$ con $\int_\Theta \pi(\theta) \, d\theta = \infty$. Se $\int_\Theta \pi(\theta) f(x \mid \theta) \, d\theta < \infty$, la legge a posteriori $\pi(\theta \mid x) \propto \pi(\theta) f(x \mid \theta)$ è una legge propria, e la usiamo come nella @def:conj-posterior.
:::

::: lean def:conj-improper
:::

::: example ex:conj-flat-normal (Una legge a priori piatta su una media normale)
Nel @thm:conj-normal-normal, sia $\pi(\mu) = 1$ su $\mathbb{R}$. La legge a posteriori è proporzionale a $\exp\big(-\frac{n(\mu - \bar x)^2}{2\sigma^2}\big)$, quindi $\mu \mid x \sim \operatorname{N}(\bar x, \frac{\sigma^2}{n})$. Questo è il limite del teorema per $\tau_0 \to \infty$. L'intervallo di credibilità al 95% $\bar x \pm 1.96 \frac{\sigma}{\sqrt n}$ è l'intervallo di confidenza per una media normale con $\sigma$ noto.
:::

Una legge a priori impropria è sicura solo quando la legge a posteriori è propria, e questo va controllato per ogni modello e insieme di dati.

::: pitfall pit:conj-improper-posterior (Una legge a posteriori impropria)
Per conteggi di Poisson con la legge a priori $\pi(\lambda) = \frac1\lambda$ su $(0, \infty)$, la legge a posteriori è proporzionale a $\lambda^{s-1}e^{-n\lambda}$. Per $s \ge 1$ questa è $\operatorname{Gamma}(s, n)$. Per $s = 0$, quando non si è osservato nessun evento, l'integrale di $\lambda^{-1}e^{-n\lambda}$ diverge in 0 e non esiste una legge a posteriori. Un programma che campiona da una simile «a posteriori» stampa comunque dei numeri, ma quei numeri non significano niente.
:::

## Piatta rispetto a quale parametro?

Una legge a priori piatta su $p$ non è piatta sul logit $\eta = \ln\frac{p}{1-p}$. Se $p \sim \operatorname{Unif}(0, 1)$, allora $\eta$ ha la densità logistica $\frac{e^\eta}{(1 + e^\eta)^2}$, che ha un picco in 0 (@exr:conj-flat-logit). Quindi «piatta» non è una proprietà delle nostre conoscenze. Dipende dal parametro che abbiamo scelto di scrivere. Jeffreys propose una regola che dà la stessa risposta in ogni parametro [@jeffreys1946].

::: definition def:conj-jeffreys (Legge a priori di Jeffreys)
Per un modello con un parametro reale e l'informazione di Fisher $I(\theta)$ della @def:mle-fisher-information, la **legge a priori di Jeffreys** è $\pi_J(\theta) \propto \sqrt{I(\theta)}$.
:::

::: lean def:conj-jeffreys
:::

::: proposition prop:conj-jeffreys-invariant (Invarianza della legge a priori di Jeffreys)
Sia $\phi = g(\theta)$ con $g$ liscia e strettamente monotona, con $g' \ne 0$. La legge a priori di Jeffreys calcolata nel parametro $\phi$ è la legge di $g(\theta)$ quando $\theta$ ha la legge a priori di Jeffreys calcolata in $\theta$.
:::

::: proof
Scrivi $\theta = h(\phi)$ con $h = g^{-1}$. La log-verosimiglianza in $\phi$ è $\ell(h(\phi))$, quindi il suo punteggio è $\ell'(h(\phi)) h'(\phi)$. L'informazione è la varianza del punteggio, quindi $I_\phi(\phi) = I_\theta(h(\phi)) h'(\phi)^2$, e
$$ \sqrt{I_\phi(\phi)} = \sqrt{I_\theta(h(\phi))} \, |h'(\phi)| . $$
Il secondo membro è la densità di $\phi = g(\theta)$ quando $\theta$ ha densità $\sqrt{I_\theta}$, per la formula di cambio di variabile per le densità. Tutti e due i membri possono essere impropri; l'identità vale come identità tra funzioni.
:::

::: lean prop:conj-jeffreys-invariant
:::

::: example ex:conj-jeffreys-cases (Tre leggi a priori di Jeffreys)
1. Bernoulli. $I(p) = \frac{1}{p(1-p)}$, quindi $\pi_J(p) \propto p^{-1/2}(1-p)^{-1/2}$. Questa è la legge propria $\operatorname{Beta}(\frac12, \frac12)$, e dopo $k$ successi su $n$ prove la legge a posteriori è $\operatorname{Beta}(k + \frac12, n - k + \frac12)$ (@fig:conj-jeffreys).
2. Media normale con $\sigma$ noto. $I(\mu) = \frac{1}{\sigma^2}$ è costante, quindi $\pi_J$ è la legge a priori piatta dell'@ex:conj-flat-normal.
3. Deviazione standard normale con media nota. $I(\sigma) = \frac{2}{\sigma^2}$, quindi $\pi_J(\sigma) \propto \frac{1}{\sigma}$, una legge a priori impropria piatta in $\ln \sigma$.
:::

::: figure fig:conj-jeffreys {fig=p2-conj-jeffreys width=0.8}
La legge a priori di Jeffreys $\operatorname{Beta}(\frac12, \frac12)$ (tratto pieno) accanto alla legge a priori uniforme (tratteggiata). La legge a priori di Jeffreys attribuisce più peso vicino a 0 e 1, dove poche prove ci dicono molto su $p$, poiché l'informazione di Fisher $\frac{1}{p(1-p)}$ lì è massima.
:::

L'intervallo a code uguali ottenuto dalla legge a posteriori di Jeffreys è un buon intervallo frequentista per una proporzione binomiale. Per 14 su 20 è $[0.483, 0.864]$, vicino all'intervallo con legge a priori uniforme $[0.478, 0.854]$ e più corto dell'intervallo di Clopper-Pearson $[0.457, 0.881]$ della @sec:conj-summaries. Per più parametri, Jeffreys usò $\sqrt{\det I(\theta)}$. Questa regola ha i suoi problemi, e i volumi successivi trattano le leggi a priori di riferimento.

## Sensibilità alla legge a priori

Un'analisi accurata ripete il calcolo con diverse leggi a priori ragionevoli. Se le conclusioni coincidono, la legge a priori non conta. Se sono diverse, i dati sono troppo pochi per decidere la questione, e la relazione dovrebbe dirlo.

::: example ex:conj-sensitivity (Tre leggi a priori, due dimensioni del campione)
Prendi le leggi a priori $\operatorname{Beta}(1, 1)$, $\operatorname{Beta}(\frac12, \frac12)$ e $\operatorname{Beta}(10, 10)$. Con 4 successi su 5 prove, le medie a posteriori sono $0.714$, $0.750$ e $0.560$, e gli intervalli al 95% sono $[0.36, 0.96]$, $[0.37, 0.98]$ e $[0.37, 0.74]$. Con 70 successi su 100, le medie sono $0.696$, $0.698$ e $0.667$, e gli intervalli sono $[0.60, 0.78]$, $[0.61, 0.78]$ e $[0.58, 0.75]$ (@fig:conj-priors). I dati di 100 prove prevalgono sulla legge a priori, i dati di 5 prove no.
:::

::: figure fig:conj-priors {fig=p2-conj-priors width=0.8}
Leggi a posteriori da tre leggi a priori: uniforme (tratto pieno), Jeffreys (tratteggiata) e $\operatorname{Beta}(10, 10)$ (tratteggiata a punti). (a) Dopo 4 successi su 5 prove le tre curve differiscono. (b) Dopo 70 successi su 100 prove coincidono quasi.
:::

::: check chk:conj-priors
1. La legge a priori $\pi(\mu) = 1$ per una media normale è propria? La sua legge a posteriori è propria?
2. Trova la legge a priori di Jeffreys per il tasso $\lambda$ di un modello esponenziale, dove $I(\lambda) = \frac{1}{\lambda^2}$.
:::
