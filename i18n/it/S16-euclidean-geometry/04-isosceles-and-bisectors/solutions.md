---
title: Soluzioni
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/solutions.md
source_hash: "ceb10649"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:iso-converse
1. $\angle X = \angle Z$, quindi i lati opposti sono uguali: $YZ = XY$. $\angle Y = 180^\circ - 144^\circ = 36^\circ$.
2. $180^\circ - 2 \cdot 35^\circ = 110^\circ$.
3. $4x + 40 = 180$, quindi $x = 35$ e gli angoli sono $70^\circ$, $70^\circ$ e $40^\circ$. Due angoli sono uguali, quindi il triangolo è isoscele per il @thm:iso-converse.
4. Per la @prop:iso-apex-line, la bisettrice di $\angle A$ è la retta passante per il punto medio di $BC$ ed è perpendicolare a $BC$. Quindi $BD = 5$ cm e $\angle ADB = 90^\circ$.
:::

::: answer chk:iso-larger-side
1. $\angle C = 180^\circ - 72^\circ - 54^\circ = 54^\circ$. L'angolo maggiore è $\angle A$, quindi il lato più lungo è $BC$. Poiché $\angle B = \angle C$, i lati $AC$ e $AB$ sono uguali.
2. L'angolo opposto al lato 8.
3. $KL = LM$, quindi $\angle M = \angle K$ (gli angoli opposti a $KL$ e $LM$). Il lato più lungo è $KM = 9$, quindi l'angolo maggiore è $\angle L$.
:::

::: answer chk:iso-triangle-inequality
1. Sì: $6 + 7 = 13 > 12$. No: $6 + 7 = 13$ non è maggiore di 13.
2. $7 - 3 < x < 7 + 3$, quindi $x$ vale 5, 6, 7, 8 o 9.
3. $AB + BC = AC$, quindi i tre punti sono allineati e $B$ è compreso tra $A$ e $C$.
:::

::: answer chk:iso-shortest
1. No: per il @thm:iso-shortest ogni segmento da $P$ a $\ell$ è lungo almeno 5 cm. No: solo il segmento fino al piede è lungo 5 cm, gli altri sono più lunghi.
2. Sì, per il criterio IC (@thm:iso-rhs).
3. Sì, per il criterio LAL: l'angolo retto è compreso tra i due cateti. Fa' corrispondere il cateto da 5 cm dell'uno al cateto da 5 cm dell'altro.
:::

::: answer chk:iso-perp-bisector
1. $MA = 5$ cm, e $\angle PMA = 90^\circ$ per il @thm:iso-perp-bisector.
2. La circonferenza di centro $O$ e raggio 3 cm.
3. $90^\circ$, perché la retta $PQ$ è l'asse del segmento $AB$ (@cor:iso-two-points).
:::

::: answer chk:iso-angle-bisector
1. 4 cm, per il @thm:iso-angle-bisector (a).
2. $35^\circ$. L'angolo è minore di $90^\circ$, quindi i piedi cadono sui lati (@exr:iso-feet-on-arms) e, per il @thm:iso-angle-bisector (b), $P$ sta sulla bisettrice.
3. Dimostra che i piedi cadono sui lati: un triangolo non può avere un angolo retto e un angolo ottuso.
:::

## Esercizi

::: solution exr:iso-find-angles
(a) $\angle R = 180^\circ - 40^\circ - 70^\circ = 70^\circ = \angle Q$. I lati opposti a $Q$ e $R$ sono uguali: $PR = PQ$ (@thm:iso-converse).

(b) $2\angle C + 2\angle C + \angle C = 180^\circ$, quindi $\angle C = 36^\circ$ e $\angle A = \angle B = 72^\circ$. I lati opposti ad $A$ e $B$ sono uguali: $BC = AC$.

(c) $\angle X = 180^\circ - 120^\circ = 60^\circ$ (angoli adiacenti), quindi $\angle Z = 60^\circ$. Tutti e tre gli angoli sono uguali e il triangolo è equilatero per il @cor:iso-equilateral.
:::

::: solution exr:iso-order-sides
(a) $\angle C = 70^\circ$. Per il @thm:iso-larger-side, l'ordine dei lati è l'ordine degli angoli opposti: $BC < AC < AB$.

(b) L'angolo opposto a $DE$ è $\angle F$, quello opposto a $EF$ è $\angle D$, quello opposto a $DF$ è $\angle E$. Quindi $\angle F < \angle D < \angle E$.
:::

::: solution exr:iso-which-lengths
(a) No, $4 + 5 < 10$. Non esistono tre punti con queste distanze, perché $AB + BC \ge AC$ per tutti i punti. (b) Sì, $6 + 6 > 11$. (c) No, $1.5 + 2.5 = 4$: i punti sono allineati e il punto con le distanze 1.5 e 2.5 dagli altri è compreso tra loro. (d) Sì, $7 + 24 > 25$.
:::

::: solution exr:iso-isosceles-third
Per il @cor:iso-difference, $9 < x < 21$, quindi $x$ è uno degli 11 numeri da 10 a 20. Se il triangolo è isoscele, $x$ vale 6 o 15, e solo 15 è ammissibile. Il perimetro è $6 + 15 + 15 = 36$ cm.
:::

::: solution exr:iso-locus-words
(a) I punti stanno sull'asse del segmento $AB$ e sulla circonferenza di raggio 5 cm di centro $A$. Sono due punti, uno da ogni parte di $AB$, ciascuno a 4 cm dal punto medio di $AB$ (per il teorema di Pitagora, $\sqrt{25 - 9} = 4$).

(b) Due rette parallele a $\ell$, una per parte, ciascuna a distanza 2 cm.

(c) La bisettrice dell'angolo retto, senza il vertice, per il @thm:iso-angle-bisector e l'@exr:iso-feet-on-arms.
:::

::: solution exr:iso-true-false
(a) Vero: due angoli sono uguali (@thm:iso-converse). (b) Vero: $AB$ è opposto ad $\angle C$ e $AC$ è opposto ad $\angle B$ (@thm:iso-larger-side). (c) Vero, per il @cor:iso-longest-side. (d) Falso: l'angolo maggiore è opposto al lato più lungo, 5.
:::

::: solution exr:iso-distance-numbers
(a) No: ogni segmento da $P$ a $\ell$ è lungo almeno 6 cm (@thm:iso-shortest). Per 6 cm c'è un solo punto, il piede $F$. Per 10 cm ce ne sono due, uno per parte rispetto a $F$ (@ex:iso-rhs-use mostra che sono equidistanti da $F$).

(b) $FQ = \sqrt{10^2 - 6^2} = 8$ cm.
:::

::: solution exr:iso-apex-bisector
Sia $X$ un punto sulla semiretta opposta a $AB$, in modo che $\angle XAC$ sia l'angolo esterno in $A$, e sia $AY$ la sua bisettrice, con $AY \parallel BC$. Allora $\angle YAC = \angle C$ (angoli alterni) e $\angle XAY = \angle B$ (angoli corrispondenti), per il @thm:pll-parallel-alternate. Poiché $\angle XAY = \angle YAC$, si ha $\angle B = \angle C$, e $AB = AC$ per il @thm:iso-converse.
:::

::: solution exr:iso-equal-altitudes
I triangoli $BEC$ e $CFB$ hanno angoli retti in $E$ e $F$, l'ipotenusa comune $BC$ e $BE = CF$. Per il @thm:iso-rhs, con $B \leftrightarrow C$, $E \leftrightarrow F$, $C \leftrightarrow B$, sono congruenti. Quindi $\angle ECB = \angle FBC$. Poiché $E$ sta sul segmento $AC$ e $F$ su $AB$, ciò significa $\angle C = \angle B$, e $AB = AC$ per il @thm:iso-converse.
:::

::: solution exr:iso-converse-alt
Sia $\angle B = \angle C$ e supponi $AB \ne AC$; diciamo $AC > AB$ (l'altro caso è identico con $B$ e $C$ scambiati). Per il @thm:iso-larger-side (a), $\angle B > \angle C$, una contraddizione. Quindi $AB = AC$.

La dimostrazione del @thm:iso-larger-side (a) usa l'Assioma 2, il teorema sugli angoli alla base, la disuguaglianza dell'angolo esterno e l'Assioma 4 (c). Non usa il @thm:iso-converse, quindi la nuova dimostrazione non è circolare.
:::

::: solution exr:iso-hypotenuse
$AB > AC$ e $AB > BC$ per il @cor:iso-longest-side. $AB < AC + BC$ è la disuguaglianza triangolare. Sommando $AC < AB$ e $BC < AB$ si ottiene $AC + BC < 2AB$.
:::

::: solution exr:iso-cevian-shorter
Gli angoli $\angle ADB$ e $\angle ADC$ formano una coppia di angoli adiacenti, quindi uno di essi è almeno di $90^\circ$. Se $\angle ADB \ge 90^\circ$, è l'angolo maggiore di $\triangle ADB$, quindi $AB > AD$ per il @cor:iso-longest-side (o per il @thm:iso-larger-side se è di $90^\circ$). Se $\angle ADC \ge 90^\circ$, allora nello stesso modo $AC > AD$, e $AB > AC > AD$.
:::

::: solution exr:iso-quadrilateral-diagonals
Nei triangoli $OAB$, $OBC$, $OCD$ e $ODA$, la disuguaglianza triangolare dà $AB < OA + OB$, $BC < OB + OC$, $CD < OC + OD$ e $DA < OD + OA$. Sommando, $p < 2(OA + OC) + 2(OB + OD) = 2(AC + BD)$, perché $O$ è compreso tra $A$ e $C$ e tra $B$ e $D$.

Nei triangoli $ABC$, $ACD$, $ABD$ e $BCD$: $AC < AB + BC$, $AC < CD + DA$, $BD < AB + DA$ e $BD < BC + CD$. Sommando, $2(AC + BD) < 2p$.
:::

::: solution exr:iso-half-perimeter
La disuguaglianza triangolare nei triangoli $PAB$, $PBC$ e $PCA$ dà $PA + PB > AB$, $PB + PC > BC$ e $PC + PA > CA$. Sommando, $2(PA + PB + PC) > AB + BC + CA$.
:::

::: solution exr:iso-three-villages
Supponi che due punti distinti $P \ne Q$ siano entrambi equidistanti da $A$, $B$ e $C$. Per il @cor:iso-two-points, la retta $PQ$ è l'asse del segmento $AB$ e anche quello di $BC$. Quindi le rette $AB$ e $BC$ sono entrambe perpendicolari a $PQ$ e passano entrambe per $B$. Per il @thm:pll-perpendicular-exists esiste una sola retta di questo tipo, quindi $A$, $B$ e $C$ stanno su un'unica retta. Questo contraddice l'ipotesi.
:::

::: solution exr:iso-find-error
La prima frase dà per buono che $m$ passa per $P$. Questo è proprio ciò che si deve dimostrare, quindi la dimostrazione è circolare (@pit:prf-circular). Inoltre la dimostrazione mostra che $PA = PB$, il che era un'ipotesi. Una dimostrazione corretta è la seconda metà della dimostrazione del @thm:iso-perp-bisector: unisci $P$ al punto medio $M$, dimostra che $\triangle PMA \cong \triangle PMB$ per il criterio LLL e concludi che $PM \perp AB$.
:::

::: solution exr:iso-feet-on-arms
Poiché $P$ è interno, $\angle AOP < \angle AOB \le 90^\circ$ per l'Assioma 4 (c). Se $F = O$, allora $\angle AOP = 90^\circ$, il che è falso. Se $F$ sta sulla semiretta opposta a $OA$, allora $\angle POF = 180^\circ - \angle AOP > 90^\circ$, e $\triangle POF$ ha un angolo retto in $F$ e un angolo ottuso in $O$, contro il @thm:pll-angle-sum. Quindi $F$ sta sulla semiretta $OA$ e $F \ne O$.
:::

::: hint exr:iso-two-lines-locus
Siano $F$ e $G$ i piedi su $\ell_1$ e $\ell_2$. Prima dimostra che $F \ne O$ e $G \ne O$ quando $PF = PG$. Poi usa il criterio IC nei triangoli $OFP$ e $OGP$.
:::

::: solution exr:iso-two-lines-locus
Siano $F$ e $G$ i piedi delle perpendicolari da $P$ a $\ell_1$ e $\ell_2$.

Supponi che la retta $OP$ divide a metà uno dei quattro angoli. La retta $OP$ è formata da due semirette opposte. Se una di esse divide a metà un angolo, l'altra divide a metà l'angolo opposto al vertice, per il @thm:prf-vertical-angles. Quindi la semiretta $OP$ divide a metà uno dei quattro angoli, e il @thm:iso-angle-bisector (a) dà $PF = PG$.

Viceversa, sia $PF = PG$. Il punto $P$ non sta su nessuna delle due rette: se $P$ stesse su $\ell_1$, allora $PF = 0 = PG$ e $P$ starebbe su entrambe le rette, quindi $P = O$. Quindi $P$ è interno a uno dei quattro angoli. Siano $r_1$ su $\ell_1$ e $r_2$ su $\ell_2$ i suoi lati, sia $\theta$ la sua misura e sia $a$ l'angolo tra $r_1$ e la semiretta $OP$. Per l'Assioma 4 (c), l'angolo tra la semiretta $OP$ e $r_2$ è $\theta - a$. Se $F$ sta su $r_1$, allora $\angle FOP = a$; se $F$ sta sulla semiretta opposta, allora $\angle FOP = 180^\circ - a$ (una coppia di angoli adiacenti). Allo stesso modo, $\angle GOP$ vale $\theta - a$ oppure $180^\circ - \theta + a$.

I piedi sono diversi da $O$: se $F = O$, allora $PG = PF = PO$, quindi $G = O$ per il @thm:iso-shortest, e entrambe le rette sarebbero perpendicolari a $OP$ in $O$, contro il @thm:prf-perpendicular-unique. Quindi i triangoli rettangoli $OFP$ e $OGP$ esistono. Hanno l'ipotenusa comune $OP$ e $PF = PG$, quindi sono congruenti per il @thm:iso-rhs, e $\angle FOP = \angle GOP$. Dei quattro casi, due danno $\theta = 180^\circ$, il che è falso. Gli altri due danno $a = \theta - a$ e $180^\circ - a = 180^\circ - \theta + a$. Entrambi dicono $\theta = 2a$, quindi la semiretta $OP$ divide a metà l'angolo tra $r_1$ e $r_2$.
:::

::: hint exr:iso-inside-point
Usa due volte la disuguaglianza triangolare, in $\triangle PDC$ e in $\triangle BAD$.
:::

::: solution exr:iso-inside-point
In $\triangle PDC$, $PC < PD + DC$. Quindi
$$PB + PC < PB + PD + DC = BD + DC,$$
poiché $P$ è compreso tra $B$ e $D$. In $\triangle BAD$, $BD < BA + AD$. Quindi
$$BD + DC < BA + AD + DC = AB + AC,$$
poiché $D$ è compreso tra $A$ e $C$. Mettendo insieme, $PB + PC < AB + AC$. È la Proposizione I.21 di Euclide.
:::

::: hint exr:iso-ssa-larger
Se $AC < DF$, scegli $G$ sulla semiretta $DF$ con $DG = AC$ e considera $\triangle EGF$.
:::

::: solution exr:iso-ssa-larger
Se $AC = DF$, i triangoli sono congruenti per LAL. Supponi $AC \ne DF$, diciamo $AC < DF$ (l'altro caso è identico con i triangoli scambiati). Sulla semiretta $DF$ scegli $G$ con $DG = AC$; allora $G$ è compreso tra $D$ e $F$. Per il criterio LAL, $\triangle ABC \cong \triangle DEG$, quindi $EG = BC = EF$. Nel triangolo isoscele $\triangle EGF$ gli angoli alla base $\angle EGF$ e $\angle EFG$ sono uguali e la loro somma è minore di $180^\circ$, quindi $\angle EGF < 90^\circ$. Allora $\angle EGD = 180^\circ - \angle EGF > 90^\circ$, e in $\triangle DEG$ il lato $DE$ opposto a questo angolo è il più lungo (@cor:iso-longest-side): $DE > EG$. Ciò dice $AB > BC$, contro $BC \ge AB$. Quindi $AC = DF$.
:::

::: hint exr:iso-polygon-inequality
Usa l'induzione su $n$, e la disuguaglianza $AB + BC \ge AC$ per tre punti qualsiasi.
:::

::: solution exr:iso-polygon-inequality
Per $n = 2$ entrambi i membri valgono $A_1A_2$. Supponi la tesi valida per $n$ punti e prendi $n + 1$ punti. Per la tesi applicata ad $A_1, \ldots, A_n$,
$$A_1A_n \le A_1A_2 + \cdots + A_{n-1}A_n.$$
Per tre punti qualsiasi, $A_1A_{n+1} \le A_1A_n + A_nA_{n+1}$: questa è la disuguaglianza triangolare quando i punti non sono allineati, e segue dall'assioma del righello (Assioma 2) quando lo sono. Quindi
$$A_1A_{n+1} \le A_1A_2 + \cdots + A_{n-1}A_n + A_nA_{n+1}.$$
:::

::: hint exr:iso-heron-reflection
Rifletti $B$ rispetto a $\ell$: sia $H$ il piede della perpendicolare da $B$, e $B'$ il punto sulla semiretta opposta a $HB$ con $HB' = HB$. Allora $XB = XB'$ per ogni $X$ su $\ell$.
:::

::: solution exr:iso-heron-reflection
Siano $H$ e $B'$ come nell'esercizio. La retta $\ell$ è perpendicolare a $BB'$ nel suo punto medio $H$, quindi è l'asse del segmento $BB'$, e $XB = XB'$ per ogni $X$ di $\ell$ (@thm:iso-perp-bisector). I punti $A$ e $B'$ stanno da parti opposte di $\ell$, quindi il segmento $AB'$ incontra $\ell$ in un punto $X_0$ (Assioma 3). Per ogni $X$ di $\ell$,
$$AX + XB = AX + XB' \ge AB' = AX_0 + X_0B' = AX_0 + X_0B,$$
e la disuguaglianza è stretta a meno che $X$ non stia sul segmento $AB'$, cioè a meno che $X = X_0$. Quindi $X_0$ è il punto migliore. In $X_0$ le rette $X_0A$ e $X_0B$ formano angoli uguali con $\ell$: l'angolo di incidenza è uguale all'angolo di riflessione.
:::

::: hint exr:iso-median-half-sum
Prolunga $AM$ oltre $M$ fino a $D$ con $MD = AM$, e confronta $\triangle AMB$ con $\triangle DMC$.
:::

::: solution exr:iso-median-half-sum
Scegli $D$ sulla semiretta opposta a $MA$ con $MD = MA$. I triangoli $AMB$ e $DMC$ hanno $MA = MD$, $MB = MC$ e angoli uguali in $M$ (angoli opposti al vertice, @thm:prf-vertical-angles). Per il criterio LAL sono congruenti, quindi $DC = AB$. Il punto $C$ non sta sulla retta $AD$, perché quella retta incontra la retta $BC$ solo in $M$. In $\triangle ACD$, $AD < AC + CD$, cioè $2AM < AC + AB$.
:::

::: hint exr:iso-hinge
Trasporta $\triangle DEF$ su $AB$: prendi $G$ dalla stessa parte di $C$ rispetto ad $AB$ con $\angle BAG = \angle EDF$ e $AG = AC$. La bisettrice di $\angle GAC$ incontra $BC$ in $K$: dimostra che $KG = KC$.
:::

::: solution exr:iso-hinge
Per gli Assiomi 4 (b) e 2, scegli $G$ dalla stessa parte di $C$ rispetto alla retta $AB$ con $\angle BAG = \angle D$ e $AG = DF = AC$. Poiché $\angle BAG < \angle BAC$, la semiretta $AG$ è interna all'angolo $\angle BAC$, e $G \ne C$. Per il criterio LAL, $\triangle ABG \cong \triangle DEF$, quindi $BG = EF$.

La bisettrice di $\angle GAC$ è interna all'angolo $\angle BAC$, quindi incontra il segmento $BC$ in un punto $K$. I triangoli $AGK$ e $ACK$ hanno $AG = AC$, il lato comune $AK$ e angoli uguali in $A$, quindi sono congruenti per il criterio LAL, e $KG = KC$. Allora
$$BC = BK + KC = BK + KG \ge BG = EF.$$
L'uguaglianza richiederebbe $K$ sul segmento $BG$. Allora $G$ starebbe sulla retta $BC$, sulla semiretta $KC$, con $KG = KC$, quindi $G = C$, il che è falso. Quindi $BC > EF$.

L'inverso: se $AB = DE$, $AC = DF$ e $BC > EF$, allora $\angle A > \angle D$. Se $\angle A = \angle D$, il criterio LAL dà $BC = EF$; se $\angle A < \angle D$, il teorema dà $BC < EF$. Entrambi contraddicono $BC > EF$.
:::

::: hint exr:iso-steiner-lehmus
Supponi $\angle B > \angle C$. In $\triangle DBC$ e $\triangle ECB$, usa l'@exr:iso-hinge per ottenere $CD > BE$. Poi scegli $F$ in modo che $BDFE$ sia un parallelogramma (Capitolo 5), così che $DF = BE$ ed $EF = BD = CE$. Confronta gli angoli dei triangoli $CEF$ e $CDF$ in $C$ e in $F$, e usa il @thm:iso-larger-side per ottenere $CD < DF = BE$, una contraddizione.
:::
