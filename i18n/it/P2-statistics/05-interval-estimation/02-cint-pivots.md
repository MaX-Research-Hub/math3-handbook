---
title: Pivot
source: content/P2-statistics/05-interval-estimation/02-cint-pivots.md
source_hash: "59fc67e0"
translator: agent
reviewed_by: ""
---

L'intervallo dell'@ex:cint-uniform-max deriva da una quantità, $\frac{M}{\theta}$, la cui legge non dipende da $\theta$. Questo è il metodo generale per gli intervalli esatti.

::: definition def:cint-pivot (Pivot)
Un **pivot** è una funzione $Q(X, \theta)$ dei dati e del parametro la cui legge sotto $P_\theta$ è la stessa per ogni $\theta \in \Theta$ ed è nota.
:::

::: lean def:cint-pivot
:::

Un pivot non è una statistica, poiché contiene $\theta$. Per un campione normale con $\sigma$ noto, $\frac{\sqrt n(\bar X_n - \mu)}{\sigma}$ è un pivot con legge $\mathcal N(0, 1)$. Con $\sigma$ incognito, lo si sostituisce con $S_n$: per il @cor:sdist-t-normal-sample, $\frac{\sqrt n(\bar X_n - \mu)}{S_n}$ ha legge $t(n - 1)$ per ogni $\mu$ e $\sigma$.

::: theorem thm:cint-pivot-interval (Intervalli da un pivot)
Sia $Q(X, \theta)$ un pivot la cui funzione di ripartizione $G$ è continua. Siano $\alpha_1, \alpha_2 \ge 0$ con $\alpha_1 + \alpha_2 = \alpha$, e siano $a$ e $b$ numeri con $G(a) = \alpha_1$ e $G(b) = 1 - \alpha_2$. Allora l'insieme
$$ C(X) = \{\theta \in \Theta : a \le Q(X, \theta) \le b\} $$
è un insieme di confidenza con livello esatto $1 - \alpha$. Se $\theta \mapsto Q(x, \theta)$ è continua e strettamente monotona per ogni $x$, allora $C(X)$ è un intervallo.
:::

::: proof
Per ogni $\theta$, gli eventi $\{\theta \in C(X)\}$ e $\{a \le Q(X, \theta) \le b\}$ coincidono. Sotto $P_\theta$ la variabile $Q(X, \theta)$ ha funzione di ripartizione $G$, che è continua, quindi $P(Q = a) = 0$ e
$$ P_\theta(\theta \in C(X)) = G(b) - G(a) = 1 - \alpha_2 - \alpha_1 = 1 - \alpha . $$
Se $Q(x, \cdot)$ è continua e strettamente crescente, allora l'insieme dei $\theta$ tali che $a \le Q(x, \theta) \le b$ è l'intervallo tra le soluzioni di $Q(x, \theta) = a$ e $Q(x, \theta) = b$, intersecato con $\Theta$. Un $Q$ decrescente dà lo stesso risultato con gli estremi scambiati.
:::

::: lean thm:cint-pivot-interval
:::

La scelta abituale è $\alpha_1 = \alpha_2 = \frac\alpha2$, le code uguali. La @fig:cint-pivot mostra il passaggio dalla legge del pivot all'intervallo per il pivot $t$.

::: theorem thm:cint-t-interval (L'intervallo $t$)
Siano $X_1, \ldots, X_n$ un campione da $\mathcal N(\mu, \sigma^2)$, con $n \ge 2$ e tutti e due i parametri incogniti. Allora
$$ \bar X_n \pm t_{n-1, \alpha/2} \frac{S_n}{\sqrt n} $$
è un intervallo di confidenza per $\mu$ con livello esatto $1 - \alpha$.
:::

::: proof
Il pivot $T = \frac{\sqrt n(\bar X_n - \mu)}{S_n}$ ha legge $t(n - 1)$ per ogni $(\mu, \sigma)$ (@cor:sdist-t-normal-sample), e la sua funzione di ripartizione è continua. Prendi $a = -t_{n-1,\alpha/2}$ e $b = t_{n-1,\alpha/2}$; la legge è simmetrica, quindi tutte e due le code hanno massa $\frac\alpha2$. L'applicazione $\mu \mapsto T$ è strettamente decrescente, e $-t_{n-1,\alpha/2} \le T \le t_{n-1,\alpha/2}$ equivale a $\bar X_n - t_{n-1,\alpha/2} \frac{S_n}{\sqrt n} \le \mu \le \bar X_n + t_{n-1,\alpha/2} \frac{S_n}{\sqrt n}$. Il @thm:cint-pivot-interval dà il livello.
:::

::: lean thm:cint-t-interval
:::

Questo è l'**intervallo t**. Il punto $t_{n-1, \alpha/2}$ è maggiore di $z_{\alpha/2}$, e la larghezza in più compensa la stima di $\sigma$. Per $\alpha = 0.05$, $t_{9, 0.025} = 2.262$, $t_{29, 0.025} = 2.045$, e il limite è $z_{0.025} = 1.960$.

::: example ex:cint-drug-one (Il primo farmaco)
La prima colonna dei dati sul sonno (@ex:desc-sleep-pairs) ha $n = 10$, $\bar x = 0.75$ e $s^2 = 3.201$, quindi $s = 1.789$ e l'errore standard è $\frac{s}{\sqrt{10}} = 0.566$. Con $t_{9,0.025} = 2.262$, l'intervallo al 95% per il sonno medio in più è
$$ 0.75 \pm 2.262 \cdot 0.566 = 0.75 \pm 1.280 = [-0.53, 2.03] . $$
Contiene 0: i dati non mostrano che il primo farmaco aggiunga sonno.
:::

::: figure fig:cint-pivot {fig=p2-cint-pivot width=1}
Il passaggio da un pivot a un intervallo. In alto: la densità $t(9)$ con l'area centrale 0.95 tra $-2.262$ e $2.262$. In basso: i valori di $\mu$ per cui il pivot $\frac{0.75 - \mu}{0.566}$ rientra in tale intervallo, l'intervallo $[-0.53, 2.03]$ dell'@ex:cint-drug-one.
:::

## Una varianza e un tasso

::: proposition prop:cint-variance-interval (L'intervallo per una varianza normale)
Per un campione da $\mathcal N(\mu, \sigma^2)$ con $n \ge 2$,
$$ \Bigl[ \frac{(n-1) S_n^2}{\chi^2_{n-1, \alpha/2}}, \; \frac{(n-1) S_n^2}{\chi^2_{n-1, 1 - \alpha/2}} \Bigr] $$
è un intervallo di confidenza per $\sigma^2$ con livello esatto $1 - \alpha$. Le radici quadrate dei suoi estremi danno un intervallo per $\sigma$.
:::

::: proof
Per il @thm:sdist-normal-sample, $Q = \frac{(n-1) S_n^2}{\sigma^2}$ ha legge $\chi^2(n - 1)$ per ogni $(\mu, \sigma)$, quindi è un pivot con funzione di ripartizione continua. Decresce in $\sigma^2$, e $\chi^2_{n-1,1-\alpha/2} \le Q \le \chi^2_{n-1,\alpha/2}$ dà l'intervallo. L'applicazione $\sigma^2 \mapsto \sigma$ è crescente, quindi gli eventi per $\sigma^2$ e per $\sigma$ coincidono.
:::

::: lean prop:cint-variance-interval
:::

::: example ex:cint-sleep-variance (La dispersione dei guadagni di sonno)
Le dieci differenze di sonno hanno $s^2 = 1.513$. Con $\chi^2_{9, 0.025} = 19.023$ e $\chi^2_{9, 0.975} = 2.700$, l'intervallo per $\sigma^2$ è
$$ \Bigl[ \frac{9 \cdot 1.513}{19.023}, \frac{9 \cdot 1.513}{2.700} \Bigr] = [0.716, 5.042] , $$
e l'intervallo per $\sigma$ è $[0.846, 2.245]$ ore. Non è simmetrico rispetto a $s = 1.230$, perché la [[chi-squared-distribution|legge chi-quadrato]] è asimmetrica (@fig:cint-chi-squared). Con dieci valori, i dati determinano $\sigma$ solo a meno di un fattore di circa 2.7.
:::

::: figure fig:cint-chi-squared {fig=p2-cint-chi-squared width=1}
A sinistra: la densità $\chi^2(9)$ con le code di massa 0.025 tagliate in 2.700 e 19.023. I punti di taglio non sono simmetrici rispetto alla media 9. A destra: l'intervallo $[0.716, 5.042]$ per $\sigma^2$ dalle differenze di sonno, con la stima $s^2 = 1.513$ vicino all'estremo sinistro.
:::

Lo stesso metodo funziona anche al di fuori del modello normale. Se $X_1, \ldots, X_n$ sono esponenziali con tasso $\lambda$, allora $\lambda X_i$ è esponenziale con tasso 1, e $2\lambda X_i$ ha legge $\chi^2(2)$, poiché $\chi^2(2)$ è la legge esponenziale con media 2. Per la @prop:sdist-chi-squared-additive il pivot $2 \lambda \sum_i X_i$ ha legge $\chi^2(2n)$.

::: example ex:cint-exponential-rate (I tempi di attesa di Lan)
I cinque tempi di attesa di Lan nel Capitolo 4 danno $\sum x_i = 6.5$ minuti (@ex:mle-exponential-likelihood), con la stima di massima verosimiglianza $\hat\lambda = \frac{5}{6.5} = 0.769$. Con $\chi^2_{10, 0.975} = 3.247$ e $\chi^2_{10, 0.025} = 20.483$, l'evento $3.247 \le 2\lambda \cdot 6.5 \le 20.483$ dà l'intervallo al 95%
$$ \Bigl[ \frac{3.247}{13}, \frac{20.483}{13} \Bigr] = [0.250, 1.576] $$
per il tasso per minuto. Cinque valori lasciano il tasso incerto per un fattore maggiore di sei.
:::

## Limiti laterali

A volte conta solo un lato: un farmaco deve aggiungere almeno un certo sonno, un componente deve durare almeno un certo tempo. Allora si mette tutto $\alpha$ in una sola coda. Dal pivot $t$, $\bar X_n - t_{n-1,\alpha} \frac{S_n}{\sqrt n}$ è un limite inferiore di confidenza per $\mu$ con livello $1 - \alpha$, poiché $P(T \le t_{n-1,\alpha}) = 1 - \alpha$. Per le differenze di sonno, $t_{9, 0.05} = 1.833$ dà il limite inferiore al 95% $1.58 - 1.833 \cdot 0.389 = 0.87$ ore. È più alto dell'estremo sinistro 0.70 dell'intervallo bilaterale, perché concentra tutto il 5% su un solo lato.

::: pitfall pit:cint-normality (I livelli esatti richiedono il modello)
L'intervallo $t$ e l'intervallo per $\sigma^2$ hanno livello esatto solo con dati normali. Per dati esponenziali con $n = 10$, una simulazione con 200000 campioni dà una copertura di 0.900 per l'intervallo $t$ al 95% e di 0.764 per l'intervallo per $\sigma^2$. Con $n = 100$ l'intervallo $t$ risale a 0.942, per il teorema del limite centrale e il [[slutsky-theorem|teorema di Slutsky]]. L'intervallo per $\sigma^2$ peggiora, a 0.691, perché la varianza di $S_n^2$ dipende dal quarto momento, e la legge chi-quadrato vale solo per dati normali. Controlla la forma dei dati prima di fidarti di un intervallo per la varianza.
:::

::: check chk:cint-pivots
1. Un campione normale di dimensione 16 ha $\bar x = 20.3$ e $s = 2.4$. Dai l'intervallo $t$ al 95% per $\mu$.
2. Dimostra che $\frac{\bar X_n - \mu}{S_n}$ è un pivot nel modello normale, e che $\bar X_n - \mu$ non lo è.
3. Dai il limite superiore di confidenza al 90% per $\sigma^2$ dalle differenze di sonno, con $\chi^2_{9, 0.90} = 4.168$.
:::
