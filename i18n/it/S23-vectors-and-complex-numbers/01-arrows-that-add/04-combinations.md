---
title: Combinazioni di due vettori
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/04-combinations.md
source_hash: "3eda5efe"
translator: agent
reviewed_by: ""
---

In una città con le strade a griglia puoi raggiungere ogni incrocio con due tipi di passi: isolati verso est e isolati verso nord. Alcuni passi tornano indietro, verso ovest o sud, e questi contano come negativi. Due vettori non paralleli svolgono lo stesso ruolo nel piano intero. Con le somme e i multipli di due vettori così raggiungi ogni punto, e ogni punto in un modo solo.

## Ogni vettore da due direzioni

Una somma $a\mathbf{u} + b\mathbf{v}$, con numeri reali $a$ e $b$, è una [[linear-combination>|combinazione lineare]] di $\mathbf{u}$ e $\mathbf{v}$. La @fig:combination-grid mostra la griglia obliqua che i multipli di $\mathbf{u}$ e $\mathbf{v}$ determinano, e su questa griglia il vettore $\mathbf{w} = 2\mathbf{u} + 1.5\mathbf{v}$.

::: figure fig:combination-grid {fig=s23-combination-grid width=0.65}
Due vettori $\mathbf{u}$ e $\mathbf{v}$ non paralleli formano una griglia obliqua. Il vettore $\mathbf{w} = 2\mathbf{u} + 1.5\,\mathbf{v}$ è la diagonale del parallelogramma con lati $2\mathbf{u}$ e $1.5\,\mathbf{v}$.
:::

::: theorem thm:two-directions (Due direzioni bastano)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori non nulli non paralleli. Per ogni vettore $\mathbf{w}$ esistono numeri reali $a$ e $b$ tali che
$$ \mathbf{w} = a\mathbf{u} + b\mathbf{v}, $$ {#eq:two-directions}
e questi due numeri sono unici.
:::

::: proof
Idea della dimostrazione: per trovare $a$ e $b$, disegniamo il parallelogramma della @fig:combination-grid al contrario, partendo dalla sua diagonale. Per l'unicità, dimostriamo che due coppie diverse di numeri renderebbero $\mathbf{u}$ e $\mathbf{v}$ paralleli.

Disegna i tre vettori da un punto $O$: $\mathbf{u} = \overrightarrow{OU}$, $\mathbf{v} = \overrightarrow{OV}$ e $\mathbf{w} = \overrightarrow{OW}$. Sia $\ell$ la retta $OU$ e $m$ la retta $OV$. Queste rette non sono parallele, perché $\mathbf{u}$ e $\mathbf{v}$ non sono paralleli. La retta per $W$ parallela a $m$ incontra quindi $\ell$ in un punto $P$. Poiché $P$ sta su $\ell$, la @prop:collinear-points dà un numero $a$ con $\overrightarrow{OP} = a\mathbf{u}$. La freccia da $P$ a $W$ sta su una retta parallela a $m$, quindi la sua freccia da $O$ sta su $m$, e la @prop:collinear-points dà un numero $b$ con $\overrightarrow{PW} = b\mathbf{v}$ (con $b = 0$ se $P = W$). Per la regola del triangolo, $\mathbf{w} = \overrightarrow{OP} + \overrightarrow{PW} = a\mathbf{u} + b\mathbf{v}$.

Supponiamo ora che anche $\mathbf{w} = a'\mathbf{u} + b'\mathbf{v}$. Sottraiamo le due equazioni: $(a - a')\mathbf{u} = (b' - b)\mathbf{v}$. Se $a \ne a'$, allora $\mathbf{u} = \frac{b' - b}{a - a'}\mathbf{v}$, e $\mathbf{u}$ sarebbe parallelo a $\mathbf{v}$ (oppure nullo), contro l'ipotesi. Quindi $a = a'$. Allora $(b' - b)\mathbf{v} = \mathbf{0}$, quindi il suo modulo $|b' - b| \, \lVert \mathbf{v} \rVert$ è $0$, e poiché $\lVert \mathbf{v} \rVert > 0$ si ha $b = b'$.
:::

::: lean thm:two-directions
:::

I numeri $a$ e $b$ sono le coordinate di $\mathbf{w}$ nella griglia obliqua. Nel prossimo capitolo i due vettori sono un passo verso est e un passo verso nord, e i numeri diventano le [[component>|componenti]] di $\mathbf{w}$.

L'unicità dà un metodo che usiamo spesso: se $a\mathbf{u} + b\mathbf{v} = c\mathbf{u} + d\mathbf{v}$ per due vettori $\mathbf{u}$ e $\mathbf{v}$ non paralleli, allora $a = c$ e $b = d$. Confronti i numeri davanti a $\mathbf{u}$, e i numeri davanti a $\mathbf{v}$, come confronti i coefficienti di due polinomi.

::: example ex:parallelogram-midpoint
Sia $OACB$ un parallelogramma con $\overrightarrow{OA} = \mathbf{u}$ e $\overrightarrow{OB} = \mathbf{v}$, e sia $M$ il punto medio di $AC$. Allora $\overrightarrow{AC} = \overrightarrow{OB} = \mathbf{v}$ e $\overrightarrow{AM} = \tfrac{1}{2}\mathbf{v}$, quindi
$$ \overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{AM} = \mathbf{u} + \tfrac{1}{2}\mathbf{v}. $$
Allo stesso modo, $\overrightarrow{BM} = \overrightarrow{BO} + \overrightarrow{OM} = -\mathbf{v} + \mathbf{u} + \tfrac{1}{2}\mathbf{v} = \mathbf{u} - \tfrac{1}{2}\mathbf{v}$.
:::

::: pitfall pit:parallel-directions-fail (Due direzioni parallele non bastano)
Il @thm:two-directions richiede $\mathbf{u}$ e $\mathbf{v}$ non paralleli. Se $\mathbf{v} = 2\mathbf{u}$, ogni combinazione $a\mathbf{u} + b\mathbf{v} = (a + 2b)\mathbf{u}$ sta su un'unica retta, e un vettore fuori da quella retta non si può scrivere come combinazione. Un vettore sulla retta si può scrivere come combinazione in molti modi: $2\mathbf{u} = 2\mathbf{u} + 0\mathbf{v} = 0\mathbf{u} + 1\mathbf{v}$. Prima di confrontare i numeri, controlla che le due direzioni non siano parallele.
:::

## Punti medi e centro di un triangolo

Scegli un punto $O$ come origine fissa. Allora ogni punto $A$ ha una freccia da $O$, il vettore $\overrightarrow{OA}$, e possiamo fare calcoli con i punti attraverso le loro frecce.

::: proposition prop:midpoint-vector (Punto medio)
Siano $A$ e $B$ punti con punto medio $M$, e sia $O$ un punto qualsiasi. Allora
$$ \overrightarrow{OM} = \tfrac{1}{2}\left(\overrightarrow{OA} + \overrightarrow{OB}\right). $$ {#eq:midpoint}
:::

::: proof
Poiché $M$ è il punto medio, $\overrightarrow{AM} = \overrightarrow{MB}$, e quindi $\overrightarrow{BM} = -\overrightarrow{AM}$. Per la regola del triangolo, $\overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{AM}$ e $\overrightarrow{OM} = \overrightarrow{OB} + \overrightarrow{BM} = \overrightarrow{OB} - \overrightarrow{AM}$. Sommiamo le due equazioni: $2\overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{OB}$. Moltiplichiamo per $\tfrac{1}{2}$.
:::

::: lean prop:midpoint-vector
:::

In una figura, l'@eq:midpoint dice che $\overrightarrow{OM}$ è metà della diagonale $\overrightarrow{OC}$ del parallelogramma generato da $\overrightarrow{OA}$ e $\overrightarrow{OB}$, perché le diagonali di un parallelogramma si tagliano a metà (@fig:midpoint).

::: figure fig:midpoint {fig=s23-midpoint width=0.5}
La freccia da $O$ al punto medio $M$ di $AB$ è metà della diagonale $\overrightarrow{OC} = \overrightarrow{OA} + \overrightarrow{OB}$ del parallelogramma $OACB$.
:::

Una [mediana]{.idx} di un triangolo unisce un vertice al punto medio del lato opposto. Forse hai già visto in geometria che le tre mediane si incontrano in un punto. Con i vettori, la dimostrazione è un breve calcolo (@fig:centroid).

::: theorem thm:medians-meet (Le mediane si incontrano in un punto)
Sia $ABC$ un triangolo, e siano $M_A$, $M_B$ e $M_C$ i punti medi di $BC$, $CA$ e $AB$. Sia $O$ un punto qualsiasi e sia $G$ il punto tale che
$$ \overrightarrow{OG} = \tfrac{1}{3}\left(\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC}\right). $$ {#eq:centroid}
Allora $\overrightarrow{AG} = \tfrac{2}{3}\overrightarrow{AM_A}$, $\overrightarrow{BG} = \tfrac{2}{3}\overrightarrow{BM_B}$ e $\overrightarrow{CG} = \tfrac{2}{3}\overrightarrow{CM_C}$. Quindi le tre mediane passano per $G$, e $G$ si trova ai due terzi del percorso da ogni vertice al punto medio del lato opposto.
:::

::: proof
Scriviamo $\mathbf{a} = \overrightarrow{OA}$, $\mathbf{b} = \overrightarrow{OB}$ e $\mathbf{c} = \overrightarrow{OC}$. Per l'@eq:midpoint, $\overrightarrow{OM_A} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c})$. Per l'@eq:difference,
$$ \overrightarrow{AM_A} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \mathbf{a}, \qquad \overrightarrow{AG} = \tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c}) - \mathbf{a} = \tfrac{1}{3}(\mathbf{b} + \mathbf{c}) - \tfrac{2}{3}\mathbf{a}. $$
L'ultimo vettore è $\tfrac{2}{3}\left(\tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \mathbf{a}\right) = \tfrac{2}{3}\overrightarrow{AM_A}$. Per la @prop:collinear-points, $G$ sta sulla retta $AM_A$, ai due terzi del percorso da $A$. La formula @eq:centroid non cambia quando si scambiano le lettere $A$, $B$ e $C$, quindi lo stesso calcolo vale per $B$ e per $C$.
:::

::: lean thm:medians-meet
:::

::: figure fig:centroid {fig=s23-centroid width=0.55}
Le tre mediane di un triangolo si incontrano nel punto $G$. Su ciascuna mediana, $G$ si trova ai due terzi del percorso dal vertice al punto medio del lato opposto.
:::

Il punto $G$ della @fig:centroid è il [baricentro]{.idx} del triangolo. Un triangolo ritagliato nel cartone sta in equilibrio su uno spillo in $G$. La dimostrazione mostra un fatto in più: il punto $G$ non dipende dalla scelta di $O$. È il punto che si trova ai due terzi della mediana $AM_A$, e questa descrizione non menziona $O$.

## La barca che approda di fronte

Ora possiamo rispondere alla domanda iniziale. La barca si muove a 4 km/h in acqua ferma, e il fiume scorre a 3 km/h. In quale direzione deve puntare la barca per approdare esattamente di fronte a $P$?

::: example ex:river-heading
Sia $\mathbf{c}$ lo spostamento dell'acqua in un'ora, 3 km a valle. Sia $\mathbf{h}$ lo spostamento della barca in acqua ferma in un'ora, nella direzione in cui punta, quindi $\lVert \mathbf{h} \rVert = 4$. In realtà la barca si muove di $\mathbf{h} + \mathbf{c}$, e questo spostamento deve attraversare il fiume in linea retta. Quindi $\mathbf{h} + \mathbf{c}$ è perpendicolare a $\mathbf{c}$, e le tre frecce $\mathbf{h}$, $\mathbf{c}$ e $\mathbf{h} + \mathbf{c}$, disegnate una in coda all'altra, formano un triangolo rettangolo con ipotenusa $\mathbf{h}$ (@fig:river-upstream). Per il teorema di Pitagora,
$$ \lVert \mathbf{h} + \mathbf{c} \rVert = \sqrt{4^2 - 3^2} = \sqrt{7} \approx 2.65. $$
L'angolo $\theta$ tra $\mathbf{h}$ e la sponda, verso monte, ha $\cos\theta = \tfrac{3}{4}$, quindi $\theta \approx 41.4^\circ$. La barca deve puntare verso monte a circa $41^\circ$ rispetto alla sponda. Attraversa così a circa 2.65 km/h, più lentamente dei 5 km/h dell'@ex:boat-speed, ma approda esattamente di fronte a $P$.
:::

::: figure fig:river-upstream {fig=s23-river-upstream width=0.6}
Per approdare esattamente di fronte, la barca punta verso monte. La rotta $\mathbf{h}$ e la corrente $\mathbf{c}$ si sommano nello spostamento $\mathbf{h} + \mathbf{c}$ perpendicolare alla sponda, di modulo $\sqrt{7}$.
:::

Se la corrente fosse più veloce della barca, nessuna rotta funzionerebbe: $\lVert \mathbf{c} \rVert > \lVert \mathbf{h} \rVert$ significa che non esiste un triangolo rettangolo con ipotenusa $\mathbf{h}$ e cateto $\mathbf{c}$. L'@exr:swimmer-drift chiede quale sia allora la rotta migliore.

::: check chk:combinations
1. Nella @fig:combination-grid, scrivi il vettore dalla fine di $\mathbf{u}$ alla fine di $\mathbf{w}$ come combinazione di $\mathbf{u}$ e $\mathbf{v}$.
2. I vettori $\mathbf{u}$ e $\mathbf{v}$ non sono paralleli e $(a - 1)\mathbf{u} + 2\mathbf{v} = 3\mathbf{u} + b\mathbf{v}$. Trova $a$ e $b$.
3. Siano $A$, $B$ e $C$ punti con frecce $\mathbf{a}$, $\mathbf{b}$ e $\mathbf{c}$ da $O$. Trova $\overrightarrow{OM}$ per il punto medio $M$ di $BC$.
4. Una barca si muove a 5 km/h in acqua ferma su un fiume che scorre a 3 km/h. A quale velocità attraversa quando punta in modo da approdare esattamente di fronte al punto di partenza?
:::
