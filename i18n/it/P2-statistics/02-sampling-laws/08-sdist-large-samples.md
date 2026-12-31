---
title: Campioni grandi
source: content/P2-statistics/02-sampling-laws/08-sdist-large-samples.md
source_hash: "30241a91"
translator: agent
reviewed_by: ""
---

Le leggi esatte delle sezioni precedenti richiedono dati normali. Per un campione grande aiuta il teorema del limite centrale: $\frac{\sqrt n(\overline{X} - \mu)}{\sigma}$ è vicino a $\mathcal{N}(0, 1)$ per qualsiasi legge con varianza finita. Ma $\sigma$ è sconosciuta e la sostituiamo con $S$. Il rapporto resta vicino a $\mathcal{N}(0, 1)$? Il **teorema di Slutsky** risponde di sì, e il metodo delta estende la risposta alle funzioni regolari di $\overline{X}$. Scrivi $\xrightarrow{d}$ per la convergenza in distribuzione (@def:convergence-in-distribution) e $\xrightarrow{\mathbb{P}}$ per la convergenza in probabilità (@def:convergence-in-probability).

## Teorema di Slutsky

::: theorem thm:sdist-slutsky (Teorema di Slutsky)
Sia $X_n \xrightarrow{d} X$ e $Y_n \xrightarrow{\mathbb{P}} c$, dove $c$ è una costante. Allora

1. $X_n + Y_n \xrightarrow{d} X + c$;
2. $Y_nX_n \xrightarrow{d} cX$;
3. $\frac{X_n}{Y_n} \xrightarrow{d} \frac Xc$ se $c \ne 0$.
:::

::: proof
Siano $F_n$ e $F$ le funzioni di ripartizione di $X_n$ e $X$. Una funzione di ripartizione ha al più un numero numerabile di punti di discontinuità, quindi ogni intervallo contiene punti di continuità di $F$.

Parte 1. La funzione di ripartizione di $X + c$ è $x \mapsto F(x - c)$. Sia $x - c$ un punto di continuità di $F$ e sia $\varepsilon > 0$ tale che $x - c \pm \varepsilon$ siano anch'esse punti di continuità. Se $X_n + Y_n \le x$ e $|Y_n - c| \le \varepsilon$, allora $X_n \le x - c + \varepsilon$. Quindi
$$ \mathbb{P}(X_n + Y_n \le x) \le F_n(x - c + \varepsilon) + \mathbb{P}(|Y_n - c| > \varepsilon) . $$
Allo stesso modo, $X_n \le x - c - \varepsilon$ e $|Y_n - c| \le \varepsilon$ comportano $X_n + Y_n \le x$, quindi
$$ \mathbb{P}(X_n + Y_n \le x) \ge F_n(x - c - \varepsilon) - \mathbb{P}(|Y_n - c| > \varepsilon) . $$
Quando $n \to \infty$, le probabilità $\mathbb{P}(|Y_n - c| > \varepsilon)$ tendono a 0 e $F_n \to F$ nei due punti. Tutti i punti limite di $\mathbb{P}(X_n + Y_n \le x)$ appartengono a $[F(x - c - \varepsilon), F(x - c + \varepsilon)]$. Facendo tendere $\varepsilon \to 0$ lungo valori ammissibili, per la continuità di $F$ in $x - c$, tutti e due gli estremi tendono a $F(x - c)$.

Parte 2. Mostriamo prima che $X_n$ resta limitata in probabilità. Sia $\eta > 0$ e scegli $M > 0$ tale che $\pm M$ siano punti di continuità di $F$ e $F(-M) + 1 - F(M) < \eta$. Allora $\mathbb{P}(|X_n| > M) \le F_n(-M) + 1 - F_n(M)$, che tende a un numero minore di $\eta$, quindi è minore di $2\eta$ per ogni $n$ abbastanza grande. Ora scriviamo $Y_nX_n = cX_n + (Y_n - c)X_n$. Per $\varepsilon > 0$,
$$ \mathbb{P}(|(Y_n - c)X_n| > \varepsilon) \le \mathbb{P}(|X_n| > M) + \mathbb{P}\Big(|Y_n - c| > \frac{\varepsilon}{M}\Big) < 3\eta $$
per ogni $n$ abbastanza grande, quindi $(Y_n - c)X_n \xrightarrow{\mathbb{P}} 0$. Per $c > 0$, $cX_n \xrightarrow{d} cX$ per la @prop:clt-affine. Per $c = 0$ è ovvio, e per $c < 0$ segue dal caso $c > 0$ applicato a $-X_n \xrightarrow{d} -X$. La parte 1, con $cX_n$ al posto di $X_n$ e la costante 0, dà $Y_nX_n \xrightarrow{d} cX$.

Parte 3. Poiché $y \mapsto \frac1y$ è continua in $c \ne 0$, $\frac{1}{Y_n} \xrightarrow{\mathbb{P}} \frac1c$ (@exr:sdist-slutsky-quotient). Applica la parte 2 a $\frac{1}{Y_n}$ e $X_n$.
:::

::: lean thm:sdist-slutsky
:::

Il teorema richiede un limite costante per $Y_n$. Con un limite aleatorio non funziona: per $Z$ normale standard, $X_n = Z$ e $Y_n = -Z$ tendono tutti e due in legge a $Z$, ma $X_n + Y_n = 0$ non tende in legge a $2Z$. Evgeny Slutsky pubblicò il risultato nel 1925, in un articolo sui limiti di successioni aleatorie [@slutsky1925].

## La media studentizzata di qualsiasi legge

::: corollary cor:sdist-studentized-mean (La media studentizzata è approssimativamente normale)
Siano $X_1, X_2, \ldots$ i.i.d. con media $\mu$ e varianza $\sigma^2$, $0 < \sigma^2 < \infty$. Allora
$$ \frac{\sqrt n(\overline{X}_n - \mu)}{S_n} \xrightarrow{d} \mathcal{N}(0, 1) . $$
:::

::: proof
Per il teorema del limite centrale (@thm:clt), $Z_n = \frac{\sqrt n(\overline{X}_n - \mu)}{\sigma} \xrightarrow{d} Z$ con $Z$ normale standard. Sviluppa poi il quadrato in $S_n^2$:
$$ S_n^2 = \frac{n}{n - 1} \Big(\frac1n \sum_{i=1}^n X_i^2 - \overline{X}_n^2\Big) . $$
Le variabili $X_i^2$ sono i.i.d. con media finita $\sigma^2 + \mu^2$. Per la legge forte (@thm:strong-law), $\frac1n\sum_i X_i^2 \to \sigma^2 + \mu^2$ e $\overline{X}_n \to \mu$ quasi certamente. Quindi $S_n^2 \to \sigma^2$ quasi certamente, e quindi in probabilità (@prop:as-implies-probability). Poiché $|\sqrt u - 1| \le |u - 1|$ per $u \ge 0$, anche $\frac{S_n}{\sigma} \xrightarrow{\mathbb{P}} 1$. La parte 3 del @thm:sdist-slutsky dà $\frac{Z_n}{S_n/\sigma} \xrightarrow{d} Z$, e questo rapporto è la media studentizzata.
:::

::: lean cor:sdist-studentized-mean
:::

Il corollario è il motivo per cui gli intervalli $t$ e i test $t$ funzionano per molte leggi diverse da quella normale. Per un $n$ grande, i punti di $t(n - 1)$ e di $\mathcal{N}(0, 1)$ sono vicini (@cor:sdist-t-limit) e tutti e due descrivono bene la media studentizzata. Il corollario non dice niente sulla velocità. La @fig:sdist-slutsky mostra che per dati asimmetrici la velocità può essere lenta.

::: figure fig:sdist-slutsky {fig=p2-sdist-slutsky width=1}
La funzione di ripartizione della media studentizzata $\frac{\sqrt n(\overline{X} - \mu)}{S}$ per campioni esponenziali di dimensione $n = 5, 20, 80$, ognuno da 40000 campioni simulati, con la normale standard $\Phi$ come curva tratteggiata. La legge è asimmetrica a sinistra, perché un campione con una media piccola tende ad avere anche un $S$ piccolo. La distanza massima da $\Phi$ è 0.16, 0.07 e 0.03.
:::

Per la legge esponenziale, $\mathbb{P}(T \le -1.96)$ con $n = 20$ vale circa 0.09, contro 0.025 per la legge normale. La coda sinistra è troppo pesante, per il motivo che mostra la @fig:sdist-opening: $\overline{X}$ e $S$ variano insieme, quindi un $\overline{X}$ piccolo viene diviso per un $S$ piccolo. L'errore diminuisce come $\frac{1}{\sqrt n}$.

## Il metodo delta

Spesso la quantità di interesse è una funzione della media. Il tasso di un processo di Poisson è $\frac1\mu$, dove $\mu$ è il tempo di attesa medio, e una trasformazione logaritmica è comune per dati positivi. Il **metodo delta** dà la legge approssimata di $g(\overline{X})$ con uno sviluppo di Taylor del primo ordine.

::: proposition prop:sdist-delta-method (Metodo delta)
Sia $\sqrt n(Y_n - \theta) \xrightarrow{d} \mathcal{N}(0, \tau^2)$ e sia $g$ derivabile in $\theta$. Allora
$$ \sqrt n\big(g(Y_n) - g(\theta)\big) \xrightarrow{d} \mathcal{N}\big(0, g'(\theta)^2\tau^2\big) . $$
Quando $g'(\theta) = 0$, il limite è il punto 0.
:::

::: proof
Definisci $r(y) = \frac{g(y) - g(\theta)}{y - \theta} - g'(\theta)$ per $y \ne \theta$ e $r(\theta) = 0$. Poiché $g$ è derivabile in $\theta$, $r$ è continua in $\theta$, e per ogni $y$
$$ g(y) - g(\theta) = \big(g'(\theta) + r(y)\big)(y - \theta) . $$
Prima, $Y_n \xrightarrow{\mathbb{P}} \theta$. Infatti la maggiorazione della parte 2 della dimostrazione del @thm:sdist-slutsky, applicata a $\sqrt n(Y_n - \theta)$, dà un $M$ con $\mathbb{P}(\sqrt n|Y_n - \theta| > M) < 2\eta$ per ogni $n$ abbastanza grande, e $\mathbb{P}(|Y_n - \theta| > \varepsilon) \le \mathbb{P}(\sqrt n|Y_n - \theta| > M)$ quando $\sqrt n\,\varepsilon \ge M$. Poi, $r(Y_n) \xrightarrow{\mathbb{P}} 0$: per $\varepsilon > 0$ scegli $\delta > 0$ tale che $|r(y)| < \varepsilon$ quando $|y - \theta| < \delta$; allora $\mathbb{P}(|r(Y_n)| \ge \varepsilon) \le \mathbb{P}(|Y_n - \theta| \ge \delta) \to 0$. Ora
$$ \sqrt n\big(g(Y_n) - g(\theta)\big) = \big(g'(\theta) + r(Y_n)\big) \cdot \sqrt n(Y_n - \theta) , $$
e la parte 2 del @thm:sdist-slutsky, con il fattore $g'(\theta) + r(Y_n) \xrightarrow{\mathbb{P}} g'(\theta)$, dà il limite $g'(\theta)W$ con $W \sim \mathcal{N}(0, \tau^2)$. Per il @thm:normal-affine, $g'(\theta)W \sim \mathcal{N}(0, g'(\theta)^2\tau^2)$.
:::

::: lean prop:sdist-delta-method
:::

Intorno a $\theta$, il grafico di $g$ è vicino alla sua tangente, e una legge stretta attorno a $\theta$ vede solo questa parte del grafico. La tangente è un'applicazione lineare, che trasforma una legge normale in una legge normale con deviazione standard moltiplicata per $|g'(\theta)|$.

::: example ex:sdist-rate (Stima di un tasso)
Sara registra i tempi tra un autobus e l'altro alla fermata. Li modella come esponenziali i.i.d. con tasso $\lambda$, quindi $\mu = \frac1\lambda$ e $\sigma^2 = \frac{1}{\lambda^2}$. La sua stima del tasso è $\frac{1}{\overline{X}}$. Per il teorema del limite centrale $\sqrt n(\overline{X} - \mu) \xrightarrow{d} \mathcal{N}(0, \sigma^2)$ e con $g(y) = \frac1y$, $g'(\mu) = -\frac{1}{\mu^2} = -\lambda^2$. Il metodo delta dà
$$ \sqrt n\Big(\frac{1}{\overline{X}} - \lambda\Big) \xrightarrow{d} \mathcal{N}\Big(0, \lambda^4 \cdot \frac{1}{\lambda^2}\Big) = \mathcal{N}(0, \lambda^2) . $$
Con $n = 50$ tempi di attesa e una media di 4 minuti, la stima è di 0.25 autobus al minuto con errore standard approssimato $\frac{0.25}{\sqrt{50}} \approx 0.035$.
:::

## Il quantile campionario

La stessa idea dà la legge di un quantile campionario per un campione grande. Sia $F$ la funzione di ripartizione della legge e sia $\xi_p = F^{-1}(p)$ il suo quantile di ordine $p$ (@def:quantile-function). Il quantile campionario $\hat\xi_p$ è la statistica d'ordine $X_{(\lceil np \rceil)}$ (@def:desc-order-statistics).

::: proposition prop:sdist-quantile-asymptotic (Il quantile campionario è approssimativamente normale) {lean="none: Mathlib has no limit law of the sample quantile; needs the central limit theorem for binomial laws whose parameter changes with n"}
Siano $X_1, X_2, \ldots$ i.i.d. con funzione di ripartizione $F$, sia $0 < p < 1$ e sia $F$ con densità $f$ continua e positiva in $\xi_p$. Allora
$$ \sqrt n(\hat\xi_p - \xi_p) \xrightarrow{d} \mathcal{N}\Big(0, \frac{p(1 - p)}{f(\xi_p)^2}\Big) . $$
:::

Enunciamo la proposizione senza dimostrazione [@vandervaart1998, Corollary 21.5].

Per la mediana di un campione normale, $f(\mu) = \frac{1}{\sigma\sqrt{2\pi}}$ e la varianza del limite è $\frac{\pi}{2}\sigma^2$, contro $\sigma^2$ per la media: la mediana richiede circa 1.57 volte più osservazioni per la stessa precisione. Per dati con code pesanti l'ordine può invertirsi (@exr:sdist-median).

::: check chk:sdist-large-samples
1. Sia $X_n \xrightarrow{d} \mathcal{N}(0, 1)$ e $Y_n \xrightarrow{\mathbb{P}} 3$. Trova le leggi limite di $X_n + Y_n$ e di $Y_nX_n$.
2. Per una legge di Poisson con media $\mu$, usa il metodo delta per trovare la legge limite di $\sqrt n(\sqrt{\overline{X}} - \sqrt\mu)$. Che cosa ha di speciale la varianza?
3. I dati di Minh provengono dalla legge uniforme su $[0, 1]$. Dai la varianza asintotica della mediana campionaria e confrontala con la varianza $\frac{1}{12}$ di un'osservazione, che è anche la varianza asintotica della media campionaria riscalata.
:::
