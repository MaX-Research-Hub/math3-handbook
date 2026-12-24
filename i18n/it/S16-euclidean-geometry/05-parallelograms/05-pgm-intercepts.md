---
title: Intercette uguali e il parallelogramma dei punti medi
source: content/S16-euclidean-geometry/05-parallelograms/05-pgm-intercepts.md
source_hash: "adf19d37"
translator: agent
reviewed_by: ""
---

Un foglio di carta rigata ha righe parallele equidistanti. Appoggiaci sopra un righello di traverso, e le righe dividono il bordo del righello in pezzi uguali. Inclina di più il righello: i pezzi diventano più lunghi, ma restano uguali tra loro. Un insieme di rette parallele si chiama anche fascio di parallele. Questa sezione dimostra che se staccano segmenti uguali su una trasversale, staccano segmenti uguali su ogni trasversale.

::: theorem thm:pgm-equal-intercepts (Teorema del fascio di parallele)
Siano $\ell_1$, $\ell_2$ e $\ell_3$ tre rette parallele. Una trasversale $t$ le incontra in $A_1$, $A_2$ e $A_3$, con $A_1 A_2 = A_2 A_3$, e un'altra trasversale $s$ le incontra in $B_1$, $B_2$ e $B_3$. Allora $B_1 B_2 = B_2 B_3$.
:::

La @fig:pgm-intercepts mostra le rette e il segmento ausiliario usato nella dimostrazione.

::: figure fig:pgm-intercepts {fig=s16-pgm-intercepts width=0.6}
Tre rette parallele staccano segmenti uguali su $t$, e quindi anche su $s$. Il segmento $A_1 B_3$ incontra $\ell_2$ nel suo punto medio $X$.
:::

::: proof
Se $B_3 = A_3$, allora $A_2$ è il punto medio del lato $A_1 A_3$ del triangolo $A_1 B_1 A_3$, e $\ell_2$ è la retta per $A_2$ parallela ad $A_1 B_1$. Per il @thm:pgm-midpoint-converse, $\ell_2$ incontra $B_1 B_3$ nel suo punto medio, che è $B_2$. Il caso $B_1 = A_1$ è analogo. Se $s$ è parallela a $t$, i quadrilateri $A_1 A_2 B_2 B_1$ e $A_2 A_3 B_3 B_2$ sono parallelogrammi, e il @thm:pgm-properties dà $B_1 B_2 = A_1 A_2 = A_2 A_3 = B_2 B_3$.

Negli altri casi, unisci $A_1$ a $B_3$. Per prima cosa, il segmento $A_1 B_3$ incontra $\ell_2$. Infatti $A_1$ e $A_3$ stanno da parti opposte di $\ell_2$, perché $A_2$ è compreso tra loro. Inoltre $A_3$ e $B_3$ stanno dalla stessa parte di $\ell_2$, perché il segmento $A_3 B_3$ sta su $\ell_3$, che non incontra $\ell_2$. Quindi $A_1$ e $B_3$ stanno da parti opposte di $\ell_2$ e, per l'Assioma 3 (b), il segmento $A_1 B_3$ incontra $\ell_2$ in un punto $X$.

Nel triangolo $A_1 A_3 B_3$, il punto $A_2$ è il punto medio di $A_1 A_3$ e $\ell_2$ è la retta per $A_2$ parallela ad $A_3 B_3$. Per il @thm:pgm-midpoint-converse, $\ell_2$ incontra $A_1 B_3$ nel suo punto medio, quindi $X$ è il punto medio di $A_1 B_3$. Ora nel triangolo $B_3 B_1 A_1$, il punto $X$ è il punto medio di $B_3 A_1$ e $\ell_2$ è la retta per $X$ parallela ad $A_1 B_1$. Ancora per il @thm:pgm-midpoint-converse, $\ell_2$ incontra $B_3 B_1$ nel suo punto medio. Questo punto sta su $\ell_2$ e su $s$, quindi è $B_2$. Quindi $B_1 B_2 = B_2 B_3$.
:::

Il teorema si estende a un numero qualsiasi di rette parallele. Se le rette $\ell_1, \ell_2, \dots, \ell_n$ sono parallele e tagliano pezzi uguali $A_1 A_2 = A_2 A_3 = \dots = A_{n-1} A_n$ su una trasversale, applica il teorema a ogni tre rette consecutive. Ogni pezzo sull'altra trasversale è uguale al suo vicino, quindi tutti i pezzi sono uguali. Il Capitolo 6 usa questa forma per dimostrare che le rette parallele dividono le trasversali nello stesso rapporto.

::: example ex:pgm-divide
Dividiamo un segmento $AB$ in tre parti uguali con riga e compasso. Guarda la @fig:pgm-divide.

1. Traccia una semiretta qualsiasi da $A$ che non stia sulla retta $AB$.
2. Con il compasso, segna sulla semiretta i punti $P_1$, $P_2$ e $P_3$ con $AP_1 = P_1 P_2 = P_2 P_3$.
3. Unisci $P_3$ a $B$.
4. Per $P_1$ e $P_2$, traccia le rette parallele a $P_3 B$. Per tracciare una parallela, copia l'angolo in $P_3$ in $P_2$ e in $P_1$, come in S12, Capitolo 1. Angoli corrispondenti uguali danno rette parallele per il @cor:pll-corresponding-parallel.
5. Le due rette incontrano $AB$ in $Q_1$ e $Q_2$. Allora $AQ_1 = Q_1 Q_2 = Q_2 B$.

Perché: traccia anche la retta per $A$ parallela a $P_3 B$. Le quattro rette parallele staccano segmenti uguali sulla semiretta, quindi per il @thm:pgm-equal-intercepts ne staccano di uguali su $AB$. Lo stesso metodo divide un segmento in un numero qualsiasi di parti uguali.
:::

::: figure fig:pgm-divide {fig=s16-pgm-divide width=0.57}
Divisione di $AB$ in tre parti uguali. Le rette per $P_1$ e $P_2$ sono parallele a $P_3 B$.
:::

## Il parallelogramma dei punti medi

Ora possiamo rispondere alla domanda della @fig:pgm-opening. Pierre Varignon diede il teorema in un libro stampato nel 1731, dopo la sua morte [@oconnor2007v].

::: theorem thm:pgm-varignon (Teorema di Varignon)
Sia $ABCD$ un quadrilatero convesso e siano $P$, $Q$, $R$ e $S$ i punti medi dei lati $AB$, $BC$, $CD$ e $DA$. Allora $PQRS$ è un parallelogramma. I suoi lati sono paralleli alle diagonali di $ABCD$ e lunghi la metà: $PQ = SR = \tfrac{1}{2} AC$ e $QR = PS = \tfrac{1}{2} BD$.
:::

La @fig:pgm-varignon mostra l'idea della dimostrazione: taglia $ABCD$ lungo una diagonale.

::: figure fig:pgm-varignon {fig=s16-pgm-varignon width=0.53}
La dimostrazione del teorema di Varignon. La diagonale $AC$ divide $ABCD$ nei triangoli $ABC$ e $ACD$. I corda dei punti medi $PQ$ e $SR$ dei due triangoli sono tutte e due parallele ad $AC$.
:::

::: proof
Nel triangolo $ABC$, $PQ$ è una corda dei punti medi, quindi $PQ \parallel AC$ e $PQ = \tfrac{1}{2} AC$ per il @thm:pgm-midpoint. Nel triangolo $ADC$, $SR$ è una corda dei punti medi, quindi $SR \parallel AC$ e $SR = \tfrac{1}{2} AC$. Allo stesso modo la diagonale $BD$ dà $QR \parallel BD$, $PS \parallel BD$ e $QR = PS = \tfrac{1}{2} BD$.

Le rette $PQ$ e $SR$ sono distinte. Infatti, per il @lem:pgm-diagonals, $B$ e $D$ stanno da parti opposte della retta $AC$. Il punto $P$ sta sulla semiretta $AB$, quindi sta dalla parte di $B$, per il @lem:prf-ray-one-side, e $S$ sta dalla parte di $D$. La retta $PQ$ non incontra la retta $AC$, quindi tutti i suoi punti stanno dalla parte di $P$, e la retta $SR$ sta dalla parte di $S$. Quindi le due rette non hanno punti in comune. Entrambe sono parallele ad $AC$, quindi per il @cor:pll-transitive sono parallele tra loro. Allo stesso modo $QR \parallel PS$. Quindi $PQRS$ è un parallelogramma.
:::

Il teorema vale anche per un quadrilatero con una rientranza, come nella @fig:pgm-opening (b). Lì una delle diagonali è esterna, e nella dimostrazione bisogna scegliere con cura quale diagonale usare; l'@exr:pgm-varignon-dent chiede i dettagli. Il parallelogramma $PQRS$ ha anche un perimetro semplice: $PQ + QR + RS + SP = AC + BD$, la somma delle diagonali di $ABCD$.

::: remark rem:pgm-varignon-family
La forma di $PQRS$ dipende solo dalle diagonali di $ABCD$, per il teorema. Quindi $PQRS$ è un rombo quando $AC = BD$, e un rettangolo quando $AC \perp BD$, per i risultati della @sec:pgm-special. Per esempio, i punti medi dei lati di un rettangolo formano un rombo, e i punti medi dei lati di un aquilone formano un rettangolo.
:::

::: check chk:pgm-intercepts
1. Quattro rette parallele dividono una trasversale in tre pezzi di 2 cm ciascuno. Incontrano una seconda trasversale in $B_1$, $B_2$, $B_3$ e $B_4$, con $B_1 B_4 = 12$ cm. Trova $B_1 B_2$.
2. Le diagonali di un quadrilatero convesso misurano 10 e 16. Trova il perimetro del suo parallelogramma dei punti medi.
3. Unisci i punti medi dei lati di un quadrato. Che figura ottieni?
:::
