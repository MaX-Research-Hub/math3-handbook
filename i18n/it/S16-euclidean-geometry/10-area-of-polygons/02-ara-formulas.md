---
title: Il parallelogramma, il triangolo e il trapezio
source: content/S16-euclidean-geometry/10-area-of-polygons/02-ara-formulas.md
source_hash: "10acac1b"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra le tre formule di S7, Capitolo 7, dall'Assioma 7. Le dimostrazioni usano solo i Capitoli da 1 a 5. Non usano triangoli simili, il teorema di Talete né il teorema di Pitagora, perché le dimostrazioni di quei fatti nei Capitoli 6 e 7 usavano le formule che dimostriamo qui.

## Base e altezza

Sia $ABCD$ un parallelogramma e prendiamo il lato $AB$ come sua base. Il lato opposto $DC$ sta su una retta parallela ad $AB$. Per il @cor:pgm-parallel-segments, tutti i segmenti perpendicolari alla retta $AB$ con un estremo su ciascuna delle due rette hanno la stessa lunghezza. Questa lunghezza è l'altezza del parallelogramma rispetto alla base $AB$. È la distanza da un qualunque punto della retta $DC$ alla retta $AB$ (@def:iso-distance-to-line).

Per un triangolo $ABC$ con base $AB$, l'altezza è la distanza dal vertice opposto $C$ alla retta $AB$. Il piede della perpendicolare può cadere fuori dal segmento $AB$, quando il triangolo ha un angolo ottuso in $A$ o in $B$. Ciascun lato può essere la base, quindi un triangolo ha tre altezze.

## Il parallelogramma

::: theorem thm:ara-parallelogram (L'area di un parallelogramma)
Un parallelogramma con base $b$ e altezza $h$ ha area $bh$.
:::

::: proof
Sia $ABCD$ il parallelogramma con base $AB = b$. Se il suo angolo in $A$ è retto, è un rettangolo, e l'Assioma 7 (d) dà l'area $bh$. Altrimenti uno degli angoli in $A$ e $B$ è acuto, e chiamiamo i vertici in modo che l'angolo in $A$ sia acuto, come nella @fig:ara-parallelogram.

Siano $D'$ e $C'$ i piedi delle perpendicolari da $D$ e $C$ alla retta $AB$. I segmenti $DD'$ e $CC'$ hanno lunghezza $h$, e sono paralleli, perché entrambi perpendicolari alla retta $AB$ (@thm:pll-alternate-parallel). Quindi $D'C'CD$ è un parallelogramma con angoli retti in $D'$ e $C'$, cioè un rettangolo, e il suo lato $D'C'$ è uguale a $DC = AB = b$ (@thm:pgm-properties). I triangoli rettangoli $AD'D$ e $BC'C$ hanno $AD = BC$ (@thm:pgm-properties) e $DD' = CC' = h$, quindi sono congruenti per il caso IC (@thm:iso-rhs). Per l'Assioma 7 (b) hanno la stessa area; chiamiamola $t$.

Ora guarda il trapezio $AC'CD$ nella figura. Il segmento $BC$ lo taglia nel parallelogramma $ABCD$ e nel triangolo $BC'C$. Il segmento $DD'$ lo taglia nel triangolo $AD'D$ e nel rettangolo $D'C'CD$. I pezzi non si sovrappongono, quindi l'Assioma 7 (c) dà
$$ \operatorname{area}(ABCD) + t = \operatorname{area}(AC'CD) = t + bh , $$
e $\operatorname{area}(ABCD) = bh$.
:::

::: figure fig:ara-parallelogram {fig=s16-ara-parallelogram width=0.9}
Il parallelogramma $ABCD$ con il triangolo $BC'C$ forma il trapezio $AC'CD$, e allo stesso modo il rettangolo $D'C'CD$ con il triangolo congruente $AD'D$. (a) Un parallelogramma che poggia un po' storto. (b) Uno che poggia molto storto: $D'$ è oltre $B$, i due triangoli si sovrappongono, e la dimostrazione non cambia.
:::

La dimostrazione è la figura del taglia-e-incolla di S7 scritta con cura. Lì il triangolo $AD'D$ viene ritagliato e spostato all'altro estremo. Quella figura funziona solo quando $D'$ cade tra $A$ e $B$. Qui aggiungiamo un triangolo invece di spostarne uno, e il caso della @fig:ara-parallelogram (b) non richiede lavoro supplementare.

## Il triangolo

::: theorem thm:ara-triangle (L'area di un triangolo)
Un triangolo con base $b$ e altezza $h$ rispetto a quella base ha area $\tfrac12 bh$.
:::

::: proof
Sia $ABC$ il triangolo con base $AB = b$, e sia $M$ il punto medio di $BC$. Prolunga la mediana $AM$ oltre $M$ fino al punto $D$ con $MD = AM$ (Assioma 2), come nella @fig:ara-triangle (a). Le diagonali $AD$ e $BC$ del quadrilatero $ABDC$ si dividono a metà in $M$, quindi $ABDC$ è un parallelogramma per il @thm:pgm-tests (c). Il suo lato $CD$ è parallelo ad $AB$, quindi la sua altezza rispetto alla base $AB$ è la distanza da $C$ alla retta $AB$, che è $h$. Per il @thm:ara-parallelogram la sua area è $bh$.

Per il @lem:pgm-convex e il @lem:pgm-diagonals, $A$ e $D$ stanno da parti opposte della retta $BC$, quindi la diagonale $BC$ taglia il parallelogramma nei triangoli $ABC$ e $DCB$, che non si sovrappongono. Questi triangoli sono congruenti per il criterio LLL, perché $AB = DC$ e $AC = DB$ (@thm:pgm-properties) e $BC$ è comune. Per l'Assioma 7 (b) e (c), ciascuno ha metà dell'area del parallelogramma, $\tfrac12 bh$.
:::

::: figure fig:ara-triangle {fig=s16-ara-triangle width=0.85}
(a) Il triangolo $ABC$ è metà del parallelogramma $ABDC$, le cui diagonali si dividono a metà in $M$. (b) In un triangolo con angolo ottuso in $B$, l'altezza rispetto alla base $AB$ cade fuori dal segmento $AB$. La dimostrazione non usa affatto il piede dell'altezza.
:::

Un triangolo ha tre basi e tre altezze, e il teorema vale per ciascuna coppia. Tre espressioni di un numero devono essere uguali, e questo dà un fatto sulle lunghezze che a prima vista non ha nulla a che fare con l'area.

::: corollary cor:ara-heights (Lati e altezze)
In un triangolo con lati $a$, $b$, $c$ e altezze $h_a$, $h_b$, $h_c$ rispetto a questi lati,
$$ a h_a = b h_b = c h_c . $$
Quindi il lato più lungo ha l'altezza più corta.
:::

::: example ex:ara-heights (Tre altezze)
Un triangolo ha lati $AB = 10$, $BC = 8$ e $CA = 6$, in centimetri, e l'altezza da $C$ ad $AB$ è $4.8$ cm. La sua area è $\tfrac12 \cdot 10 \cdot 4.8 = 24$ cm². L'altezza relativa a $BC$ è $2 \cdot 24 / 8 = 6$ cm e quella relativa a $CA$ è $2 \cdot 24 / 6 = 8$ cm. L'altezza relativa a $BC$ coincide con il lato $CA$ e quella relativa a $CA$ coincide con il lato $BC$: il triangolo ha un angolo retto in $C$.
:::

## Il trapezio

::: theorem thm:ara-trapezoid (L'area di un trapezio)
Un trapezio con lati paralleli $a$ e $c$ e distanza $h$ tra loro ha area $\tfrac12 (a + c) h$.
:::

::: proof
Sia $ABCD$ il trapezio con $AB \parallel DC$, $AB = a$ e $DC = c$. Un trapezio i cui lati non si incrociano è convesso; lo prendiamo dalla figura. Quindi per il @lem:pgm-diagonals la diagonale $AC$ lo taglia nei triangoli $ABC$ e $ACD$, che non si sovrappongono (@fig:ara-trapezoid). Il triangolo $ABC$ ha base $AB = a$, e la sua altezza è la distanza da $C$ alla retta $AB$, che è $h$. Il triangolo $ACD$ ha base $DC = c$, e la sua altezza è la distanza da $A$ alla retta $DC$, che è di nuovo $h$ (@cor:pgm-parallel-segments). Per il @thm:ara-triangle e l'Assioma 7 (c),
$$ \operatorname{area}(ABCD) = \tfrac12 ah + \tfrac12 ch = \tfrac12 (a + c) h . $$
:::

::: figure fig:ara-trapezoid {fig=s16-ara-trapezoid width=0.5}
La diagonale $AC$ taglia il trapezio in due triangoli con basi $a$ e $c$ e la stessa altezza $h$.
:::

Un parallelogramma è un trapezio con $c = a$, e la formula dà $\tfrac12 (a + a) h = ah$. Un triangolo è il caso limite $c = 0$, che dà $\tfrac12 ah$. Il fattore $\tfrac12 (a + c)$ è la media dei lati paralleli. È anche la lunghezza del corda dei punti medi del trapezio (@exr:pgm-trapezoid-midsegment), quindi l'area è la corda dei punti medi per l'altezza.

::: proposition prop:ara-diagonals (Diagonali perpendicolari)
Un quadrilatero convesso le cui diagonali sono perpendicolari e hanno lunghezze $d_1$ e $d_2$ ha area $\tfrac12 d_1 d_2$. In particolare questo vale per ogni rombo e ogni aquilone convesso.
:::

::: proof
Siano le diagonali $AC = d_1$ e $BD = d_2$ che si incontrano in $O$ (@lem:pgm-diagonals). La diagonale $AC$ taglia il quadrilatero nei triangoli $ABC$ e $ACD$ con base comune $AC$. Le loro altezze rispetto a questa base sono $BO$ e $OD$, perché $BD$ è perpendicolare ad $AC$. Quindi l'area è $\tfrac12 d_1 \cdot BO + \tfrac12 d_1 \cdot OD = \tfrac12 d_1 (BO + OD) = \tfrac12 d_1 d_2$.
:::

::: remark rem:ara-promise (Le promesse dei Capitoli 6 e 7)
Le dimostrazioni in questa sezione hanno usato l'Assioma 7 e i Capitoli da 1 a 5, nient'altro. Quindi la dimostrazione del teorema di Talete nel Capitolo 6, che si basa sul @thm:ara-triangle, ora si basa sugli assiomi. Lo stesso vale per le dimostrazioni di Euclide e Garfield nel Capitolo 7: i quattro fatti che la @sec:pyt-euclid ha elencato sono l'Assioma 7 (b), (c), (d) e il @thm:ara-triangle, e la dimostrazione di Garfield aggiunge il @thm:ara-trapezoid. D'ora in poi possiamo usare i triangoli simili e il teorema di Pitagora con l'area con la stessa libertà di prima.
:::

::: check chk:ara-formulas
1. Un parallelogramma ha lati di 10 cm e 6 cm, e l'altezza rispetto al lato di 10 cm è 4 cm. Trova la sua area e la sua altezza rispetto al lato di 6 cm.
2. Un trapezio ha lati paralleli di 7 cm e 13 cm e area 60 cm². A che distanza sono i lati paralleli?
3. Nella dimostrazione del @thm:ara-triangle, quale fatto mostra che i triangoli $ABC$ e $DCB$ non si sovrappongono?
:::
