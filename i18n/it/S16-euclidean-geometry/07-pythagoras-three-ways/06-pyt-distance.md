---
title: Distanza e altri utilizzi
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/06-pyt-distance.md
source_hash: "d6ac47bb"
translator: agent
reviewed_by: ""
---

Il teorema di Pitagora trasforma le domande sulle lunghezze in aritmetica. Questa sezione lo usa per la distanza tra due punti con coordinate, per la diagonale di una scatola e per alcune lunghezze pratiche.

## La distanza tra due punti

In S10, Capitolo 11, hai collocato dei punti in un piano con due assi perpendicolari, e a ogni punto $P$ sono state assegnate le coordinate $(x, y)$. Su una retta orizzontale la distanza tra due punti è la differenza delle loro coordinate $x$, presa in valore positivo, e su una retta verticale è la differenza delle loro coordinate $y$. Il Capitolo 12 costruisce gli assi a partire dai nostri assiomi. Qui prendiamo questi fatti dai volumi precedenti. La @fig:pyt-distance mostra come il teorema di Pitagora li trasformi in una formula.

::: corollary cor:pyt-distance (La distanza tra due punti)
La distanza tra i punti $P = (x_1, y_1)$ e $Q = (x_2, y_2)$ è
$$ PQ = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} . $$ {#eq:pyt-distance}
:::

::: figure fig:pyt-distance {fig=s16-pyt-distance width=0.6}
I punti $P$ e $Q$ e il punto $R = (x_2, y_1)$. Il segmento $PR$ è orizzontale, il segmento $RQ$ è verticale e $PQ$ è l'ipotenusa del triangolo rettangolo $PRQ$.
:::

::: proof
Sia $R = (x_2, y_1)$, come nella @fig:pyt-distance. Il punto $R$ sta sulla retta orizzontale per $P$ e sulla retta verticale per $Q$, quindi $PR = |x_2 - x_1|$ e $RQ = |y_2 - y_1|$. Se entrambi sono positivi, il triangolo $PRQ$ ha un angolo retto in $R$, perché le rette orizzontale e verticale sono perpendicolari. Per il teorema di Pitagora,
$$ PQ^2 = PR^2 + RQ^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 , $$
e $PQ$ è la radice quadrata positiva. Se $x_1 = x_2$, i punti stanno su un'unica retta verticale, $PQ = |y_2 - y_1|$, e la formula dà lo stesso numero, perché $\sqrt{t^2} = |t|$. Il caso $y_1 = y_2$ è analogo.
:::

::: example ex:pyt-distance-points (Un triangolo rettangolo su una griglia)
Prendi $K = (1, 1)$, $L = (4, 5)$ e $M = (8, 2)$. Per l'@eq:pyt-distance,
$$ KL = \sqrt{3^2 + 4^2} = 5, \quad LM = \sqrt{4^2 + 3^2} = 5, \quad KM = \sqrt{7^2 + 1^2} = \sqrt{50} . $$
Poiché $5^2 + 5^2 = 50$, il triangolo $KLM$ ha un angolo retto in $L$ (@thm:pyt-converse), ed è isoscele. Quindi i suoi angoli sono $45^\circ$, $45^\circ$ e $90^\circ$. Abbiamo trovato l'angolo retto dalle coordinate, senza goniometro.
:::

Una circonferenza di centro $(x_0, y_0)$ e raggio $r$ è l'insieme dei punti alla distanza $r$ dal centro. Per l'@eq:pyt-distance, sono i punti $(x, y)$ tali che $(x - x_0)^2 + (y - y_0)^2 = r^2$. Il Capitolo 12 usa questa equazione per le dimostrazioni con le coordinate.

## La diagonale di una scatola

Una scatola ha spigoli $a$, $b$ e $c$, con angoli retti a ogni vertice. La sua diagonale spaziale va da un vertice attraverso l'interno della scatola al vertice opposto (@fig:pyt-box).

::: figure fig:pyt-box {fig=s16-pyt-box width=0.5}
Una scatola con spigoli $a$, $b$ e $c$. La diagonale $PR$ della base ha $PR^2 = a^2 + b^2$, e la diagonale spaziale $PS$ ha $PS^2 = PR^2 + c^2$.
:::

::: proposition prop:pyt-box (La diagonale di una scatola)
Una scatola con spigoli $a$, $b$ e $c$ ha diagonale spaziale $d = \sqrt{a^2 + b^2 + c^2}$.
:::

::: proof
Sia $PR$ la diagonale della base, un rettangolo con lati $a$ e $b$. Il teorema di Pitagora nella base dà $PR^2 = a^2 + b^2$. Lo spigolo verticale $RS$ è perpendicolare alla base, quindi è perpendicolare alla retta $PR$, che sta nella base. Nel triangolo rettangolo $PRS$, $PS^2 = PR^2 + RS^2 = a^2 + b^2 + c^2$.
:::

La dimostrazione usa un fatto dello spazio: un spigolo perpendicolare alla base è perpendicolare a ogni retta della base passante per il suo piede. I nostri assiomi descrivono solo un piano, quindi qui prendiamo questo fatto sulle scatole da S7, Capitolo 10. In S23, i vettori nello spazio danno la stessa formula $\sqrt{x^2 + y^2 + z^2}$ per la lunghezza del vettore $(x, y, z)$.

::: example ex:pyt-box-rod (Un'asta in una scatola)
Un'asta lunga 1.3 m può stare dentro una scatola di 1.2 m per 0.4 m per 0.3 m? La diagonale spaziale ha $d^2 = 1.44 + 0.16 + 0.09 = 1.69$, quindi $d = 1.3$ m. L'asta ci sta esattamente lungo la diagonale spaziale, ma non lungo nessun spigolo e nessuna diagonale di una faccia: la diagonale di faccia più lunga è $\sqrt{1.44 + 0.16} \approx 1.26$ m.
:::

## Alcune lunghezze in pratica

::: example ex:pyt-door (Un piano rotondo attraverso una porta)
Un piano di tavolo rotondo ha diametro 2.6 m. Può passare attraverso una porta larga 1 m e alta 2.4 m, se lo incliniamo? La diagonale della porta ha lunghezza $\sqrt{1^2 + 2.4^2} = \sqrt{6.76} = 2.6$ m. Quindi un piano sottile ci passa lungo la diagonale, senza margine. I numeri sono la terna $(5, 12, 13)$ divisa per 5.
:::

::: example ex:pyt-horizon (Quanto lontano vedi)
Sei su una torre all'altezza $h$ sul mare e guardi il punto dell'orizzonte $T$. Sia $O$ il centro della Terra e $R \approx 6370$ km il suo raggio. La linea di vista $ET$ dal tuo occhio $E$ tocca la Terra in $T$, e il Capitolo 8 dimostra che è perpendicolare al raggio $OT$. Nel triangolo rettangolo $OTE$,
$$ ET^2 = (R + h)^2 - R^2 = 2Rh + h^2 . $$
Per $h = 0.05$ km, una torre alta 50 m, $ET^2 = 637 + 0.0025$, quindi $ET \approx 25$ km. Poiché $h^2$ è trascurabile rispetto a $2Rh$, la distanza è quasi $\sqrt{2Rh}$ e cresce come la radice quadrata dell'altezza. Quattro volte più in alto, vedi il doppio.
:::

::: check chk:pyt-distance
1. Calcola la distanza tra $(-2, 3)$ e $(4, -5)$.
2. Il triangolo di vertici $(0, 0)$, $(5, 0)$ e $(1, 2)$ è rettangolo? Dove?
3. Calcola la diagonale spaziale di un cubo di spigolo 1 m.
:::
