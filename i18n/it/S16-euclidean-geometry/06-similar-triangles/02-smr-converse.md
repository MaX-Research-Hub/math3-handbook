---
title: L'inverso e la divisione di un segmento
source: content/S16-euclidean-geometry/06-similar-triangles/02-smr-converse.md
source_hash: "d52bb0cf"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo promesso di enunciare l'inverso di ogni teorema principale e di dire se è vero. L'inverso del teorema di Talete dice che rapporti uguali su due lati determinano una parallela. È vero, e la sua dimostrazione usa un altro fatto sui rapporti su un segmento.

## Un punto per ogni rapporto

::: lemma lem:smr-one-point (Un punto per ogni rapporto)
Sia $r$ un numero con $0 < r < 1$. Su un segmento $AC$ esiste esattamente un punto $E$ tale che $AE / AC = r$.
:::

::: proof
La condizione dice $AE = r \cdot AC$, una lunghezza compresa tra 0 e $AC$. Per l'assioma del righello (@def:prf-axiom-ruler), sulla semiretta $AC$ esiste esattamente un punto a ogni distanza da $A$, e il punto alla distanza $r \cdot AC$ è compreso tra $A$ e $C$ perché $r \cdot AC < AC$.
:::

## L'inverso

::: theorem thm:smr-intercept-converse (Inverso del teorema di Talete)
Sia $ABC$ un triangolo, sia $D$ un punto del lato $AB$ ed $E$ un punto del lato $AC$, diversi dai vertici. Se
$$ \frac{AD}{AB} = \frac{AE}{AC} , $$
allora $DE$ è parallela a $BC$.
:::

::: proof
Sia $r = AD / AB$, quindi $0 < r < 1$. Per $D$ passa una retta parallela a $BC$ (@cor:pll-parallel-exists). Questa retta non passa per $B$ né per $C$, perché è parallela a $BC$, e non passa per $A$, perché l'unica retta per $A$ e $D$ è la retta $AB$, che incontra $BC$. Incontra il lato $AB$ in $D$, quindi per il teorema di Pasch (@exr:prf-pasch) incontra il lato $AC$ oppure il lato $BC$. Non può incontrare $BC$, perché è parallela a $BC$, quindi incontra il lato $AC$ in un punto $E'$. Ora $DE'$ è parallela a $BC$, e il @thm:smr-intercept dà $AE' / AC = AD / AB = r$. Per ipotesi anche $AE / AC = r$. Per il @lem:smr-one-point esiste un solo punto così su $AC$, quindi $E' = E$, e $DE = DE'$ è parallela a $BC$.
:::

Questo schema di dimostrazione torna nella Sezione 4. Non dimostriamo direttamente che le rette sono parallele. Tracciamo la parallela che sappiamo esistere, mostriamo che arriva in un punto con la stessa proprietà di $E$, e poi mostriamo che un solo punto ha quella proprietà.

L'inverso vale anche nella forma $AD / DB = AE / EC$, perché le due forme si ricavano una dall'altra con l'algebra alla fine della dimostrazione del @thm:smr-intercept.

::: example ex:smr-converse-test
In un triangolo $ABC$, $AB = 12$, $AC = 9$, $AD = 8$ su $AB$ e $AE = 6$ su $AC$. Allora $AD / AB = 8/12 = 2/3$ e $AE / AC = 6/9 = 2/3$, quindi $DE$ è parallela a $BC$ per il @thm:smr-intercept-converse. Se invece $AE = 5$, allora $5/9 \ne 2/3$ e $DE$ non è parallela a $BC$: se se se se se se se lo fosse, il @thm:smr-intercept darebbe $AE / AC = 2/3$.
:::

::: pitfall pit:smr-converse-sides (Un rapporto con il terzo lato non basta)
Supponi che $AD / AB = DE / BC$. $DE$ è parallela a $BC$? Non sempre. Nella @fig:smr-converse-fail la circonferenza di centro $D$ passante per $E$ incontra $AC$ in un secondo punto $E'$, e $DE' = DE$. Quindi anche $AD / AB = DE' / BC$, ma $DE'$ non è parallela a $BC$. L'inverso richiede i rapporti sui due lati che la retta interseca, non il rapporto della retta stessa.
:::

::: figure fig:smr-converse-fail {fig=s16-smr-converse-fail width=0.53}
Il segmento $DE$ è parallelo a $BC$, e $DE' = DE$. Entrambi danno $AD / AB = DE / BC$, e solo uno dei due è parallelo a $BC$.
:::

## Dividere un segmento in un dato rapporto

Il teorema di Talete fornisce una costruzione con riga e compasso che non richiede le tacche sul righello. Dividiamo un segmento $AB$ in un punto $X$ tale che $AX : XB = 2 : 3$ (@fig:smr-divide).

1. Traccia da $A$ una semiretta qualsiasi che non stia sulla retta $AB$.
2. Con il compasso, segna sulla semiretta 5 passi uguali a partire da $A$: i punti $P_1, P_2, \dots, P_5$.
3. Traccia il segmento $P_5 B$.
4. Traccia la retta per $P_2$ parallela a $P_5 B$. Incontra $AB$ in $X$.

::: figure fig:smr-divide {fig=s16-smr-divide width=0.64}
Cinque passi uguali su una semiretta da $A$ e le parallele a $P_5 B$ dividono $AB$ in cinque parti uguali. Il punto $X$ divide $AB$ nel rapporto $2 : 3$.
:::

Perché $X$ è il punto giusto? Nel triangolo $A P_5 B$ la retta $P_2 X$ è parallela al lato $P_5 B$, quindi per il @thm:smr-intercept, $AX / XB = A P_2 / P_2 P_5 = 2 / 3$. La parallela per un punto si può tracciare con riga e compasso copiando un angolo, come in S12, Capitolo 3; il Capitolo 11 dice di più su queste costruzioni.

Gli stessi passi con $m + n$ passi uguali dividono un segmento in qualsiasi rapporto $m : n$ di numeri interi. Traccia tutte le parallele, e il segmento $AB$ si divide in $m + n$ parti uguali.

::: example ex:smr-divide-numbers
Una tavola lunga 1.2 m deve essere tagliata nel rapporto $3 : 5$. I pezzi sono $\tfrac{3}{8} \cdot 1.2 = 0.45$ m e $\tfrac{5}{8} \cdot 1.2 = 0.75$ m. Con la costruzione qui sopra segni 8 passi uguali e tracci la parallela per il terzo passo, senza fare alcun calcolo. Questo è importante quando la lunghezza non è un numero tondo sul tuo righello.
:::

::: check chk:smr-converse
1. In un triangolo $ABC$, $AB = 10$, $AD = 4$, $AC = 15$ e $AE = 6$. $DE$ è parallela a $BC$?
2. Nello stesso triangolo, quale lunghezza di $AE$ rende $DE$ parallela a $BC$ quando $AD = 3$?
3. Per dividere un segmento nel rapporto $4 : 3$, quanti passi uguali segni e per quale passo tracci la parallela?
4. Quale passo della dimostrazione del @thm:smr-intercept-converse usa il @lem:smr-one-point?
:::
