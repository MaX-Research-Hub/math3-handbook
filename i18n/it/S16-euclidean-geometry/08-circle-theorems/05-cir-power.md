---
title: Corde incidenti e potenza di un punto
source: content/S16-euclidean-geometry/08-circle-theorems/05-cir-power.md
source_hash: "60bb2c75"
translator: agent
reviewed_by: ""
---

Due corde di una circonferenza si intersecano in un punto $P$. Ciascuna corda viene divisa in due pezzi. Misurali in alcuni disegni: i pezzi cambiano, ma il prodotto dei due pezzi di una corda è sempre uguale al prodotto per l'altra. Triangoli simili (Capitolo 6) spiegano questo fatto.

::: theorem thm:cir-intersecting-chords (Corde incidenti)
Siano $AB$ e $CD$ due corde di una circonferenza che si intersecano in un punto $P$, tale che $P$ sia compreso tra $A$ e $B$ e tra $C$ e $D$. Allora
$$PA \cdot PB = PC \cdot PD.$$
:::

La @fig:cir-power (a) mostra le due corde.

::: figure fig:cir-power {fig=s16-cir-power width=1.0}
(a) Corde incidenti: $\triangle PAC \sim \triangle PDB$, quindi $PA \cdot PB = PC \cdot PD$. (b) Due secanti da un punto esterno: $PA \cdot PB = PC \cdot PD$. (c) Una tangente e una secante: $PT^2 = PA \cdot PB$.
:::

::: proof
Guarda i triangoli $PAC$ e $PDB$ nella @fig:cir-power (a). Gli angoli $\angle APC$ e $\angle DPB$ sono angoli opposti al vertice, quindi sono uguali (per il @thm:prf-vertical-angles).

I punti $A$ e $D$ stanno dalla stessa parte della retta $BC$. Infatti $A$ sta sulla semiretta $BP$, perché $P$ è compreso tra $A$ e $B$, e $D$ sta sulla semiretta $CP$, perché $P$ è compreso tra $C$ e $D$. Per il @lem:prf-ray-one-side entrambi stanno dal lato di $P$. Quindi per il @cor:cir-same-arc gli angoli alla circonferenza $\angle BAC$ e $\angle BDC$ sulla corda $BC$ sono uguali, cioè $\angle PAC = \angle PDB$.

Per il criterio AA (per il @thm:smr-aa), $\triangle PAC \sim \triangle PDB$, con $P \to P$, $A \to D$, $C \to B$. I rapporti tra i lati corrispondenti sono uguali: $PA : PD = PC : PB$. Moltiplicando in croce si ottiene $PA \cdot PB = PC \cdot PD$.
:::

::: example ex:cir-arch (Il raggio di un arco)
Un arco in pietra sopra una strada è una parte di circonferenza. L'arco è largo 24 m a livello del suolo e alto 4 m in corrispondenza del punto più elevato. Trova il suo raggio. Siano $A$ e $B$ gli estremi dell'arco e sia $M$ il punto medio di $AB$. La retta passante per $M$ perpendicolare ad $AB$ passa per il centro (per il @thm:cir-chord-perp) e interseca la circonferenza nel vertice $T$ dell'arco e in un punto $S$ sotto la strada, con $TS = 2r$. Le corde $AB$ e $TS$ si intersecano in $M$, quindi $MA \cdot MB = MT \cdot MS$, cioè $12 \cdot 12 = 4 \cdot (2r - 4)$. Quindi $2r - 4 = 36$ e $r = 20$ m.
:::

Lo stesso prodotto compare quando il punto è esterno alla circonferenza.

::: proposition prop:cir-secants (Due secanti da un punto)
Sia $P$ un punto esterno a una circonferenza. Una retta per $P$ interseca la circonferenza in $A$ e $B$, con $A$ compreso tra $P$ e $B$. Una seconda retta per $P$ interseca la circonferenza in $C$ e $D$, con $C$ compreso tra $P$ e $D$. Allora
$$PA \cdot PB = PC \cdot PD.$$
:::

::: proof
I triangoli $PAD$ e $PCB$ hanno l'angolo comune in $P$. Il punto $B$ sta dalla parte opposta della retta $AC$ rispetto a $P$, perché $A$ è compreso tra $P$ e $B$. Allo stesso modo, $D$ sta dalla parte opposta della retta $AC$ rispetto a $P$. Quindi $B$ e $D$ stanno dalla stessa parte della retta $AC$ e, per il @cor:cir-same-arc, $\angle ABC = \angle ADC$, cioè $\angle PBC = \angle PDA$. Per il criterio AA, $\triangle PAD \sim \triangle PCB$, con $P \to P$, $A \to C$, $D \to B$. Quindi $PA : PC = PD : PB$ e $PA \cdot PB = PC \cdot PD$.
:::

Se la seconda retta ruota fino a toccare la circonferenza, $C$ e $D$ coincidono nel punto di contatto $T$, e il prodotto $PC \cdot PD$ diventa $PT^2$. Il teorema della tangente e della corda dimostra questo caso limite.

::: proposition prop:cir-tangent-secant (Una tangente e una secante)
Sia $P$ un punto esterno a una circonferenza e sia la tangente da $P$ che tocca la circonferenza in $T$. Una retta per $P$ interseca la circonferenza in $A$ e $B$, con $A$ compreso tra $P$ e $B$. Allora
$$PT^2 = PA \cdot PB.$$
:::

::: proof
I punti $P$ e $B$ stanno da parti opposte della retta $TA$, perché $A$ è compreso tra loro. Per il @thm:cir-tangent-chord, applicato alla corda $TA$ e al punto $P$ della tangente, $\angle PTA = \angle TBA$, cioè $\angle PTA = \angle PBT$. I triangoli $PTA$ e $PBT$ hanno inoltre l'angolo comune in $P$. Per il criterio AA, $\triangle PTA \sim \triangle PBT$, con $P \to P$, $T \to B$, $A \to T$. Quindi $PT : PB = PA : PT$ e $PT^2 = PA \cdot PB$.
:::

::: example ex:cir-horizon (Quanto è lontano l'orizzonte?)
Dalla cima di una torre alta 100 m, quanto lontano si vede su un mare calmo? Considera la Terra come una sfera di raggio $R = 6371$ km e tagliala con il piano passante per la torre e per il centro. In questo piano la torre sorge su una circonferenza di raggio $R$, e la linea di vista tocca la circonferenza in un punto $T$ dell'orizzonte. La retta dalla cima $P$ per il centro interseca la circonferenza alla base $A$ della torre e nel punto opposto $B$. Per la @prop:cir-tangent-secant, $PT^2 = PA \cdot PB = 0.1 \cdot (0.1 + 12\,742)$ in chilometri, cioè circa $1274.2$. Quindi $PT \approx 35.7$ km.
:::

## La potenza di un punto

Nei tre risultati di questa sezione, un punto $P$ e una retta per esso danno un prodotto $PA \cdot PB$, e il prodotto è lo stesso per ogni retta per $P$. Quindi il prodotto appartiene al punto e alla circonferenza. Ora lo calcoliamo.

::: definition def:cir-power (Potenza di un punto)
Sia data una circonferenza di centro $O$ e raggio $r$, e sia $P$ un punto. Il numero $OP^2 - r^2$ è la **potenza del punto** $P$ rispetto alla circonferenza.
:::

La potenza è negativa quando $P$ è interno alla circonferenza, nulla quando $P$ le appartiene e positiva quando $P$ è esterno.

::: proposition prop:cir-power (Il prodotto è la potenza)
Sia $P$ un punto non appartenente a una circonferenza di centro $O$ e raggio $r$. Se una retta per $P$ interseca la circonferenza in $A$ e $B$, allora
$$PA \cdot PB = |OP^2 - r^2|.$$
Se $P$ è esterno alla circonferenza e la tangente da $P$ la tocca in $T$, allora $PT^2 = OP^2 - r^2$.
:::

::: proof
Se $P = O$, ogni corda per $P$ è un diametro e $PA \cdot PB = r \cdot r = r^2 = |0 - r^2|$. Altrimenti la retta $OP$ interseca la circonferenza nei due punti $E$ e $F$ con $OE = OF = r$, uno su ciascun lato di $O$, per l'assioma del righello. Su un righello posto lungo questa retta con $O$ in 0 e $P$ in $p = OP > 0$, i punti $E$ e $F$ sono in $-r$ e $r$. Quindi
$$PE \cdot PF = |p + r| \cdot |p - r| = |p^2 - r^2| = |OP^2 - r^2|.$$
Se $P$ è interno alla circonferenza, per il @thm:cir-intersecting-chords si ha $PA \cdot PB = PE \cdot PF$ per ogni corda $AB$ per $P$. Se $P$ è esterno, per la @prop:cir-secants si ottiene lo stesso per ogni secante per $P$, e per la @prop:cir-tangent-secant si ha $PT^2 = PE \cdot PF$.
:::

Per la tangente, il teorema di Pitagora fornisce una seconda dimostrazione: il triangolo $OTP$ ha un angolo retto in $T$, quindi $PT^2 = OP^2 - r^2$.

::: pitfall pit:cir-power-pieces (I pezzi sbagliati)
Per due secanti da un punto esterno $P$, la regola moltiplica le distanze da $P$ ai due punti di ciascuna retta: $PA \cdot PB$, dove $PB$ è il segmento secante intero. Un errore comune è moltiplicare il pezzo esterno per il pezzo interno, $PA \cdot AB$. Con $PA = 4$, $AB = 5$ e $PC = 3$, la regola corretta dà $4 \cdot 9 = 3 \cdot PD$, quindi $PD = 12$ e $CD = 9$. La regola sbagliata dà $4 \cdot 5 = 3 \cdot CD$ e $CD = 20/3$, il che è falso. Per corde incidenti i due pezzi si misurano entrambi da $P$, quindi lì i prodotti dei pezzi sono corretti.
:::

::: check chk:cir-power
1. Due corde si intersecano in $P$, con $PA = 6$, $PB = 4$ e $PC = 3$. Trova $PD$.
2. Una secante da $P$ interseca una circonferenza in $A$ e $B$, con $PA = 5$ e $PB = 20$. Quanto è lungo il segmento tangente da $P$?
3. Una circonferenza ha raggio 5 e $OP = 3$. Trova la potenza di $P$ e il prodotto $PA \cdot PB$ per una corda $AB$ per $P$.
:::
