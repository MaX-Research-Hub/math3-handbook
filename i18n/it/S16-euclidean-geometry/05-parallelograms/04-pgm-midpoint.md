---
title: Il teorema della corda dei punti medi
source: content/S16-euclidean-geometry/05-parallelograms/04-pgm-midpoint.md
source_hash: "bdbbb978"
translator: agent
reviewed_by: ""
---

Sia $ABC$ un triangolo e siano $M$ e $N$ i punti medi dei lati $AB$ e $AC$. Il segmento $MN$ è una **corda dei punti medi** del triangolo. Ogni triangolo ha tre corde dei punti medi, una per ogni coppia di lati. Disegna alcuni triangoli e misura: la corda dei punti medi $MN$ sembra sempre parallela a $BC$ e lunga la metà.

::: theorem thm:pgm-midpoint (Il teorema della corda dei punti medi)
Siano $M$ e $N$ i punti medi dei lati $AB$ e $AC$ del triangolo $ABC$. Allora $MN \parallel BC$ e $MN = \tfrac{1}{2} BC$.
:::

L'idea della dimostrazione è raddoppiare la corda dei punti medi. Prolunga $MN$ oltre $N$ fino a un punto $P$ con $NP = MN$. Allora $MP$ è il doppio di $MN$ e mostriamo che $MBCP$ è un parallelogramma, così che $MP = BC$. La @fig:pgm-midpoint (b) mostra la costruzione. La dimostrazione richiede attenzione alle due parti delle rette, quindi la scriviamo su due colonne e spieghiamo dopo le righe 7 e 8.

::: figure fig:pgm-midpoint {fig=s16-pgm-midpoint width=0.83}
(a) La corda dei punti medi $MN$ è parallela a $BC$ e lunga la metà. (b) La dimostrazione: $P$ sta sulla semiretta $MN$ con $NP = MN$. I triangoli $AMN$ e $CPN$ sono congruenti, così come $MBC$ e $CPM$.
:::

::: proof
| Enunciato | Motivo |
| --- | --- |
| 1. Esiste un punto $P$ con $N$ compreso tra $M$ e $P$ e $NP = NM$ | l'assioma del righello, la @def:prf-axiom-ruler |
| 2. $AN = CN$ e $\angle ANM = \angle CNP$ | $N$ è il punto medio di $AC$; angoli opposti al vertice, il @thm:prf-vertical-angles |
| 3. $\triangle ANM \cong \triangle CNP$ | LAL, la @def:cgr-axiom-sas, con 2 e $NM = NP$ |
| 4. $CP = AM = MB$ e $\angle NAM = \angle NCP$ | parti corrispondenti di 3; $M$ è il punto medio di $AB$ |
| 5. $M$ e $P$ stanno da parti opposte della retta $AC$ | il segmento $MP$ incontra la retta $AC$ in $N$, Assioma 3 (a), la @def:prf-axiom-plane |
| 6. $AB \parallel CP$ | per 4 e 5, $\angle MAC$ e $\angle PCA$ sono angoli alterni uguali, il @thm:pll-alternate-parallel |
| 7. $B$ e $P$ stanno da parti opposte della retta $MC$ | vedi sotto |
| 8. $\angle BMC = \angle PCM$ | angoli alterni della trasversale $MC$ delle rette parallele $AB$ e $CP$, con 7, il @thm:pll-parallel-alternate |
| 9. $\triangle MBC \cong \triangle CPM$ | LAL, con $MB = CP$ da 4, 8, e il lato comune $MC$ |
| 10. $BC = PM$ e $\angle BCM = \angle PMC$ | parti corrispondenti di 9 |
| 11. $MP \parallel BC$ | per 7 e 10, $\angle PMC$ e $\angle BCM$ sono angoli alterni uguali, il @thm:pll-alternate-parallel |
| 12. $MN \parallel BC$ e $MN = \tfrac{1}{2} MP = \tfrac{1}{2} BC$ | $N$ sta sulla retta $MP$ ed è il suo punto medio; 10 e 11 |
:::

La riga 7 usa tre volte il @lem:prf-ray-one-side. Il punto $M$ sta sulla retta $MC$ e $B$ sta sulla semiretta opposta alla semiretta $MA$, quindi $B$ sta dalla parte opposta della retta $MC$ rispetto ad $A$. Il punto $C$ sta sulla retta $MC$ e $N$ sta sulla semiretta $CA$, quindi $N$ sta dalla parte di $A$. Infine $M$ sta sulla retta $MC$ e $P$ sta sulla semiretta $MN$, quindi $P$ sta dalla parte di $N$, cioè dalla parte di $A$. Quindi $P$ e $B$ stanno da parti opposte. Una figura mostra questo a colpo d'occhio. La dimostrazione non può affidarsi alla figura, perché la figura di una dimostrazione falsa ha comunque un aspetto corretto, come nel @pit:cgr-all-isosceles.

La riga 8 è l'unica che usa l'Assioma 6. Quindi il teorema della corda dei punti medi è un teorema della geometria euclidea e richiede l'assioma delle parallele. Nell'@exr:pgm-midpoint-parallelogram dai una dimostrazione con il @thm:pgm-tests (d). Quella dimostrazione suppone che $MBCP$ sia convesso, e l'ipotesi prende il posto delle righe 7 e 8.

::: example ex:pgm-pond
Uno stagno si trova tra due pali $B$ e $C$, quindi non possiamo misurare $BC$ con un metro. Scegli un punto $A$ da cui si arriva ai due pali camminando sull'asciutto. Misura $AB$ e $AC$ e segna i loro punti medi $M$ e $N$. Misura $MN$. Se $MN = 23$ m, allora $BC = 46$ m per il @thm:pgm-midpoint.
:::

L'inverso del teorema parte da una retta parallela invece di un secondo punto medio.

::: theorem thm:pgm-midpoint-converse (Inverso del teorema della corda dei punti medi)
Sia $M$ il punto medio del lato $AB$ del triangolo $ABC$. La retta per $M$ parallela a $BC$ incontra il lato $AC$ nel suo punto medio.
:::

::: proof
Sia $N$ il punto medio di $AC$. Per il @thm:pgm-midpoint, la retta $MN$ è parallela a $BC$. Anche la retta data è parallela a $BC$ e passa per $M$. Il punto $M$ non sta sulla retta $BC$, quindi per l'Assioma 6 (la @def:pll-axiom-parallel) esiste una sola retta per $M$ parallela a $BC$. Quindi la retta data è la retta $MN$ e incontra $AC$ in $N$.
:::

Questa dimostrazione segue lo schema del @thm:pll-parallel-alternate: si costruisce l'oggetto che ha la proprietà, poi si mostra con un assioma di unicità che è l'oggetto da cui siamo partiti.

Le tre corde dei punti medi di un triangolo lo dividono in quattro triangoli. Per il teorema della corda dei punti medi ogni corda dei punti medi è la metà di un lato, quindi i quattro triangolini hanno gli stessi tre lati e per LLL sono congruenti (@exr:pgm-medial). Quello centrale si chiama triangolo mediale, e il suo perimetro è la metà del perimetro di $ABC$.

::: check chk:pgm-midpoint
1. I lati di un triangolo misurano 6, 8 e 11. Quanto misurano le sue tre corde dei punti medi?
2. Nel triangolo $ABC$, $M$ è il punto medio di $AB$ e la retta per $M$ parallela a $BC$ incontra $AC$ in $X$. Se $AC = 9$, trova $AX$.
3. Nella dimostrazione del @thm:pgm-midpoint, perché la riga 6 può usare il @thm:pll-alternate-parallel, che non richiede l'Assioma 6, mentre la riga 8 richiede il @thm:pll-parallel-alternate?
:::
