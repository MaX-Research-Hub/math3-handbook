---
title: "Cambi di unità e confronti"
source: content/S22-statistics/05-z-scores/02-zsc-change.md
source_hash: "174ee616"
translator: agent
reviewed_by: ""
---

Una temperatura può essere espressa in gradi Celsius o in gradi Fahrenheit, e una lunghezza in centimetri o in pollici. I valori della lista cambiano con l'unità. Dimostriamo qui che i punteggi z non cambiano, o al massimo cambiano segno. Poi usiamo i punteggi z per confrontare valori provenienti da due liste diverse.

## Un cambio lineare di unità

Un passo da gradi Celsius $c$ a gradi Fahrenheit $f$ è $f = 1.8c + 32$. Un passo da metri a centimetri è $y = 100x$. Entrambi sono lineari: $y = ax + b$ con numeri $a \ne 0$ e $b$.

::: proposition prop:zsc-change (Punteggi z dopo un cambio di unità)
Sia $x_1, \dots, x_n$ una lista con media $\bar{x}$ e deviazione standard $\sigma_x > 0$. Siano $a \ne 0$ e $b$ numeri, e sia $y_i = a x_i + b$. Allora:

1. la media dei $y_i$ è $\bar{y} = a\bar{x} + b$, e la loro deviazione standard è $\sigma_y = |a| \, \sigma_x$;
2. se $a > 0$, ogni $y_i$ ha lo stesso punteggio z di $x_i$; se $a < 0$, il punteggio z di $y_i$ è l'opposto del punteggio z di $x_i$.
:::

::: proof
1. Per la @prop:sig-add, la @prop:sig-factor e la @prop:sig-constant, $\sum (a x_i + b) = a \sum x_i + nb$. Dividiamo per $n$: $\bar{y} = a\bar{x} + b$. Quindi ogni scarto è $y_i - \bar{y} = a x_i + b - a\bar{x} - b = a(x_i - \bar{x})$. Il suo quadrato è $a^2 (x_i - \bar{x})^2$. Per la @prop:sig-factor, la media di questi quadrati è $a^2 \sigma_x^2$. La deviazione standard è $\sqrt{a^2 \sigma_x^2} = |a| \, \sigma_x$.

2. Per il punto 1, $\sigma_y > 0$ e
$$ \frac{y_i - \bar{y}}{\sigma_y} = \frac{a(x_i - \bar{x})}{|a| \, \sigma_x} = \frac{a}{|a|} \cdot \frac{x_i - \bar{x}}{\sigma_x} . $$
Il fattore $\frac{a}{|a|}$ vale 1 quando $a > 0$ e $-1$ quando $a < 0$.
:::

::: example ex:zsc-temps (Una settimana in due unità)
Le temperature più alte di una settimana inventata sono 28, 29, 30, 31, 32, 33 e 34 gradi Celsius. La media è 31. La somma dei quadrati degli scarti è $9 + 4 + 1 + 0 + 1 + 4 + 9 = 28$, quindi $\sigma = \sqrt{28 / 7} = 2$. Il giorno più caldo, 34 gradi, ha punteggio z $\frac{34 - 31}{2} = 1.5$.

In gradi Fahrenheit la lista è $f = 1.8c + 32$: 82.4, 84.2, 86, 87.8, 89.6, 91.4, 93.2. Per la @prop:zsc-change, la media è $1.8 \cdot 31 + 32 = 87.8$ e la deviazione standard è $1.8 \cdot 2 = 3.6$. Il giorno più caldo ha punteggio z $\frac{93.2 - 87.8}{3.6} = 1.5$ anche questa volta.
:::

Un punteggio z indica una posizione nella lista, e un cambio di unità non sposta un valore all'interno della sua lista. Un cambio con $a < 0$ capovolge la lista: il valore massimo diventa il minimo. Un esempio è il passo da «minuti necessari» a «minuti risparmiati». Quindi i punteggi z cambiano segno.

## Confrontare valori provenienti da due liste

Due valori provenienti da due liste possono avere unità diverse o dispersioni diverse. I loro punteggi z sono sulla stessa scala, quindi possiamo confrontarli.

::: example ex:zsc-lan (I due esami di Lan)
Nella @fig:zsc-opening, l'esame di matematica ha media 60 e deviazione standard 10, e l'esame di inglese ha media 72 e deviazione standard 4. Lan ha preso 70 in matematica e 80 in inglese.

I punteggi z sono $\frac{70 - 60}{10} = 1$ in matematica e $\frac{80 - 72}{4} = 2$ in inglese. Rispetto alla classe, Lan ha ottenuto un risultato migliore in inglese. Il vantaggio assoluto sulla media era minore, 8 punti contro 10, ma i voti in inglese erano molto più vicini tra loro.
:::

Alcuni esami riportano ogni risultato su una nuova scala con media e deviazione standard fissate. Una scelta comune è media 50 e deviazione standard 10, con il punteggio riportato $50 + 10z$. Per la @prop:zsc-change, la nuova lista ha media 50 e deviazione standard 10, e ogni punteggio z resta invariato. Su questa scala Lan ha $50 + 10 \cdot 1 = 60$ in matematica e $50 + 10 \cdot 2 = 70$ in inglese. I punteggi su una scala così si confrontano direttamente, perché sono punteggi z in una nuova unità.

::: pitfall pit:zsc-direction (Quale direzione è migliore?)
In una gara, un tempo breve è un bene. Un corridore con punteggio z $-2$ nei 100 metri è veloce, e un saltatore con punteggio z $2$ nel salto in lungo salta lontano. Prima di confrontare, orienta le liste in modo che «migliore» voglia dire la stessa direzione, oppure confronta i valori assoluti dei punteggi z con attenzione.
:::

::: pitfall pit:zsc-shape (Punteggi z uguali, rarità diverse)
Il punteggio z 2 è raro in alcune liste e comune in altre. Nei tempi di attesa inventati dell'@ex:nor-waits, la media è 10 minuti e la deviazione standard è 8.15 minuti. I valori 26 e 33 hanno punteggi z 1.96 e 2.82. Quindi 2 dei 20 valori, il 10%, hanno un punteggio z pari o superiore a 1.96. In una lista normale solo il 2.5% si trova sopra $z = 1.96$. Due punteggi z si confrontano in modo affidabile solo quando le due liste hanno forme simili.
:::

::: check chk:zsc-change
Una lista di lunghezze ha media 2.5 m e deviazione standard 0.4 m. (a) Trova la media e la deviazione standard in centimetri. (b) Una lunghezza ha punteggio z 1.2 in metri. Qual è il suo punteggio z in centimetri?
:::
