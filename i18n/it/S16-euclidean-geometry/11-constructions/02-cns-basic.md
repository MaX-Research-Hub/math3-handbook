---
title: Le costruzioni fondamentali, con dimostrazioni
source: content/S16-euclidean-geometry/11-constructions/02-cns-basic.md
source_hash: "1e078aae"
translator: agent
reviewed_by: ""
---

Ogni costruzione di questa sezione era un disegno in S12. Qui ciascuna è una proposizione: i passi, poi l'enunciato, poi una dimostrazione. La dimostrazione ha due parti. Primo, ogni punto usato nei passi deve esistere, e per questo usiamo l'Assioma 8 o la @prop:cir-line-distance. Secondo, il risultato deve avere la proprietà richiesta, e per questo usiamo i teoremi dei Capitoli 2-4.

Per copiare un segmento $AB$ su una semiretta con estremo $E$, disegna la circonferenza di centro $E$ e raggio $AB$. Per l'assioma del righello la semiretta ha esattamente un punto $X$ con $EX = AB$, e questo punto sta sulla circonferenza. Quindi la circonferenza incontra la semiretta in un punto solo, e $EX = AB$.

## Copiare un angolo

::: proposition prop:cns-copy-angle (Copiare un angolo)
Sia $\angle ABC$ un angolo e sia $ED$ una semiretta. Scegli un raggio $r > 0$. La circonferenza di centro $B$ e raggio $r$ incontra le semirette $BA$ e $BC$ in $P$ e $Q$. La circonferenza di centro $E$ e raggio $r$ incontra la semiretta $ED$ in $X$. La circonferenza di centro $X$ e raggio $PQ$ incontra la circonferenza di centro $E$ in un punto $Y$ da ciascuna parte della retta $ED$, e
$$ \angle XEY = \angle ABC . $$
I passi sono illustrati nella @fig:cns-copy-angle.
:::

::: figure fig:cns-copy-angle {fig=s16-cns-copy-angle width=0.85}
(a) L'arco di centro $B$ taglia i lati dell'angolo in $P$ e $Q$. (b) Lo stesso arco di centro $E$ taglia la semiretta $ED$ in $X$, e l'arco di centro $X$ e raggio $PQ$ lo taglia in $Y$. I triangoli $BPQ$ ed $EXY$ sono congruenti.
:::

::: proof
I punti $P$, $Q$ e $X$ esistono per l'assioma del righello, come per un segmento copiato. Ora verifichiamo la condizione dell'Assioma 8 per la circonferenza di centro $E$ e raggio $r$ e la circonferenza di centro $X$ e raggio $PQ$. La distanza dei centri è $EX = r$. I punti $P$, $B$, $Q$ non sono allineati, quindi per la disuguaglianza triangolare nel triangolo $BPQ$,
$$ PQ < BP + BQ = 2r . $$
Quindi $PQ - r < r$, e anche $r - PQ < r$ e $r < r + PQ$, perché $PQ > 0$. Questa è la condizione $|r - PQ| < r < r + PQ$, e l'Assioma 8 dà il punto $Y$ su ciascun lato di $ED$.

I triangoli $BPQ$ ed $EXY$ hanno $BP = EX = r$, $BQ = EY = r$ e $PQ = XY$. Per il criterio LLL (@thm:cgr-sss), $\triangle BPQ \cong \triangle EXY$, con $B \to E$, $P \to X$, $Q \to Y$. Quindi $\angle XEY = \angle PBQ$. Poiché $P$ sta sulla semiretta $BA$ e $Q$ sulla semiretta $BC$, $\angle PBQ = \angle ABC$.
:::

## Dividere a metà un segmento e un angolo

::: proposition prop:cns-perp-bisector (L'asse del segmento)
Sia $AB$ un segmento. Le circonferenze di centri $A$ e $B$ e raggio $AB$ si incontrano in due punti $P$ e $Q$, da parti opposte della retta $AB$. La retta $PQ$ è l'asse del segmento $AB$. Incontra $AB$ nel punto medio $M$ di $AB$ (@fig:cns-bisect (a)).
:::

::: figure fig:cns-bisect {fig=s16-cns-bisect width=0.85}
(a) Le circonferenze di raggio $AB$ di centro $A$ e $B$ si incontrano in $P$ e $Q$, e $PQ$ è l'asse del segmento $AB$. (b) Un arco di centro $A$ dà $AB = AC$. Gli archi di raggio $BC$ di centro $B$ e $C$ si incontrano in $D$ oltre $BC$, e la semiretta $AD$ divide a metà l'angolo.
:::

::: proof
Con $d = AB$ e entrambi i raggi uguali a $d$, la condizione $0 < d < 2d$ dell'Assioma 8 è soddisfatta. Quindi per la @prop:cns-two-circles ci sono esattamente due punti comuni $P$ e $Q$, uno per parte rispetto ad $AB$. Ciascuno è equidistante da $A$ e da $B$: $PA = AB = PB$ e $QA = QB$. Per il @thm:iso-perp-bisector, entrambi stanno sull'asse del segmento $AB$. Sono punti distinti, quindi la retta $PQ$ è questo asse (@cor:iso-two-points). Per definizione passa per il punto medio $M$ di $AB$.
:::

Un raggio maggiore di $\frac12 AB$ funziona allo stesso modo, perché allora $0 < AB < 2r$. Non prendere un raggio minore o uguale a $\frac12 AB$: allora le circonferenze non si incontrano, oppure si toccano solo in $M$.

::: proposition prop:cns-angle-bisector (La bisettrice di un angolo)
Sia $\angle BAC$ un angolo con $AB = AC$. Per ottenerlo, disegna una circonferenza di centro il vertice $A$, e siano $B$ e $C$ i suoi punti sui lati dell'angolo. Le circonferenze di centri $B$ e $C$ e raggio $BC$ hanno un punto comune $D$ dalla parte della retta $BC$ che non contiene $A$. La semiretta $AD$ divide a metà $\angle BAC$.
:::

::: proof
Il punto $D$ esiste per l'Assioma 8, con raggi uguali a $BC$, come nella @prop:cns-perp-bisector. Allora $DB = DC = BC$ e $AB = AC$. I punti $A$ e $D$ stanno da parti opposte di $BC$, quindi $A \ne D$, e per il @cor:iso-two-points la retta $AD$ è l'asse del segmento $BC$. Quindi la retta $AD$ incontra la retta $BC$ nel punto medio $M$ di $BC$, e solo lì (@thm:prf-lines-meet-once).

Il segmento $AD$ incontra la retta $BC$, per l'Assioma 3, perché $A$ e $D$ stanno da parti opposte. Questo punto comune sta su entrambe le rette, quindi è $M$. Quindi $M$ è compreso tra $A$ e $D$, e la semiretta $AD$ è la semiretta $AM$. Per il @cor:cgr-isosceles-half, $AM$ divide a metà $\angle BAC$ nel triangolo isoscele $ABC$.
:::

Questa dimostrazione risolve anche l'@exr:cgr-bisect-construction del Capitolo 2, dove avevamo dovuto supporre che due circonferenze si incontrano. Prendere $D$ oltre $BC$ è una scelta che rende breve la dimostrazione. Il punto $D$ dalla parte di $A$ funziona altrettanto bene, purché sia diverso da $A$ (@exr:cns-same-side).

## Perpendicolari e parallele

::: proposition prop:cns-perpendiculars (Perpendicolari)
Sia $\ell$ una retta e $P$ un punto.

(a) Se $P$ sta su $\ell$, scegli un punto $A \ne P$ di $\ell$. La circonferenza di centro $P$ passante per $A$ incontra $\ell$ di nuovo in un punto $B$. L'asse del segmento $AB$ è la perpendicolare a $\ell$ per $P$.

(b) Se $P$ non sta su $\ell$, scegli un punto $X$ di $\ell$ e un raggio $r > PX$. La circonferenza di centro $P$ e raggio $r$ incontra $\ell$ in due punti $A$ e $B$. L'asse del segmento $AB$ è la perpendicolare da $P$ a $\ell$ (@fig:cns-perp-parallel (a)).
:::

::: figure fig:cns-perp-parallel {fig=s16-cns-perp-parallel width=0.85}
(a) La circonferenza di centro $P$ taglia $\ell$ in $A$ e $B$, e l'asse $PQ$ del segmento $AB$ è la perpendicolare da $P$ a $\ell$. (b) La retta $m$ è perpendicolare a $\ell$, e $n$ è perpendicolare a $m$ in $P$. Allora $n$ è parallela a $\ell$.
:::

::: proof
(a) Per l'assioma del righello, la semiretta opposta alla semiretta $PA$ ha un punto $B$ con $PB = PA$. Quindi $P$ è il punto medio di $AB$. L'asse del segmento $AB$ passa per $P$ ed è perpendicolare ad $AB$, cioè a $\ell$. Per il @thm:prf-perpendicular-unique è la perpendicolare a $\ell$ per $P$.

(b) Il punto $X$ di $\ell$ è interno alla circonferenza, perché $PX < r$. Quindi per la @prop:cir-line-distance la retta $\ell$ incontra la circonferenza in due punti $A$ e $B$ (@fig:cns-perp-parallel (a)). Allora $PA = PB = r$, quindi $P$ appartiene all'asse del segmento $AB$ (@thm:iso-perp-bisector). Questa retta passa per $P$ ed è perpendicolare a $\ell$. Per il @thm:pll-perpendicular-exists è la perpendicolare da $P$ a $\ell$.
:::

Nel caso (b) costruiamo l'asse del segmento $AB$ con la @prop:cns-perp-bisector. Uno dei due punti che si ottengono può coincidere con il punto dato $P$; la retta è comunque la stessa.

::: proposition prop:cns-parallel (Una parallela per un punto)
Sia $\ell$ una retta e $P$ un punto che non sta su $\ell$. Costruisci la perpendicolare $m$ da $P$ a $\ell$ con la @prop:cns-perpendiculars (b), poi la perpendicolare $n$ a $m$ per $P$ con la @prop:cns-perpendiculars (a). Allora $n$ è la parallela a $\ell$ per $P$.
:::

::: proof
La retta $m$ è una trasversale di $\ell$ e $n$, e forma angoli retti con entrambe (@fig:cns-perp-parallel (b)). Quindi gli angoli alterni rispetto a $m$ sono entrambi di $90^\circ$, e sono uguali. Per il @thm:pll-alternate-parallel, $n$ è parallela a $\ell$. Per l'assioma delle parallele è l'unica parallela a $\ell$ per $P$.
:::

In S12 si disegnava la parallela in un altro modo: si copia l'angolo che una retta per $P$ forma con $\ell$, in modo che le due rette formino angoli corrispondenti uguali. La sua dimostrazione usa lo stesso criterio di parallelismo (@cor:pll-corresponding-parallel), con la @prop:cns-copy-angle al posto delle perpendicolari.

::: check chk:cns-basic
1. Nella @prop:cns-copy-angle, quale teorema mostra che l'angolo copiato ha la stessa misura?
2. Per dividere a metà un segmento di 6 cm, si possono usare circonferenze di raggio 3 cm? Di raggio 4 cm?
3. Perché la retta $n$ della @prop:cns-parallel è parallela a $\ell$, e perché non esiste un'altra parallela per $P$?
:::
