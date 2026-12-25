---
title: "La deviazione standard del campione"
source: content/S22-statistics/03-standard-deviation/05-sdv-sample.md
source_hash: "2f7f1bc3"
translator: agent
reviewed_by: ""
---

Spesso la lista è un campione e noi vogliamo la deviazione standard della popolazione da cui proviene. La deviazione standard della lista è la stima naturale. Ma tende a essere troppo piccola, e una piccola modifica alla formula corregge questo difetto.

## Due tasti della calcolatrice

::: definition def:sdv-sample (Deviazione standard del campione)
La **deviazione standard del campione** di un campione $x_1, \ldots, x_n$ con $n \geq 2$ è
$$ s = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})^2} . $$
:::

L'unica differenza rispetto a $\sigma$ è il divisore $n - 1$ al posto di $n$. Molte calcolatrici hanno un tasto per ciascuna. Il tasto per $\sigma$ è spesso indicato con $\sigma_x$ o $\sigma_n$, e quello per $s$ con $s_x$ o $\sigma_{n-1}$. Per la lista 1, 2, 3 la somma dei quadrati degli scarti è 2. Quindi $\sigma = \sqrt{2/3} \approx 0.816$ e $s = \sqrt{2/2} = 1$. Prova la tua calcolatrice con questa lista per scoprire quale tasto è quale.

::: proposition prop:sdv-s-sigma (Le due deviazioni standard)
Per una lista di $n \geq 2$ valori, $s = \sigma \sqrt{\frac{n}{n - 1}}$. Quindi $s > \sigma$ a meno che $\sigma = 0$.
:::

::: proof
Tutte e due sono radici della stessa somma $\sum (x_i - \bar{x})^2$, divisa per $n - 1$ e per $n$. Quindi $s^2 = \frac{n}{n - 1} \sigma^2$. Prendiamo le radici quadrate. Se $\sigma > 0$, allora $\sqrt{n/(n - 1)} > 1$ dà $s > \sigma$.
:::

Per liste grandi i due numeri sono vicini. Per i 299 tempi di attesa, $\sqrt{299/298} \approx 1.0017$, quindi $s \approx 13.89$ minuti e $\sigma \approx 13.87$ minuti. Per campioni piccoli la differenza conta: per $n = 4$ il fattore è $\sqrt{4/3} \approx 1.155$.

## Perché il divisore n - 1

Supponiamo che una popolazione abbia media $\mu$ e deviazione standard $\sigma$, e che un campione di $n$ valori abbia media $\bar{x}$. Se conoscessimo $\mu$, misureremmo gli scarti rispetto a $\mu$. Ma dobbiamo usare $\bar{x}$, e la @prop:sdv-min con $c = \mu$ dà
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2 = \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 + (\bar{x} - \mu)^2 . $$ {#eq:sdv-split}
Quindi gli scarti rispetto a $\bar{x}$ sono più piccoli di quelli rispetto a $\mu$, a meno che $\bar{x} = \mu$. La media del campione sta proprio al centro del campione, più vicina ai valori della media della popolazione. Dividere per $n - 1$ rende la stima più grande e corregge questo effetto.

Una popolazione piccola mostra l'effetto in modo esatto. Prendi la popolazione 1, 2, 3, con $\mu = 2$ e $\sigma^2 = \frac23$. Estraiamo un campione di 2 valori con reinserimento. I 9 campioni ordinati (1, 1), (1, 2), ..., (3, 3) sono equiprobabili. La @fig:sdv-samples mostra, per ogni campione, la varianza $v$ con divisore 2 e il valore $s^2$ con divisore 1.

::: figure fig:sdv-samples {fig=s22-sdv-samples width=1}
I 9 campioni di dimensione 2 dalla popolazione 1, 2, 3. La media dei 9 valori di $v$ è $\frac13$, troppo piccola. La media dei 9 valori di $s^2$ è $\frac23$, la varianza della popolazione.
:::

::: example ex:sdv-nine (I nove campioni)
I campioni (1, 1), (2, 2) e (3, 3) danno $v = 0$. I quattro campioni (1, 2), (2, 1), (2, 3) e (3, 2) danno $v = \frac14$, e (1, 3) e (3, 1) danno $v = 1$. La media di $v$ è $\frac{0 + 4 \cdot \frac14 + 2 \cdot 1}{9} = \frac13$. Ogni $s^2$ è $2v$, quindi la media di $s^2$ è $\frac23 = \sigma^2$.
:::

Lo stesso vale per ogni popolazione e ogni $n$ quando i valori vengono estratti a caso con reinserimento: a lungo andare la media di $s^2$ è $\sigma^2$. La dimostrazione usa il valore atteso di S21, e il Capitolo 8 torna sulla dispersione dei campioni.

::: pitfall pit:sdv-which (Quale deviazione standard riportare)
Usa $\sigma$ per una lista che è l'intero gruppo che ti interessa, come i voti di una classe. Usa $s$ per stimare la deviazione standard di una popolazione a partire da un campione. Con $n = 1$ non esiste $s$: un solo valore non dice nulla sulla dispersione.
:::

::: check chk:sdv-sample
1. Per il campione 4, 8, trova $\sigma$ e $s$.
2. Per il campione 12, 15, 18, 15, trova $\sigma$ e $s$.
3. Un campione di 100 valori ha $\sigma = 5$. Trova $s$ con due cifre decimali.
:::
