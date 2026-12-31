---
title: Covarianza e correlazione
source: content/P1-probability/07-joint-distributions/05-jd-covariance.md
source_hash: "a475427d"
translator: agent
reviewed_by: ""
---

Lancia due dadi. Sia $X$ il numero rosso e $S$ la somma dei due numeri. Quando $X$ è grande, anche $S$ tende a essere grande, ma non è fisso: con $X = 6$ la somma può avere qualsiasi valore da 7 a 12. Le due variabili sono dipendenti e si muovono nella stessa direzione. In questa sezione misuriamo questa relazione con un numero. Prima di tutto ci serve il valore atteso di un prodotto.

## Il valore atteso di un prodotto

Nel Capitolo 4 abbiamo promesso la regola $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ per variabili indipendenti.

::: theorem thm:expectation-product-independent (Valore atteso di un prodotto di variabili indipendenti)
Siano $X$ e $Y$ indipendenti e integrabili. Allora $XY$ è integrabile e
$$ \mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y] . $$
La stessa uguaglianza vale per $X, Y \ge 0$ senza l'ipotesi di integrabilità, con valori in $[0, \infty]$.
:::

::: proof
Passo 1: un numero finito di valori. Sia $X$ a valori $s \in S$ e $Y$ a valori $t \in T$, con $S$ e $T$ finiti. La variabile $XY$ assume il valore $st$ sull'evento $\{X = s, Y = t\}$, quindi per il @thm:jd-lotus e per l'indipendenza
$$ \mathbb{E}[XY] = \sum_{s \in S} \sum_{t \in T} st \, \mathbb{P}(X = s) \, \mathbb{P}(Y = t) = \Big( \sum_{s} s \, \mathbb{P}(X = s) \Big) \Big( \sum_{t} t \, \mathbb{P}(Y = t) \Big) . $$

Passo 2: $X, Y \ge 0$. Sia $\psi_n$ la funzione di arrotondamento della @def:expectation-general. Le variabili $\psi_n(X)$ e $\psi_n(Y)$ sono indipendenti per la @prop:jd-functions-independent e hanno un numero finito di valori. I prodotti $\psi_n(X) \psi_n(Y) \ge 0$ crescono con $n$ e tendono a $XY$. Per la parte 1 del @thm:exp-general-agrees e per il Passo 1,
$$ \mathbb{E}[XY] = \lim_n \mathbb{E}[\psi_n(X) \psi_n(Y)] = \lim_n \mathbb{E}[\psi_n(X)] \, \mathbb{E}[\psi_n(Y)] = \mathbb{E}[X] \, \mathbb{E}[Y] . $$

Passo 3: il caso generale. Per il Passo 2, $\mathbb{E}[|XY|] = \mathbb{E}[|X|] \, \mathbb{E}[|Y|] < \infty$, quindi $XY$ è integrabile. Scrivi $X = X^+ - X^-$ e $Y = Y^+ - Y^-$. Allora $XY = X^+ Y^+ - X^+ Y^- - X^- Y^+ + X^- Y^-$, ogni $X^\pm$ è indipendente da ogni $Y^\pm$ per la @prop:jd-functions-independent, e il Passo 2 si applica ai quattro prodotti. La linearità dà $\mathbb{E}[XY] = (\mathbb{E}[X^+] - \mathbb{E}[X^-])(\mathbb{E}[Y^+] - \mathbb{E}[Y^-])$.
:::

::: lean thm:expectation-product-independent
:::

Con la @prop:jd-functions-independent vale anche $\mathbb{E}[g(X) h(Y)] = \mathbb{E}[g(X)] \, \mathbb{E}[h(Y)]$ per $X$ e $Y$ indipendenti e $g(X)$, $h(Y)$ integrabili. Senza indipendenza la regola non vale: se $X$ vale $\pm 1$ con probabilità $\frac12$ ognuna, allora $\mathbb{E}[X \cdot X] = 1$ ma $\mathbb{E}[X]^2 = 0$.

## Covarianza

La differenza $\mathbb{E}[XY] - \mathbb{E}[X] \, \mathbb{E}[Y]$ misura di quanto $X$ e $Y$ si allontanano da questa regola.

::: definition def:covariance (Covarianza)
Siano $X$ e $Y$ con momenti secondi finiti, $\mathbb{E}[X^2] < \infty$ e $\mathbb{E}[Y^2] < \infty$. La **covarianza** di $X$ e $Y$ è
$$ \operatorname{Cov}(X, Y) = \mathbb{E}\big[(X - \mathbb{E}[X])(Y - \mathbb{E}[Y])\big] . $$
Se $\operatorname{Cov}(X, Y) = 0$, le variabili sono **non correlate**.
:::

::: lean def:covariance
:::

Il prodotto è integrabile, poiché $|ab| \le \frac12 (a^2 + b^2)$ per numeri reali $a$ e $b$. La covarianza è positiva quando $X$ e $Y$ tendono a superare insieme le loro medie, ed è negativa quando una tende a stare sopra la media proprio quando l'altra sta sotto.

::: proposition prop:jd-covariance-rules (Regole della covarianza)
Siano $X$, $Y$, $Z$ con momenti secondi finiti e siano $a, b, c \in \mathbb{R}$. Allora:

1. $\operatorname{Cov}(X, Y) = \mathbb{E}[XY] - \mathbb{E}[X] \, \mathbb{E}[Y]$;
2. $\operatorname{Cov}(X, Y) = \operatorname{Cov}(Y, X)$ e $\operatorname{Cov}(X, X) = \operatorname{Var}(X)$;
3. $\operatorname{Cov}(aX + bY + c, Z) = a \operatorname{Cov}(X, Z) + b \operatorname{Cov}(Y, Z)$;
4. se $X$ e $Y$ sono indipendenti, allora $\operatorname{Cov}(X, Y) = 0$.
:::

::: proof
Poni $\mu = \mathbb{E}[X]$ e $\nu = \mathbb{E}[Y]$. Sviluppa $(X - \mu)(Y - \nu) = XY - \nu X - \mu Y + \mu\nu$ e prendi i valori attesi per linearità: $\mathbb{E}[XY] - \nu\mu - \mu\nu + \mu\nu$. Questa è la parte 1. La parte 2 segue dalla definizione e dalla @def:variance. Per la parte 3, $aX + bY + c$ meno la sua media è $a(X - \mu) + b(Y - \nu)$, e la linearità dà la tesi. La parte 4 segue dalla parte 1 e dal @thm:expectation-product-independent.
:::

::: lean prop:jd-covariance-rules
:::

::: example ex:jd-die-and-sum (Un dado e la somma)
Siano $X$ e $Y$ due dadi equilibrati e indipendenti e sia $S = X + Y$. Per la parte 3, la parte 4 e la parte 2, $\operatorname{Cov}(X, S) = \operatorname{Cov}(X, X) + \operatorname{Cov}(X, Y) = \operatorname{Var}(X) = \frac{35}{12}$. La covarianza è positiva, come ci si aspetta. Per la densità $x + y$ sul quadrato unitario (@ex:jd-x-plus-y), $\mathbb{E}[XY] = \frac13$ e $\mathbb{E}[X] = \mathbb{E}[Y] = \int_0^1 x(x + \frac12) \, dx = \frac{7}{12}$, quindi $\operatorname{Cov}(X, Y) = \frac13 - \frac{49}{144} = -\frac{1}{144}$, un valore negativo piccolo.
:::

## La varianza di una somma

::: theorem thm:variance-of-sum (Varianza di una somma)
Siano $X_1, \ldots, X_n$ con momenti secondi finiti. Allora
$$ \operatorname{Var}(X_1 + \cdots + X_n) = \sum_{i=1}^n \operatorname{Var}(X_i) + 2 \sum_{1 \le i < j \le n} \operatorname{Cov}(X_i, X_j) . $$
Se le $X_i$ sono non correlate a due a due, e in particolare se sono indipendenti, allora $\operatorname{Var}(X_1 + \cdots + X_n) = \operatorname{Var}(X_1) + \cdots + \operatorname{Var}(X_n)$.
:::

::: proof
Per la parte 2 e la parte 3 della @prop:jd-covariance-rules, applicate a tutti e due gli argomenti,
$$ \operatorname{Var}\Big( \sum_i X_i \Big) = \operatorname{Cov}\Big( \sum_i X_i, \sum_j X_j \Big) = \sum_{i} \sum_{j} \operatorname{Cov}(X_i, X_j) . $$
I termini con $i = j$ sono le varianze. I termini con $i \ne j$ vengono a coppie, $\operatorname{Cov}(X_i, X_j) = \operatorname{Cov}(X_j, X_i)$. Le variabili indipendenti sono non correlate per la parte 4 della @prop:jd-covariance-rules.
:::

::: lean thm:variance-of-sum
:::

::: example ex:jd-negative-binomial-variance (La varianza della legge binomiale negativa)
Sia $N_r$ la prova dell'$r$-esimo successo in prove indipendenti con probabilità di successo $p$, così che $N_r \sim \operatorname{NegBin}(r, p)$. Per l'@ex:jd-geometric-gaps, $N_r = G_1 + \cdots + G_r$ con $G_i \sim \operatorname{Geom}(p)$ indipendenti, e ognuna ha varianza $(1 - p)/p^2$ (@prop:dl-geometric-mean-variance). Per il @thm:variance-of-sum,
$$ \operatorname{Var}(N_r) = r \, \frac{1 - p}{p^2} . $$
Allo stesso modo, una variabile binomiale è una somma di $n$ indicatrici indipendenti, ognuna con varianza $p(1 - p)$, e questo dà di nuovo $\operatorname{Var}(X) = np(1 - p)$ (@thm:binomial-mean-variance).
:::

::: example ex:jd-sample-mean (Un esempio svolto: la media di molte misure)
Siano $X_1, \ldots, X_n$ indipendenti con la stessa media $\mu$ e la stessa varianza $\sigma^2$, per esempio $n$ misure della stessa lunghezza. La loro media $\bar X = (X_1 + \cdots + X_n)/n$ ha $\mathbb{E}[\bar X] = \mu$ e
$$ \operatorname{Var}(\bar X) = \frac{1}{n^2} \operatorname{Var}(X_1 + \cdots + X_n) = \frac{1}{n^2} \cdot n \sigma^2 = \frac{\sigma^2}{n} . $$
Quindi la deviazione standard della media è $\sigma / \sqrt n$: con il quadruplo delle misure l'errore si dimezza. La disuguaglianza di Chebyshev (@thm:chebyshev-inequality) dà $\mathbb{P}(|\bar X - \mu| \ge \varepsilon) \le \sigma^2 / (n \varepsilon^2)$, che tende a 0 per $n \to \infty$. Questa è la legge debole dei grandi numeri, l'oggetto del Capitolo 10.
:::

## Correlazione

La covarianza ha unità di misura: per lunghezze espresse in metri è in metri quadrati. Per ottenere un numero puro dividiamo per le deviazioni standard.

::: definition def:correlation (Correlazione)
Siano $X$ e $Y$ con momenti secondi finiti e con varianze positive. Il **coefficiente di correlazione** di $X$ e $Y$, o la loro **correlazione**, è
$$ \rho(X, Y) = \frac{\operatorname{Cov}(X, Y)}{\sqrt{\operatorname{Var}(X) \operatorname{Var}(Y)}} . $$
:::

::: lean def:correlation
:::

Per $a, c > 0$ si ha $\rho(aX + b, cY + d) = \rho(X, Y)$: la correlazione non cambia con le unità di misura. I suoi valori appartengono a $[-1, 1]$, per una disuguaglianza sui valori attesi che è la forma probabilistica della disuguaglianza di Cauchy-Schwarz per vettori (@prop:rn-cauchy-schwarz-sums).

::: theorem thm:cauchy-schwarz-expectation (Disuguaglianza di Cauchy-Schwarz)
Siano $X$ e $Y$ con momenti secondi finiti. Allora
$$ \mathbb{E}[XY]^2 \le \mathbb{E}[X^2] \, \mathbb{E}[Y^2] . $$
L'uguaglianza vale esattamente quando $\mathbb{P}(aX = bY) = 1$ per certi numeri $a$ e $b$, non tutti e due nulli.
:::

::: proof
Se $\mathbb{E}[X^2] = 0$, allora $X = 0$ con probabilità 1 per la disuguaglianza di Markov, applicata a $X^2$ e a ogni livello $1/k$. Allora $XY = 0$ con probabilità 1, tutti e due i membri valgono 0 e si può prendere $a = 1$, $b = 0$. Ora supponi $\mathbb{E}[X^2] > 0$. Per ogni reale $t$,
$$ 0 \le \mathbb{E}\big[(tX - Y)^2\big] = t^2 \, \mathbb{E}[X^2] - 2t \, \mathbb{E}[XY] + \mathbb{E}[Y^2] . $$
Un polinomio di secondo grado in $t$ con coefficiente principale positivo che non è mai negativo ha al più una radice reale, quindi il suo discriminante è al più 0: $4 \mathbb{E}[XY]^2 - 4 \mathbb{E}[X^2] \mathbb{E}[Y^2] \le 0$. L'uguaglianza significa una radice doppia $t_0$, per cui $\mathbb{E}[(t_0 X - Y)^2] = 0$, quindi $t_0 X = Y$ con probabilità 1. Viceversa, se $aX = bY$ con probabilità 1, allora $X = 0$ (quando $b = 0$) oppure $Y = tX$ con $t = a/b$, e in tutti e due i casi i due membri sono uguali.
:::

::: lean thm:cauchy-schwarz-expectation
:::

::: proposition prop:correlation-bounds (Limiti della correlazione)
Siano $X$ e $Y$ con momenti secondi finiti e con varianze positive. Allora $-1 \le \rho(X, Y) \le 1$. Inoltre $\rho(X, Y) = 1$ esattamente quando $Y = aX + b$ con probabilità 1 per certi $a > 0$ e $b$, e $\rho(X, Y) = -1$ esattamente quando questo vale con un certo $a < 0$.
:::

::: proof
Applica il @thm:cauchy-schwarz-expectation a $X' = X - \mathbb{E}[X]$ e $Y' = Y - \mathbb{E}[Y]$. Dà $\operatorname{Cov}(X, Y)^2 \le \operatorname{Var}(X) \operatorname{Var}(Y)$, quindi $\rho^2 \le 1$. Se $|\rho| = 1$, c'è uguaglianza, quindi $Y' = t X'$ con probabilità 1 per un certo $t$ (qui $b \ne 0$ nel teorema, poiché $\operatorname{Var}(Y) > 0$). Allora $Y = tX + (\mathbb{E}[Y] - t\,\mathbb{E}[X])$, e $\operatorname{Cov}(X, Y) = t \operatorname{Var}(X)$ ha il segno di $t$. Viceversa, se $Y = aX + b$, allora $\operatorname{Cov}(X, Y) = a \operatorname{Var}(X)$ e $\operatorname{Var}(Y) = a^2 \operatorname{Var}(X)$, quindi $\rho = a / |a|$.
:::

::: lean prop:correlation-bounds
:::

Per il dado e la somma, $\operatorname{Var}(S) = 2 \cdot \frac{35}{12}$ e $\rho(X, S) = \frac{35/12}{\sqrt{35/12 \cdot 35/6}} = \frac{1}{\sqrt2} \approx 0.71$. La @fig:jd-correlation-gallery mostra nuvole di punti con diverse correlazioni. La correlazione misura quanto la nuvola è vicina a una retta, non la pendenza della retta.

::: figure fig:jd-correlation-gallery {fig=p1-correlation-gallery width=1}
200 coppie simulate da leggi normali bivariate (@sec:jd-bivariate-normal) con correlazioni $-0.9$, $-0.5$, $0$, $0.5$ e $0.9$. Più $|\rho|$ è vicino a 1, più la nuvola è vicina a una retta. Il segno dà la direzione della retta.
:::

## Non correlato non significa indipendente

Le variabili indipendenti sono non correlate. Il viceversa è falso. Sia $X$ a valori $-1$, $0$, $1$ con probabilità $\frac13$ ognuna e sia $Y = X^2$. Allora $\mathbb{E}[X] = 0$ e $XY = X^3 = X$, quindi $\operatorname{Cov}(X, Y) = \mathbb{E}[X] - \mathbb{E}[X] \, \mathbb{E}[Y] = 0$. Ma $Y$ è una funzione di $X$: $\mathbb{P}(X = 0, Y = 0) = \frac13$, mentre $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = \frac19$. La @fig:jd-zero-correlation-dependent mostra questo esempio e uno continuo.

::: figure fig:jd-zero-correlation-dependent {fig=p1-zero-correlation-dependent width=1}
Non correlate ma dipendenti. (a) $X$ uniforme su $\{-1, 0, 1\}$ e $Y = X^2$: i tre punti della funzione di massa congiunta, ognuno con probabilità $\frac13$. (b) $X$ uniforme su $[-1, 1]$ e $Y = X^2$, 200 coppie simulate. La retta che si adatta meglio ai punti è la retta orizzontale $y = \mathbb{E}[Y] = \frac13$ (tratteggiata): nessuna tendenza lineare, anche se $Y$ è una funzione di $X$.
:::

::: pitfall pit:jd-correlation-linear (La correlazione misura la dipendenza lineare)
Una correlazione vicina a 0 non significa che $X$ e $Y$ non siano in relazione. Significa che nessuna retta le descrive, come nella parabola della figura. Una correlazione vicina a 1 non significa che $X$ causi $Y$: tutte e due possono dipendere da una terza variabile, come le vendite di gelato e il numero di scottature solari, che dipendono tutti e due dal tempo che fa.
:::

::: check chk:jd-covariance
1. Siano $X$ e $Y$ indipendenti con $\operatorname{Var}(X) = 4$ e $\operatorname{Var}(Y) = 9$. Calcola $\operatorname{Var}(2X - Y)$ e $\operatorname{Cov}(X + Y, X - Y)$.
2. Calcola $\rho(X, -3X + 5)$ per una variabile $X$ con varianza positiva.
3. Si lancia una moneta equilibrata 10 volte; $H$ è il numero di teste e $T$ quello di croci. Calcola $\operatorname{Cov}(H, T)$ e $\rho(H, T)$.
:::
