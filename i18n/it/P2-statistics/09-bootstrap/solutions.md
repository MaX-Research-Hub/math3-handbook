---
title: Soluzioni
source: content/P2-statistics/09-bootstrap/solutions.md
source_hash: "6f4d3220"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:boot-plug-in
1. Tre dei dieci valori, 2.4, 1.8 e 4.6, superano 1.5, quindi la stima per sostituzione è $0.3$.
2. $\bar x = 3$, quindi $\hat\sigma^2 = \frac{4 + 1 + 9}{3} = \frac{14}{3}$ e $s^2 = \frac{14}{2} = 7$.
3. La stima per sostituzione di $E X^2$ è $\frac1n \sum_i x_i^2$, il cui valore atteso è $E X^2$, quindi è non distorta. La stima per sostituzione di $(E X)^2$ è $\bar x^2$, e $E \bar X_n^2 = \mu^2 + \frac{\sigma^2}{n}$, quindi è distorta verso l'alto.
:::

::: answer chk:boot-idea
1. $\binom{7}{4} = 35$ ricampionamenti distinti. Il ricampionamento uguale ai dati ha probabilità $\frac{4!}{4^4} = 0.09375$.
2. Per l'@eq:boot-multinomial, $\frac{10!}{2!\,2!} \cdot 10^{-10} = 907200 \cdot 10^{-10} \approx 9.07 \cdot 10^{-5}$.
3. La deviazione standard è al più $\frac{1}{2\sqrt B}$, quindi $B \ge 10000$.
:::

::: answer chk:boot-standard-error
1. La media delle repliche è 4 e la somma dei quadrati degli scarti è 10, quindi $\widehat{\operatorname{se}}_{\mathrm{boot}} = \sqrt{10/4} = 1.581$. La stima della distorsione è $4 - 3.5 = 0.5$.
2. La correlazione dipende da come le due coordinate variano insieme. Ricampionare le colonne separatamente dà repliche vicine a 0.
3. Per l'@eq:boot-se-mc, $\frac{0.2}{\sqrt{2B}} \le 0.005$ dà $\sqrt{2B} \ge 40$, quindi $B \ge 800$.
:::

::: answer chk:boot-intervals
1. Le repliche sono $\lceil 0.05 \cdot 1000 \rceil = 50$ e $\lceil 0.95 \cdot 1000 \rceil = 950$.
2. L'elevamento al quadrato è crescente su $[0, \infty)$, quindi per la @prop:boot-percentile-invariance l'intervallo è $[4, 25]$.
3. $[2 \cdot 10 - 15, \; 2 \cdot 10 - 8] = [5, 12]$.
:::

::: answer chk:boot-consistency
1. $1 - 0.95^{20} = 0.6415$.
2. Dati i dati, un ricampionamento viene estratto da $F_n$, la cui media è $\bar X_n$ e non $\mu$.
3. No. La prima parte richiede solo che i dati siano distinti. La legge uniforme entra solo attraverso la vera legge di $n(\theta - X_{(n)})$.
:::

::: answer chk:boot-parametric
1. Calcola $\bar x$, estrai $B$ campioni di dimensione $n$ dalla legge di Poisson con media $\bar x$, e calcola $(\bar x^*)^2$ per ognuno.
2. Il ricampionamento è i.i.d. $\mathcal{N}(\bar x, \hat\sigma^2)$, quindi $\bar X^* \sim \mathcal{N}(\bar x, \frac{\hat\sigma^2}{n})$.
3. Una variabile esponenziale con media $\mu$ è $\mu$ volte una con media 1. Sia $S$ sia $\bar X$ sono moltiplicate per $\mu$, quindi il rapporto non dipende da $\mu$.
:::

::: answer chk:boot-jackknife
1. Le medie leave-one-out sono 4, 3.5 e 1.5, con media 3. Allora $v_J = \frac23 (1 + 0.25 + 2.25) = \frac73$, che è uguale a $\frac{s^2}{3} = \frac73$, come dice la @prop:boot-jackknife-mean.
2. Le varianze per sostituzione leave-one-out sono 4, 6.25 e 0.25, con media 3.5. Quindi $\hat b_J = 2\big(3.5 - \frac{14}{3}\big) = -\frac73$, e $\hat\theta_J = \frac{14}{3} + \frac73 = 7 = s^2$.
3. Due: togliere un valore minore o uguale a $X_{(m)}$ dà $X_{(m+1)}$, e togliere un valore maggiore dà $X_{(m)}$.
:::

::: answer chk:boot-tests
1. $\hat p$ assume i valori $\frac{k}{100}$ per $k = 1, \dots, 100$. Per la @prop:boot-test-level il livello è $\frac{\lfloor 0.05 \cdot 100 \rfloor}{100} = 0.05$.
2. Sostituisci ogni $x_i$ con $x_i - \bar x + 2$, in modo che la legge di ricampionamento abbia media 2, e ricampiona i valori traslati.
3. Senza la traslazione, le repliche $T^*$ sono centrate vicino al valore osservato $t$, quindi circa la metà le supera.
:::

## Esercizi

::: solution exr:boot-small-laws
1. $X_{(3)}^* \le 2$ quando tutte e tre le estrazioni sono 1 o 2, con probabilità $\frac{8}{27}$. Quindi il valore massimo è 1, 2 e 6 con probabilità $\frac{1}{27}$, $\frac{7}{27}$ e $\frac{19}{27}$. Per simmetria il valore minimo è 6, 2 e 1 con probabilità $\frac{1}{27}$, $\frac{7}{27}$ e $\frac{19}{27}$.
2. I ricampionamenti $(3, 3)$, $(3, 7)$, $(7, 3)$ e $(7, 7)$ hanno varianze per sostituzione 0, 4, 4 e 0. Quindi $\hat\sigma^{2*}$ vale 0 o 4, ognuno con probabilità $\frac12$. Allora $E^* \hat\sigma^{2*} = 2$ e $\hat\sigma^2 = 4$, quindi la stima bootstrap della distorsione è $-2 = -\frac{\hat\sigma^2}{n}$, come mostra in generale l'@exr:boot-bias-correction.
:::

::: solution exr:boot-plug-in-data
1. La media è 8. Gli scarti sono $-5, -3, -3, -2, 0, 1, 4, 8$, con somma dei quadrati pari a 128, quindi $\hat\sigma^2 = 16$ e $s^2 = \frac{128}{7} \approx 18.29$. La mediana per sostituzione è $x_{(4)} = 6$, mentre la mediana usuale è 7.
2. Due degli otto valori superano 10, quindi la stima è $0.25$.
3. La somma dei cubi degli scarti è 390, quindi il terzo momento centrale è $\frac{390}{8} = 48.75$, e l'asimmetria è $\frac{48.75}{4^3} \approx 0.76$.
:::

::: solution exr:boot-percentile-given
1. Con $B = 20$, il quantile d'ordine $0.05$ è la replica $\lceil 1 \rceil = 1$ e quello d'ordine $0.95$ è la replica 19. L'intervallo percentile è $[0.97, 2.22]$, e l'intervallo base è $[3.16 - 2.22, \; 3.16 - 0.97] = [0.94, 2.19]$.
2. $1.58 \pm 1.645 \cdot 0.455 = [0.83, 2.33]$.
3. Le repliche 2 e 18 danno $[0.98, 2.05]$. Per un intervallo al 95% gli estremi sarebbero le repliche 1 e 20, il valore minimo e quello massimo, ognuno determinato da una singola estrazione, quindi l'errore Monte Carlo è grande.
:::

::: solution exr:boot-count-resamples
1. Ognuna delle $n$ estrazioni ha $n$ scelte, quindi ci sono $n^n$ ricampionamenti ordinati. Per $n = 5$ questo è 3125, contro $\binom{9}{5} = 126$ ricampionamenti distinti.
2. Un ricampionamento con le frequenze $m_i$ ha probabilità $\frac{n!}{m_1! \cdots m_n!} \, n^{-n}$. Il prodotto $m_1! \cdots m_n!$ è almeno 1, con uguaglianza solo quando ogni $m_i$ è 0 o 1. Poiché la somma delle frequenze è $n$, questo significa che ogni $m_i = 1$.
:::

::: solution exr:boot-median-three
1. La mediana di tre estrazioni è 1 quando almeno due estrazioni sono 1. Questo ha probabilità $3 \cdot \frac19 \cdot \frac23 + \frac{1}{27} = \frac{7}{27}$. Per simmetria la mediana è 6 con probabilità $\frac{7}{27}$, e negli altri casi è 2.
2. $E^* \hat\theta^* = \frac{7 + 26 + 42}{27} = \frac{25}{9}$ e $E^* \hat\theta^{*2} = \frac{7 + 52 + 252}{27} = \frac{311}{27}$. Quindi $\operatorname{Var}^* \hat\theta^* = \frac{311}{27} - \frac{625}{81} = \frac{308}{81}$, $\operatorname{se}_{\mathrm{boot}} = \frac{\sqrt{308}}{9} \approx 1.95$, e la stima della distorsione è $\frac{25}{9} - 2 = \frac79$.
:::

::: solution exr:boot-jackknife-linear
1. Scrivi $g_i = g(x_i)$ e $\bar g = \hat\theta$. Allora $\hat\theta_{(i)} = \frac{n\bar g - g_i}{n - 1}$, e la dimostrazione della @prop:boot-jackknife-mean con $g_i$ al posto di $x_i$ dà $\hat\theta_{(\cdot)} = \bar g$, quindi $\hat b_J = 0$.
2. La stessa dimostrazione dà $v_J = \frac1n \cdot \frac{1}{n-1}\sum_i (g_i - \bar g)^2 = \frac{S_g^2}{n}$.
3. Con $g(x) = \mathbf{1}\{x > 10\}$, $\bar g = 0.25$ e $S_g^2 = \frac{2 \cdot 0.75^2 + 6 \cdot 0.25^2}{7} = \frac{1.5}{7}$. Quindi $v_J = \frac{1.5}{56}$ e l'errore standard jackknife è $0.164$.
:::

::: solution exr:boot-jackknife-variance
1. Senza $x_i$ la media si sposta di $\bar x_{(i)} - \bar x = \frac{\bar x - x_i}{n - 1}$. La somma dei quadrati degli altri valori rispetto a $\bar x$ è $n\hat\sigma_n^2 - (x_i - \bar x)^2$. Passare alla loro media sottrae $(n - 1)(\bar x_{(i)} - \bar x)^2 = \frac{(x_i - \bar x)^2}{n - 1}$, e questo dà la formula. Dividi per $n - 1$ per ottenere $\hat\theta_{(i)}$.
2. La media di $(x_i - \bar x)^2$ è $\hat\sigma_n^2$, quindi $\hat\theta_{(\cdot)} = \hat\sigma_n^2 \big( \frac{n}{n-1} - \frac{n}{(n-1)^2} \big) = \frac{n(n-2)}{(n-1)^2}\hat\sigma_n^2$. Allora $\hat\theta_J = n\hat\sigma_n^2 - \frac{n(n-2)}{n-1}\hat\sigma_n^2 = \frac{n}{n-1}\hat\sigma_n^2 = S_n^2$.
3. Per 1, 2, 6, $\hat\theta_{(\cdot)} = \frac{3}{4} \cdot \frac{14}{3} = 3.5$ e $\hat\theta_J = 7$, come nel @chk:boot-jackknife.
:::

::: solution exr:boot-percentile-monotone
1. L'applicazione $u \mapsto e^u$ è crescente, quindi l'intervallo è $[e^{0.96}, e^{2.42}] = [2.61, 11.25]$.
2. Per $\theta$ l'intervallo base è $[0 - 3, \; 0 + 1] = [-3, 1]$. Per $e^\theta$ la stima è 1 e i quantili sono $e^{-1} = 0.37$ e $e^3 = 20.09$, quindi l'intervallo base è $[2 - 20.09, \; 2 - 0.37] = [-18.09, 1.63]$. L'immagine di $[-3, 1]$ è $[0.05, 2.72]$, e il secondo intervallo contiene persino valori negativi, che $e^\theta$ non può assumere.
:::

::: solution exr:boot-bias-correction
1. Sotto $P^*$ il ricampionamento è i.i.d. con varianza $\hat\sigma_n^2$. Per la @prop:boot-plug-in-variance applicata a $F_n$, $E^* \hat\sigma^{2*} = \frac{n-1}{n}\hat\sigma_n^2$, quindi la stima della distorsione è $-\frac{\hat\sigma_n^2}{n}$.
2. $2\hat\sigma_n^2 - \frac{n-1}{n}\hat\sigma_n^2 = \big(1 + \frac1n\big)\hat\sigma_n^2$. Poiché $S_n^2 = \frac{n}{n-1}\hat\sigma_n^2$ e $\frac{n+1}{n} < \frac{n}{n-1}$, i due sono diversi.
3. $E\big(1 + \frac1n\big)\hat\sigma_n^2 = \frac{n+1}{n} \cdot \frac{n-1}{n}\sigma^2 = \big(1 - \frac{1}{n^2}\big)\sigma^2$, quindi la distorsione è $-\frac{\sigma^2}{n^2}$. La correzione bootstrap riduce la distorsione dall'ordine $\frac1n$ all'ordine $\frac{1}{n^2}$, mentre il jackknife la elimina.
:::

::: solution exr:boot-compute
Per ogni campione chiama `Percentile(rng, x, bootstrap.Mean, 999, 0.05)` e `BootstrapT(rng, x, bootstrap.Mean, bootstrap.MeanSE, 999, 0.05)`. L'intervallo base è $[2\hat\theta - \mathrm{hi}, \; 2\hat\theta - \mathrm{lo}]$. Conta gli intervalli che contengono il valore vero. La deviazione standard Monte Carlo di una copertura vicina a 0.9 è $\sqrt{0.9 \cdot 0.1 / 1000} \approx 0.01$. Un'esecuzione della stessa simulazione con un altro generatore ha dato i valori seguenti; i tuoi dovrebbero essere uguali a meno di circa 0.03.

1. Percentile 0.86, base 0.83 e bootstrap-t 0.95, vicini ai punti a $n = 10$ nella @fig:boot-coverage.
2. Percentile 0.94 e base 0.76. La legge bootstrap della mediana è irregolare e asimmetrica, e rifletterla rispetto a $\hat\theta$ mette l'intervallo base dal lato sbagliato.
:::

::: hint exr:boot-max-general
Per la parte 1, la dimostrazione del @thm:boot-max-fails usa solo il fatto che il valore massimo appaia una volta nei dati. Per la parte 2, il secondo valore maggiore di un ricampionamento è $X_{(n)}$ quando $X_{(n)}$ viene estratto almeno due volte. L'evento complementare è «mai» o «esattamente una volta», con probabilità $(1 - \frac1n)^n$ e $(1 - \frac1n)^{n-1}$. Il limite è $1 - 2e^{-1} \approx 0.264$.
:::

::: hint exr:boot-jackknife-square
Per la parte 1, $E \bar X_n^2 = \operatorname{Var} \bar X_n + \mu^2$, quindi $a = \sigma^2$ e $b = 0$. Per la parte 2, poni $d_i = \bar x - x_i$, sviluppa il quadrato, e usa $\sum_i d_i = 0$ e $\sum_i d_i^2 = (n - 1)S_n^2$. Per la parte 3, $\hat b_J = (n - 1) \cdot \frac{S_n^2}{n(n-1)}$, e $E S_n^2 = \sigma^2$.
:::

::: hint exr:boot-basic-coverage
Per la parte 1, risolvi le disuguaglianze per $\mu$. Per la parte 2, $H_n(x) \to \Phi(\frac x\sigma)$ uniformemente per il teorema del limite centrale, quindi $\hat H_n(x) \to \Phi(\frac x\sigma)$ uniformemente, quasi certamente. Un limite continuo e strettamente crescente fa convergere i quantili, e $\Phi^{-1}(p) = z_{1-p}$. Per la parte 3, $\sqrt n (\bar X_n - \mu)$ tende a $\mathcal{N}(0, \sigma^2)$, e i limiti dei due estremi sono costanti. Funziona anche l'intervallo percentile, perché il limite normale è simmetrico.
:::

::: hint exr:boot-mc-se
Per la parte 1, scrivi $m$ per la media della legge e $V_B = \frac{1}{B-1}\sum_b (\hat\theta_b^* - m)^2 - \frac{B}{B-1}(\bar\theta^* - m)^2$. Al primo termine si applica il teorema del limite centrale con varianza $\operatorname{Var}(\hat\theta^* - m)^2 = \mu_4 - \sigma^4$, e il secondo è dell'ordine $\frac1B$. Per la parte 2, $h'(\sigma^2) = \frac{1}{2\sigma}$, e $\mu_4 = 3\sigma^4$ per una legge normale. Per la parte 3, $\frac{0.229\sqrt{19.9}}{2\sqrt{200}} \approx 0.036$, quindi due deviazioni standard danno la semiampiezza 0.072 della fascia nella @fig:boot-b. Confronta $\frac{0.229}{\sqrt{400}} \approx 0.011$ per una legge normale.
:::

::: hint exr:boot-efron-median
Per la parte 1, $X_{(m)}^* > x_{(l)}$ esattamente quando al più $m - 1$ estrazioni sono al più $x_{(l)}$, e ogni estrazione è al più $x_{(l)}$ con probabilità $\frac ln$. Per la parte 2, sottrai i valori per $l - 1$ e $l$. Per la parte 3, $P(\operatorname{Bin}(13, \frac{6}{13}) \le 6) - P(\operatorname{Bin}(13, \frac{7}{13}) \le 6) \approx 0.611 - 0.389 = 0.223$.
:::

::: hint exr:boot-bickel-freedman
Per la parte 1, dati i dati, $E^* S_n^{*2} = \hat\sigma_n^2$, e $\operatorname{Var}^* S_n^{*2}$ è al più una costante volte $\frac{\hat\mu_{4,n}}{n}$, dove $\hat\mu_{4,n} = \frac1n\sum_i (X_i - \bar X_n)^4 \to \mu_4$ quasi certamente per la legge forte dei grandi numeri. Per la parte 2, $\hat\sigma_n \to \sigma > 0$ quasi certamente, quindi $\frac{S_n^*}{\sigma} \to 1$ in probabilità $P^*$, e il limite $\Phi$ è continuo, e questo rende la convergenza uniforme. Per la parte 3, segui l'@exr:boot-basic-coverage con i quantili delle repliche studentizzate.
:::

::: hint exr:boot-quenouille
Per la parte 1, $E\, \hat\theta_{(\cdot\cdot)} = \theta + \frac{a}{n-2} + \frac{b}{(n-2)^2} + \frac{c}{(n-2)^3}$. I pesi devono soddisfare $\sum w_j = 1$, $\sum \frac{w_j}{n-j} = 0$ e $\sum \frac{w_j}{(n-j)^2} = 0$. Per la parte 2, verifica le tre equazioni, e trova la distorsione residua $\frac{c}{n(n-1)(n-2)}$. I pesi crescono come $n^2$, e questo può aumentare la varianza di un fattore grande.
:::
