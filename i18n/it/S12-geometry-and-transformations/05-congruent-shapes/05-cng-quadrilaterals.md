---
title: Congruenza nei quadrilateri
source: content/S12-geometry-and-transformations/05-congruent-shapes/05-cng-quadrilaterals.md
source_hash: "969f5f1f"
translator: agent
reviewed_by: ""
---

In S7 hai incontrato la famiglia dei quadrilateri: il [[parallelogram|parallelogramma]], il [[rectangle|rettangolo]], il [[rhombus|rombo]], il [[kite|aquilone]] e il [[square|quadrato]]. Hai scoperto proprietà dei loro lati, angoli e [[diagonal|diagonali]] piegando e misurando. Ora una diagonale divide ogni figura in due triangoli, e i criteri dimostrano le proprietà.

## Il parallelogramma

In S7, la @prop:shp-para-opposite diceva che i lati opposti di un parallelogramma sono uguali, e anche gli angoli opposti. Il motivo era un ragionamento con un taglio lungo una diagonale e una mezza figura ruotata. Ora abbiamo una dimostrazione.

::: theorem thm:cng-parallelogram (Lati, angoli e diagonali di un parallelogramma)
Sia $ABCD$ un parallelogramma.

1. I lati opposti sono uguali: $AB = CD$ e $BC = DA$.
2. Gli angoli opposti sono uguali: $\angle A = \angle C$ e $\angle B = \angle D$.
3. Le diagonali si dimezzano a vicenda.
:::

La @fig:cng-parallelogram mostra i due passi della dimostrazione.

::: figure fig:cng-parallelogram {fig=s12-cng-parallelogram width=0.8}
(a) La diagonale $AC$ divide il parallelogramma nei triangoli $ABC$ e $CDA$. Un arco e due archi indicano le due coppie di angoli alterni interni. (b) Le diagonali si incontrano in $M$, e ciascuna è divisa in due parti uguali.
:::

::: proof
Parti 1 e 2. La diagonale $AC$ interseca le rette parallele $AB$ e $DC$. Per il @thm:apl-alternate, $\angle BAC = \angle DCA$. Interseca anche le rette parallele $AD$ e $BC$, quindi $\angle BCA = \angle DAC$. I triangoli $ABC$ e $CDA$ hanno il lato comune $AC$ e gli angoli uguali ai suoi estremi. Per il @thm:cng-asa, $ABC \cong CDA$. Quindi $AB = CD$, $BC = DA$ e $\angle B = \angle D$. L'angolo $A$ è la somma degli angoli $BAC$ e $CAD$, e l'angolo $C$ è la somma dei due angoli loro uguali. Quindi $\angle A = \angle C$.

Parte 3. Le diagonali si incontrino in $M$. Confrontiamo i triangoli $ABM$ e $CDM$. Per la Parte 1, $AB = CD$. La diagonale $AC$ dà $\angle BAM = \angle DCM$, e la diagonale $BD$ dà $\angle ABM = \angle CDM$, entrambi per il @thm:apl-alternate. Per il @thm:cng-asa, $ABM \cong CDM$. Quindi $AM = CM$ e $BM = DM$.
:::

È vero anche l'inverso della Parte 1. Se un quadrilatero $ABCD$ ha $AB = CD$ e $BC = DA$, allora $ABC \cong CDA$ per il @thm:cng-sss. Quindi $\angle BAC = \angle DCA$, e il @thm:apl-parallel-test dà $AB \parallel DC$. Allo stesso modo $AD \parallel BC$, quindi $ABCD$ è un parallelogramma.

Esiste un secondo criterio per i parallelogrammi, che usa solo una coppia di lati.

::: proposition prop:cng-para-test (Una coppia di lati uguali e paralleli)
Se un quadrilatero $ABCD$ ha $AB = DC$ e $AB \parallel DC$, allora è un parallelogramma.
:::

::: proof
La diagonale $AC$ interseca le rette parallele $AB$ e $DC$, quindi $\angle BAC = \angle DCA$ per il @thm:apl-alternate. I triangoli $ABC$ e $CDA$ hanno $AB = CD$, il lato comune $AC$, e gli angoli uguali compresi tra essi. Per il @thm:cng-sas, $ABC \cong CDA$. Quindi $\angle BCA = \angle DAC$. Questi sono angoli alterni interni delle rette $BC$ e $AD$ con la trasversale $AC$. Per il @thm:apl-parallel-test, $AD \parallel BC$.
:::

Una traslazione produce un tale quadrilatero. Trasla un segmento $AB$ in $DC$. I segmenti sono uguali, e sono paralleli oppure sulla stessa retta. Se non sono sulla stessa retta, la @prop:cng-para-test mostra che $ABCD$ è un parallelogramma.

## Rettangoli, rombi, aquiloni e quadrati

Un rettangolo ha quattro angoli retti. Due lati opposti sono entrambi perpendicolari a un terzo lato, quindi sono paralleli per il @cor:apl-test-forms. Quindi un rettangolo è un parallelogramma, e il @thm:cng-parallelogram vale per esso.

::: proposition prop:cng-rectangle (Le diagonali di un rettangolo)
Le diagonali di un rettangolo sono uguali.
:::

::: proof
Sia $ABCD$ un rettangolo. Confrontiamo i triangoli $ABC$ e $BAD$. Hanno il lato comune $AB$. Gli angoli in $B$ e in $A$ sono entrambi angoli retti. Inoltre $BC = AD$, perché un rettangolo è un parallelogramma. Per il @thm:cng-sas, $ABC \cong BAD$. Quindi $AC = BD$.
:::

::: proposition prop:cng-kite (Le diagonali di un aquilone)
Sia $ABCD$ un aquilone con $AB = AD$ e $CB = CD$. Allora la retta $AC$ è l'asse del segmento $BD$. Quindi le diagonali si incontrano ad angolo retto, e $AC$ divide $BD$ a metà.
:::

::: proof
Il punto $A$ è equidistante da $B$ e da $D$. Per il @thm:cng-equidistant, $A$ sta sull'asse del segmento $BD$. Lo stesso vale per $C$. Due punti distinti determinano una retta, quindi la retta $AC$ è quell'asse.
:::

Un rombo ha quattro lati uguali. Quindi è un aquilone in due modi, con $AB = AD$ e $CB = CD$, e anche con $BA = BC$ e $DA = DC$. Per la @prop:cng-kite, ogni diagonale è l'asse dell'altra. Inoltre, i suoi lati opposti sono uguali, quindi un rombo è un parallelogramma.

Un quadrato ha quattro angoli retti e quattro lati uguali. Quindi è sia un rettangolo sia un rombo, e ha tutte le proprietà sopra. La @fig:cng-special mostra i tre casi.

::: figure fig:cng-special {fig=s12-cng-special width=0.9}
Un rettangolo con quattro metà uguali delle sue diagonali, un rombo le cui diagonali si incontrano ad angolo retto, e un aquilone $ABCD$ con $AB = AD$ e $CB = CD$.
:::

::: pitfall pit:cng-converse (Una proprietà e il suo inverso)
Le diagonali di un rettangolo sono uguali. Uno studente legge la frase al contrario: «un quadrilatero con diagonali uguali è un rettangolo». Questo è falso. Disegna due segmenti di 6 cm che si incontrano ad angolo retto nel punto medio di uno di essi, a 1 cm da un estremo dell'altro. I quattro estremi formano un aquilone con diagonali uguali, e non ha alcun angolo retto. L'inverso vale solo per un parallelogramma, come mostra l'@exr:cng-rectangle-test.
:::

::: example ex:cng-rhombus (Una diagonale di un rombo)
Un rombo $ABCD$ ha lati di 5 cm, e la sua diagonale $AC$ misura 8 cm. Quanto è lunga la diagonale $BD$?

Passo 1. Le diagonali si incontrano in un punto $M$, ad angolo retto, e si dimezzano a vicenda. Quindi $AM = 4$ cm.

Passo 2. Il triangolo $ABM$ ha un angolo retto in $M$, con $AB = 5$ cm e $AM = 4$ cm. Disegna $AM$, la perpendicolare ad esso in $M$, e un arco di raggio 5 cm con centro in $A$. L'arco incontra la perpendicolare in $B$, e misurando trovi $BM = 3$ cm. Il Capitolo 9 trova questa lunghezza con un calcolo (@thm:pyth-theorem).

Passo 3. Quindi $BD = 2\,BM = 6$ cm.
:::

::: check chk:cng-quadrilaterals
1. In un parallelogramma $ABCD$, $AB = 7$ e $\angle A = 65^\circ$. Trova $CD$ e $\angle C$.
2. Le diagonali di un parallelogramma misurano 10 e 6. Quanto misurano le quattro metà?
3. Ogni rombo è un aquilone? Ogni aquilone è un rombo?
:::
