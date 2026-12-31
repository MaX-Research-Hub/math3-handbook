---
title: Statistiche e loro leggi
source: content/P2-statistics/02-sampling-laws/01-sdist-statistics.md
source_hash: "6e87866e"
translator: agent
reviewed_by: ""
---

Lan pesa 16 sacchi di riso da una grande consegna e calcola il peso medio. Il numero che ottiene dipende da quali 16 sacchi ha scelto. Altri 16 sacchi darebbero un'altra media. Prima di pesare, la media è una variabile aleatoria e ha una legge. Questa legge dice a Lan quanto la sua media può allontanarsi dalla media di tutta la consegna.

## Statistiche

Un campione è un elenco di variabili aleatorie $X_1, \ldots, X_n$. Nella maggior parte di questo libro le $X_i$ sono indipendenti e hanno una sola legge, la legge della popolazione. Diciamo che il campione è i.i.d. (indipendente e identicamente distribuito). La legge contiene numeri sconosciuti, come la sua media $\mu$ e la sua varianza $\sigma^2$. Questi numeri sono parametri.

::: definition def:sdist-statistic (Statistica)
Siano $X_1, \ldots, X_n$ un campione. Una **statistica** è una variabile aleatoria $T = g(X_1, \ldots, X_n)$, dove $g$ è una funzione fissata da $\mathbb{R}^n$ a $\mathbb{R}^m$ che non dipende dai parametri sconosciuti.
:::

::: lean def:sdist-statistic
:::

Una statistica è un numero, o un elenco di numeri, che possiamo calcolare quando vediamo i dati. La media campionaria e la [[sample-variance|varianza campionaria]] del Capitolo 1 (@def:desc-sample-variance) sono statistiche:
$$ \overline{X} = \frac1n \sum_{i=1}^n X_i , \qquad S^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X})^2 . $$ {#eq:sdist-mean-variance}
Lo sono anche il valore massimo $\max_i X_i$, la mediana e la coppia $(\overline{X}, S^2)$. Quando serve indicare la dimensione del campione, scriviamo $\overline{X}_n$ e $S_n^2$. La funzione $g$ deve essere misurabile; tutte le funzioni di questo libro lo sono.

::: definition def:sdist-sampling-distribution (Distribuzione campionaria)
La **distribuzione campionaria** di una statistica $T$ è la legge di $T$ come variabile aleatoria: le probabilità $\mathbb{P}(T \in B)$ per gli insiemi $B$ di valori.
:::

::: lean def:sdist-sampling-distribution
:::

La distribuzione campionaria dipende dalla legge del campione e da $n$. Per una legge fissata, dice come $T$ varia da un campione all'altro.

::: pitfall pit:sdist-statistic-parameter (Una statistica non può contenere un parametro sconosciuto)
La quantità $\frac{\overline{X} - \mu}{\sigma / \sqrt n}$ è una variabile aleatoria, ma non è una statistica quando $\mu$ o $\sigma$ è sconosciuto: non possiamo calcolarla dai dati. Usiamo spesso quantità di questo tipo, perché la loro legge è spesso nota quando quella della statistica non lo è. Il Capitolo 5 le chiama pivot.
:::

## La media e la varianza della media campionaria

I due risultati seguenti valgono per ogni legge con varianza finita. Non richiedono una legge normale.

::: proposition prop:sdist-mean-of-mean (La media e la varianza della media campionaria)
Siano $X_1, \ldots, X_n$ i.i.d. con media $\mu$ e varianza $\sigma^2 < \infty$. Allora
$$ \mathbb{E}[\overline{X}] = \mu , \qquad \operatorname{Var}(\overline{X}) = \frac{\sigma^2}{n} . $$
:::

::: proof
La media è lineare, quindi $\mathbb{E}[\overline{X}] = \frac1n \sum_i \mathbb{E}[X_i] = \frac{n\mu}{n} = \mu$. Le $X_i$ sono indipendenti, quindi la varianza della loro somma è la somma delle varianze (@thm:variance-of-sum). Con $\operatorname{Var}(cY) = c^2 \operatorname{Var}(Y)$,
$$ \operatorname{Var}(\overline{X}) = \frac{1}{n^2} \sum_{i=1}^n \operatorname{Var}(X_i) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
:::

::: lean prop:sdist-mean-of-mean
:::

P1 ha incontrato questo risultato nell'@ex:jd-sample-mean. La deviazione standard di $\overline{X}$ è $\frac{\sigma}{\sqrt n}$, l'errore standard della media. Per dimezzare l'errore standard, Lan deve pesare quattro volte più sacchi.

::: proposition prop:sdist-unbiased-s2 (La varianza campionaria è non distorta)
Siano $X_1, \ldots, X_n$ i.i.d. con varianza $\sigma^2 < \infty$ e sia $n \ge 2$. Allora $\mathbb{E}[S^2] = \sigma^2$.
:::

::: proof
Sia $\mu$ la media. Scrivi $X_i - \mu = (X_i - \overline{X}) + (\overline{X} - \mu)$, eleva al quadrato e somma su $i$. I termini misti danno $2(\overline{X} - \mu) \sum_i (X_i - \overline{X}) = 0$, perché $\sum_i (X_i - \overline{X}) = n\overline{X} - n\overline{X} = 0$. Quindi
$$ \sum_{i=1}^n (X_i - \overline{X})^2 = \sum_{i=1}^n (X_i - \mu)^2 - n (\overline{X} - \mu)^2 . $$ {#eq:sdist-sum-squares}
Prendi i valori attesi. Ciascun $\mathbb{E}[(X_i - \mu)^2]$ vale $\sigma^2$, e $\mathbb{E}[(\overline{X} - \mu)^2] = \operatorname{Var}(\overline{X}) = \frac{\sigma^2}{n}$ per la @prop:sdist-mean-of-mean. Il secondo membro ha media $n\sigma^2 - \sigma^2 = (n - 1)\sigma^2$. Dividi per $n - 1$.
:::

::: lean prop:sdist-unbiased-s2
:::

La dimostrazione spiega il divisore $n - 1$. Gli scarti da $\overline{X}$, che sta al centro dei dati, sono in media più piccoli degli scarti da $\mu$. La perdita è una varianza di $\overline{X}$ per ognuno dei $n$ termini, $\sigma^2$ in tutto. Il Capitolo 3 chiama non distorto uno stimatore con la media giusta.

::: example ex:sdist-two-dice (La legge esatta della media di due dadi)
Minh lancia un dado equilibrato due volte. La media $\overline{X} = \frac{X_1 + X_2}{2}$ assume i valori $1, 1.5, \ldots, 6$. I 36 esiti sono ugualmente probabili, e il numero di esiti con somma $s$ è $6 - |s - 7|$, quindi
$$ \mathbb{P}\Big(\overline{X} = \frac{s}{2}\Big) = \frac{6 - |s - 7|}{36} , \qquad s = 2, \ldots, 12 . $$
Questa è tutta la distribuzione campionaria: una tenda con il vertice in 3.5. Un dado ha $\mu = 3.5$ e $\sigma^2 = \frac{35}{12}$, quindi la @prop:sdist-mean-of-mean dà $\mathbb{E}[\overline{X}] = 3.5$ e $\operatorname{Var}(\overline{X}) = \frac{35}{24} \approx 1.46$. La varianza campionaria di due numeri è $S^2 = \frac{(X_1 - X_2)^2}{2}$. Il suo valore atteso è $\frac{35}{12}$, come afferma la @prop:sdist-unbiased-s2.
:::

## Distribuzioni campionarie per simulazione

Con due dadi possiamo elencare gli esiti; con 16 sacchi di riso non possiamo. Come nel Capitolo 8 di S22, un computer può comunque mostrare la legge: estrai un campione di dimensione $n$, calcola la statistica, registra il suo valore e ripeti molte volte. L'istogramma dei valori approssima la densità della distribuzione campionaria.

La @fig:sdist-mean-histograms mostra il risultato per la media di campioni esponenziali. Una singola estrazione ha una legge asimmetrica con una lunga coda a destra. La media di 4 estrazioni è meno asimmetrica, e la media di 16 estrazioni è vicina a una curva normale. La dispersione si riduce come $\frac{1}{\sqrt n}$, come prevede la @prop:sdist-mean-of-mean.

::: figure fig:sdist-mean-histograms {fig=p2-sdist-mean-histograms width=1}
Istogrammi di $\overline{X}$ per 20000 campioni di dimensione $n = 1, 4, 16$ dalla legge esponenziale con media 1. La curva in ogni riquadro è la densità normale con media 1 e varianza $\frac1n$. Le deviazioni standard delle 20000 medie sono 1.00, 0.50 e 0.25. L'asimmetria degli istogrammi è 2.0, 1.0 e 0.5, cioè $\frac{2}{\sqrt n}$.
:::

Due di questi fatti valgono per ogni legge: la media di $\overline{X}$ resta $\mu$ e la sua deviazione standard è $\frac{\sigma}{\sqrt n}$. La forma è diversa. Tende a una forma normale per il teorema del limite centrale (@thm:clt), ma per ogni $n$ fissato dipende dalla legge del campione. Per una famiglia di leggi la forma è esatta per ogni $n$: se le $X_i$ sono normali, lo è anche $\overline{X}$. Il resto del capitolo trova le leggi esatte per campioni normali, poi ritorna ai campioni grandi di una legge qualsiasi nella @sec:sdist-large-samples.

::: check chk:sdist-statistics
1. Le altezze della classe di Ana hanno media sconosciuta $\mu$. Quali di queste sono statistiche: $\overline{X}$, $\overline{X} - \mu$, $\max_i X_i - \min_i X_i$, $\frac{\overline{X}}{S}$?
2. Una legge ha $\sigma = 12$. Quanto deve essere grande $n$ perché l'errore standard di $\overline{X}$ sia al più 1.5?
3. Tom calcola $\frac1n \sum_i (X_i - \overline{X})^2$ per campioni di dimensione 5 da una legge con $\sigma^2 = 10$. Qual è il valore atteso della sua statistica?
:::
