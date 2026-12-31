---
title: Il jackknife
source: content/P2-statistics/09-bootstrap/07-boot-jackknife.md
source_hash: "f2ac792a"
translator: agent
reviewed_by: ""
---

Prima che i computer potessero generare migliaia di ricampionamenti, gli statistici usavano un insieme più piccolo di sottocampioni: gli $n$ campioni che si ottengono togliendo un'osservazione per volta. Questo è il jackknife. Richiede solo $n$ valutazioni della statistica, elimina esattamente il termine $\frac1n$ di una distorsione e, per statistiche regolari, dà un errore standard vicino a quello del bootstrap. Per la mediana non funziona.

## Stime leave-one-out

::: definition def:boot-jackknife (Jackknife)
Sia $\hat\theta = s(x_1, \dots, x_n)$. La stima **leave-one-out** (cioè «lasciane fuori una») $\hat\theta_{(i)}$ è la statistica calcolata sugli $n - 1$ valori diversi da $x_i$, e $\hat\theta_{(\cdot)} = \frac1n \sum_i \hat\theta_{(i)}$ è la loro media. Le stime **jackknife** della distorsione e della varianza di $\hat\theta$ sono
$$ \hat b_J = (n - 1)\big( \hat\theta_{(\cdot)} - \hat\theta \big) , \qquad v_J = \frac{n - 1}{n} \sum_{i=1}^n \big( \hat\theta_{(i)} - \hat\theta_{(\cdot)} \big)^2 . $$
La stima corretta per la distorsione è $\hat\theta_J = \hat\theta - \hat b_J = n\hat\theta - (n - 1)\hat\theta_{(\cdot)}$, e $\sqrt{v_J}$ è l'errore standard jackknife.
:::

::: lean def:boot-jackknife
:::

I fattori $n - 1$ possono sembrare strani. Le stime leave-one-out sono molto più vicine tra loro di copie indipendenti di $\hat\theta$, perché due qualsiasi di esse condividono $n - 2$ valori. I fattori compensano questa riduzione, come mostrano i due risultati seguenti.

::: algorithm alg:boot-jackknife (Jackknife)
In ingresso: i dati $x_1, \dots, x_n$ e una statistica $s$. In uscita: le stime leave-one-out, $\hat b_J$ e $\sqrt{v_J}$.

1. Per $i = 1, \dots, n$, poni $\hat\theta_{(i)}$ uguale a $s$ calcolata sui dati privi di $x_i$.
2. Calcola la loro media $\hat\theta_{(\cdot)}$ e la loro varianza campionaria $w$.
3. Restituisci $\hat b_J = (n - 1)(\hat\theta_{(\cdot)} - s(x))$ e $\sqrt{v_J} = \sqrt{\frac{(n-1)^2}{n} w}$.
:::

```go file=examples/P2/bootstrap/bootstrap.go region=jackknife
n := len(x)
loo = make([]float64, n)
rest := make([]float64, n-1)
for i := range x {
    copy(rest, x[:i])
    copy(rest[i:], x[i+1:])
    loo[i] = stat(rest)
}
m, v := MeanVar(loo)
nf := float64(n)
bias = (nf - 1) * (m - stat(x))
se = math.Sqrt((nf - 1) * (nf - 1) / nf * v) // (n-1)/n times the sum of squares
return loo, bias, se
```

## La distorsione

Quenouille introdusse la stima jackknife della distorsione [@quenouille1956; @efron2016, Sezione 10.6]. Molti stimatori hanno una distorsione con uno sviluppo in potenze di $\frac1n$. Il jackknife elimina il primo termine.

::: theorem thm:boot-jackknife-bias (Il jackknife elimina la distorsione in 1/n)
Supponi che per ogni dimensione del campione $k$ la statistica $\hat\theta$ di $k$ valori i.i.d. abbia media $E\, \hat\theta = \theta + \frac ak + \frac{b}{k^2}$, con costanti $a$ e $b$. Allora per $n \ge 2$,
$$ E\, \hat\theta_J = \theta - \frac{b}{n(n-1)} . $$
In particolare $\hat\theta_J$ è non distorto quando $b = 0$.
:::

::: proof
Ogni $\hat\theta_{(i)}$ è la statistica di $n - 1$ valori i.i.d., quindi $E\, \hat\theta_{(i)} = \theta + \frac{a}{n-1} + \frac{b}{(n-1)^2}$, e $E\, \hat\theta_{(\cdot)}$ ha lo stesso valore. Allora
$$ E\, \hat\theta_J = n\theta + a + \frac bn - (n - 1)\theta - a - \frac{b}{n-1} = \theta + b\Big( \frac1n - \frac{1}{n-1} \Big) = \theta - \frac{b}{n(n-1)} . $$
:::

::: lean thm:boot-jackknife-bias
:::

La varianza per sostituzione ha $E\, \hat\sigma_n^2 = \sigma^2 - \frac{\sigma^2}{n}$ per la @prop:boot-plug-in-variance, quindi $a = -\sigma^2$ e $b = 0$, e la sua correzione jackknife è non distorta. L'@exr:boot-jackknife-variance mostra che coincide esattamente con $S_n^2$.

## La varianza

Tukey notò che gli stessi valori leave-one-out stimano una varianza e chiamò il metodo jackknife, cioè coltello a serramanico: uno strumento rozzo ma sempre pronto [@efron2016, Sezione 10.6]. Per la media, dà esattamente la risposta usuale.

::: proposition prop:boot-jackknife-mean (Il jackknife della media)
Per $\hat\theta = \bar x$, la stima jackknife della distorsione è 0 e $v_J = \frac{s^2}{n}$, dove $s^2$ è la varianza campionaria.
:::

::: proof
Senza $x_i$ la media è $\hat\theta_{(i)} = \frac{n\bar x - x_i}{n - 1}$. La media di questi valori è $\frac{n\bar x - \bar x}{n-1} = \bar x$, quindi $\hat b_J = 0$. Inoltre $\hat\theta_{(i)} - \bar x = \frac{\bar x - x_i}{n - 1}$, quindi
$$ v_J = \frac{n-1}{n} \sum_{i=1}^n \frac{(x_i - \bar x)^2}{(n-1)^2} = \frac1n \cdot \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar x)^2 = \frac{s^2}{n} . $$
:::

::: lean prop:boot-jackknife-mean
:::

Per i dati sul sonno, le medie leave-one-out sono $\frac{15.8 - x_i}{9}$, da 1.24 a 1.76, e l'errore standard jackknife è $\frac{s}{\sqrt{10}} = 0.389$. Per statistiche regolari, come un rapporto tra medie o una correlazione, gli errori standard jackknife e bootstrap sono vicini. Efron descrisse il jackknife come un'approssimazione lineare del bootstrap [@efron1979, p. 1]. La @fig:boot-jackknife mostra le medie leave-one-out dei dati sul sonno, e anche le mediane.

::: figure fig:boot-jackknife {fig=p2-boot-jackknife width=0.68}
Le stime leave-one-out dei dati sul sonno. In alto: le dieci medie, attorno alla tratteggiata in $\bar x = 1.58$; due di esse coincidono. In basso: le dieci mediane, tutte uguali a 1.3.
:::

## La mediana

La @fig:boot-jackknife mostra il problema. Ogni mediana leave-one-out dei dati sul sonno è 1.3, quindi $v_J = 0$, mentre l'errore standard bootstrap è 0.229. La causa è generale.

::: proposition prop:boot-jackknife-median (Il jackknife della mediana) {lean="none: needs the law of the difference of two order statistics of a uniform sample; Mathlib does not have it"}
Sia $n = 2m$, sia $\hat\theta$ la mediana, e sia $D = X_{(m+1)} - X_{(m)}$. Allora $v_J = \frac{n-1}{4} D^2$. Se le $X_i$ sono uniformi su $(0, 1)$, allora $P(D > d) = (1 - d)^n$ per $0 \le d \le 1$, e $n v_J$ converge in distribuzione a $\frac{E^2}{4}$ con $E$ esponenziale di media 1. Il valore giusto è la costante $\frac14$, la varianza della legge limite di $\sqrt n (\hat\theta - \frac12)$.
:::

::: proof
Togli uno degli $m$ valori più piccoli. I $2m - 1$ valori rimanenti hanno come valore centrale $X_{(m+1)}$. Togli uno degli $m$ valori più grandi, e il valore centrale è $X_{(m)}$. Quindi metà delle $\hat\theta_{(i)}$ vale $X_{(m)}$ e metà vale $X_{(m+1)}$, la loro media è il punto medio, e ognuna sta alla distanza $\frac D2$ da esso. Quindi $v_J = \frac{n-1}{n} \cdot n \cdot \frac{D^2}{4}$.

Per valori uniformi, la coppia $(X_{(m)}, X_{(m+1)})$ ha densità $c\, u^{m-1} (1 - v)^{m-1}$ su $0 < u < v < 1$, con $c = \frac{n!}{(m-1)!\,(m-1)!}$: un valore cade vicino a $u$, uno vicino a $v$, $m - 1$ sotto $u$ e $m - 1$ sopra $v$. Quindi
$$ P(D > d) = \int_0^{1-d} c\, u^{m-1} \int_{u+d}^1 (1 - v)^{m-1} \, dv \, du = \frac cm \int_0^{1-d} u^{m-1} (1 - d - u)^m \, du . $$
Poni $u = (1 - d) w$. L'integrale diventa $(1 - d)^{2m} \int_0^1 w^{m-1} (1 - w)^m \, dw = (1-d)^n \frac{(m-1)!\, m!}{n!}$, per l'integrale Beta, e $\frac cm \cdot \frac{(m-1)!\,m!}{n!} = 1$.

Allora $P(nD > y) = (1 - \frac yn)^n \to e^{-y}$ per il @lem:clt-exp-limit, quindi $nD$ converge in distribuzione a $E$. Poiché $n v_J = \frac{n-1}{4n} (nD)^2$, il teorema di Slutsky (@thm:sdist-slutsky) e la funzione continua $y \mapsto y^2$ danno il limite $\frac{E^2}{4}$. L'ultima affermazione segue dalla @prop:sdist-quantile-asymptotic con $p = \frac12$ e densità 1.
:::

Quindi $\frac{n v_J}{1/4}$ tende alla variabile aleatoria $E^2$, di media 2 e varianza 20, invece che a 1. Efron presenta questo limite e lo confronta con il bootstrap, che stima correttamente la varianza della mediana [@efron1979, Sezione 3]. La mediana salta tra statistiche d'ordine vicine, e le $n$ piccole variazioni del jackknife non vedono la grandezza del salto.

::: pitfall pit:boot-jackknife-unsmooth (Il jackknife richiede una statistica regolare)
Usa l'errore standard jackknife solo per statistiche che variano in modo regolare al variare dei dati: medie, rapporti tra medie, correlazioni, funzioni regolari dei momenti. Per mediane, quantili e massimi, usa il bootstrap. Efron e Hastie considerano il bootstrap più affidabile del jackknife per statistiche non regolari [@efron2016, Sezione 10.2].
:::

::: check chk:boot-jackknife
1. Per i dati 1, 2, 6, calcola le medie leave-one-out e $v_J$. Confronta con $\frac{s^2}{3}$.
2. Calcola la stima jackknife della distorsione della varianza per sostituzione per i dati 1, 2, 6.
3. Per $n = 2m$ e dati con $X_{(m)} < X_{(m+1)}$, quanti valori distinti assumono le mediane leave-one-out?
:::
