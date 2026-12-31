---
title: Esercizi
source: content/P2-statistics/02-sampling-laws/exercises.md
source_hash: "17c04287"
translator: agent
reviewed_by: ""
---

::: exercise exr:sdist-die-sample {level=1}
Ana lancia un dado equilibrato $n = 4$ volte. Sia $\overline{X}$ la media e $S^2$ la varianza campionaria dei quattro risultati.

1. Calcola $\mathbb{E}[\overline{X}]$, $\operatorname{Var}(\overline{X})$ e $\mathbb{E}[S^2]$.
2. Qual è il valore massimo possibile di $S^2$, e per quali risultati?
3. $\overline{X}$ è normale? $\frac{3S^2}{\sigma^2}$ è una variabile $\chi^2(3)$? Spiega.
:::

::: exercise exr:sdist-t-table {level=1}
Sia $T \sim t(10)$. La tavola dà $t_{10,0.05} = 1.812$, $t_{10,0.025} = 2.228$ e $t_{10,0.01} = 2.764$. Trova

1. $\mathbb{P}(T > 2.228)$ e $\mathbb{P}(|T| \le 1.812)$;
2. $\mathbb{P}(T < -2.764)$ e $\mathbb{P}(-1.812 < T < 2.764)$;
3. il numero $c$ tale che $\mathbb{P}(|T| > c) = 0.05$.
:::

::: exercise exr:sdist-chi-squared-mgf {level=2}
Sia $Z$ una variabile normale standard.

1. Calcola $\mathbb{E}[e^{tZ^2}]$ per $t < \frac12$ direttamente, dalla densità normale.
2. Deduci la funzione generatrice dei momenti di $Z_1^2 + \cdots + Z_k^2$, e verifica che coincide con la @prop:sdist-chi-squared-mgf.
3. Dalla funzione generatrice dei momenti, trova $\mathbb{E}[V^3]$ per $V \sim \chi^2(k)$.
:::

::: exercise exr:sdist-pairs-variance {level=2}
Siano $X_1, \ldots, X_n$ i.i.d. con varianza $\sigma^2$.

1. Dimostra che $\sum_{i<j} (X_i - X_j)^2 = n \sum_i (X_i - \overline{X})^2$, e che quindi $S^2 = \frac{1}{n(n - 1)} \sum_{i<j} (X_i - X_j)^2$.
2. Usa la parte 1 per dare una seconda dimostrazione di $\mathbb{E}[S^2] = \sigma^2$, senza usare $\mu$.
:::

::: exercise exr:sdist-t1-cauchy {level=2}
Siano $Z$ e $Z'$ indipendenti e normali standard.

1. Dimostra che $T = \frac{Z}{|Z'|}$ ha legge $t(1)$.
2. Scrivi $(Z', Z) = (R\cos\Theta, R\sin\Theta)$ in coordinate polari. Usa il risultato della parte 1, secondo cui $\Theta$ è uniforme e indipendente da $R$, per dimostrare che $\frac{Z}{Z'} = \tan\Theta$ ha legge di Cauchy (@prop:cl-cauchy-tangent).
3. Spiega perché $\frac{Z}{|Z'|}$ e $\frac{Z}{Z'}$ hanno la stessa legge.
:::

::: exercise exr:sdist-helmert-three {level=2}
1. Scrivi la matrice di Helmert $H$ di ordine 3, e verifica che $HH^{\mathsf T} = I$.
2. I dati di Lan sono $\mathbf{x} = (4, 7, 10)^{\mathsf T}$. Calcola $\mathbf{y} = H\mathbf{x}$ e verifica che $y_2^2 + y_3^2 = \sum_i (x_i - \overline{x})^2$.
3. Per $\mathbf{X} \sim \mathcal{N}_3(\mu\mathbf{1}, \sigma^2 I)$, determina la legge congiunta di $(Y_1, Y_2, Y_3)$.
:::

::: exercise exr:sdist-delta-log {level=2}
1. Siano $X_1, X_2, \ldots$ i.i.d. con legge esponenziale di media $\mu$. Dimostra che $\sqrt n(\ln\overline{X} - \ln\mu) \xrightarrow{d} \mathcal{N}(0, 1)$, un limite che non dipende da $\mu$.
2. Fai lo stesso per variabili di Poisson i.i.d. con media $\mu$. Quale funzione $g$ dà una varianza limite che non dipende da $\mu$?
:::

::: exercise exr:sdist-normal-sample-helmert {level=3}
Dimostra il @thm:sdist-normal-sample usando la matrice di Helmert $H$ della @def:sdist-helmert-matrix al posto della proiezione $P$. Usa $\mathbf{Y} = H\mathbf{X}$, la @prop:sdist-orthogonal-invariance e l'@eq:sdist-helmert-split. Quale coordinata di $\mathbf{Y}$ contiene $\overline{X}$?
:::

::: exercise exr:sdist-slutsky-quotient {level=3}
1. Sia $Y_n \xrightarrow{\mathbb{P}} c$ e sia $h$ una funzione continua in $c$. Dimostra che $h(Y_n) \xrightarrow{\mathbb{P}} h(c)$.
2. Deduci la parte 3 del @thm:sdist-slutsky dalla parte 2.
3. Sia $X_n \xrightarrow{d} X$ e $Y_n \xrightarrow{d} c$ per una costante $c$. Dimostra che $Y_n \xrightarrow{\mathbb{P}} c$, così che il teorema di Slutsky vale con questa condizione.
:::

::: exercise exr:sdist-t-density-conditional {level=3}
Ricava la densità di $t(k)$ con un secondo metodo. Dato $V = v$, la variabile $T = \frac{Z}{\sqrt{V/k}}$ è $\mathcal{N}(0, \frac kv)$. Quindi $f_k(t) = \int_0^\infty \sqrt{\frac{v}{2\pi k}} e^{-t^2v/(2k)} g_k(v) \, dv$, con $g_k$ la densità $\chi^2(k)$. Calcola l'integrale, e spiega perché si tratta dello stesso calcolo della dimostrazione della @prop:sdist-t-density.
:::

::: exercise exr:sdist-var-s2 {level=3}
Siano $X_1, \ldots, X_n$ i.i.d. con media $\mu$, varianza $\sigma^2$ e momenti centrali $\mu_3 = \mathbb{E}[(X - \mu)^3]$ e $\mu_4 = \mathbb{E}[(X - \mu)^4]$, tutti finiti.

1. Per un campione normale, dimostra che $\operatorname{Var}(S^2) = \frac{2\sigma^4}{n - 1}$ usando il @thm:sdist-normal-sample.
2. In generale, dimostra che $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n}$.
3. In generale, dimostra che $\operatorname{Var}(S^2) = \frac{\mu_4}{n} - \frac{(n - 3)\sigma^4}{n(n - 1)}$, e riscrivila usando l'eccesso di curtosi come nel @pit:sdist-variance-not-robust.
:::

::: exercise exr:sdist-median {level=3}
Usa la @prop:sdist-quantile-asymptotic per confrontare la media campionaria e la mediana campionaria come stimatori del centro $m$ di una legge simmetrica. Per ogni legge, determina le varianze asintotiche di $\sqrt n(\overline{X} - m)$ e di $\sqrt n(\hat\xi_{1/2} - m)$, oppure indica che una di esse non esiste.

1. La legge normale $\mathcal{N}(m, \sigma^2)$.
2. La legge di Laplace con densità $\frac12 e^{-|x - m|}$.
3. La legge di Cauchy con densità $\frac{1}{\pi(1 + (x - m)^2)}$.
4. La legge $t(3)$ traslata di $m$, con densità $f_3(x - m)$.
:::

::: exercise exr:sdist-student-z {level=4 source=student1908}
Gosset lavorò con $z = \frac{\overline{x} - \mu}{s}$, dove $s^2 = \frac1n\sum_i (x_i - \overline{x})^2$ ha divisore $n$ [@student1908; @hanley2008].

1. Dimostra che $z = \frac{t}{\sqrt{n - 1}}$, dove $t$ è la media studentizzata dell'@eq:sdist-studentized, e che $z$ ha densità proporzionale a $(1 + z^2)^{-n/2}$, come trovò Gosset.
2. Gosset calcolò i primi quattro momenti di $s^2$ per campioni normali e adattò loro una curva di tipo III di Pearson. Calcola $\mathbb{E}[(\frac{ns^2}{\sigma^2})^j]$ per $j = 1, 2, 3, 4$ dalla legge $\chi^2(n - 1)$, e verifica che sono i momenti di una legge gamma, così che l'adattamento è esatto.
3. Gosset simulò 750 campioni di dimensione 4 e confrontò l'istogramma di $z$ con la sua curva. Ripeti l'esperimento con campioni normali in Go, e confronta la frazione di campioni con $|z| > 1$ con il valore esatto ottenuto da `TSF`.
:::

::: exercise exr:sdist-fisher-geometry {level=4 source=fisher1915}
La dimostrazione di Fisher della legge $t$ usò la geometria dello spazio campionario [@fisher1915]. Sia $\mathbf{X} \sim \mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$ e $\mathbf{D} = \mathbf{X} - \mu\mathbf{1}$.

1. Sia $\theta$ l'angolo tra $\mathbf{D}$ e $\mathbf{1}$. Dimostra che la media studentizzata è $\sqrt{n - 1}\cot\theta$.
2. La legge di $\frac{\mathbf{D}}{\lVert \mathbf{D} \rVert}$ è uniforme sulla sfera unitaria di $\mathbb{R}^n$, poiché la legge di $\mathbf{D}$ dipende solo da $\lVert \mathbf{D} \rVert$. Dai per noto che l'area della parte della sfera in cui l'angolo con $\mathbf{1}$ appartiene a $[\theta, \theta + d\theta]$ sia proporzionale a $\sin^{n-2}\theta \, d\theta$. Trova la densità di $\theta$ su $(0, \pi)$.
3. Cambia variabile in $t = \sqrt{n - 1}\cot\theta$ e ottieni la densità di $t(n - 1)$, a meno di una costante moltiplicativa.
:::

::: exercise exr:sdist-tables-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/dist` in Go.

1. Stampa una tabella di $t_{k,\alpha}$ per $k = 1, \ldots, 10, 20, 30, 60, 120$ e $\alpha = 0.05, 0.025, 0.005$, con tre decimali. Verifica che $t_{10,0.025} = 2.228$.
2. Stampa $\chi^2_{k,0.05}$ e $\chi^2_{k,0.95}$ per $k = 1, \ldots, 10$. Verifica che $\chi^2_{1,0.05} = 3.841$ e confronta $\chi^2_{2,\alpha}$ con $-2\ln\alpha$.
3. Stampa $F_{m,n,0.05}$ per $m = 1, 2, 3, 5, 10$ e $n = 5, 10, 20$. Verifica che $F_{3,20,0.05} = 3.098$ e che $F_{1,n,0.05} = t_{n,0.025}^2$.
4. Quanto deve essere grande $k$ perché $t_{k,0.025}$ si arrotondi a $1.96$?
:::

## Approfondimento

- Spiega a un amico perché la media e la dispersione di un campione normale sono indipendenti, usando la @fig:sdist-helmert e senza formule. Perché la figura non funziona per dati esponenziali?
- Un collega dice: «il test $F$ per due varianze e il test $t$ per due medie richiedono le stesse ipotesi, quindi sono ugualmente affidabili». Usa il @pit:sdist-variance-not-robust e la @fig:sdist-slutsky per rispondere.
