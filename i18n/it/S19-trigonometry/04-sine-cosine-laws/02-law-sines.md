---
title: "L'area e il teorema dei seni"
source: content/S19-trigonometry/04-sine-cosine-laws/02-law-sines.md
source_hash: "66f85df5"
translator: agent
reviewed_by: ""
---

In un triangolo $ABC$ indichiamo con $a$, $b$ e $c$ i lati opposti agli angoli $A$, $B$ e $C$. Quindi $a = BC$, $b = CA$ e $c = AB$. Con questa notazione, le formule di questo capitolo sono facili da leggere e da ricordare: ogni lato ha la stessa lettera dell'angolo opposto.

## L'area da due lati e un angolo

L'area di un triangolo è metà di un lato per l'altezza relativa a quel lato (@thm:ara-triangle). Con il seno, l'altezza si ricava da un lato e da un angolo.

::: proposition prop:law-area (L'area con il seno)
L'area di un triangolo $ABC$ è
$$ \frac12 ab \sin C = \frac12 bc \sin A = \frac12 ca \sin B . $$
:::

::: proof
Sia $H$ il piede dell'altezza $h$ da $A$ alla retta $BC$. Dimostriamo che $h = b \sin C$. Guarda la @fig:law-area. Se $C$ è acuto, il triangolo $AHC$ ha l'angolo retto in $H$, l'ipotenusa $CA = b$ e l'angolo $C$ in $C$, quindi $h = b \sin C$. Se $C = 90^\circ$, allora $H = C$ e $h = b = b \sin 90^\circ$. Se $C$ è ottuso, $H$ si trova sul prolungamento di $BC$ oltre $C$. Il triangolo $AHC$ ha l'angolo $180^\circ - C$ in $C$, quindi $h = b \sin(180^\circ - C) = b \sin C$ per la @prop:law-supplement. In ogni caso l'area è $\frac12 a h = \frac12 ab \sin C$. Le altre due forme si ottengono nello stesso modo, con le altezze da $B$ e da $C$.
:::

::: figure fig:law-area {fig=s19-law-area width=1}
L'altezza $h$ da $A$. (a) Se $C$ è acuto, il piede $H$ sta sul lato $CB$, e $h = b \sin C$. (b) Se $C$ è ottuso, $H$ sta sul prolungamento di $BC$, e $h = b \sin(180^\circ - C) = b \sin C$.
:::

A parole: l'area è metà del prodotto di due lati per il seno dell'angolo compreso tra essi.

::: example ex:law-area (Due lati e l'angolo compreso)
Un triangolo ha i lati 7 e 10, e l'angolo compreso è $120^\circ$. La sua area è
$$ \frac12 \cdot 7 \cdot 10 \cdot \sin 120^\circ = 35 \cdot \frac{\sqrt3}{2} = \frac{35\sqrt3}{2} \approx 30.31 . $$
:::

::: example ex:law-octagon (Un ottagono regolare)
Un ottagono regolare ha i suoi otto vertici su una circonferenza di raggio 1. I segmenti dal centro ai vertici lo dividono in otto triangoli. Ognuno ha due lati uguali a 1 e l'angolo $\frac{360^\circ}{8} = 45^\circ$ compreso tra essi. Quindi l'area dell'ottagono è $8 \cdot \frac12 \sin 45^\circ = 4 \cdot \frac{\sqrt2}{2} = 2\sqrt2 \approx 2.83$. Il cerchio ha area $\pi \approx 3.14$, un po' di più.
:::

## Il teorema dei seni

Le tre forme dell'area sono uguali. Da questo fatto semplice segue il primo teorema.

::: theorem thm:law-sines (Il teorema dei seni)
In ogni triangolo $ABC$,
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} . $$ {#eq:law-sines}
:::

::: proof
Per la @prop:law-area, $\frac12 bc \sin A = \frac12 ca \sin B = \frac12 ab \sin C$. Dividi ogni termine per $\frac12 abc$. Si ottiene $\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c}$. Tutti questi numeri sono positivi, quindi possiamo prendere i reciproci.
:::

Il **teorema dei seni** afferma che i lati di un triangolo sono nello stesso rapporto dei seni degli angoli opposti. Un angolo maggiore ha il lato opposto maggiore, come dimostrato in S16 (@thm:iso-larger-side), ma i lati non sono in proporzione agli angoli. Sono in proporzione ai seni.

::: example ex:law-asa (Due angoli e un lato)
In un triangolo, $A = 40^\circ$, $B = 65^\circ$ e $c = 12$. Trova gli altri lati.

Il terzo angolo è $C = 180^\circ - 40^\circ - 65^\circ = 75^\circ$. Per il teorema dei seni,
$$ a = \frac{c \sin A}{\sin C} = \frac{12 \sin 40^\circ}{\sin 75^\circ} \approx 7.99, \qquad b = \frac{c \sin B}{\sin C} = \frac{12 \sin 65^\circ}{\sin 75^\circ} \approx 11.26 . $$
:::

::: example ex:law-river (La larghezza di un fiume)
I punti $A$ e $B$ su una sponda di un fiume distano 200 m. Un albero $T$ si trova sull'altra sponda. Gli angoli $TAB = 52^\circ$ e $TBA = 71^\circ$ sono misurati sulla sponda vicina. Quanto è largo il fiume?

L'angolo in $T$ è $180^\circ - 52^\circ - 71^\circ = 57^\circ$. Per il teorema dei seni nel triangolo $ABT$, $AT = \frac{200 \sin 71^\circ}{\sin 57^\circ} \approx 225.48$ m. La larghezza è l'altezza da $T$ alla sponda. Come nel Capitolo 3, la larghezza vale $AT \sin 52^\circ \approx 177.68$ m.
:::

## Il rapporto comune e la circonferenza circoscritta

Il rapporto comune $\frac{a}{\sin A}$ ha un significato. Ogni triangolo ha una circonferenza circoscritta, la circonferenza passante per i suoi tre vertici (@def:ctr-circumcentre). Sia $R$ il suo raggio.

::: theorem thm:law-sines-circle (Il rapporto comune è il diametro)
In ogni triangolo $ABC$ con raggio della circonferenza circoscritta $R$,
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R . $$
:::

::: proof
Per il @thm:law-sines, basta dimostrare che $a = 2R \sin A$. Sia $O$ il centro della circonferenza circoscritta, e sia $BD$ il diametro per $B$, quindi $BD = 2R$ (@fig:law-circum).

Se $A = 90^\circ$, allora $BC$ è un diametro (@cor:cir-semicircle), e $a = 2R = 2R \sin 90^\circ$.

Se $A \ne 90^\circ$, allora $D \ne C$, e l'angolo $BCD$ insiste sul diametro $BD$, quindi è un angolo retto (@cor:cir-semicircle). Nel triangolo rettangolo $BCD$, $a = BC = BD \sin \angle BDC = 2R \sin \angle BDC$.

Se $A$ e $D$ stanno dalla stessa parte di $BC$, gli angoli $BAC$ e $BDC$ insistono sullo stesso arco, quindi $\angle BDC = A$ (@cor:cir-same-arc). Se stanno da parti opposte, $ABDC$ è un quadrilatero inscrittibile, quindi $\angle BDC = 180^\circ - A$ (@thm:cir-cyclic). In entrambi i casi $\sin \angle BDC = \sin A$ per la @prop:law-supplement, e $a = 2R \sin A$.
:::

::: figure fig:law-circum {fig=s19-law-circum width=0.5}
Il diametro $BD$ della circonferenza circoscritta. L'angolo $BCD$ è un angolo retto, e l'angolo in $D$ è uguale all'angolo in $A$. Quindi $a = 2R \sin A$.
:::

::: example ex:law-radius (Il raggio della circonferenza circoscritta)
Un triangolo ha $a = 6$ e $A = 30^\circ$. Qualunque siano gli altri suoi elementi, il raggio della circonferenza circoscritta è $R = \frac{a}{2 \sin A} = \frac{6}{2 \cdot \frac12} = 6$. Tutti questi triangoli stanno in una circonferenza di raggio 6, e il lato $a$ ne è una corda fissa.
:::

::: check chk:law-sines
1. Trova l'area di un triangolo con $b = 6$, $c = 9$ e $A = 150^\circ$.
2. In un triangolo, $A = 35^\circ$, $C = 100^\circ$ e $a = 10$. Trova $b$.
3. Un triangolo ha gli angoli $30^\circ$, $60^\circ$ e $90^\circ$ e il raggio della circonferenza circoscritta è 5. Trova i suoi lati.
:::
