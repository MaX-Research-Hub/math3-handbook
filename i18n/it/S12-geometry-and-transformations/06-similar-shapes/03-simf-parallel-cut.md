---
title: Una retta parallela a un lato
source: content/S12-geometry-and-transformations/06-similar-shapes/03-simf-parallel-cut.md
source_hash: "574cef40"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra il fatto fondamentale delle omotetie, @prop:simf-basic. Il passo principale è un fatto su un triangolo e una retta, e la sua dimostrazione usa le aree. Euclide lo dimostrò nello stesso modo, nel Libro VI degli *Elementi*.

## Il taglio parallelo

@fig:simf-cut mostra un triangolo $ABC$ e una retta parallela al lato $BC$. La retta taglia il lato $AB$ in $D$ e il lato $AC$ in $E$.

::: figure fig:simf-cut {fig=s12-simf-cut width=0.5}
Il segmento $DE$ è parallelo al lato $BC$. Le frecce indicano i due segmenti paralleli. Qui $D$ ed $E$ si trovano a 0.6 del percorso da $A$ a $B$ e da $A$ a $C$.
:::

::: theorem thm:simf-parallel-cut (Il taglio parallelo)
Nel triangolo $ABC$, sia $D$ un punto tra $A$ e $B$, e sia $E$ un punto tra $A$ e $C$. Se $DE$ è parallelo a $BC$, allora
$$
\frac{AD}{AB} = \frac{AE}{AC}.
$$
:::

La dimostrazione confronta le aree di quattro triangoli. Usa la regola di S7 per l'area di un triangolo: metà del prodotto della base per l'altezza (@prop:cutm-triangle). Due triangoli con la stessa altezza hanno aree proporzionali alle loro basi. Il primo passo è quello della @fig:simf-areas.

::: figure fig:simf-areas {fig=s12-simf-areas width=0.85}
(a) Il triangolo $DBE$ e la sua altezza da $B$ alla retta $DE$. (b) Il triangolo $DCE$ e la sua altezza da $C$ alla retta $DE$. I due triangoli hanno per base $DE$ e la stessa altezza, perché $BC$ è parallelo a $DE$.
:::

::: proof
Passo 1. I triangoli $DBE$ e $DCE$ hanno la stessa area. Hanno la stessa base $DE$. Siano $H$ e $K$ i piedi delle perpendicolari da $B$ e da $C$ alla retta $DE$. Le rette $BH$ e $CK$ sono entrambe perpendicolari a $DE$, quindi sono parallele, per il @cor:apl-two-perpendiculars. La retta $HK$ è la retta $DE$, che è parallela a $BC$. Quindi $BHKC$ è un parallelogramma, e $BH = CK$ per il @thm:cng-parallelogram. Le due altezze sono uguali.

Passo 2. Il segmento $ED$ divide il triangolo $ABE$ nei triangoli $ADE$ e $DBE$. Il segmento $DE$ divide il triangolo $ACD$ nei triangoli $ADE$ e $DCE$. Per il Passo 1, i triangoli $ABE$ e $ACD$ hanno la stessa area.

Passo 3. I triangoli $ADE$ e $ABE$ hanno le basi $AD$ e $AB$ su una stessa retta, e la stessa altezza da $E$ a questa retta. Quindi
$$
\frac{\text{area di } ADE}{\text{area di } ABE} = \frac{AD}{AB}.
$$
 Allo stesso modo, $ADE$ e $ACD$ hanno le basi $AE$ e $AC$ su una stessa retta, e la stessa altezza da $D$:
$$
\frac{\text{area di } ADE}{\text{area di } ACD} = \frac{AE}{AC}.
$$
 I due membri di sinistra sono uguali, per il Passo 2. Quindi $AD \div AB = AE \div AC$.
:::

È vero anche il viceversa. Se una retta taglia due lati nello stesso rapporto, è parallela al terzo lato.

::: proposition prop:simf-converse (Il viceversa del taglio parallelo)
Nel triangolo $ABC$, sia $D$ un punto tra $A$ e $B$, ed $E$ un punto tra $A$ e $C$. Se $AD \div AB = AE \div AC$, allora $DE$ è parallelo a $BC$.
:::

::: proof
Per il @thm:apl-one-parallel esiste una sola retta per $D$ parallela a $BC$. Questa retta entra nel triangolo in $D$, e non può incontrare $BC$, quindi esce dal triangolo attraverso il lato $AC$, in un punto $E'$. Per il @thm:simf-parallel-cut, $AE' \div AC = AD \div AB$, e questo è $AE \div AC$. Quindi $AE' = AE$. I punti $E$ ed $E'$ sono sul segmento $AC$ alla stessa distanza da $A$, quindi $E' = E$. La parallela per $D$ passa per $E$.
:::

## Il terzo lato

Il taglio parallelo dà il rapporto su due lati. Il terzo lato ha lo stesso rapporto. @fig:simf-third-side mostra la retta aggiuntiva della dimostrazione.

::: figure fig:simf-third-side {fig=s12-simf-third-side width=0.5}
La retta per $E$ parallela ad $AB$ incontra $BC$ in $F$. Il quadrilatero $DBFE$ è un parallelogramma, quindi $DE = BF$.
:::

::: corollary cor:simf-third-side (Il terzo lato)
Nel @thm:simf-parallel-cut,
$$
\frac{AD}{AB} = \frac{AE}{AC} = \frac{DE}{BC}.
$$
:::

::: proof
La retta per $E$ parallela ad $AB$ non può incontrare il lato $AB$, quindi esce dal triangolo attraverso il lato $BC$, in un punto $F$. Usiamo il @thm:simf-parallel-cut nel triangolo $CAB$, con la retta $EF$ parallela ad $AB$:
$$
\frac{CF}{CB} = \frac{CE}{CA}.
$$
Allora $BF \div BC = 1 - CF \div CB = 1 - CE \div CA = AE \div AC$. In $DBFE$ il lato $DB$ è parallelo a $FE$, e $DE$ è parallelo a $BF$. Quindi $DBFE$ è un parallelogramma, e $DE = BF$ per il @thm:cng-parallelogram. Quindi $DE \div BC = BF \div BC = AE \div AC$.
:::

Quindi il triangolo $ADE$ è l'immagine di $ABC$ nell'omotetia da $A$ con fattore di scala $k = AD \div AB$. Ogni lato di $ADE$ è $k$ volte il lato corrispondente di $ABC$.

::: example ex:simf-cut-numbers (Trova le lunghezze mancanti)
Nel triangolo $ABC$, il segmento $DE$ è parallelo a $BC$, con $D$ su $AB$ ed $E$ su $AC$. Inoltre $AD = 3$ cm, $DB = 2$ cm, $AC = 10$ cm e $BC = 8$ cm. Trova $AE$ e $DE$.

Passo 1. $AB = 3 + 2 = 5$ cm, quindi $AD \div AB = 3 \div 5 = 0.6$.

Passo 2. Per il @thm:simf-parallel-cut, $AE = 0.6 \times 10 = 6$ cm.

Passo 3. Per il @cor:simf-third-side, $DE = 0.6 \times 8 = 4.8$ cm.
:::

## La dimostrazione del fatto fondamentale

Ora dimostriamo la @prop:simf-basic, in tre passi. L'omotetia abbia centro $O$ e fattore di scala $k$. Quando $k = 1$ nulla si muove, quindi sia $k$ diverso da 1.

Passo 1. Lunghezze e parallele. Siano $A'$ e $B'$ le immagini di $A$ e $B$. Supponiamo prima che $O$, $A$ e $B$ non stiano su una stessa retta, e che $k$ sia maggiore di 1. Allora $A$ è tra $O$ e $A'$, e $B$ è tra $O$ e $B'$, con
$$
\frac{OA}{OA'} = \frac{OB}{OB'} = \frac{1}{k}.
$$
Nel triangolo $OA'B'$, la @prop:simf-converse mostra che $AB$ è parallelo ad $A'B'$, e il @cor:simf-third-side dà $AB \div A'B' = 1 \div k$. Quindi $A'B' = k \times AB$. Quando $k$ è minore di 1, il punto $A'$ è tra $O$ e $A$, il punto $B'$ è tra $O$ e $B$, e gli stessi passi nel triangolo $OAB$ danno $A'B' \div AB = k$.

Se $O$, $A$ e $B$ stanno su una stessa retta, allora $A'$ e $B'$ stanno su di essa. Quando $A$ e $B$ sono sulla stessa semiretta da $O$, con $A$ più vicino, $A'B' = OB' - OA' = k \times OB - k \times OA = k \times AB$. Quando sono su semirette opposte uscenti da $O$, $A'B' = OA' + OB' = k \times AB$.

Passo 2. La regola della griglia. Dimostriamo la @prop:simf-origin. Sia $P = (x, y)$. Se $P$ sta sull'asse $x$, allora $P'$ sta sulla stessa metà dell'asse, a distanza da $O$ moltiplicata per $k$, quindi $P' = (kx, 0)$. I punti sull'asse $y$ si trattano allo stesso modo. Altrimenti sia $X = (x, 0)$, così che $XP$ è verticale. L'omotetia porta $X$ in $X' = (kx, 0)$. Per il Passo 1, $X'P'$ è parallelo ad $XP$, quindi è verticale anch'esso, e $X'P' = k \times XP$. Il punto $P'$ sta sulla semiretta $OP$, dalla stessa parte dell'asse $x$ di $P$. Quindi $P' = (kx, ky)$.

Il Passo 2 usa solo il Passo 1. D'ora in poi possiamo usare la @prop:simf-origin, la @prop:simf-any-centre e la @prop:simf-two-centres.

Passo 3. Segmenti e angoli. Per la @prop:simf-two-centres, l'omotetia da $O$ è l'omotetia da $A$ con lo stesso $k$, seguita da una traslazione. L'omotetia da $A$ porta ogni punto $X$ del segmento $AB$ nel punto della semiretta $AB$ alla distanza $k \times AX$ da $A$. Quindi porta il segmento $AB$ nel segmento $AB_1$ con $AB_1 = k \times AB$. La traslazione porta questo segmento in un segmento, per il @thm:mov-line. Quindi l'immagine del segmento $AB$ è il segmento $A'B'$.

Per un angolo $ABC$, usa il centro $B$ allo stesso modo. L'omotetia da $B$ porta la semiretta $BA$ in sé stessa e la semiretta $BC$ in sé stessa, quindi conserva l'angolo $ABC$. La traslazione conserva ogni angolo, per la @prop:mov-basic. Quindi l'omotetia da $O$ conserva l'angolo $ABC$. Questo completa la dimostrazione.

::: check chk:simf-parallel-cut
1. Nel triangolo $ABC$, $DE$ è parallelo a $BC$, con $D$ su $AB$ ed $E$ su $AC$. Inoltre $AD = 2$, $AB = 6$ e $AC = 9$. Trova $AE$.
2. Nello stesso triangolo, $BC = 12$. Trova $DE$.
3. Perché i triangoli $DBE$ e $DCE$ nella dimostrazione del @thm:simf-parallel-cut hanno la stessa area?
:::
