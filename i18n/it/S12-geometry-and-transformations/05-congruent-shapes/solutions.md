---
title: Soluzioni
source: content/S12-geometry-and-transformations/05-congruent-shapes/solutions.md
source_hash: "4557f315"
translator: agent
reviewed_by: ""
---

::: answer chk:cng-same-size
1. $LM = YZ$, perché $L$ va in $Y$ e $M$ va in $Z$. L'angolo in $X$ è uguale all'angolo in $K$.
2. Sì. La traslazione e poi la rotazione formano una catena di movimenti che porta $F$ in $H$.
3. No. Un triangolo con base 4 e altezza 1 e un triangolo con base 2 e altezza 2 hanno la stessa area 2, ma i loro lati non sono uguali.
:::

::: answer chk:cng-sas-asa
1. Il criterio LAL. L'angolo in $Q$ è compreso tra $PQ$ e $QR$, e l'angolo in $Y$ è compreso tra $XY$ e $YZ$.
2. Sì, per la @prop:cng-legs. Gli angoli retti sono compresi tra i cateti, quindi il criterio LAL si applica.
3. Le semirette $DF$ ed $EF$ stanno su rette diverse, perché $D$, $E$ e $F$ non sono su una stessa retta. Due rette diverse si incontrano al massimo in un punto.
:::

::: answer chk:cng-isosceles
1. $KM = 6$, per il @thm:cng-base-angles-converse.
2. $90^\circ$. Per il @thm:cng-equidistant, $P$ sta sull'asse del segmento $AB$, quindi $PM$ è perpendicolare ad $AB$.
3. La simmetria assiale rispetto all'asse di simmetria del triangolo. Lascia $A$ dov'è, e porta $B$ in $C$ e $C$ in $B$.
:::

::: answer chk:cng-sss
1. Sì, per il criterio LLL, abbinando il lato 5 al lato 5, il 6 al 6 e il 7 al 7.
2. Sì. I terzi angoli sono entrambi $60^\circ$, quindi $\angle C = \angle F$. Il lato $BC$ è compreso tra gli angoli $B$ e $C$, e $EF$ tra $E$ e $F$, quindi il criterio ALA si applica.
3. Disegna un triangolo rettangolo con due cateti di 2 cm, e uno con due cateti di 3 cm. Entrambi hanno angoli $90^\circ$, $45^\circ$ e $45^\circ$, ma i loro cateti sono diversi.
:::

::: answer chk:cng-quadrilaterals
1. $CD = 7$ e $\angle C = 65^\circ$, per il @thm:cng-parallelogram.
2. Le diagonali si dimezzano a vicenda, quindi le metà sono 5, 5, 3 e 3.
3. Ogni rombo è un deltoide, perché i suoi quattro lati sono uguali. Non ogni deltoide è un rombo: un deltoide con $AB = AD = 2$ e $CB = CD = 3$ ha lati non tutti uguali.
:::

::: solution exr:cng-name-parts
$AB = RS$, $BC = ST$ e $CA = TR$. $\angle A = \angle R$, $\angle B = \angle S$ e $\angle C = \angle T$.
:::

::: solution exr:cng-pairs
1. Congruenti, per il criterio LLL.
2. Congruenti, per il criterio LAL: l'angolo indicato è compreso tra i due lati indicati.
3. Non dimostrato. L'angolo indicato non è compreso tra i due lati indicati, quindi questo è il caso LLA. I due triangoli sono in realtà diversi, come mostrano le lunghezze dei loro terzi lati.
4. Congruenti, per il criterio AAL: due angoli e un lato che non è compreso tra essi.
:::

::: solution exr:cng-which-test
1. Sì, LAL.
2. Sì, ALA.
3. No. I triangoli possono avere dimensioni diverse.
4. Sì, LLL.
5. No. L'angolo $B$ non è compreso tra $AB$ e $AC$, quindi questo è il caso LLA.
6. Sì, AAL.
:::

::: solution exr:cng-base-numbers
1. $\angle C = 50^\circ$ e $\angle A = 180^\circ - 100^\circ = 80^\circ$.
2. $\angle B = \angle C = 90^\circ \div 2 = 45^\circ$.
3. $\angle B = \angle C = 80^\circ \div 2 = 40^\circ$.
:::

::: solution exr:cng-para-numbers
$CD = 6$ cm e $DA = 4$ cm, perché i lati opposti sono uguali. $\angle C = 110^\circ$, perché gli angoli opposti sono uguali. $\angle B = 180^\circ - 110^\circ = 70^\circ$, per il @thm:apl-co-interior sulle parallele $AD$ e $BC$. Quindi anche $\angle D = 70^\circ$.
:::

::: solution exr:cng-diagonal-numbers
1. $BD = 10$ cm, per la @prop:cng-rectangle. Le diagonali si dimezzano a vicenda, quindi $AM = BM = 5$ cm.
2. Per la @prop:cng-kite, $AC$ è l'asse del segmento $BD$. Quindi $BM = 4$ cm e $\angle AMB = 90^\circ$.
:::

::: solution exr:cng-true-false
1. Vero. I lati corrispondenti sono uguali, quindi le somme sono uguali.
2. Falso. I lati 3, 4, 5 e i lati 4, 4, 4 danno entrambi il perimetro 12.
3. Vero, per il criterio LLL.
4. Falso. Uno può essere una copia ingrandita dell'altro. I due triangoli hanno gli stessi angoli ma lati di lunghezze diverse.
:::

::: solution exr:cng-cross
Confronta i triangoli $AMC$ e $BMD$. $AM = BM$ e $CM = DM$, perché $M$ è il punto medio di ciascun segmento. Gli angoli $AMC$ e $BMD$ sono opposti al vertice, quindi sono uguali per il @thm:apl-vertically-opposite. Per il criterio LAL, $AMC \cong BMD$, quindi $AC = BD$.
:::

::: solution exr:cng-kite-angles
Confronta i triangoli $ABC$ e $ADC$. $AB = AD$, $CB = CD$, e $AC$ è un lato comune. Per il criterio LLL, $ABC \cong ADC$. Quindi $\angle B = \angle D$, $\angle BAC = \angle DAC$ e $\angle BCA = \angle DCA$.
:::

::: solution exr:cng-equilateral
Sia $ABC$ un triangolo con tre lati uguali. $AB = AC$, quindi $\angle B = \angle C$ per il @thm:cng-base-angles. $BA = BC$, quindi $\angle A = \angle C$ nello stesso modo. Quindi i tre angoli sono uguali. La loro somma è $180^\circ$, quindi ciascuno è $60^\circ$.
:::

::: solution exr:cng-median
Confronta i triangoli $ABM$ e $ACM$. $AB = AC$, $BM = CM$, e $AM$ è un lato comune. Per il criterio LLL, $ABM \cong ACM$. Quindi $\angle BAM = \angle CAM$, e $AM$ dimezza l'angolo in $A$. Inoltre $\angle AMB = \angle AMC$. Questi due angoli sono adiacenti sulla retta $BC$, quindi la loro somma è $180^\circ$, e ciascuno è $90^\circ$.
:::

::: solution exr:cng-copy-triangle
Disegna una retta e marca un punto $D$ su di essa. Copia la lunghezza $AB$ da $D$ lungo la retta, e chiama l'estremo $E$. Traccia un arco con centro $D$ e raggio $AC$ e un arco con centro $E$ e raggio $BC$. Chiama $F$ un punto d'intersezione. Allora $DE = AB$, $DF = AC$ e $EF = BC$, quindi $ABC \cong DEF$ per il criterio LLL.
:::

::: solution exr:cng-aas
Per il @thm:asum-triangle-sum, gli angoli di un triangolo hanno somma $180^\circ$. Quindi $\angle C = 180^\circ - \angle A - \angle B = 180^\circ - \angle D - \angle E = \angle F$. Ora il lato $BC$ è compreso tra gli angoli $B$ e $C$, il lato $EF$ è compreso tra $E$ e $F$, e $\angle B = \angle E$, $\angle C = \angle F$, $BC = EF$. Per il @thm:cng-asa, $ABC \cong DEF$.
:::

::: solution exr:cng-rectangle-test
Confronta i triangoli $ABC$ e $BAD$. $AB$ è un lato comune, $BC = AD$ per il @thm:cng-parallelogram, e $AC = BD$. Per il criterio LLL, $ABC \cong BAD$, quindi $\angle B = \angle A$. I lati $AD$ e $BC$ sono paralleli, e $AB$ li interseca, quindi $\angle A + \angle B = 180^\circ$ per il @thm:apl-co-interior. Quindi ciascuno è $90^\circ$. Gli angoli opposti $C$ e $D$ sono uguali a questi, quindi tutti e quattro gli angoli sono retti.
:::

::: solution exr:cng-rhombus-test
Le diagonali si incontrino in $M$. Per il @thm:cng-parallelogram, $AM = CM$. Confronta i triangoli $ABM$ e $CBM$. $AM = CM$, $BM$ è un lato comune, e gli angoli in $M$ sono entrambi retti. Per il criterio LAL, $ABM \cong CBM$, quindi $AB = CB$. I lati opposti di un parallelogramma sono uguali, quindi $CD = AB$ e $DA = BC$. Tutti e quattro i lati sono uguali.
:::

::: hint exr:cng-right-leg
Muovi $ABC$ in modo che $A$ sia in $D$, $C$ sia in $F$, e $B$ vada dalla parte opposta della retta $DF$ rispetto a $E$. Poi guarda il triangolo grande che ottieni.
:::

::: solution exr:cng-right-leg
Usa i Passi 1 e 2 della dimostrazione del @thm:cng-sas con le semirette $AC$ e $DF$. Poiché $AC = DF$, i movimenti portano $A$ in $D$ e $C$ in $F$. Sia $B'$ l'immagine di $B$. Se $B'$ sta dalla stessa parte di $E$ rispetto alla retta $DF$, applica la simmetria assiale rispetto alla retta $DF$.

Gli angoli $DFB'$ e $DFE$ sono entrambi retti, e stanno da parti opposte di $DF$. Quindi hanno per somma $180^\circ$, e $B'$, $F$ ed $E$ stanno su una stessa retta. Inoltre $DB' = AB = DE$, quindi $D$ sta sull'asse del segmento $B'E$, per il @thm:cng-equidistant. La retta $DF$ è perpendicolare alla retta $B'E$, e per la @prop:apl-one-perpendicular-through è l'unica retta perpendicolare passante per $D$. Quindi $DF$ è l'asse del segmento, e $F$ è il punto medio di $B'E$. Quindi $CB = FB' = FE$. Ora $AB = DE$, $BC = EF$ e $CA = FD$, e il criterio LLL dà $ABC \cong DEF$.
:::

::: hint exr:cng-bisector-distance
Guarda i triangoli $OXP$ e $OYP$. Quali coppie di angoli sono uguali? Quale lato hanno in comune?
:::

::: solution exr:cng-bisector-distance
Se $P = O$, allora $PX = PY = 0$. Altrimenti confronta i triangoli $OXP$ e $OYP$. Gli angoli in $O$ sono uguali, perché $OP$ è la bisettrice. Gli angoli in $X$ e in $Y$ sono retti. Il lato $OP$ è comune, e non è compreso tra le due coppie di angoli. Per il criterio AAL dell'@exr:cng-aas, $OXP \cong OYP$. Quindi $PX = PY$.
:::

::: hint exr:cng-square-test
Le diagonali si incontrino in $M$. Dimostra che $MA$, $MB$, $MC$ e $MD$ sono uguali. Poi guarda i quattro triangoli rettangoli attorno a $M$.
:::

::: solution exr:cng-square-test
Le diagonali si incontrino in $M$. Si dimezzano a vicenda e sono uguali, quindi $MA = MB = MC = MD$. I quattro triangoli $AMB$, $BMC$, $CMD$ e $DMA$ hanno angoli retti in $M$ e gli stessi due cateti. Per la @prop:cng-legs sono congruenti, quindi $AB = BC = CD = DA$.

Ciascuno dei quattro triangoli è isoscele con un angolo retto in $M$. Per il @thm:cng-base-angles i suoi altri due angoli sono uguali, e hanno somma $90^\circ$, quindi ciascuno è $45^\circ$. L'angolo di $ABCD$ in $B$ è $\angle ABM + \angle MBC = 45^\circ + 45^\circ = 90^\circ$. Lo stesso vale per gli altri tre angoli. Quindi $ABCD$ ha quattro lati uguali e quattro angoli retti: è un quadrato.
:::
