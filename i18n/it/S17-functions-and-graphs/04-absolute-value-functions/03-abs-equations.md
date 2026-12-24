---
title: "Equazioni e disequazioni con valori assoluti"
source: content/S17-functions-and-graphs/04-absolute-value-functions/03-abs-equations.md
source_hash: "d6a3c0a3"
translator: agent
reviewed_by: ""
---

Un'equazione con valori assoluti nasconde più equazioni senza barre. In questa sezione le troviamo in due modi: con l'idea di distanza e con i casi. Ognuno dei due è utile, e i casi richiedono una verifica finale.

## Un valore assoluto e un numero

Le equazioni e le disequazioni più semplici confrontano $|u|$ con un numero $c$. Qui $u$ rappresenta una qualsiasi espressione, per esempio $2x - 5$.

::: proposition prop:abs-basic (Un valore assoluto)
Sia $u$ un numero reale e sia $c > 0$.

1. $|u| = c$ esattamente quando $u = c$ oppure $u = -c$.
2. $|u| < c$ esattamente quando $-c < u < c$.
3. $|u| > c$ esattamente quando $u < -c$ oppure $u > c$.

Inoltre $|u| = 0$ esattamente quando $u = 0$, e $|u| = c$ non ha soluzioni quando $c < 0$.
:::

::: proof
Usiamo la @prop:abs-cases. Se $u \ge 0$, allora $|u| = u$. Gli enunciati diventano $u = c$, $u < c$ e $u > c$, e questi coincidono con gli enunciati a destra per $u \ge 0$, poiché $-c < 0 \le u$. Se $u < 0$, allora $|u| = -u$. Gli enunciati diventano $-u = c$, $-u < c$ e $-u > c$, cioè $u = -c$, $u > -c$ e $u < -c$ per la @prop:ine-moves. Questi coincidono con gli enunciati a destra per $u < 0$, poiché $u < 0 < c$. Le ultime due affermazioni seguono da $|u| \ge 0$ e dalla @prop:opp-abs-rules.
:::

L'idea è quella di distanza da 0. I numeri con $|u| < 2$ sono i numeri distanti meno di 2 unità da 0, l'intervallo $(-2, 2)$. I numeri con $|u| > 2$ si trovano all'esterno dell'intervallo chiuso $[-2, 2]$. Con $\le$ e $\ge$ al posto di $<$ e $>$, gli estremi appartengono agli insiemi.

::: example ex:abs-solve-eq (Un'equazione)
Risolvi $|2x - 5| = 3$.

Per la @prop:abs-basic, $2x - 5 = 3$ oppure $2x - 5 = -3$. Quindi $x = 4$ oppure $x = 1$. Verifica: $|8 - 5| = 3$ e $|2 - 5| = 3$.

Con una distanza: $|2x - 5| = 2\left|x - \frac52\right|$ per la @prop:abs-product. L'equazione dice che $x$ dista $\frac32$ unità da $\frac52$. Questo dà gli stessi due numeri.
:::

::: example ex:abs-solve-ineq (Due disequazioni)
(a) Risolvi $|x - 1| < 2$. I numeri $x$ distanti meno di 2 unità da 1 formano l'intervallo aperto $(-1, 3)$. Con la @prop:abs-basic: $-2 < x - 1 < 2$, quindi $-1 < x < 3$.

(b) Risolvi $|3 - 2x| \ge 5$. Per la @prop:abs-basic con $\ge$, $3 - 2x \le -5$ oppure $3 - 2x \ge 5$. La prima dà $-2x \le -8$, quindi $x \ge 4$. La seconda dà $-2x \ge 2$, quindi $x \le -1$. L'insieme delle soluzioni è formato da tutti gli $x$ con $x \le -1$ oppure $x \ge 4$. Prova: per $x = 0$ si ha $|3| = 3 < 5$, quindi 0 non è una soluzione, come indica la risposta.
:::

## Due valori assoluti

::: proposition prop:abs-equal (Due valori assoluti uguali)
Per tutti i numeri reali $u$ e $v$, $|u| = |v|$ esattamente quando $u = v$ oppure $u = -v$.
:::

::: proof
Entrambi i membri sono positivi o nulli. Come nell'ultimo passo della dimostrazione del @thm:abs-triangle, $|u| = |v|$ vale esattamente quando $|u|^2 = |v|^2$, cioè quando $u^2 = v^2$. Questo significa che $(u - v)(u + v) = 0$, quindi $u = v$ oppure $u = -v$.
:::

::: example ex:abs-midpoint (Il punto a metà)
Risolvi $|x - 1| = |x + 3|$.

Per la @prop:abs-equal, $x - 1 = x + 3$ oppure $x - 1 = -(x + 3)$. La prima dà $-1 = 3$, il che è falso per ogni $x$. La seconda dà $2x = -2$, quindi $x = -1$. Con le distanze: $x$ dista da 1 quanto da $-3$, quindi $x$ è il punto medio $\frac{1 + (-3)}{2} = -1$.
:::

## Casi e verifica

Quando l'altro membro non è un numero, spezziamo la retta in casi. In ogni caso eliminiamo le barre con la @prop:abs-cases. Una soluzione di un caso vale solo se appartiene all'intervallo di quel caso.

::: example ex:abs-cases-eq (Una V e una retta)
Risolvi $|x - 2| = 2x - 1$.

Caso $x \ge 2$: l'equazione è $x - 2 = 2x - 1$, quindi $x = -1$. Ma $-1$ non appartiene all'intervallo $x \ge 2$ di questo caso. Lo scartiamo.

Caso $x < 2$: l'equazione è $2 - x = 2x - 1$, quindi $x = 1$. Questo appartiene all'intervallo $x < 2$.

Quindi l'unica soluzione è $x = 1$. Verifica: $|1 - 2| = 1$ e $2 \cdot 1 - 1 = 1$. La @fig:abs-meet mostra perché c'è una sola soluzione: la retta $y = 2x - 1$ interseca la V di $y = |x - 2|$ una volta. Il numero scartato $-1$ è il punto in cui la retta interseca il prolungamento tratteggiato della metà destra della V.
:::

::: figure fig:abs-meet {fig=s17-abs-meet width=0.65}
La V di $y = |x - 2|$ (tratto pieno), la retta $y = 2x - 1$ (tratteggiata) e il loro punto comune $(1, 1)$. La retta tratteggiata $y = x - 2$ interseca la retta tratteggiata in $(-1, -3)$, un punto che non appartiene alla V.
:::

## Somme di valori assoluti

Con due valori assoluti la retta si divide in tre parti, nei due punti in cui si annullano le espressioni dentro le barre. Li chiamiamo punti di rottura.

::: example ex:abs-sum-eq (Una somma di due distanze)
Risolvi $|x - 1| + |x + 2| = 5$.

I punti di rottura sono 1 e $-2$. Eliminiamo le barre su ogni parte con la @prop:abs-cases.

Per $x \ge 1$: $(x - 1) + (x + 2) = 2x + 1$. L'equazione $2x + 1 = 5$ dà $x = 2$, che appartiene all'intervallo.

Per $-2 \le x < 1$: $(1 - x) + (x + 2) = 3$. L'equazione $3 = 5$ non ha soluzioni.

Per $x < -2$: $(1 - x) + (-x - 2) = -2x - 1$. L'equazione $-2x - 1 = 5$ dà $x = -3$, che appartiene all'intervallo.

Quindi $x = 2$ oppure $x = -3$. Le distanze confermano il risultato. Il membro di sinistra è la somma delle distanze da $x$ a 1 e a $-2$. Per $x$ compreso tra $-2$ e 1 questa somma è la lunghezza 3 del segmento. Fuori dal segmento la somma cresce di 2 ogni volta che ci si allontana di 1. La @fig:abs-sum mostra il grafico con la sua base piatta.
:::

::: figure fig:abs-sum {fig=s17-abs-sum width=0.65}
Il grafico di $y = |x - 1| + |x + 2|$: la pendenza è $-2$ per $x < -2$, 0 su $[-2, 1]$ e 2 per $x > 1$. La retta $y = 5$ lo interseca in $x = -3$ e $x = 2$.
:::

::: pitfall pit:abs-forget-check (Tenere la soluzione del caso sbagliato)
Nell'@ex:abs-cases-eq il caso $x \ge 2$ dà $x = -1$. L'algebra del caso è corretta, ma $-1$ non soddisfa la condizione del caso, e $|-1 - 2| = 3 \ne -3$. Ogni caso è una coppia: un'equazione e un intervallo. Tieni una soluzione solo se soddisfa entrambe.
:::

::: check chk:abs-equations
1. Risolvi $|3x + 1| = 8$ e $|3x + 1| = -8$.
2. Risolvi $|2x - 3| \le 7$ e $|x + 4| > 1$. Scrivi le risposte come intervalli.
3. Risolvi $|2x - 1| = |x + 5|$.
4. Risolvi $|x + 1| = 3x - 5$ con i casi, e verifica la tua risposta.
:::
