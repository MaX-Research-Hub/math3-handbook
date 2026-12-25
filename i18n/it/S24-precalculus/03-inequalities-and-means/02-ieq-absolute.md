---
title: "Disequazioni con il valore assoluto"
source: content/S24-precalculus/03-inequalities-and-means/02-ieq-absolute.md
source_hash: "319d1784"
translator: agent
reviewed_by: ""
---

Il valore assoluto $|u|$ è la distanza da $u$ a 0 sulla retta dei numeri, e $|x - a|$ è la distanza tra $x$ e $a$. Quindi una disequazione come $|x - 5| < 3$ parla di distanze: $x$ dista meno di 3 da 5. Leggendola così, la risposta è immediata: $2 < x < 8$.

## Dentro e fuori

::: definition def:ieq-abs-inequality (Disequazione con il valore assoluto)
Una **disequazione con il valore assoluto** è una disequazione in cui l'incognita compare dentro un valore assoluto, come $|2x - 3| \le 5$ oppure $|x - 1| < |x + 3|$.
:::

Le più semplici confrontano un valore assoluto con un numero. Le soluzioni si ricavano dai due casi della definizione.

::: proposition prop:ieq-abs-interval (Un valore assoluto)
Sia $r > 0$ e sia $u$ un numero reale. Allora

1. $|u| < r$ esattamente quando $-r < u < r$;
2. $|u| > r$ esattamente quando $u < -r$ oppure $u > r$.

Lo stesso vale con $\le$ e $\ge$ al posto di $<$ e $>$.
:::

::: proof
Se $u \ge 0$, allora $|u| = u$ e $|u| < r$ significa $u < r$. Poiché $u \ge 0 > -r$, questo equivale a $-r < u < r$ per tali $u$. Se $u < 0$, allora $|u| = -u$ e $|u| < r$ significa $-u < r$, cioè $u > -r$. Poiché $u < 0 < r$, si ottiene di nuovo $-r < u < r$. Quindi in entrambi i casi $|u| < r$ esattamente quando $-r < u < r$. Il secondo enunciato è la negazione del primo con $\le$: $|u| > r$ non vale esattamente quando $|u| \le r$, cioè quando $-r \le u \le r$.
:::

Con $u = x - a$, la prima parte dice che $|x - a| < r$ è l'intervallo aperto da $a - r$ a $a + r$. Il numero $a$ è il suo centro e $r$ è il suo raggio. Ogni intervallo limitato si può scrivere in questo modo: il centro è il punto medio e il raggio è la metà della lunghezza.

::: example ex:ieq-milestone (Un problema di riferimento)
Risolvi $|2x - 3| \le 5$. Per la @prop:ieq-abs-interval con $u = 2x - 3$,
$$ -5 \le 2x - 3 \le 5. $$
Aggiungi 3 a tutti e tre i membri: $-2 \le 2x \le 8$, e dividi per 2: $-1 \le x \le 4$. Per verificare gli estremi, $|2 \cdot (-1) - 3| = |-5| = 5$ e $|2 \cdot 4 - 3| = 5$.

La risposta segue anche dalle distanze. Dividi per 2: $|2x - 3| = 2 \left|x - \frac{3}{2}\right|$, quindi la disequazione dice $\left|x - \frac{3}{2}\right| \le \frac{5}{2}$. I numeri entro $\frac{5}{2}$ da $\frac{3}{2}$ vanno da $-1$ a 4.
:::

La @fig:ieq-abs-band mostra la stessa soluzione su un grafico. Il grafico di $y = |2x - 3|$ è una V con il vertice in $\left(\frac{3}{2}, 0\right)$ e resta nella fascia sotto la retta $y = 5$ esattamente tra $x = -1$ e $x = 4$.

::: figure fig:ieq-abs-band {fig=s24-ieq-abs-band width=0.85}
Il grafico di $y = |2x - 3|$ e la retta $y = 5$. Il grafico sta sulla retta o più in basso esattamente per $-1 \le x \le 4$, l'intervallo chiuso evidenziato sull'asse $x$.
:::

::: example ex:ieq-tolerance (Una tolleranza)
Una fabbrica produce bulloni che devono essere lunghi 20 mm, e accetta un bullone se la sua lunghezza $L$ si scosta al massimo di 0.05 mm. La regola è $|L - 20| \le 0.05$, cioè $19.95 \le L \le 20.05$. Al contrario, un termostato che mantiene la temperatura $T$ tra 19 e 23 gradi la tiene nell'intervallo di centro 21 e raggio 2, quindi $|T - 21| \le 2$.
:::

La seconda parte della @prop:ieq-abs-interval riguarda l'esterno dell'intervallo. La soluzione di $|x + 1| > 2$ è l'insieme dei numeri che distano più di 2 da $-1$: o $x + 1 < -2$, quindi $x < -3$, oppure $x + 1 > 2$, quindi $x > 1$. La risposta ha due pezzi e non si può scrivere come un'unica catena di disequazioni.

::: pitfall pit:ieq-abs-or (Due pezzi non sono un'unica catena)
La soluzione di $|x + 1| > 2$ è «$x < -3$ oppure $x > 1$». Scriverla come $-3 > x > 1$ è sbagliato: questa catena dice che $x$ è minore di $-3$ e contemporaneamente maggiore di 1, il che è impossibile per un numero. Allo stesso modo, $|x + 1| > 2$ non diventa $-2 > x + 1 > 2$. Usa la parola «oppure», o scrivi l'unione di due intervalli.
:::

## Due valori assoluti

Quando entrambi i membri contengono valori assoluti, le distanze restano utili. La disequazione $|x - 1| < |x + 3|$ dice che $x$ è più vicino a 1 che a $-3$. Il punto medio tra 1 e $-3$ è $-1$, e i numeri più vicini a 1 sono quelli alla sua destra: $x > -1$.

::: example ex:ieq-two-abs (Elevare al quadrato due valori assoluti)
Per dimostrare algebricamente la soluzione di $|x - 1| < |x + 3|$, osserva che nessuno dei due membri è negativo. Per la @prop:ieq-squares, la disequazione vale esattamente quando
$$ (x - 1)^2 < (x + 3)^2, \qquad x^2 - 2x + 1 < x^2 + 6x + 9, \qquad -8 < 8x, $$
cioè quando $x > -1$. Questo è il metodo delle [[equivalent-inequalities|disequazioni equivalenti]] di S17: elevare al quadrato è lecito perché i due membri sono valori assoluti.
:::

Con una somma di due distanze bisogna distinguere i casi. Considera
$$ |x - 1| + |x + 3| \le 6. $$
Il primo membro è la distanza da $x$ a 1 più la distanza da $x$ a $-3$. Se $x$ è compreso tra $-3$ e 1, le due distanze danno la distanza da $-3$ a 1, che è 4. Se $x$ sta fuori da questo intervallo, la somma è maggiore. La @fig:ieq-sum-distances mostra il grafico del primo membro: un tratto piatto a quota 4 tra $-3$ e 1, e due semirette di pendenza $\pm 2$ ai due lati.

::: figure fig:ieq-sum-distances {fig=s24-ieq-sum-distances width=0.85}
Il grafico di $y = |x - 1| + |x + 3|$. Tra $-3$ e 1 il valore è 4. All'esterno cresce, da ciascun lato, di 2 per ogni unità e raggiunge 6 in $x = -4$ e $x = 2$. Quindi $|x - 1| + |x + 3| \le 6$ esattamente per $-4 \le x \le 2$.
:::

::: example ex:ieq-sum-cases (Una somma di due distanze)
Risolvi $|x - 1| + |x + 3| \le 6$. I numeri $-3$ e 1 dividono la retta in tre parti.

1. Per $x < -3$, sia $x - 1$ sia $x + 3$ sono negativi. Il primo membro è $-(x - 1) - (x + 3) = -2x - 2$, e $-2x - 2 \le 6$ dà $x \ge -4$. Quindi $-4 \le x < -3$.
2. Per $-3 \le x \le 1$, il primo membro è $-(x - 1) + (x + 3) = 4 \le 6$. Tutti questi $x$ sono soluzioni.
3. Per $x > 1$, il primo membro è $(x - 1) + (x + 3) = 2x + 2$, e $2x + 2 \le 6$ dà $x \le 2$. Quindi $1 < x \le 2$.

Mettendo insieme i tre casi, la risposta è $-4 \le x \le 2$, come mostra la @fig:ieq-sum-distances. Nel piano, i punti la cui somma delle distanze da due punti fissi è costante formano un'ellisse. Il Capitolo 4 parte da questo fatto.
:::

::: check chk:ieq-absolute
1. Risolvi $|3x + 2| < 7$ e scrivi la risposta come intervallo.
2. Scrivi l'intervallo $-4 \le x \le 10$ nella forma $|x - c| \le r$.
3. Risolvi $|x - 2| \ge 5$.
4. Risolvi $|x - 4| \le |x|$.
:::
