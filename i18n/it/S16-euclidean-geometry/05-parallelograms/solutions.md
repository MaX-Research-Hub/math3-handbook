---
title: Soluzioni
source: content/S16-euclidean-geometry/05-parallelograms/solutions.md
source_hash: "d5435fa5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pgm-properties
1. $\angle D = 107^\circ$, e $\angle A = \angle C = 180^\circ - 107^\circ = 73^\circ$.
2. 5, 5, 7 e 7. Le diagonali si dimezzano a vicenda.
3. Righe 1, 2 e 9. Usano il @thm:pll-parallel-alternate, la cui dimostrazione usa l'Assioma 6.
:::

::: answer chk:pgm-tests
1. No. Il punto $X$ è il punto medio di $KM$ ma non di $LN$. $KLMN$ non è proprio un parallelogramma, perché per il @thm:pgm-properties (c) le diagonali di un parallelogramma si dimezzano a vicenda.
2. No. Un aquilone $ABCD$ con $BA = BC$ e $DA = DC$ ha $\angle A = \angle C$, e questi angoli possono essere $75^\circ$ mentre $\angle B = 120^\circ$ e $\angle D = 90^\circ$. Il criterio (b) richiede entrambe le coppie di angoli opposti.
3. Criterio (c). Il punto d'intersezione $O$ è dato, e mostra che $B$ e $D$ stanno da parti opposte della retta $AC$. Gli altri test richiedono la convessità per ricavare questo fatto dal @lem:pgm-diagonals.
:::

::: answer chk:pgm-special
1. Un rettangolo, per il @thm:pgm-rectangle-rhombus (a).
2. Un rombo. Per il @thm:pgm-tests (c) è un parallelogramma, e per il @thm:pgm-rectangle-rhombus (b) un parallelogramma con diagonali perpendicolari è un rombo.
3. Sì. È un rettangolo, quindi un parallelogramma, e i suoi lati opposti sono uguali. Con due lati adiacenti uguali, tutti e quattro i lati sono uguali.
:::

::: answer chk:pgm-midpoint
1. 3, 4 e 5.5.
2. $AX = 4.5$. Per il @thm:pgm-midpoint-converse, $X$ è il punto medio di $AC$.
3. La riga 6 passa da angoli alterni uguali a rette parallele. Questo è il criterio del @thm:pll-alternate-parallel, che richiede solo gli Assiomi da 1 a 5. La riga 8 va nel verso opposto, da rette parallele ad angoli uguali, e questo verso richiede l'Assioma 6.
:::

::: answer chk:pgm-intercepts
1. 4 cm. I tre pezzi sulla seconda trasversale sono uguali, e hanno somma 12 cm.
2. $10 + 16 = 26$.
3. Un quadrato. Le diagonali di un quadrato sono uguali e perpendicolari, quindi il parallelogramma dei punti medi è un rombo e un rettangolo.
:::

## Esercizi

::: solution exr:pgm-angles
(a) $\angle C = 64^\circ$, e $\angle B = \angle D = 180^\circ - 64^\circ = 116^\circ$.

(b) $2 \cdot (11 + 6) = 34$.

(c) $AC = 2 \cdot 4.5 = 9$ e $OD = \tfrac{1}{2} \cdot 13 = 6.5$.

(d) $\angle A + 3 \angle A = 180^\circ$, quindi $\angle A = \angle C = 45^\circ$ e $\angle B = \angle D = 135^\circ$.
:::

::: solution exr:pgm-which-test
(a) Sì, criterio (d).

(b) No. Un trapezio isoscele che non è un rettangolo ha $AB \parallel DC$ e $AD = BC$.

(c) Sì, criterio (c).

(d) Sì, criterio (b).

(e) No. Un aquilone con $AB = AD = 2$ e $CB = CD = 4$.

(f) No. Lo stesso aquilone ha diagonali perpendicolari.
:::

::: solution exr:pgm-midsegment-numbers
(a) $EF = \tfrac{1}{2} BC = 6$, $FD = \tfrac{1}{2} CA = 5$ e $DE = \tfrac{1}{2} AB = 4$.

(b) Il perimetro di $DEF$ è $15$, la metà del perimetro $30$ di $ABC$.

(c) $DE$ unisce i punti medi di $BC$ e $CA$, quindi $DE \parallel AB$.
:::

::: solution exr:pgm-family-table
| Proprietà | Parallelogramma | Rettangolo | Rombo | Quadrato |
| --- | --- | --- | --- | --- |
| Le diagonali si dimezzano a vicenda | sempre | sempre | sempre | sempre |
| Le diagonali sono uguali | non sempre | sempre | non sempre | sempre |
| Le diagonali sono perpendicolari | non sempre | non sempre | sempre | sempre |
| Ogni diagonale divide a metà due angoli | non sempre | non sempre | sempre | sempre |
| Angoli adiacenti hanno somma $180^\circ$ | sempre | sempre | sempre | sempre |
:::

::: solution exr:pgm-intercepts-numbers
(a) Tutti e quattro i pezzi sulla seconda trasversale sono uguali a $4.2$, per il @thm:pgm-equal-intercepts applicato a ogni terna di rette consecutive. Quindi $B_1 B_5 = 4 \cdot 4.2 = 16.8$ e $B_2 B_4 = 2 \cdot 4.2 = 8.4$.

(b) No. Sposta la seconda trasversale lungo le rette, mantenendone la direzione. I pezzi restano $4.2$, ma $A_1 B_1$ cambia.
:::

::: solution exr:pgm-true-false
(a) Vero. Per il @thm:pgm-tests (c) è un parallelogramma, e per il @thm:pgm-rectangle-rhombus (a) un parallelogramma con diagonali uguali è un rettangolo.

(b) Falso. Prendi $A = (0, 1)$, $C = (4, 1)$, $B = (1, 3)$ e $D = (1, -1)$. Le diagonali hanno lunghezza 4 e sono perpendicolari, ma $AB = \sqrt{5}$ e $BC = \sqrt{13}$. Le diagonali non si dimezzano a vicenda, quindi il quadrilatero non è nemmeno un parallelogramma.

(c) Vero. Sia $\angle A = 90^\circ$. Allora $\angle C = 90^\circ$, e $\angle B = \angle D = 180^\circ - 90^\circ = 90^\circ$, per il @thm:pgm-properties e gli angoli coniugati interni.

(d) Vero. Sia $\angle A = \angle B = \angle C = 90^\circ$. Le rette $AD$ e $BC$ sono entrambe perpendicolari ad $AB$, quindi sono parallele per il @cor:pll-corresponding-parallel. La retta $DC$ è perpendicolare a $BC$, quindi è perpendicolare anche ad $AD$ per il @cor:pll-perp-to-parallel. Quindi $\angle D = 90^\circ$.

(e) Falso. Un aquilone con lati 2, 2, 4 e 4.

(f) Vero. Se $AB = BC$, allora $CD = AB$ e $DA = BC$ per il @thm:pgm-properties, quindi tutti e quattro i lati sono uguali.
:::

::: solution exr:pgm-bisectors
Gli angoli $\angle A$ e $\angle B$ sono angoli coniugati interni delle rette parallele $AD$ e $BC$ rispetto alla trasversale $AB$, quindi $\angle A + \angle B = 180^\circ$. Nel triangolo $ABX$, l'angolo in $A$ è $\tfrac{1}{2} \angle A$ e l'angolo in $B$ è $\tfrac{1}{2} \angle B$. Per la somma degli angoli (@thm:pll-angle-sum),
$$ \angle AXB = 180^\circ - \tfrac{1}{2} (\angle A + \angle B) = 180^\circ - 90^\circ = 90^\circ. $$
:::

::: solution exr:pgm-crossed-proof
(a) I triangoli $ABC$ e $CDA$ hanno $AB = CD$, $BC = DA$ e il lato comune $AC$. Per il criterio LLL, $\triangle ABC \cong \triangle CDA$, e quindi $\angle BAC = \angle DCA$.

(b) Gli angoli $\angle BAC$ e $\angle DCA$ sono angoli alterni solo quando $B$ e $D$ stanno da parti opposte della retta $AC$. Nella figura incrociata $B$ e $D$ stanno dalla stessa parte, quindi i due angoli non sono angoli alterni, e il @thm:pll-alternate-parallel non si applica.
:::

::: solution exr:pgm-midpoint-parallelogram
I segmenti $AC$ e $MP$ hanno lo stesso punto medio $N$. Per il @thm:pgm-tests (c), $AMCP$ è un parallelogramma, quindi $CP \parallel AM$ e $CP = AM$ per il @thm:pgm-properties. Poiché $M$ sta su $AB$ e $AM = MB$, si ha $CP \parallel MB$ e $CP = MB$. Il quadrilatero $MBCP$ è convesso, quindi per il @thm:pgm-tests (d) è un parallelogramma. Quindi $MP = BC$ e $MP \parallel BC$, e $MN = \tfrac{1}{2} MP = \tfrac{1}{2} BC$.

L'ipotesi sostituisce le righe 7 e 8. Il criterio (d) usa il @lem:pgm-diagonals per le due parti rispetto a una diagonale, e poi gli angoli alterni uguali. Senza l'ipotesi dimostreremmo di nuovo la riga 7.
:::

::: solution exr:pgm-medial
Per il @thm:pgm-midpoint ogni corda dei punti medi è la metà del lato a cui è parallela: $EF = \tfrac{1}{2} BC$, $FD = \tfrac{1}{2} CA$ e $DE = \tfrac{1}{2} AB$. Inoltre $AF = FB = \tfrac{1}{2} AB$, $BD = DC = \tfrac{1}{2} BC$ e $CE = EA = \tfrac{1}{2} CA$. Quindi ciascuno dei quattro triangoli ha lati $\tfrac{1}{2} AB$, $\tfrac{1}{2} BC$ e $\tfrac{1}{2} CA$. Per il criterio LLL,
$$ \triangle AFE \cong \triangle FBD \cong \triangle EDC \cong \triangle DEF. $$
In ciascuno, la prima lettera è il vertice compreso tra i lati $\tfrac{1}{2} AB$ e $\tfrac{1}{2} CA$, e la seconda è il vertice compreso tra $\tfrac{1}{2} AB$ e $\tfrac{1}{2} BC$.
:::

::: solution exr:pgm-diagonal-points
Sia $O$ il punto medio di $AC$, dove si incontrano le diagonali di $ABCD$. Il punto $E$ sta sulla semiretta $AB$ e $F$ sulla semiretta $CD$. Quindi rispetto alla retta $AC$ il punto $E$ sta dalla parte di $B$, e $F$ dalla parte di $D$, per il @lem:prf-ray-one-side. Queste sono parti opposte, per il @lem:pgm-diagonals. Quindi $\angle OAE = \angle BAC$ e $\angle OCF = \angle DCA$ sono angoli alterni delle rette parallele $AB$ e $DC$, e sono uguali. Con $AO = CO$ e $AE = CF$, il criterio LAL dà $\triangle AOE \cong \triangle COF$. Quindi $OE = OF$ e $\angle AOE = \angle COF$.

La semiretta opposta a $OE$ forma con $OC$ un angolo uguale a $\angle AOE$, per gli angoli opposti al vertice, e sta dalla parte di $D$. Per la @def:prf-axiom-protractor (b), una sola semiretta da quella parte forma questo angolo, ed è proprio $OF$. Quindi $F$ sta sulla semiretta opposta a $OE$, e $O$ è compreso tra $E$ e $F$. Quindi $O$ è il punto medio di $EF$. Le diagonali $AC$ ed $EF$ di $AECF$ si dimezzano a vicenda, e il @thm:pgm-tests (c) mostra che $AECF$ è un parallelogramma. Il segmento $EF$ passa per $O$.
:::

::: solution exr:pgm-varignon-shapes
(a) Per il @thm:pgm-varignon, $PQ \parallel AC$ e $QR \parallel BD$. Se $AC \perp BD$, allora per il @cor:pll-perp-to-parallel la retta $PQ$ è perpendicolare a $BD$, e quindi a $QR$. Quindi il parallelogramma $PQRS$ ha un angolo retto in $Q$. Per l'@exr:pgm-true-false (c) è un rettangolo.

(b) $PQ = \tfrac{1}{2} AC$ e $QR = \tfrac{1}{2} BD$. Se $AC = BD$, due lati adiacenti di $PQRS$ sono uguali, quindi è un rombo per l'@exr:pgm-true-false (f).

(c) Per un quadrato, valgono sia (a) sia (b), quindi $PQRS$ è un quadrato. Un trapezio isoscele ha diagonali uguali (@exr:pgm-isosceles-trapezoid), quindi $PQRS$ è un rombo.
:::

::: solution exr:pgm-construct
Traccia una semiretta da un estremo $A$ del segmento $AB$. Con il compasso, segna sette pezzi uguali $AP_1 = P_1 P_2 = \dots = P_6 P_7$ sulla semiretta. Unisci $P_7$ a $B$. Per $P_1, \dots, P_6$ traccia rette parallele a $P_7 B$, copiando l'angolo in $P_7$. Intersecano $AB$ in sei punti, che lo dividono in sette parti uguali. Il motivo è il @thm:pgm-equal-intercepts per otto rette parallele, con la retta per $A$ parallela a $P_7 B$, come nell'@ex:pgm-divide.
:::

::: hint exr:pgm-isosceles-trapezoid
Se $\angle A = 90^\circ$, il trapezio è un rettangolo. Altrimenti traccia le perpendicolari $DD'$ e $CC'$ alla retta $AB$, e confronta i triangoli $AD'D$ e $BC'C$ con il criterio AAL.
:::

::: solution exr:pgm-isosceles-trapezoid
Se $\angle A = \angle B = 90^\circ$, allora $ABCD$ ha $\angle C = \angle D = 90^\circ$ per gli angoli coniugati interni, quindi è un rettangolo, e il @thm:pgm-properties con il @thm:pgm-rectangle-rhombus danno il risultato. Altrimenti siano $D'$ e $C'$ i piedi delle perpendicolari da $D$ e $C$ alla retta $AB$ (@thm:pll-perpendicular-exists). I segmenti $DD'$ e $CC'$ sono segmenti perpendicolari tra le rette parallele $AB$ e $DC$, quindi $DD' = CC'$ per il @cor:pgm-parallel-segments. Nel triangolo $AD'D$, l'angolo in $A$ è $\angle A$ se $D'$ sta sulla semiretta $AB$, e $180^\circ - \angle A$ se sta sulla semiretta opposta. Se $\angle A < 90^\circ$, il secondo caso è impossibile, perché il triangolo avrebbe due angoli di almeno $90^\circ$. Se $\angle A > 90^\circ$, il primo caso è impossibile per lo stesso motivo. Lo stesso vale in $B$, e $\angle A = \angle B$. Quindi in entrambi i casi gli angoli dei triangoli in $A$ e in $B$ sono uguali. I triangoli $AD'D$ e $BC'C$ hanno questi angoli uguali, angoli retti in $D'$ e $C'$, e $DD' = CC'$. Per il criterio AAL (@thm:pll-aas) sono congruenti, quindi $AD = BC$.

Ora i triangoli $DAB$ e $CBA$ hanno $DA = CB$, $\angle DAB = \angle CBA$ e il lato comune $AB$. Per il criterio LAL sono congruenti, quindi $DB = CA$.
:::

::: hint exr:pgm-trapezoid-midsegment
Sia $K$ il punto medio della diagonale $AC$. Usa il teorema della corda dei punti medi nei triangoli $ACD$ e $CAB$, e poi l'Assioma 6 per mostrare che $M$, $K$ e $N$ stanno su un'unica retta.
:::

::: solution exr:pgm-trapezoid-midsegment
Sia $K$ il punto medio di $AC$. Nel triangolo $ADC$, $MK$ è una corda dei punti medi, quindi $MK \parallel DC$ e $MK = \tfrac{1}{2} DC$. Nel triangolo $CBA$, $KN$ è una corda dei punti medi, quindi $KN \parallel AB$ e $KN = \tfrac{1}{2} AB$. La retta $MK$ è parallela a $DC$, e $DC \parallel AB$, quindi $MK \parallel AB$ per il @cor:pll-transitive. Le rette $MK$ e $KN$ passano per $K$ e sono parallele ad $AB$, quindi per l'Assioma 6 sono la stessa retta. Quindi $M$, $K$ e $N$ stanno su un'unica retta, parallela ad $AB$.

Per il @lem:pgm-diagonals, $B$ e $D$ stanno da parti opposte della retta $AC$. Il punto $M$ sta sulla semiretta $AD$ e $N$ sulla semiretta $CB$, quindi $M$ e $N$ stanno anche loro da parti opposte, per il @lem:prf-ray-one-side. Quindi il segmento $MN$ interseca la retta $AC$, e il punto d'intersezione è $K$, l'unico punto comune delle rette $MN$ e $AC$. Quindi $K$ è compreso tra $M$ e $N$, e
$$ MN = MK + KN = \tfrac{1}{2} DC + \tfrac{1}{2} AB = \tfrac{1}{2} (AB + DC). $$
:::

::: hint exr:pgm-third
Traccia la retta per $M$ parallela a $BQ$. Interseca $AC$ in $Y$. Usa il @thm:pgm-midpoint-converse nel triangolo $BCQ$ e poi nel triangolo $AMY$.
:::

::: solution exr:pgm-third
La retta per $M$ parallela a $BQ$ interseca $AC$ in $Y$. Nel triangolo $CBQ$, $M$ è il punto medio di $CB$, e la retta $MY$ è parallela a $BQ$. Per il @thm:pgm-midpoint-converse, $Y$ è il punto medio di $CQ$, quindi $QY = YC$. Nel triangolo $AMY$, $P$ è il punto medio di $AM$, e la retta $BQ$ passa per $P$ ed è parallela a $MY$. Di nuovo per il @thm:pgm-midpoint-converse, la retta $BQ$ interseca $AY$ nel suo punto medio. La retta $BQ$ interseca la retta $AC$ solo in $Q$, quindi $Q$ è il punto medio di $AY$, e $AQ = QY$. Quindi $AQ = QY = YC$, e $AQ = \tfrac{1}{3} AC$.
:::

::: hint exr:pgm-varignon-dent
Mostra prima che le rette $QR$ e $PS$ sono diverse, guardando le due parti della retta $BD$. Poi le rette $PQ$ e $SR$ non possono essere la stessa retta.
:::

::: solution exr:pgm-varignon-dent
Il primo paragrafo della dimostrazione del @thm:pgm-varignon non usa la convessità: dà $PQ \parallel AC \parallel SR$ e $QR \parallel BD \parallel PS$ con le lunghezze. Solo la dimostrazione che le rette sono diverse deve cambiare, perché $B$ e $D$ ora stanno dalla stessa parte della retta $AC$.

Usa la retta $BD$. Il punto $Q$ sta sulla semiretta $BC$ e $R$ sulla semiretta $DC$, quindi entrambi stanno dalla parte di $C$, per il @lem:prf-ray-one-side. I punti $P$ e $S$ stanno sulle semirette $BA$ e $DA$, quindi entrambi stanno dalla parte di $A$. Queste parti sono diverse, quindi la retta $QR$, che non interseca $BD$, sta dalla parte di $C$, e la retta $PS$ sta dalla parte di $A$. Quindi le rette $QR$ e $PS$ sono diverse, e parallele per il @cor:pll-transitive. Se le rette $PQ$ e $SR$ fossero un'unica retta, allora $P$, $Q$, $R$ e $S$ starebbero tutti su questa retta, e le rette $QR$ e $PS$ sarebbero questa retta. Questo è falso. Quindi $PQ$ e $SR$ sono rette parallele diverse, e $PQRS$ è un parallelogramma.
:::

::: hint exr:pgm-square-inside
Mostra che i quattro triangoli $HAE$, $EBF$, $FCG$ e $GDH$ sono congruenti. Poi trova l'angolo $\angle HEF$ dagli angoli in $E$ lungo la retta $AB$.
:::

::: solution exr:pgm-square-inside
Sia $a$ il lato del quadrato e $AE = x$. Allora $EB = FC = GD = HA = a - x$. I triangoli $HAE$, $EBF$, $FCG$ e $GDH$ hanno un angolo retto tra i lati $a - x$ e $x$, quindi sono congruenti per il criterio LAL. Quindi $HE = EF = FG = GH$, e $EFGH$ è un rombo, quindi un parallelogramma per la @prop:pgm-special-parallelogram.

Da $\triangle HAE \cong \triangle EBF$ si ha $\angle AHE = \angle BEF$. Nel triangolo $HAE$, $\angle AHE + \angle AEH = 90^\circ$, per la somma degli angoli. Quindi $\angle AEH + \angle BEF = 90^\circ$. Gli angoli $\angle AEH$, $\angle HEF$ e $\angle FEB$ riempiono l'angolo piatto in $E$, quindi $\angle HEF = 180^\circ - 90^\circ = 90^\circ$. Un parallelogramma con un angolo retto è un rettangolo, per l'@exr:pgm-true-false (c). Un rettangolo con quattro lati uguali è un quadrato.
:::

::: hint exr:pgm-centroid
Siano $X$ e $Y$ i punti medi di $BG$ e $CG$. Mostra che $MNYX$ è un parallelogramma le cui diagonali sono $MY$ e $NX$, e che si incontrano in $G$.
:::

::: solution exr:pgm-centroid
Siano $X$ e $Y$ i punti medi di $GB$ e $GC$. Nel triangolo $ABC$, $MN \parallel BC$. Nel triangolo $GBC$, $XY \parallel BC$. Nel triangolo $BAG$, $MX \parallel AG$, e nel triangolo $CAG$, $NY \parallel AG$. Le rette $MN$ e $XY$ sono diverse. Infatti $X$ sta sulla retta $BN$, e questa retta interseca la retta $MN$ solo in $N$. Ma $X \ne N$, perché $X$ è compreso tra $B$ e $G$ e $G$ è compreso tra $B$ e $N$. Quindi $X$ non sta sulla retta $MN$. Quindi $MN \parallel XY$ per il @cor:pll-transitive. Allo stesso modo $MX \parallel NY$. Quindi $MNYX$ è un parallelogramma.

Le sue diagonali sono $MY$, che sta sulla retta $CM$, e $NX$, che sta sulla retta $BN$. Queste rette si incontrano in $G$, quindi le diagonali si incontrano in $G$. Per il @thm:pgm-properties (c), $GX = GN$ e $GY = GM$. Poiché $X$ è il punto medio di $BG$, $BG = 2 \, GX = 2 \, GN$. Allo stesso modo $CG = 2 \, GY = 2 \, GM$.

Ora la mediana da $A$ al punto medio di $BC$ interseca $BN$ in $G'$. Lo stesso ragionamento per le mediane da $A$ e da $B$ dà $BG' = 2 \, G'N$. Quindi $G$ e $G'$ sono punti del segmento $BN$ con $BG = BG' = \tfrac{2}{3} BN$. Per l'assioma del righello esiste un solo punto così, quindi $G' = G$. Le tre mediane passano per $G$.
:::

::: hint exr:pgm-bimedians
Mostra che $PK$ e $LR$ sono entrambe parallele a $BC$, e che $PL$ e $KR$ sono entrambe parallele ad $AD$. Per la seconda parte, usa le diagonali di due parallelogrammi.
:::

::: solution exr:pgm-bimedians
Nel triangolo $ABC$, $PK$ è una corda dei punti medi, quindi $PK \parallel BC$. Nel triangolo $DBC$, $LR$ è una corda dei punti medi, quindi $LR \parallel BC$. Nel triangolo $BAD$, $PL \parallel AD$, e nel triangolo $CAD$, $KR \parallel AD$. Se le rette $PK$ e $LR$ fossero la stessa retta, allora $P$, $K$, $L$ e $R$ starebbero su questa retta, e questa retta sarebbe parallela a $BC$ e, attraverso $PL$, ad $AD$. Allora $AD \parallel BC$, il che è falso. Quindi $PK$ e $LR$ sono rette diverse, entrambe parallele a $BC$, e sono parallele. Allo stesso modo $PL \parallel KR$. Quindi $PKRL$ è un parallelogramma. Le sue diagonali sono $PR$ e $KL$, e si dimezzano a vicenda per il @thm:pgm-properties (c). Quindi il punto medio di $KL$ è il punto medio di $PR$.

Per il @thm:pgm-varignon, $PQRS$ è un parallelogramma, con diagonali $PR$ e $QS$. Si dividono a vicenda in parti uguali, quindi il punto medio di $QS$ è anche il punto medio di $PR$. Quindi tutti e tre i segmenti hanno lo stesso punto medio.
:::

::: hint exr:pgm-ruler-only
Appoggia la riga in modo che i suoi due bordi passino per $A$ e $B$, e traccia le due rette. Poi appoggiala nell'altro verso attraverso $AB$ e traccia altre due rette. Cerca un parallelogramma con diagonale $AB$.
:::

::: solution exr:pgm-ruler-only
Appoggia la riga in modo che un bordo passi per $A$ e l'altro per $B$. Questo è possibile poiché $AB > 3$ cm. Traccia la retta $\ell$ lungo il bordo per $A$ e la retta $m$ lungo il bordo per $B$. Poi appoggia la riga attraverso $AB$ con l'inclinazione opposta, di nuovo con $A$ su un bordo e $B$ sull'altro, e traccia le rette $\ell'$ per $A$ e $m'$ per $B$. La retta $\ell$ interseca $m'$ in $X$, e $m$ interseca $\ell'$ in $Y$. Nel quadrilatero $AXBY$, $AX$ sta su $\ell$ e $BY$ su $m$, che sono parallele, e $XB$ sta su $m'$ e $YA$ su $\ell'$, che sono parallele. Quindi $AXBY$ è un parallelogramma. Traccia la retta $XY$ lungo un bordo. Per il @thm:pgm-properties (c) interseca $AB$ nel punto medio di $AB$.
:::
