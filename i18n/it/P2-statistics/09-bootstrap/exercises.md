---
title: Esercizi
source: content/P2-statistics/09-bootstrap/exercises.md
source_hash: "395b4654"
translator: agent
reviewed_by: ""
---

::: exercise exr:boot-small-laws {level=1}
1. Per i dati 1, 2, 6 dell'@ex:boot-three-points, trova la legge bootstrap del valore massimo $X_{(3)}^*$ di un ricampionamento e del valore minimo $X_{(1)}^*$.
2. Per i dati 3, 7, trova la legge bootstrap della varianza per sostituzione $\hat\sigma^{2*}$ di un ricampionamento e la stima bootstrap della distorsione di $\hat\sigma^2$.
:::

::: exercise exr:boot-plug-in-data {level=1}
Mai annota i minuti di attesa per l'autobus in otto mattine: 3, 5, 5, 6, 8, 9, 12, 16.

1. Trova le stime per sostituzione della media, della varianza e della mediana, e la varianza campionaria $s^2$.
2. Trova la stima per sostituzione di $P(X > 10)$.
3. Trova la stima per sostituzione del terzo momento centrale $E(X - \mu)^3$ e dell'asimmetria, cioè il terzo momento centrale diviso $\sigma^3$.
:::

::: exercise exr:boot-percentile-given {level=1}
Venti medie bootstrap dei dati sul sonno sono state estratte e ordinate. Le prime dieci sono 0.97, 0.98, 1.09, 1.17, 1.20, 1.34, 1.37, 1.44, 1.50 e 1.73. Le ultime dieci sono 1.75, 1.77, 1.89, 1.90, 1.90, 1.98, 2.03, 2.05, 2.22, 2.69. La media dei dati è 1.58.

1. Trova l'intervallo percentile al 90% e l'intervallo base al 90%, con la convenzione sui quantili dell'@alg:boot-percentile.
2. La deviazione standard dei venti valori è 0.455. Trova l'intervallo normale al 90%, con $z_{0.05} = 1.645$.
3. Trova l'intervallo percentile all'80%. Perché $B = 20$ è troppo piccolo per un intervallo al 95%?
:::

::: exercise exr:boot-count-resamples {level=2}
1. Quanti ricampionamenti ordinati di $n$ punti esistono? Confrontali con il numero $\binom{2n-1}{n}$ di ricampionamenti distinti del @thm:boot-distinct-resamples per $n = 5$.
2. Usa l'@eq:boot-multinomial per dimostrare che tra i ricampionamenti distinti di $n$ valori distinti, i dati stessi, con tutte le frequenze pari a 1, hanno la probabilità massima.
:::

::: exercise exr:boot-median-three {level=2}
Riprendi i dati 1, 2, 6 e la mediana $\hat\theta = x_{(2)} = 2$.

1. Dimostra che la mediana di un ricampionamento vale 1 con probabilità $\frac{7}{27}$, 6 con probabilità $\frac{7}{27}$ e 2 con probabilità $\frac{13}{27}$.
2. Trova l'errore standard bootstrap ideale e la stima bootstrap della distorsione della mediana.
:::

::: exercise exr:boot-jackknife-linear {level=2}
Sia $g$ una funzione e $\hat\theta = \frac1n \sum_{i=1}^n g(x_i)$.

1. Dimostra che la stima jackknife della distorsione di $\hat\theta$ è 0.
2. Dimostra che $v_J = \frac{S_g^2}{n}$, dove $S_g^2$ è la varianza campionaria dei valori $g(x_1), \dots, g(x_n)$.
3. Usa la parte 2 per trovare l'errore standard jackknife della stima per sostituzione di $P(X > 10)$ per i dati dell'@exr:boot-plug-in-data.
:::

::: exercise exr:boot-jackknife-variance {level=2}
Sia $\hat\theta = \hat\sigma_n^2$, la varianza per sostituzione della @prop:boot-plug-in-variance.

1. Dimostra che $\sum_{j \ne i} (x_j - \bar x_{(i)})^2 = n\hat\sigma_n^2 - \frac{n}{n-1}(x_i - \bar x)^2$, dove $\bar x_{(i)}$ è la media senza $x_i$. Deduci che $\hat\theta_{(i)} = \frac{n}{n-1}\hat\sigma_n^2 - \frac{n}{(n-1)^2}(x_i - \bar x)^2$.
2. Deduci che $\hat\theta_{(\cdot)} = \frac{n(n-2)}{(n-1)^2} \hat\sigma_n^2$ e che la stima corretta per la distorsione $\hat\theta_J$ è esattamente $S_n^2$.
3. Verifica il risultato sui dati 1, 2, 6 del @chk:boot-jackknife.
:::

::: exercise exr:boot-percentile-monotone {level=2}
1. L'intervallo percentile al 95% per la media dei dati sul sonno è $[0.96, 2.42]$, dall'@ex:boot-sleep-intervals. Usa la @prop:boot-percentile-invariance per scrivere l'intervallo percentile per $e^{\mu}$ a partire dagli stessi ricampionamenti.
2. Supponi $\hat\theta = 0$, $q_{0.025}^* = -1$ e $q_{0.975}^* = 3$. Trova l'intervallo base per $\theta$ e l'intervallo base per $e^\theta$ a partire dalle repliche $e^{\hat\theta_b^*}$. Il secondo è l'immagine del primo con $u \mapsto e^u$?
:::

::: exercise exr:boot-bias-correction {level=2}
1. Dimostra che la stima bootstrap ideale della distorsione di $\hat\sigma_n^2$ è $-\frac{\hat\sigma_n^2}{n}$. Usa il fatto che, sotto $P^*$, il ricampionamento è i.i.d. con varianza $\hat\sigma_n^2$.
2. Dimostra che la stima corretta per la distorsione $2\hat\theta - E^*\hat\theta^*$ è $\hat\sigma_n^2 \big(1 + \frac1n\big)$ e che non coincide con $S_n^2$.
3. Trova la distorsione della stima corretta come stimatore di $\sigma^2$ e confrontala con quella dell'@exr:boot-jackknife-variance.
:::

::: exercise exr:boot-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/bootstrap` per stimare la copertura degli intervalli al 95% per simulazione. Per ognuno dei $R = 1000$ campioni, chiama `Percentile` e `BootstrapT` con $B = 999$, e costruisci l'intervallo base dall'intervallo percentile e dalla stima. Estrai i campioni con `rng.ExpFloat64` o `rng.Float64` da `math/rand/v2`.

1. Per la media di campioni esponenziali con media 1 e $n = 10$, stima la copertura degli intervalli percentile, base e bootstrap-t. Confronta con la @fig:boot-coverage.
2. Per la mediana di campioni esponenziali con $n = 11$, la mediana vera è $\ln 2$. Stima la copertura degli intervalli percentile e base, con la statistica `Median`.
:::

::: exercise exr:boot-max-general {level=3}
Siano $X_1, \dots, X_n$ i.i.d. da una legge con funzione di ripartizione continua, così che i dati siano distinti con probabilità 1.

1. Dimostra che $P^*(X_{(n)}^* = X_{(n)}) \to 1 - e^{-1}$, come nel @thm:boot-max-fails, per ogni legge di questo tipo.
2. Dimostra che il secondo valore massimo di un ricampionamento è uguale a $X_{(n)}$ con probabilità $1 - (1 - \frac1n)^n - (1 - \frac1n)^{n-1}$, e trova il suo limite.
:::

::: exercise exr:boot-jackknife-square {level=3}
Sia $\hat\theta = \bar x^2$, una stima di $\mu^2$.

1. Dimostra che $E\, \bar X_n^2 = \mu^2 + \frac{\sigma^2}{n}$ e concludi dal @thm:boot-jackknife-bias che $\hat\theta_J$ è non distorto.
2. Scrivi $\hat\theta_{(i)} = \big(\bar x + \frac{\bar x - x_i}{n-1}\big)^2$ e dimostra che $\hat\theta_{(\cdot)} = \bar x^2 + \frac{S_n^2}{n(n-1)}$.
3. Deduci che $\hat\theta_J = \bar x^2 - \frac{S_n^2}{n}$ e verifica direttamente la sua media.
:::

::: exercise exr:boot-basic-coverage {level=3}
Supponi le condizioni del @thm:boot-mean-consistent e sia $q_p^*$ il quantile esatto della legge bootstrap di $\bar X_n^*$, con $B = \infty$.

1. Dimostra che l'intervallo base contiene $\mu$ esattamente quando $q_{\alpha/2}^* - \bar X_n \le \bar X_n - \mu \le q_{1-\alpha/2}^* - \bar X_n$.
2. Usa il teorema e il teorema del limite centrale per dimostrare che $\sqrt n (q_p^* - \bar X_n) \to \sigma z_{1-p}$ quasi certamente, per $0 < p < 1$.
3. Concludi che la copertura dell'intervallo base tende a $1 - \alpha$. La stessa dimostrazione funziona per l'intervallo percentile?
:::

::: exercise exr:boot-mc-se {level=3}
Dati i dati, le repliche $\hat\theta_1^*, \dots, \hat\theta_B^*$ sono i.i.d. con varianza $\sigma^2$ e quarto momento centrale $\mu_4$.

1. Dimostra che la varianza campionaria $V_B$ delle repliche soddisfa $\sqrt B (V_B - \sigma^2) \to \mathcal{N}(0, \mu_4 - \sigma^4)$ in legge per $B \to \infty$. Usa lo sviluppo della varianza campionaria attorno alla media della legge.
2. Applica il [[delta-method|metodo delta]] con $h(v) = \sqrt v$ per ricavare @eq:boot-se-mc, e dimostra che dà $\frac{\sigma}{\sqrt{2B}}$ per una legge normale.
3. La legge bootstrap della mediana dei dati sul sonno ha $\sigma = 0.229$ e la curtosi $\frac{\mu_4}{\sigma^4} = 20.9$. Calcola la deviazione standard Monte Carlo per $B = 200$, e confrontala con il valore normale.
:::

::: exercise exr:boot-efron-median {level=4 source=efron1979}
Il primo esempio di Efron del bootstrap fu la mediana [@efron1979, Sezione 3]. Sia $n = 2m - 1$ dispari, i dati $x_{(1)} < \dots < x_{(n)}$ distinti, e $X_{(m)}^*$ la mediana di un ricampionamento.

1. Dimostra che $P^*(X_{(m)}^* > x_{(l)}) = P\big( \operatorname{Bin}(n, \frac ln) \le m - 1 \big)$ per $l = 1, \dots, n$.
2. Deduci una formula per $P^*(X_{(m)}^* = x_{(l)})$ e per l'errore standard bootstrap ideale della mediana, senza ricampionamento.
3. Per il caso di Efron con $n = 13$, calcola $P^*(X_{(7)}^* = x_{(7)})$.
:::

::: exercise exr:boot-bickel-freedman {level=4 source=bickel1981}
Bickel e Freedman dimostrarono che il bootstrap è asintoticamente valido per molte statistiche, inclusa la media studentizzata, e diedero controesempi [@bickel1981]. Supponi $E X_1^4 < \infty$ e $\sigma^2 > 0$, per una dimostrazione più breve.

1. Sia $S_n^{*2}$ la varianza campionaria di un ricampionamento. Dimostra che, per quasi ogni successione di dati, $S_n^{*2} - \hat\sigma_n^2 \to 0$ in probabilità $P^*$. Usa la disuguaglianza di Chebyshev condizionatamente ai dati.
2. Combina la parte 1 con il @thm:boot-mean-consistent e il teorema di Slutsky, applicato sotto $P^*$, per dimostrare che la legge bootstrap di $\frac{\sqrt n (\bar X_n^* - \bar X_n)}{S_n^*}$ tende a $\mathcal{N}(0, 1)$, uniformemente in $x$.
3. Deduci che l'intervallo bootstrap-t per la media ha copertura asintotica $1 - \alpha$.
:::

::: exercise exr:boot-quenouille {level=4 source=quenouille1956}
La correzione della distorsione di Quenouille combina stime dal campione e da campioni più piccoli [@quenouille1956]. Il @thm:boot-jackknife-bias elimina il termine $\frac ak$. Supponi ora $E\, \hat\theta = \theta + \frac ak + \frac{b}{k^2} + \frac{c}{k^3}$ per ogni dimensione del campione $k$.

1. Sia $\hat\theta_{(\cdot\cdot)}$ la media della statistica sui $\binom n2$ campioni privi di due dei valori. Trova pesi $w_0, w_1, w_2$ tali che $w_0 \hat\theta + w_1 \hat\theta_{(\cdot)} + w_2 \hat\theta_{(\cdot\cdot)}$ sia libero dai termini in $a$ e $b$.
2. Dimostra che i pesi sono $\frac{n^2}{2}$, $-(n-1)^2$ e $\frac{(n-2)^2}{2}$, e trova la distorsione residua.
:::

## Approfondimento

- Una risposta bootstrap dipende dal seme casuale. Rifletti su che cosa dovrebbe indicare una relazione perché chi legge possa fidarsi di un errore standard bootstrap.
- Il ricampionamento dei dati tratta il campione come se fosse la popolazione. Discuti un caso in cui un campione di 1000 unità rappresenta male la sua popolazione, e che cosa ci dice allora il bootstrap.
- Il jackknife e il bootstrap vanno d'accordo per statistiche regolari e non per la mediana. Discuti come sceglieresti tra due metodi che danno risposte diverse, prima di conoscere le risposte.
