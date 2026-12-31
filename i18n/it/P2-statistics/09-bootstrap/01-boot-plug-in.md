---
title: Il principio di sostituzione
source: content/P2-statistics/09-bootstrap/01-boot-plug-in.md
source_hash: "b7a7af4e"
translator: agent
reviewed_by: ""
---

Quasi tutti i parametri di una legge si calcolano dalla sua funzione di ripartizione. La media di $F$ è un integrale rispetto a $F$, la mediana è un valore della funzione quantile di $F$, e la varianza è di nuovo un integrale. Se sostituiamo $F$ con la funzione di ripartizione empirica $F_n$, otteniamo una stima del parametro. Questa sezione rende precisa l'idea e mostra che dà le stime note.

## Parametri come funzionali

Sia $\mathcal{F}$ un insieme di funzioni di ripartizione su $\mathbb{R}$ che contiene ogni funzione di ripartizione empirica. In questo capitolo $F_n$ è la [[empirical-distribution-function|funzione di ripartizione empirica]] dei dati (@def:desc-ecdf). È la funzione di ripartizione della legge che assegna la massa $\frac1n$ a ogni valore osservato, e la massa $\frac{k}{n}$ a un valore che compare $k$ volte.

::: definition def:boot-functional (Funzionale statistico)
Un **funzionale statistico** è un'applicazione $T : \mathcal{F} \to \mathbb{R}$. Quando i dati sono un [[iid-sample|campione i.i.d.]] da $F \in \mathcal{F}$, il numero $\theta = T(F)$ è il parametro che $T$ descrive.
:::

::: lean def:boot-functional
:::

::: example ex:boot-functionals (Quattro funzionali)
1. La media: $T(F) = \int x \, dF(x)$, sulle leggi con $\int |x| \, dF(x) < \infty$. Per una legge con densità $f$ vale $\int x f(x) \, dx$, e per una legge sui punti $a_1, \dots, a_k$ con le masse $p_1, \dots, p_k$ vale $\sum_j a_j p_j$.
2. La varianza: $T(F) = \int (x - \mu_F)^2 \, dF(x)$, dove $\mu_F$ è la media di $F$.
3. La mediana: $T(F) = F^{-1}(\frac12)$, il valore della [[quantile-function|funzione quantile]] in $\frac12$ (@def:quantile-function).
4. La correlazione: per una legge $F$ su $\mathbb{R}^2$ con varianze finite, $T(F)$ è la [[correlation|correlazione]] delle due coordinate.
:::

Un parametro che non è una funzione di $F$ non si può stimare da dati i.i.d., perché i dati non portano altre informazioni. Quindi la definizione copre ogni parametro di un modello i.i.d.

## La stima per sostituzione

::: definition def:boot-plug-in (Stima per sostituzione)
Il **principio di sostituzione** stima $\theta = T(F)$ con $\hat\theta = T(F_n)$, lo stesso funzionale applicato alla funzione di ripartizione empirica. Il numero $T(F_n)$ è la stima per sostituzione di $\theta$.
:::

::: lean def:boot-plug-in
:::

Per la media, $T(F_n) = \sum_i x_i \cdot \frac1n = \bar x$. Per la varianza, la media di $F_n$ è $\bar x$, quindi
$$ T(F_n) = \frac1n \sum_{i=1}^n (x_i - \bar x)^2 = \hat\sigma_n^2 , $$
cioè la varianza con divisore $n$ della @def:desc-sample-variance. Per la mediana, $F_n^{-1}(\frac12)$ è il [[sample-quantile|quantile campionario]] di ordine $\frac12$, che vale $x_{(m)}$ quando $n = 2m$ oppure $n = 2m - 1$ (@prop:desc-ecdf-quantile). Per la correlazione, la legge empirica delle coppie dà la correlazione campionaria $r$.

::: example ex:boot-sleep-plug-in (I dati sul sonno)
Per i dati sul sonno, la media per sostituzione è $\bar x = 1.58$ e la varianza per sostituzione è $\hat\sigma^2 = 1.3616$. La varianza campionaria è $s^2 = \frac{10}{9} \cdot 1.3616 = 1.5129$, quindi $s = 1.230$. La mediana per sostituzione è $x_{(5)} = 1.3$, e qui anche la mediana usuale $\frac12(x_{(5)} + x_{(6)})$ vale 1.3, perché $x_{(5)} = x_{(6)} = 1.3$.
:::

La mediana usuale di un campione di dimensione pari, cioè la media dei due valori centrali, non è esattamente una stima per sostituzione. Il bootstrap non ha bisogno della forma per sostituzione: funziona con qualsiasi statistica $\hat\theta = s(x_1, \dots, x_n)$. La forma per sostituzione aiuta a capire perché funziona.

## La distorsione di una stima per sostituzione

Una stima per sostituzione è spesso distorta. Il caso più semplice è la varianza.

::: proposition prop:boot-plug-in-variance (La varianza per sostituzione)
Siano $X_1, \dots, X_n$ i.i.d. con varianza $\sigma^2$, e sia $\hat\sigma_n^2 = T(F_n)$ la varianza per sostituzione. Allora
$$ E\, \hat\sigma_n^2 = \frac{n-1}{n} \sigma^2 , \qquad b(\sigma^2) = -\frac{\sigma^2}{n} . $$
La stima per sostituzione della varianza $\frac{\sigma^2}{n}$ di $\bar X_n$ è $\frac{\hat\sigma_n^2}{n}$.
:::

::: proof
Per la @def:desc-sample-variance, $\hat\sigma_n^2 = \frac{n-1}{n} S_n^2$, e $E\, S_n^2 = \sigma^2$ (Capitolo 3). Quindi $E\, \hat\sigma_n^2 = \frac{n-1}{n} \sigma^2$, e la distorsione della @def:pest-bias è $\frac{n-1}{n}\sigma^2 - \sigma^2 = -\frac{\sigma^2}{n}$. La varianza di $\bar X_n$ è il funzionale $F \mapsto \frac1n \operatorname{Var}_F(X)$, e il suo valore per sostituzione è $\frac1n \hat\sigma_n^2$.
:::

::: lean prop:boot-plug-in-variance
:::

La distorsione è dell'ordine di $\frac1n$, e l'errore standard di $\hat\sigma_n^2$ è dell'ordine di $\frac{1}{\sqrt n}$. Quindi per $n$ grande la distorsione è piccola rispetto all'errore casuale. Succede così per molti funzionali regolari, e la Sezione 7 lo usa per eliminare la distorsione.

## Perché il principio di sostituzione funziona

Il teorema di Glivenko-Cantelli (@thm:desc-glivenko-cantelli) dice che
$$ \sup_x |F_n(x) - F(x)| \to 0 \quad \text{quasi certamente.} $$
Quindi se $T$ è continua rispetto alla distanza $\sup_x |G(x) - H(x)|$ in $F$, allora $T(F_n) \to T(F)$ quasi certamente e la stima per sostituzione è consistente (@def:pest-consistent). La mediana è un funzionale così quando $F$ è continua e strettamente crescente vicino alla sua mediana: allora $F_n^{-1}(\frac12) \to F^{-1}(\frac12)$.

::: pitfall pit:boot-plug-in-continuity (La media non è un funzionale continuo)
La media non è continua rispetto a questa distanza. Sposta la massa $\varepsilon$ di una legge nel punto $\frac{1}{\varepsilon^2}$: la funzione di ripartizione cambia al più di $\varepsilon$, ma la media cambia di circa $\frac1\varepsilon$. La media per sostituzione $\bar x$ resta comunque consistente, per la legge forte dei grandi numeri, ma il motivo non è il teorema di Glivenko-Cantelli. Pochi valori grandi nella coda possono spostare $\bar x$ di molto, e $F_n$ non vede questo rischio.
:::

Il principio di sostituzione dà una stima, ma non la sua accuratezza. L'accuratezza è una proprietà della [[sampling-distribution|distribuzione campionaria]] di $\hat\theta$ (@def:sdist-sampling-distribution), e anche questa legge è una funzione di $F$. La sezione successiva applica a essa il principio di sostituzione.

::: check chk:boot-plug-in
1. Trova la stima per sostituzione di $P(X > 1.5)$ per i dati sul sonno.
2. Per i dati 1, 2, 6, trova la varianza per sostituzione e la varianza campionaria.
3. La stima per sostituzione di $E X^2$ è non distorta? La stima per sostituzione di $(E X)^2$ è non distorta?
:::
