---
title: Soluzioni
source: content/P2-statistics/02-sampling-laws/solutions.md
source_hash: "c21f60f5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sdist-statistics
1. $\overline{X}$, $\max_i X_i - \min_i X_i$ e $\frac{\overline{X}}{S}$ sono statistiche. $\overline{X} - \mu$ non lo è, poiché $\mu$ è ignoto.
2. $\frac{12}{\sqrt n} \le 1.5$ richiede $\sqrt n \ge 8$, quindi $n \ge 64$.
3. La sua statistica è $\frac{n-1}{n}S^2$, con valore atteso $\frac45 \cdot 10 = 8$.
:::

::: answer chk:sdist-mvn
1. $X_1 + X_2 + X_3 \sim \mathcal{N}(0, 3)$. La coppia è $B\mathbf{X}$ con righe $(1, 1, 0)$ e $(1, -1, 0)$ di $B$, e $BB^{\mathsf T} = 2I_2$, quindi la coppia è $\mathcal{N}_2(\mathbf{0}, 2I_2)$. Le sue componenti sono parti non correlate di un vettore normale, quindi sono indipendenti (@thm:sdist-mvn-independence).
2. No. Con $\mathbf{a} = (1, -1)^{\mathsf T}$, $\mathbf{a}^{\mathsf T}\Sigma\mathbf{a} = 1 - 4 + 1 = -2 < 0$, e una varianza non può essere negativa.
3. $\operatorname{Cov}(X_2 - bX_1, X_1) = 3 - 4b = 0$ per $b = \frac34$. La coppia $(X_1, X_2 - \frac34 X_1)$ è un'immagine affine di $\mathbf{X}$, quindi è normale, e non correlato significa indipendente.
:::

::: answer chk:sdist-orthogonal
1. La matrice con righe $(0.6, 0.8)$ e $(0.8, -0.6)$ è ortogonale, quindi la coppia è di nuovo un vettore normale standard: due variabili indipendenti $\mathcal{N}(0, 1)$.
2. $H\mathbf{x} = (8, -\sqrt2, -\frac{2}{\sqrt6}, -\frac{8}{\sqrt{12}})^{\mathsf T}$. I quadrati delle ultime tre componenti danno $2 + \frac23 + \frac{16}{3} = 8$, e $\sum_i (x_i - 4)^2 = 4 + 0 + 0 + 4 = 8$.
3. No. $Q\mathbf{X} = (-X_2, X_1)^{\mathsf T}$ ha matrice di covarianza con diagonale $(4, 1)$, non $(1, 4)$.
:::

::: answer chk:sdist-chi-squared
1. $\chi^2(3)$, con valore atteso 3 e varianza 6.
2. Il piano è un sottospazio di dimensione 3, quindi $\mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(3)$ e $\operatorname{tr} P = 3$.
3. $\chi^2_{2,0.01} = -2\ln 0.01 = 9.210$, e $1.96^2 = 3.8416$, che arrotondato dà $3.841$ con $z_{0.025} = 1.95996$.
:::

::: answer chk:sdist-normal-sample
1. $\overline{X} \sim \mathcal{N}(50, 4)$ e $\frac{15S^2}{64} \sim \chi^2(15)$. $\mathbb{E}[S^2] = 64$ e $\operatorname{Var}(S^2) = \frac{2 \cdot 64^2}{15} \approx 546$.
2. $I - P = I - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$, con traccia $n - 1$.
3. La legge esponenziale: $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n} = \frac2n > 0$ per il valore atteso 1.
:::

::: answer chk:sdist-t
1. $\mathbb{P}(-2.228 \le T \le 2.228) = 0.95$ e $\mathbb{P}(T < -2.228) = 0.025$, per simmetria.
2. $t = \frac{3 \cdot 2.1}{2.4} = 2.625$. È maggiore di $2.306$. Quando $\mu = 500$, un valore di $|T|$ così grande ha probabilità inferiore a 0.05.
3. $\mathbb{E}[|T|^r]$ è finita solo per $r < k = 2$. Quindi il valore atteso esiste, con $r = 1$, e $\mathbb{E}[T^2] = \infty$.
:::

::: answer chk:sdist-f
1. $F_{1,20,0.05} = 2.086^2 = 4.351$.
2. $c = \frac{1}{F_{10,5,0.05}} = \frac{1}{4.735} = 0.211$.
3. $Y = \frac{U}{U + V}$ con $\frac m2 = 2$ e $\frac n2 = 3$, quindi $m = 4$, $n = 6$, e $\frac{3Y}{2(1 - Y)} = \frac{U/4}{V/6} \sim F(4, 6)$.
:::

::: answer chk:sdist-large-samples
1. $X_n + Y_n \xrightarrow{d} \mathcal{N}(3, 1)$ e $Y_nX_n \xrightarrow{d} \mathcal{N}(0, 9)$.
2. Con $g(y) = \sqrt y$, $g'(\mu) = \frac{1}{2\sqrt\mu}$ e $\sigma^2 = \mu$, il limite è $\mathcal{N}(0, \frac14)$. La varianza non dipende da $\mu$: la radice stabilizza la varianza.
3. $f = 1$ nella mediana $\frac12$, quindi la varianza asintotica è $\frac14$, tre volte il $\frac{1}{12}$ della media.
:::

## Esercizi

::: solution exr:sdist-die-sample
1. Un dado ha $\mu = 3.5$ e $\sigma^2 = \frac{35}{12}$. Quindi $\mathbb{E}[\overline{X}] = 3.5$, $\operatorname{Var}(\overline{X}) = \frac{35}{48} \approx 0.729$ e $\mathbb{E}[S^2] = \frac{35}{12} \approx 2.917$.
2. La somma degli scarti quadratici di quattro numeri in $[1, 6]$ è massima con due a ogni estremo: $(1, 1, 6, 6)$ in qualsiasi ordine, con $\overline{x} = 3.5$ e $S^2 = \frac{4 \cdot 2.5^2}{3} = \frac{25}{3}$.
3. No a tutti e due. $\overline{X}$ prende un numero finito di valori, quindi non ha densità. Anche $\frac{3S^2}{\sigma^2}$ prende un numero finito di valori. Il @thm:sdist-normal-sample richiede un campione normale.
:::

::: solution exr:sdist-t-table
1. $\mathbb{P}(T > 2.228) = 0.025$ e $\mathbb{P}(|T| \le 1.812) = 1 - 2 \cdot 0.05 = 0.90$.
2. $\mathbb{P}(T < -2.764) = 0.01$ e $\mathbb{P}(-1.812 < T < 2.764) = 1 - 0.05 - 0.01 = 0.94$.
3. $c = t_{10,0.025} = 2.228$.
:::

::: solution exr:sdist-chi-squared-mgf
1. $\mathbb{E}[e^{tZ^2}] = \int \frac{1}{\sqrt{2\pi}} e^{-(1 - 2t)z^2/2} \, dz = (1 - 2t)^{-1/2}$, con la sostituzione $u = \sqrt{1 - 2t}\,z$.
2. I quadrati sono indipendenti, quindi la funzione generatrice dei momenti della somma è $(1 - 2t)^{-k/2}$, come nella @prop:sdist-chi-squared-mgf.
3. $M'''(t) = k(k + 2)(k + 4)(1 - 2t)^{-k/2 - 3}$, quindi $\mathbb{E}[V^3] = k(k + 2)(k + 4)$.
:::

::: solution exr:sdist-pairs-variance
1. $\sum_{i<j} (X_i - X_j)^2 = \frac12 \sum_{i,j} (X_i - X_j)^2 = n\sum_i X_i^2 - (\sum_i X_i)^2 = n\big(\sum_i X_i^2 - n\overline{X}^2\big) = n\sum_i (X_i - \overline{X})^2$.
2. Per $i \ne j$, $X_i - X_j$ ha valore atteso 0 e varianza $2\sigma^2$, quindi $\mathbb{E}[(X_i - X_j)^2] = 2\sigma^2$. Ci sono $\frac{n(n - 1)}{2}$ coppie, quindi $\mathbb{E}[S^2] = \frac{1}{n(n - 1)} \cdot \frac{n(n - 1)}{2} \cdot 2\sigma^2 = \sigma^2$.
:::

::: solution exr:sdist-t1-cauchy
1. $V = Z'^2 \sim \chi^2(1)$ è indipendente da $Z$, e $\sqrt{V/1} = |Z'|$. Quindi $T$ è $t(1)$ per la @def:sdist-t.
2. L'angolo $\Theta$ del punto $(Z', Z)$ è uniforme su $(-\pi, \pi]$. Poiché $\tan$ ha periodo $\pi$, $\tan\Theta$ ha la legge di $\tan\Theta'$ con $\Theta'$ uniforme su $(-\frac\pi2, \frac\pi2)$, che è la legge di Cauchy.
3. $\frac{Z}{Z'} = \frac{\varepsilon Z}{|Z'|}$ con $\varepsilon$ il segno di $Z'$. Il segno $\varepsilon$ è indipendente da $|Z'|$ e da $Z$, quindi $\varepsilon Z$ è normale standard e indipendente da $|Z'|$. Quindi $\frac{Z}{Z'}$ ha la legge di $\frac{Z}{|Z'|}$.
:::

::: solution exr:sdist-helmert-three
1. Le righe sono $\frac{1}{\sqrt3}(1, 1, 1)$, $\frac{1}{\sqrt2}(1, -1, 0)$ e $\frac{1}{\sqrt6}(1, 1, -2)$. Ognuna ha lunghezza 1, e i prodotti scalari tra righe diverse sono $0$.
2. $\mathbf{y} = (7\sqrt3, -\frac{3}{\sqrt2}, -\frac{9}{\sqrt6})^{\mathsf T}$. Quindi $y_2^2 + y_3^2 = 4.5 + 13.5 = 18$, e $\sum_i (x_i - 7)^2 = 9 + 0 + 9 = 18$.
3. $Y_1, Y_2, Y_3$ sono indipendenti, $Y_1 \sim \mathcal{N}(\sqrt3\,\mu, \sigma^2)$ e $Y_2, Y_3 \sim \mathcal{N}(0, \sigma^2)$.
:::

::: solution exr:sdist-delta-log
1. Qui $\sigma = \mu$, $g = \ln$ e $g'(\mu) = \frac1\mu$, quindi la varianza limite è $\frac{\mu^2}{\mu^2} = 1$.
2. Per la legge di Poisson, $\sigma^2 = \mu$, e $\ln$ dà varianza $\frac{\mu}{\mu^2} = \frac1\mu$. La radice $g(y) = \sqrt y$ dà $\frac{\mu}{4\mu} = \frac14$, che non dipende da $\mu$.
:::

::: hint exr:sdist-normal-sample-helmert
Per la @prop:sdist-orthogonal-invariance, $Y_1, \ldots, Y_n$ sono indipendenti con varianza $\sigma^2$, e $Y_2, \ldots, Y_n$ hanno valore atteso 0. Quindi $\overline{X} = \frac{Y_1}{\sqrt n}$, e per l'@eq:sdist-helmert-split $(n - 1)S^2 = Y_2^2 + \cdots + Y_n^2$.
:::

::: hint exr:sdist-slutsky-quotient
1. Per $\varepsilon > 0$ scegli $\delta$ tale che $|h(y) - h(c)| < \varepsilon$ quando $|y - c| < \delta$.
2. Usa $h(y) = \frac1y$, continua in $c \ne 0$.
3. $\mathbb{P}(|Y_n - c| > \varepsilon) \le \mathbb{P}(Y_n \le c - \varepsilon) + 1 - \mathbb{P}(Y_n \le c + \frac\varepsilon2)$, e $c \pm \varepsilon$, $c + \frac\varepsilon2$ sono punti di continuità della funzione di ripartizione della costante $c$.
:::

::: hint exr:sdist-t-density-conditional
La funzione integranda è $\frac{1}{\sqrt{2\pi k}} \frac{1}{2^{k/2}\Gamma(k/2)} v^{(k+1)/2 - 1} e^{-v(1 + t^2/k)/2}$. È la densità congiunta di $(T, W)$ dalla dimostrazione della @prop:sdist-t-density, scritta come densità condizionata di $T$ per la densità di $V$.
:::

::: hint exr:sdist-var-s2
1. $\operatorname{Var}(\chi^2(n - 1)) = 2(n - 1)$.
2. Prendi $\mu = 0$ e usa $(n - 1)S^2 = \sum_j X_j^2 - n\overline{X}^2$. Quindi $\mathbb{E}[\overline{X}\sum_j X_j^2] = \mu_3$ e $\mathbb{E}[\overline{X}^3] = \frac{\mu_3}{n^2}$.
3. Con $\mu = 0$, espandi $\mathbb{E}[(\sum_j X_j^2 - n\overline{X}^2)^2]$; solo i prodotti in cui ogni indice compare almeno due volte hanno valore atteso non nullo.
:::

::: hint exr:sdist-median
La mediana di una legge simmetrica è $m$, e la varianza del limite è $\frac{1}{4f(m)^2}$.

1. Media $\sigma^2$, mediana $\frac\pi2\sigma^2$.
2. Media 2, mediana 1: la mediana è migliore.
3. La media non ha una legge limite di questa forma, poiché $\overline{X}$ è di nuovo di Cauchy. La mediana ha $\frac{\pi^2}{4} \approx 2.47$.
4. Media $3$, mediana $\frac{3\pi^2}{16} \approx 1.85$, da $f_3(0) = \frac{2}{\pi\sqrt3}$.
:::

::: hint exr:sdist-student-z
1. $s^2 = \frac{n-1}{n}S^2$. Cambia variabile nell'@eq:sdist-t-density con $k = n - 1$ e $t = \sqrt{n - 1}\,z$.
2. Con $V = \frac{ns^2}{\sigma^2} \sim \chi^2(n - 1)$, $\mathbb{E}[V^j] = k(k + 2)\cdots(k + 2j - 2)$ con $k = n - 1$, i momenti di $\operatorname{Gamma}(\frac k2, \frac12)$.
3. Per $n = 4$, $|z| > 1$ significa $|t| > \sqrt3$ per $t(3)$, con probabilità $2\,\mathrm{TSF}(\sqrt3, 3) \approx 0.182$. Tra 750 campioni, aspettati circa 136, con deviazione standard vicina a 11.
:::

::: hint exr:sdist-fisher-geometry
1. $\overline{X} - \mu = \frac{\lVert \mathbf{D} \rVert\cos\theta}{\sqrt n}$, e il vettore degli scarti ha lunghezza $\lVert \mathbf{D} \rVert\sin\theta = \sqrt{n - 1}\,S$.
2. La densità di $\theta$ è $c_n\sin^{n-2}\theta$ su $(0, \pi)$.
3. $\frac{dt}{d\theta} = -\frac{\sqrt{n - 1}}{\sin^2\theta}$ e $\sin^2\theta = \frac{1}{1 + t^2/(n - 1)}$, quindi la densità di $t$ è proporzionale a $\sin^n\theta = (1 + \frac{t^2}{n - 1})^{-n/2}$.
:::

::: solution exr:sdist-tables-compute
Il pacchetto dà, tra l'altro, $t_{10,0.025} = 2.228$, $t_{60,0.025} = 2.000$, $t_{120,0.025} = 1.980$; $\chi^2_{1,0.05} = 3.841$, $\chi^2_{2,0.05} = 5.991 = -2\ln 0.05$, $\chi^2_{4,0.95} = 0.711$; $F_{3,20,0.05} = 3.098$, $F_{m,10,0.05} = 4.965, 4.103, 3.708, 3.326, 2.978$ per $m = 1, 2, 3, 5, 10$, e $F_{1,10,0.05} = 4.965 = 2.2281^2$. Per la parte 4, $t_{k,0.025} < 1.965$ per la prima volta con $k = 473$, dove vale $1.96499$. La differenza $t_{k,0.025} - z_{0.025}$ è vicina a $\frac{2.37}{k}$, quindi una regola che interrompe la tabella a 30 è accurata a circa $0.08$ in quel punto.
:::
