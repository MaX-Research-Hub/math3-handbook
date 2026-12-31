---
title: Varianza, deviazione standard e momenti
source: content/P1-probability/04-expectation/05-exp-variance.md
source_hash: "d7ca5039"
translator: agent
reviewed_by: ""
---

Due giochi sono gratuiti. Nel primo, una moneta equilibrata decide se vinci o perdi 1 euro. Nel secondo, la moneta decide se vinci o perdi 1000 euro. Tutti e due i giochi hanno guadagno medio 0, ma pochi li trovano ugualmente invitanti. La media dice dove si equilibrano i valori. Non dice niente su quanto si disperdono attorno a quel punto. Questa sezione misura la dispersione.

## La definizione

Una prima idea è la distanza media $\mathbb{E}[|X - \mu|]$ dalla media $\mu$. Il valore assoluto è scomodo da calcolare. Il quadrato è più facile, e porta alla formula della @prop:variance-formula, alla disuguaglianza di Chebyshev e, nei capitoli successivi, al teorema del limite centrale.

::: definition def:variance (Varianza e deviazione standard)
Sia $X$ una variabile aleatoria con $\mathbb{E}[X^2] < \infty$ e sia $\mu = \mathbb{E}[X]$. La **varianza** di $X$ è
$$ \operatorname{Var}(X) = \mathbb{E}\big[(X - \mu)^2\big] , $$
e la **deviazione standard** di $X$ è $\sigma = \sqrt{\operatorname{Var}(X)}$. Scriviamo $\sigma_X$ quando dobbiamo nominare la variabile.
:::

::: lean def:variance
:::

La definizione richiede $\mu$, quindi $X$ deve essere integrabile. Questo segue da $\mathbb{E}[X^2] < \infty$, poiché $|x| \le \frac12 (1 + x^2)$ per ogni $x$. Allora $(X - \mu)^2 = X^2 - 2\mu X + \mu^2$ è integrabile per linearità. La varianza è almeno 0, poiché è la media di un quadrato. Ha le unità di $X$ al quadrato: per una lunghezza in metri, la varianza è in metri quadrati. La deviazione standard ha le unità di $X$, ed è la dimensione tipica della deviazione $X - \mu$.

::: proposition prop:variance-formula (Regole per la varianza)
Sia $\mathbb{E}[X^2] < \infty$ e siano $a, b \in \mathbb{R}$. Allora
$$ \operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2 \qquad \text{e} \qquad \operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X) . $$
In particolare $\mathbb{E}[X]^2 \le \mathbb{E}[X^2]$ e la deviazione standard di $aX + b$ è $|a| \, \sigma_X$.
:::

::: proof
Sia $\mu = \mathbb{E}[X]$. Per linearità (@thm:linearity-expectation),
$$ \mathbb{E}\big[(X - \mu)^2\big] = \mathbb{E}[X^2] - 2\mu \, \mathbb{E}[X] + \mu^2 = \mathbb{E}[X^2] - \mu^2 . $$
La variabile $aX + b$ ha media $a\mu + b$, quindi $(aX + b) - (a\mu + b) = a(X - \mu)$, e $\operatorname{Var}(aX + b) = \mathbb{E}[a^2 (X - \mu)^2] = a^2 \operatorname{Var}(X)$. La disuguaglianza vale perché la varianza è almeno 0.
:::

::: lean prop:variance-formula
:::

Una traslazione di $b$ sposta tutti i valori, ma non cambia la dispersione. Un cambio di scala di fattore $a$ moltiplica tutte le distanze per $|a|$. Quindi se $\sigma_X > 0$, la variabile standardizzata $Z = (X - \mu)/\sigma_X$ ha media 0 e varianza 1. Un valore di $Z$ dice di quante deviazioni standard $X$ si trova dalla sua media.

## Esempi

::: example ex:exp-variance-examples (Varianze)
1. Un'indicatrice $\mathbf{1}_A$ con $\mathbb{P}(A) = p$: $\mathbf{1}_A^2 = \mathbf{1}_A$, quindi $\operatorname{Var}(\mathbf{1}_A) = p - p^2 = p(1 - p)$. Una moneta equilibrata dà $\frac14$, il valore massimo.
2. Un dado equilibrato: $\mathbb{E}[X^2] = \frac{91}{6}$ e $\mathbb{E}[X] = \frac72$, quindi $\operatorname{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{35}{12}$ e $\sigma \approx 1.71$.
3. Uniforme su $[a, b]$: prima per $[0, 1]$, $\operatorname{Var}(U) = \frac13 - \frac14 = \frac{1}{12}$. Poi $X = a + (b - a) U$ è uniforme su $[a, b]$, e $\operatorname{Var}(X) = \frac{(b - a)^2}{12}$.
4. Esponenziale di parametro $\lambda$: $\mathbb{E}[X^2] = \int_0^\infty x^2 \lambda e^{-\lambda x} \, dx = \frac{2}{\lambda^2}$ per due integrazioni per parti, quindi $\operatorname{Var}(X) = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$. La deviazione standard è uguale alla media $\frac{1}{\lambda}$.
5. I due giochi dell'introduzione hanno varianze 1 e $10^6$, e deviazioni standard 1 e 1000 euro.
:::

La @fig:exp-variance-spread mostra tre densità con media 0 e deviazioni standard $\frac12$, 1 e 2. Una deviazione standard piccola concentra la massa vicino alla media. Una grande la disperde.

::: figure fig:exp-variance-spread {fig=p1-variance-spread width=1}
Tre densità con media 0. (a) Densità normali con deviazioni standard $\frac12$, 1 e 2; i segni indicano $\pm \sigma$ per ognuna. (b) Densità uniformi su $[-\sqrt3 \, \sigma, \sqrt3 \, \sigma]$ per gli stessi valori di $\sigma$: l'ampiezza di una legge uniforme con deviazione standard $\sigma$ è $2\sqrt3 \, \sigma$.
:::

Un controesempio: una variabile può avere una media ma non una varianza. Sia $X$ con densità $2x^{-3}$ su $[1, \infty)$. Allora $\mathbb{E}[X] = \int_1^\infty 2x^{-2} \, dx = 2$, ma $\mathbb{E}[X^2] = \int_1^\infty 2x^{-1} \, dx = \infty$. Quindi $X$ è integrabile, ma $\operatorname{Var}(X)$ non è definita. In questo caso scriviamo $\operatorname{Var}(X) = \infty$.

## Momenti

La media usa $X$, e la varianza usa $X^2$. Le potenze successive misurano altre caratteristiche della forma: la terza riguarda l'asimmetria, la quarta il peso delle code.

::: definition def:moment (Momenti)
Sia $k \ge 1$ un intero, e sia $X$ una variabile aleatoria con $\mathbb{E}[|X|^k] < \infty$. Il **momento** di ordine $k$ di $X$ è $\mathbb{E}[X^k]$, e il momento centrale di ordine $k$ è $\mathbb{E}[(X - \mathbb{E}[X])^k]$.
:::

::: lean def:moment
:::

Quindi la media è il primo momento, e la varianza è il secondo momento centrale. Per il @thm:lotus, $\mathbb{E}[X^k] = \sum_x x^k p_X(x)$ per una $X$ discreta, e $\mathbb{E}[X^k] = \int x^k f_X(x) \, dx$ per una $X$ con densità.

::: proposition prop:exp-lower-moments (I momenti di ordine minore esistono)
Se $\mathbb{E}[|X|^k] < \infty$ e $1 \le j \le k$, allora $\mathbb{E}[|X|^j] < \infty$.
:::

::: proof
Per $|x| \le 1$ si ha $|x|^j \le 1$, e per $|x| > 1$ si ha $|x|^j \le |x|^k$. Quindi $|X|^j \le 1 + |X|^k$, e la monotonia dà $\mathbb{E}[|X|^j] \le 1 + \mathbb{E}[|X|^k] < \infty$.
:::

::: lean prop:exp-lower-moments
:::

::: example ex:exp-moments-worked (Un esempio svolto: i momenti della legge uniforme)
Sia $U$ uniforme su $[0, 1]$. Allora $\mathbb{E}[U^k] = \int_0^1 x^k \, dx = \frac{1}{k + 1}$. Sia $X = 2U - 1$, uniforme su $[-1, 1]$. I suoi momenti dispari sono 0 per simmetria, e i suoi momenti pari sono $\mathbb{E}[X^{2m}] = \int_{-1}^1 \frac{x^{2m}}{2} \, dx = \frac{1}{2m + 1}$. Quindi $\operatorname{Var}(X) = \frac13$, che è $4 \cdot \frac{1}{12}$, come dice la @prop:variance-formula con $a = 2$. Il quarto momento diviso il quadrato della varianza è $\frac{1/5}{1/9} = \frac95$; per le leggi normali questo rapporto è 3 (Capitolo 6), poiché le loro code sono più pesanti.
:::

::: pitfall pit:exp-variance-scale (Le varianze si sommano come quadrati)
$\operatorname{Var}(2X) = 4 \operatorname{Var}(X)$, non $2 \operatorname{Var}(X)$. E in generale $\operatorname{Var}(X + Y) \ne \operatorname{Var}(X) + \operatorname{Var}(Y)$: per $Y = -X$ il primo membro è 0. Il Capitolo 7 mostra che le varianze di variabili indipendenti si sommano. Le deviazioni standard non si sommano mai in questo modo, nemmeno per variabili indipendenti.
:::

::: check chk:exp-variance
1. Calcola la varianza e la deviazione standard di una variabile con valori 0 e 10, ognuno con probabilità $\frac12$.
2. Una temperatura in gradi Celsius ha media 20 e deviazione standard 5. Calcola la media e la deviazione standard in gradi Fahrenheit, $F = \frac95 C + 32$.
3. Dimostra che $\operatorname{Var}(X) = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] - \mathbb{E}[X]^2$.
:::
