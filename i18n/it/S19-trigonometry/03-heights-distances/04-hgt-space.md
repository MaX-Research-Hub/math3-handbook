---
title: "Triangoli nello spazio e la dimensione della Terra"
source: content/S19-trigonometry/03-heights-distances/04-hgt-space.md
source_hash: "d35a5c4b"
translator: agent
reviewed_by: ""
---

Molti problemi di altezze e distanze non stanno in un solo piano. Una torre è vista da due punti in direzioni diverse, oppure un tetto pende in due direzioni. Il metodo resta lo stesso: trova triangoli rettangoli, uno alla volta, ciascuno nel proprio piano.

## Una retta e un piano

Una torre verticale sorge su terreno piano. La retta da un punto $A$ del terreno alla cima $P$ della torre è una retta obliqua. Il piede $F$ della torre è il punto del terreno sotto $P$. L'angolo di elevazione di $P$ da $A$ è l'angolo $PAF$.

::: definition def:hgt-line-plane (Angolo tra una retta e un piano)
Sia una retta che incontra un piano nel punto $A$, e sia $P$ un altro punto della retta. Sia $F$ il piede della perpendicolare da $P$ al piano. Se $F \ne A$, l'angolo $PAF$ è l'angolo che la retta forma con il piano, o in breve, il suo **angolo con il piano**. Se $F = A$, la retta è perpendicolare al piano, e l'angolo è $90^\circ$.
:::

L'angolo non dipende dalla scelta di $P$ sulla retta. Un altro punto $P'$ dà un piede $F'$ sulla retta $AF$, e i triangoli rettangoli $AFP$ e $AF'P'$ sono simili. Quindi un angolo di elevazione è l'angolo tra la linea di vista e il piano orizzontale.

La perpendicolare $PF$ è perpendicolare a ogni retta del piano passante per $F$. Quindi ogni triangolo $PFX$, con $X$ nel piano, ha un angolo retto in $F$. Questo fatto dà i triangoli rettangoli negli esempi seguenti.

## Una torre vista da due direzioni

Nella @fig:hgt-space una torre è vista da un punto a sud e da un punto a est.

::: figure fig:hgt-space {fig=s19-hgt-space width=0.6}
Una torre verticale $FP$ su terreno piano. Il punto $A$ è esattamente a sud di $F$, e $B$ è esattamente a est di $F$. Gli angoli $AFP$, $BFP$ e $AFB$ sono angoli retti.
:::

::: example ex:hgt-tower-space (Due osservatori)
Dal punto $A$, a 50 m a sud del piede $F$ di una torre, l'elevazione della cima $P$ è $38^\circ$. Da un punto $B$ a est di $F$, l'elevazione di $P$ è $26^\circ$. Trova l'altezza della torre e la distanza $AB$.

Guarda la @fig:hgt-space. Il triangolo $AFP$ si trova in un piano verticale e ha l'angolo retto in $F$. Quindi l'altezza è $h = FP = 50 \tan 38^\circ \approx 39.06$ m. Il triangolo $BFP$ si trova in un altro piano verticale, con l'angolo retto in $F$. Quindi $FB = \frac{h}{\tan 26^\circ} \approx 80.09$ m. Il terzo triangolo $AFB$ giace sul terreno. Sud ed est formano un angolo retto in $F$, quindi $AB = \sqrt{50^2 + 80.09^2} \approx 94.42$ m.
:::

Ciascuno dei tre triangoli rettangoli giace nel proprio piano. Disegna ciascuno di essi in piano, accanto allo schizzo nello spazio, e scrivi su di esso le lunghezze note.

## Le facce e gli spigoli di una piramide

::: example ex:hgt-pyramid (La Grande Piramide)
Una piramide ha una base quadrata di lato 230 m, e la sua cima $P$ è a 146 m sopra il centro $O$ della base. Trova l'angolo tra una faccia e la base, e l'angolo tra uno spigolo e la base.

Sia $M$ il punto medio di un lato della base. Allora $OM = 115$ m. La retta $PM$ sale diritta lungo la faccia, perpendicolarmente al lato, ed è la retta più ripida della faccia. Consideriamo come angolo tra la faccia e la base l'angolo tra questa retta e la base. È l'angolo $PMO$, nel triangolo rettangolo $POM$. Quindi $\tan \angle PMO = \frac{146}{115}$ e l'angolo è circa $51.77^\circ$.

Sia $C$ un vertice della base. La distanza $OC$ è metà della diagonale del quadrato, $115\sqrt2 \approx 162.63$ m. L'angolo tra lo spigolo $PC$ e la base è l'angolo $PCO$, con $\tan \angle PCO = \frac{146}{162.63}$. Quindi questo angolo è circa $41.91^\circ$.
:::

Lo spigolo è meno ripido della faccia, poiché $OC > OM$. Una persona che sale lungo uno spigolo sale più lentamente di chi sale diritto al centro di una faccia.

## Quanto è lontano l'orizzonte

La superficie della Terra è quasi una sfera di raggio $R \approx 6371$ km. Una persona sulla spiaggia vede il mare fino all'orizzonte. La linea di vista verso l'orizzonte tocca la sfera, come nella @fig:hgt-horizon.

::: figure fig:hgt-horizon {fig=s19-hgt-horizon width=0.55}
Un taglio attraverso il centro $O$ della Terra. Il punto $M$ è all'altezza $h$ sopra la superficie. La retta $MH$ tocca la circonferenza in $H$, quindi $OH \perp MH$. La depressione $\theta$ dell'orizzonte da $M$ è uguale all'angolo $MOH$.
:::

::: example ex:hgt-horizon (La distanza dall'orizzonte)
L'occhio di una persona si trova all'altezza $h$ sul livello del mare. Nella @fig:hgt-horizon la tangente $MH$ è perpendicolare al raggio $OH$ (per il @thm:cir-tangent-radius). Il teorema di Pitagora nel triangolo $OHM$ dà
$$ MH^2 = (R + h)^2 - R^2 = 2Rh + h^2 . $$
Quando $h$ è piccolo rispetto a $R$, il termine $h^2$ è trascurabile e $MH \approx \sqrt{2Rh}$. Per un occhio a 1.7 m sul livello del mare, $h = 0.0017$ km, e $MH \approx \sqrt{2 \cdot 6371 \cdot 0.0017} \approx 4.65$ km.
:::

## Misurare la Terra

L'orizzonte offre anche un modo per misurare la Terra. Dalla cima $M$ di una montagna, l'orizzonte è un po' sotto l'orizzontale. Questo angolo $\theta$ è la depressione dell'orizzonte.

::: example ex:hgt-earth (Il raggio della Terra da una montagna)
La retta orizzontale per $M$ è perpendicolare a $OM$ e $MH$ è perpendicolare a $OH$. Quindi l'angolo tra le due rette in $M$ è uguale all'angolo $MOH$ al centro: entrambi valgono $90^\circ - \angle OMH$. Nel triangolo rettangolo $OHM$,
$$ \cos \theta = \frac{OH}{OM} = \frac{R}{R + h} . $$
Risolviamo rispetto a $R$: $R \cos \theta + h \cos \theta = R$, quindi
$$ R = \frac{h \cos \theta}{1 - \cos \theta} . $$
Per una montagna con $h = 1$ km e la depressione $\theta = 1.00^\circ$, si ottiene $R \approx 6565$ km.
:::

Questo metodo è sensibile all'angolo misurato. Con $\theta = 1.01^\circ$ la formula dà $R \approx 6435$ km, e con $\theta = 0.99^\circ$ dà $R \approx 6698$ km. Un errore di un centesimo di grado varia $R$ del 2%. Il motivo è di nuovo una piccola differenza: $1 - \cos \theta$ è vicino a 0. L'aria piega inoltre la luce vicino al suolo, e questo modifica la depressione. Quindi il metodo dà la dimensione della Terra, ma non con molte cifre.

::: check chk:hgt-space
1. Nell'@ex:hgt-tower-space, trova l'elevazione della cima della torre dal punto medio di $AB$.
2. Un cubo ha lo spigolo 1. Trova l'angolo tra una diagonale del cubo e la sua base.
3. Fino a che distanza può vedere una persona dalla cima di una torre alta 100 m sopra il mare?
:::
