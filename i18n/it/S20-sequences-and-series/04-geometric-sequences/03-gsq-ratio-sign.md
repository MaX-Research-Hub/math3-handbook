---
title: "Che cosa ci dice la ragione"
source: content/S20-sequences-and-series/04-geometric-sequences/03-gsq-ratio-sign.md
source_hash: "433c8340"
translator: agent
reviewed_by: ""
---

Una progressione aritmetica cresce, decresce o resta costante. Una progressione geometrica ha comportamenti più vari, poiché la sua ragione può essere positiva o negativa, e in valore assoluto maggiore o minore di 1. La @fig:gsq-six-cases mostra i sei casi, tutti con primo termine 1.

::: figure fig:gsq-six-cases {fig=s20-gsq-six-cases width=0.9}
I primi termini di $a_n = r^{n-1}$ per sei ragioni. (a) $r = 1.5$: cresce, sempre più in fretta. (b) $r = 1$: costante. (c) $r = 0.6$: decresce verso 0. (d) $r = -0.6$: i segni cambiano, le grandezze si riducono. (e) $r = -1$: i termini sono 1 e $-1$ alternati. (f) $r = -1.5$: i segni cambiano, le grandezze crescono.
:::

## Cresce o decresce

::: proposition prop:gsq-monotone (Cresce o decresce)
Sia $a_n$ una progressione geometrica con $a_1 > 0$ e ragione $r$.

1. Se $r > 1$, la progressione è crescente.
2. Se $0 < r < 1$, la progressione è decrescente.
3. Se $r = 1$, la progressione è costante.
4. Se $r < 0$, i termini sono alternativamente positivi e negativi, quindi la progressione non è né crescente né decrescente.

Per $a_1 < 0$ vale lo stesso con «crescente» e «decrescente» scambiati.
:::

::: proof
Per il @thm:gsq-nth, $a_{n+1} - a_n = a_1 r^{n} - a_1 r^{n-1} = a_1 r^{n-1}(r - 1)$. Se $r > 0$, allora $r^{n-1} > 0$, quindi la differenza ha il segno di $a_1(r - 1)$ per ogni $n$. Per $a_1 > 0$ è positiva quando $r > 1$, negativa quando $r < 1$ e 0 quando $r = 1$. Se $r < 0$, allora $r^{n-1}$ è positivo per $n$ dispari e negativo per $n$ pari, quindi i termini $a_1 r^{n-1}$ cambiano segno a ogni passo e crescono e decrescono alternativamente. Per $a_1 < 0$ ogni segno di $a_1(r - 1)$ si inverte.
:::

## Quanto grandi, quanto piccoli

Il valore assoluto di un termine è $|a_n| = |a_1| \cdot |r|^{n-1}$, quindi $|r|$ stabilisce se le grandezze dei termini crescono o diminuiscono. S18 ha usato la disuguaglianza di Bernoulli per dimostrare che ogni decadimento scende sotto qualsiasi livello (@prop:dbl-decay-small). Lo stesso strumento dà il quadro completo.

::: theorem thm:gsq-size (Termini grandi e termini piccoli)
Sia $a_n$ una progressione geometrica con ragione $r$.

1. Se $|r| > 1$, allora per ogni numero $L$ esiste un $N$ tale che $|a_n| > L$ per ogni $n \ge N$.
2. Se $|r| < 1$, allora per ogni numero $\varepsilon > 0$ esiste un $N$ tale che $|a_n| < \varepsilon$ per ogni $n \ge N$.
:::

::: proof
1. Scriviamo $|r| = 1 + h$ con $h > 0$. Per la @prop:dbl-bernoulli, $|r|^{n-1} \ge 1 + (n - 1)h > (n - 1)h$. Quindi $|a_n| > |a_1|(n - 1)h$. Scegliamo un numero intero $N$ con $N - 1 > \frac{L}{|a_1| h}$. Per ogni $n \ge N$ si ha $|a_n| > |a_1|(N - 1)h > L$.

2. Scriviamo $\frac{1}{|r|} = 1 + h$ con $h > 0$. Per la @prop:dbl-bernoulli, $\frac{1}{|r|^{n-1}} \ge 1 + (n - 1)h > (n - 1)h$, quindi $|a_n| < \frac{|a_1|}{(n - 1)h}$ per $n \ge 2$. Scegliamo un numero intero $N \ge 2$ con $N - 1 > \frac{|a_1|}{h \varepsilon}$. Per ogni $n \ge N$ si ha $|a_n| < \frac{|a_1|}{(N - 1)h} < \varepsilon$.
:::

La seconda parte dice che i termini si avvicinano a 0 quanto si vuole e poi restano così vicini per sempre, anche se nessun termine è 0. La @fig:gsq-hops lo mostra per $r = -\frac12$.

::: figure fig:gsq-hops {fig=s20-gsq-hops width=1}
La successione $16, -8, 4, -2, 1, -\frac12, \frac14, \dots$ con $r = -\frac12$ su una retta dei numeri. Ogni arco porta sul lato opposto rispetto a 0, e i termini si avvicinano a 0 dai due lati.
:::

## Di nuovo la palla che rimbalza

La palla dell'inizio del capitolo si ferma mai? Nel modello le altezze $2 \cdot 0.75^k$ non sono mai 0, quindi rimbalza per sempre, anche se per il @thm:gsq-size i rimbalzi diventano presto più piccoli di un granello di sabbia. Una palla vera si ferma perché il modello non vale per i rimbalzi minuscoli. Allora la palla percorre una distanza infinita? No: il Capitolo 11 mostra che la distanza è 14 m.

## I fattori battono i passi

S18 ha dimostrato che la crescita con un fattore fisso batte ogni regola lineare (@prop:dbl-wins). Nel linguaggio delle successioni: se $a_n$ è geometrica con $a_1 > 0$ e $r > 1$, e $b_n$ è una qualsiasi progressione aritmetica, allora $a_n > b_n$ per ogni $n$ a partire da un certo $N$.

::: example ex:gsq-race (Una gara)
Sara risparmia 1000 ogni anno. Tom parte da 1 e raddoppia il risparmio ogni anno. Dopo $n$ anni Sara ha $1000n$ e Tom ha $2^{n-1}$. Chi ha di più dopo 10 anni, e dopo 15 anni?

Dopo 10 anni Sara ha $10\,000$ e Tom $2^9 = 512$. Dopo 15 anni Sara ha $15\,000$ e Tom $2^{14} = 16\,384$. Tom supera Sara nell'anno 15. Verifica: nell'anno 14, Sara ha $14\,000$ e Tom solo $2^{13} = 8192$.
:::

::: check chk:gsq-ratio-sign
1. La successione $a_n = -3 \cdot 2^n$ è crescente o decrescente?
2. Descrivi i termini di $a_n = 5 \cdot (-1.2)^n$ e di $b_n = 5 \cdot (-0.9)^n$.
3. Usa i logaritmi: a partire da quale $n$ si ha $0.95^n < 0.01$?
4. Una progressione geometrica ha $a_1 = 4$ e $a_2 = 3$. $a_{100}$ è maggiore o minore di 0.0001?
:::
