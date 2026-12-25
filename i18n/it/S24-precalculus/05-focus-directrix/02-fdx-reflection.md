---
title: "La tangente e la proprietà di riflessione"
source: content/S24-precalculus/05-focus-directrix/02-fdx-reflection.md
source_hash: "8d2182f0"
translator: agent
reviewed_by: ""
---

Un raggio di luce che colpisce uno specchio piano riparte con lo stesso angolo con cui è arrivato. In S16, l'@exr:iso-heron-reflection ha trovato questa regola cercando il percorso più breve da un punto a un altro passando per lo specchio. Uno specchio curvo si comporta in ogni punto come uno specchio piano lungo la retta tangente in quel punto. Quindi per seguire un raggio dentro un'antenna parabolica ci serve la tangente alla parabola, e la direttrice la dà con pochissima algebra.

## La tangente è un asse del segmento

Prendi la parabola $x^2 = 4fy$ con $f > 0$, il suo fuoco $F = (0, f)$ e la sua direttrice $\ell$, la retta $y = -f$. Per un punto $P = (x_0, y_0)$ della parabola, sia $D = (x_0, -f)$ la sua proiezione su $\ell$. Allora $PF = PD$, quindi $P$ sta sull'[[perpendicular-bisector|asse del segmento]] $FD$, come nella @fig:fdx-tangent.

::: lemma lem:fdx-bisector-tangent (La tangente divide a metà $FD$)
Sia $m$ l'asse del segmento $FD$. Allora $m$ passa per $P$, non è verticale e incontra la parabola solo in $P$. Quindi $m$ è la [[tangent-to-parabola|tangente]] in $P$, nel senso della @def:sys-tangent. Passa per il punto medio $M = \left(\frac{x_0}{2}, 0\right)$ di $FD$.
:::

::: proof
L'asse del segmento $FD$ è l'insieme dei punti equidistanti da $F$ e $D$, e $PF = PD$, quindi $P$ sta su $m$. I punti $F$ e $D$ hanno quote diverse, $f$ e $-f$, quindi $FD$ non è orizzontale e $m$, che gli è perpendicolare, non è verticale.

Sia $Q$ un punto di $m$ diverso da $P$, e sia $E$ la sua proiezione su $\ell$. Se $E = D$, allora $Q$ sta sulla retta verticale per $D$, che incontra $m$ solo in $P$; quindi $E \neq D$. Allora $QD$ è l'ipotenusa del triangolo rettangolo $QED$, e
$$ QF = QD > QE = d(Q, \ell). $$
Quindi $Q$ non sta sulla parabola. Il punto medio di $F = (0, f)$ e $D = (x_0, -f)$ è $\left(\frac{x_0}{2}, 0\right)$.
:::

::: figure fig:fdx-tangent {fig=s24-fdx-tangent width=0.6}
La parabola $x^2 = 4y$ e il suo punto $P = (3, 2.25)$. La tangente in $P$ è l'asse del segmento che unisce $F$ e $D$ e passa per il loro punto medio $M$. Un raggio che arriva dall'alto lungo la verticale per $P$ viene riflesso lungo $PF$: i tre angoli segnati sono uguali.
:::

Il lemma dà anche la pendenza della tangente. La retta $m$ passa per $M = \left(\frac{x_0}{2}, 0\right)$ e per $P = (x_0, y_0)$, quindi per $x_0 \neq 0$ la sua pendenza è
$$ \frac{y_0 - 0}{x_0 - \frac{x_0}{2}} = \frac{2y_0}{x_0} = \frac{x_0}{2f}, $$
usando $y_0 = \frac{x_0^2}{4f}$. Per $y = x^2$, con $f = \frac{1}{4}$, la pendenza è $2x_0$, come nella @prop:sys-tangent-slope di S15. Nel vertice, con $x_0 = 0$, i punti $P$ e $M$ coincidono e la tangente è l'asse $x$.

## Angoli uguali

::: theorem thm:fdx-reflection (La proprietà di riflessione della parabola)
In ogni punto $P$ di una parabola, la tangente forma angoli uguali con il segmento $PF$ verso il fuoco e con la retta per $P$ parallela all'asse. Quindi un raggio che viaggia parallelo all'asse e colpisce l'interno della parabola in $P$ esce lungo $PF$, passando per il fuoco. Un raggio che parte dal fuoco esce parallelo all'asse.
:::

::: proof
Se $P$ è il vertice, il raggio corre lungo l'asse, colpisce la tangente perpendicolarmente e torna indietro passando per $F$. Altrimenti, il triangolo $FPD$ ha $PF = PD$, quindi è un [[isosceles-triangle|triangolo isoscele]] di vertice $P$. I triangoli $PMF$ e $PMD$ hanno $PF = PD$, $MF = MD$ e il lato $PM$ in comune, quindi sono congruenti per il terzo criterio. Quindi la tangente $PM$ forma angoli uguali con $PF$ e con $PD$.

La retta $PD$ è la verticale per $P$, parallela all'asse. Un raggio che scende lungo questa retta fino a $P$ arriva lungo il prolungamento di $DP$ oltre $P$. L'angolo tra questo prolungamento e la tangente è opposto al vertice all'angolo tra $PD$ e la tangente. Quindi il raggio in arrivo e il raggio riflesso $PF$ formano angoli uguali con la tangente, che è la legge dello specchio. Un raggio che parte da $F$ percorre questo tragitto all'inverso.
:::

Questa è la **proprietà di riflessione** della parabola: ogni raggio parallelo all'asse viene mandato nel fuoco, come nella @fig:fdx-opening. Ogni raggio colpisce l'antenna con un angolo diverso, ma tutti arrivano in $F$. La parola *focus* in latino significa «focolare»: la luce del sole raccolta da uno specchio parabolico scalda il fuoco abbastanza da accendere una fiamma. Una seconda dimostrazione, con un triangolo isoscele sull'asse, è nell'@exr:fdx-isosceles.

## Piegare una parabola

Il lemma dà un modo di costruire una parabola con un foglio di carta. Segna un punto $F$ vicino al bordo inferiore del foglio e prendi il bordo come retta $\ell$. Scegli un punto $D$ sul bordo e piega il foglio in modo che $D$ cada su $F$. La piega è l'insieme dei punti equidistanti da $D$ e $F$, cioè l'asse del segmento $FD$. Quindi, per il @lem:fdx-bisector-tangent, è una tangente della parabola di fuoco $F$ e direttrice $\ell$. Ripeti con molti punti $D$, e le pieghe delimitano la parabola, come nella @fig:fdx-fold.

::: figure fig:fdx-fold {fig=s24-fdx-fold width=0.75}
Diciassette pieghe, ciascuna ottenuta portando un punto $D$ della retta $\ell$ (la linea spessa in basso) sul punto $F$. Ogni piega tocca la parabola di fuoco $F$ e direttrice $\ell$, e insieme la delimitano.
:::

## Progettare un'antenna

::: example ex:fdx-dish (Dove va il ricevitore)
Un'antenna parabolica è larga 60 cm e ha una profondità di 9 cm. Metti il suo vertice nell'origine con l'asse verso l'alto, come nella @fig:fdx-dish. Il suo bordo passa per $(30, 9)$ e la sua sezione è $x^2 = 4fy$, quindi $900 = 4f \cdot 9$ e $f = 25$. Il ricevitore va sull'asse, a 25 cm dal fondo dell'antenna. È 16 cm oltre il bordo: per questo il braccio di un'antenna sporge così tanto.
:::

::: figure fig:fdx-dish {fig=s24-fdx-dish width=0.7}
Un'antenna larga 60 cm e profonda 9 cm, disegnata in scala. Il fuoco $F$, dove va il ricevitore, è a 25 cm dal fondo, ben oltre il bordo.
:::

Un'antenna molto profonda ha il fuoco al suo interno, e una poco profonda lo ha molto lontano. Per un'antenna di larghezza $w$ e profondità $h$, il bordo è in $\left(\frac{w}{2}, h\right)$, quindi $\frac{w^2}{4} = 4fh$ e $f = \frac{w^2}{16h}$. Un faro d'automobile usa la proprietà di riflessione all'inverso. La lampadina sta nel fuoco di uno specchio parabolico, e la luce che dalla lampadina va verso lo specchio esce come un fascio parallelo.

## L'ellisse riflette da un fuoco all'altro

Anche l'ellisse ha una proprietà di riflessione, con il secondo fuoco al posto della sorgente lontana. Come per la circonferenza in S16, una tangente a un'ellisse è una retta che la incontra in un solo punto.

::: proposition prop:fdx-ellipse-reflection (La proprietà di riflessione dell'ellisse)
Sia $P$ un punto di un'ellisse di fuochi $F_1$ e $F_2$. La retta $m$ per $P$ che forma angoli uguali con $PF_1$ e con $PF_2$, da una parte e dall'altra di $P$, è la tangente in $P$. Quindi un raggio che parte da $F_1$ e colpisce l'interno dell'ellisse in $P$ viene riflesso verso $F_2$.
:::

::: proof
Se $P$ sta sulla retta $F_1F_2$, è un vertice, $m$ è la verticale in quel punto, e l'enunciato vale per simmetria. Altrimenti, sia $F_2'$ l'[[reflection-in-a-line|immagine simmetrica]] di $F_2$ rispetto a $m$, come nella @fig:fdx-ellipse-reflect. La riflessione lascia fermo $P$ e trasforma la semiretta $PF_2$ nella semiretta, dall'altra parte di $m$, che forma con $m$ lo stesso angolo. Quello è il prolungamento di $F_1P$ oltre $P$. Quindi $F_2'$ sta sulla retta $F_1P$, oltre $P$, con $PF_2' = PF_2$, e
$$ F_1F_2' = PF_1 + PF_2 = 2a. $$
Sia $Q$ un altro punto qualsiasi di $m$. Allora $QF_2 = QF_2'$, perché $m$ è lo specchio. I punti $F_1$, $Q$ e $F_2'$ non sono allineati, perché la retta $F_1F_2'$ incontra $m$ solo in $P$. Per la disuguaglianza triangolare,
$$ QF_1 + QF_2 = QF_1 + QF_2' > F_1F_2' = 2a, $$
quindi $Q$ è esterno all'ellisse. Quindi $m$ incontra l'ellisse solo in $P$, ed è la tangente. Gli angoli uguali sono la legge dello specchio.
:::

::: figure fig:fdx-ellipse-reflect {fig=s24-fdx-ellipse-reflect width=0.65}
L'ellisse $\frac{x^2}{25} + \frac{y^2}{9} = 1$ con la tangente in $P$. Un raggio che parte da $F_1$ viene riflesso verso $F_2$, con angoli uguali sui due lati. L'immagine simmetrica $F_2'$ di $F_2$ rispetto alla tangente sta sulla retta $F_1P$, alla distanza $2a = 10$ da $F_1$.
:::

Questa è la dimostrazione di S16 per il percorso più breve che rimbalza su una retta. Di tutti i percorsi da $F_1$ a $F_2$ passando per la retta $m$, quello per $P$ è il più breve, e tutti gli altri sono più lunghi di $2a$. L'iperbole ha una proprietà analoga, con la tangente tra i due segmenti che vanno ai fuochi, invece che all'esterno; è nell'@exr:fdx-hyperbola-reflect.

::: check chk:fdx-reflection
1. Un'antenna parabolica è larga 1.2 m e ha una profondità di 0.2 m. A che distanza dal fondo si trova il fuoco?
2. Usa il @lem:fdx-bisector-tangent per trovare la tangente a $x^2 = 4y$ nel punto $(2, 1)$, e verifica che incontra la parabola una sola volta.
3. Un suono parte dal fuoco $(-4, 0)$ della sala ellittica $\frac{x^2}{25} + \frac{y^2}{9} = 1$. Per quale punto passano tutti gli echi riflessi dalle pareti?
4. Un raggio viaggia lungo l'asse di uno specchio parabolico. Dove va dopo aver colpito lo specchio?
:::
