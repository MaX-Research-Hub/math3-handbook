---
title: Omotetia da un punto
source: content/S12-geometry-and-transformations/06-similar-shapes/01-simf-enlarge.md
source_hash: "c6aa341c"
translator: agent
reviewed_by: ""
---

Un proiettore mette una piccola immagine su uno schermo grande. La luce esce dalla lampada in linee rette, e ogni punto dell'immagine finisce sullo schermo lungo la sua linea. Se lo schermo è a distanza doppia dalla lampada, due punti dell'immagine si trovano a distanza doppia l'uno dall'altro. Questa è la trasformazione di questa sezione.

## Il centro e il fattore di scala

::: definition def:simf-enlargement (Omotetia)
Sia $O$ un punto e sia $k$ un numero positivo. L'**omotetia** con centro $O$ e fattore di scala $k$ porta ogni punto $P$ nel punto $P'$ sulla semiretta $OP$ con
$$
OP' = k \times OP.
$$
Il punto $O$ è il **centro dell'omotetia**. Esso va in sé stesso.
:::

Altrove un'omotetia si chiama anche dilatazione da un punto. La @fig:simf-enlarge-def mostra l'omotetia con fattore di scala 2. La semiretta da $O$ per $A$ si estende fino ad $A'$, e $A'$ dista da $O$ il doppio di $A$. Allo stesso modo $OB' = 2 \times OB$ e $OC' = 2 \times OC$.

::: figure fig:simf-enlarge-def {fig=s12-simf-enlarge-def width=0.85}
L'omotetia con centro $O$ e fattore di scala 2. Ogni vertice del triangolo $ABC$ va lungo la sua semiretta da $O$ fino a una distanza doppia da $O$. L'immagine $A'B'C'$ ha la stessa forma, e i suoi lati sono doppi.
:::

Il [[scale-factor|fattore di scala]] di S9 moltiplica ogni lunghezza di una figura e dà la lunghezza nella copia (@def:scl-factor). Un'omotetia produce una copia di questo tipo, e fissa anche dove si trova la copia. Quando $k$ è maggiore di 1, l'immagine è più grande della figura. Quando $k$ è minore di 1, l'immagine è più piccola, e si trova tra $O$ e la figura. S9 chiamava una copia così una riduzione. In questo libro la chiamiamo comunque omotetia, così un solo nome vale per ogni fattore di scala. Quando $k = 1$, ogni punto resta dov'è.

Un'omotetia non è un'[[rigid-motion|isometria]] quando $k$ non è 1, perché cambia le lunghezze. Ma non cambia la forma. Il fatto seguente dice che cosa conserva. Lo usiamo d'ora in poi, e lo dimostriamo nella @sec:simf-parallel-cut.

::: proposition prop:simf-basic (Il fatto fondamentale delle omotetie)
Un'omotetia con fattore di scala $k$ porti i punti $A$ e $B$ in $A'$ e $B'$. Allora porta il segmento $AB$ nel segmento $A'B'$. Questo segmento è parallelo ad $AB$, oppure sta sulla stessa retta, e
$$
A'B' = k \times AB.
$$
Un'omotetia conserva l'ampiezza di ogni angolo.
:::

Nella @fig:simf-enlarge-def puoi verificarlo con una riga e un goniometro. Ogni lato di $A'B'C'$ è parallelo al lato corrispondente di $ABC$ ed è doppio, e gli angoli sono uguali.

## Omotetie sulla griglia

Sulla griglia cartesiana, un'omotetia dall'origine ha una regola breve.

::: proposition prop:simf-origin (Omotetia dall'origine)
L'omotetia con centro $(0, 0)$ e fattore di scala $k$ porta ogni punto $(x, y)$ nel punto $(kx, ky)$.
:::

Dimostriamo questa regola alla fine della @sec:simf-parallel-cut. Qui la usiamo. La @fig:simf-grid mostra due esempi.

::: figure fig:simf-grid {fig=s12-simf-grid width=0.85}
Omotetie dall'origine. (a) Il fattore di scala 2 porta il triangolo con vertici $(1, 1)$, $(3, 1)$ e $(1, 2)$ nel triangolo con vertici $(2, 2)$, $(6, 2)$ e $(2, 4)$. (b) Il fattore di scala $\tfrac{1}{2}$ porta il rettangolo con vertici $(2, 2)$ e $(6, 4)$ nel rettangolo con vertici $(1, 1)$ e $(3, 2)$.
:::

::: example ex:simf-grid (Omotetie sulla griglia)
Trova l'immagine del triangolo con vertici $(1, 1)$, $(3, 1)$ e $(1, 2)$ nell'omotetia dall'origine con fattore di scala 2. Poi fai lo stesso per il rettangolo con vertici $(2, 2)$, $(6, 2)$, $(6, 4)$ e $(2, 4)$ con fattore di scala $\tfrac{1}{2}$.

Passo 1. Moltiplica ogni coordinata per 2. Il triangolo va in $(2, 2)$, $(6, 2)$ e $(2, 4)$.

Passo 2. Controlla i lati. Il lato inferiore era lungo 2, ora è lungo 4. Il lato verticale era lungo 1, ora è lungo 2. Entrambi sono raddoppiati.

Passo 3. Moltiplica ogni coordinata del rettangolo per $\tfrac{1}{2}$. I vertici vanno in $(1, 1)$, $(3, 1)$, $(3, 2)$ e $(1, 2)$. Il rettangolo era 4 per 2, ora è 2 per 1.
:::

Per un centro $O = (a, b)$ che non è l'origine, usa una traslazione. La traslazione di vettore $(-a, -b)$ porta $O$ nell'origine, e conserva lunghezze e semirette. Quindi applica l'omotetia dall'origine, e poi trasla di vettore $(a, b)$.

::: proposition prop:simf-any-centre (Omotetia da un centro qualsiasi)
L'omotetia con centro $(a, b)$ e fattore di scala $k$ porta il punto $(x, y)$ in
$$
\bigl(a + k(x - a),\; b + k(y - b)\bigr).
$$
:::

::: proof
La traslazione di vettore $(-a, -b)$ porta $(x, y)$ in $(x - a, y - b)$. L'omotetia dall'origine porta questo punto in $\bigl(k(x - a), k(y - b)\bigr)$, per la @prop:simf-origin. La traslazione di vettore $(a, b)$ lo porta nel punto dell'enunciato. Le due traslazioni conservano tutte le distanze e portano semirette in semirette, quindi i tre passi insieme danno l'omotetia da $(a, b)$.
:::

## Trovare il centro

A volte vedi una figura e la sua immagine, e vuoi trovare il centro e il fattore di scala. Ogni punto e la sua immagine stanno su una semiretta uscente dal centro. Quindi la retta per $A$ e $A'$ passa per $O$, e allo stesso modo le rette per $B$ e $B'$ e per $C$ e $C'$. La @fig:simf-find-centre mostra le tre rette.

::: figure fig:simf-find-centre {fig=s12-simf-find-centre width=0.85}
Un triangolo $ABC$ e la sua immagine $A'B'C'$. Le rette per i vertici corrispondenti si incontrano in un punto. Quel punto è il centro $O$ dell'omotetia. Qui il fattore di scala è 2.5.
:::

Per trovare il centro, disegna due di queste rette. Si incontrano in $O$. La terza retta è una verifica: deve passare anch'essa per $O$. Per trovare il fattore di scala, dividi un lato dell'immagine per il lato corrispondente della figura. Per la @prop:simf-basic, questo dà $k$ per ogni lato. Nella @fig:simf-find-centre, $A'B' \div AB = 2.5$.

## Due centri, stesso fattore di scala

Che cosa cambia se teniamo fisso il fattore di scala e spostiamo il centro? La @fig:simf-two-centres dà la risposta: l'immagine si sposta, e nient'altro cambia.

::: figure fig:simf-two-centres {fig=s12-simf-two-centres width=0.85}
Due omotetie con fattore di scala 2. Quella da $O$ porta il triangolo $PQR$ in $P'Q'R'$. Quella dal vertice $P$ lo porta in $PQ_1R_1$. La traslazione lungo la freccia da $P$ a $P'$ porta $PQ_1R_1$ in $P'Q'R'$.
:::

::: proposition prop:simf-two-centres (Due centri differiscono per una traslazione)
Siano $O$ e $P$ due punti e $k$ un numero positivo. Per ogni punto $X$, sia $X'$ la sua immagine nell'omotetia da $O$, e $X_1$ la sua immagine nell'omotetia da $P$, entrambe con fattore di scala $k$. Allora la traslazione che porta $P$ in $P'$ porta ogni $X_1$ in $X'$.
:::

::: proof
Sia $O = (a, b)$, $P = (c, d)$ e $X = (x, y)$. Per la @prop:simf-any-centre, la prima coordinata di $X'$ è $a + k(x - a)$, e la prima coordinata di $X_1$ è $c + k(x - c)$. La prima meno la seconda è
$$
a - ka - c + kc = (1 - k)(a - c).
$$
Allo stesso modo le seconde coordinate differiscono di $(1 - k)(b - d)$. Queste differenze non dipendono da $X$. Quindi la stessa traslazione porta ogni $X_1$ in $X'$. Per $X = P$ si ha $P_1 = P$, quindi questa traslazione porta $P$ in $P'$.
:::

Questo fatto ci permette di scegliere il centro che ci conviene. Un'omotetia da un punto qualsiasi è un'omotetia da un vertice della figura, seguita da una traslazione. Le dimostrazioni nella @sec:simf-parallel-cut e nella @sec:simf-two-angles usano questa scelta.

::: check chk:simf-enlarge
1. L'omotetia dall'origine con fattore di scala 3 porta $(2, -1)$ in quale punto?
2. In un'omotetia con centro $O$ e fattore di scala 1.5, $OA = 4$ cm. Quanto dista $A'$ da $O$, e dove si trova?
3. Un segmento di 6 cm va in un segmento di 2 cm in un'omotetia. Qual è il fattore di scala?
:::
