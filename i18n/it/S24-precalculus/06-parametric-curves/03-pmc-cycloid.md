---
title: "La cicloide"
source: content/S24-precalculus/06-parametric-curves/03-pmc-cycloid.md
source_hash: "f5707c95"
translator: agent
reviewed_by: ""
---

Ora possiamo rispondere alla prima domanda del capitolo. Una ruota rotola lungo una retta e noi seguiamo un punto della sua circonferenza.

::: definition def:pmc-cycloid (Cicloide)
Una ruota di raggio $r$ rotola senza strisciare lungo una retta. La **cicloide** è la curva descritta da un punto della circonferenza della ruota.
:::

«Senza strisciare» significa che la ruota non slitta: il tratto di strada percorso è lungo quanto l'arco della ruota che ha toccato la strada. Questa sola condizione determina tutta la curva.

## Le equazioni

Metti la retta sull'asse $x$ e fai rotolare la ruota verso destra, con il punto $P$ all'inizio nell'origine $O$. Sia $t$ l'angolo, in radianti, di cui la ruota ha girato. La @fig:pmc-cycloid-derive mostra la ruota all'angolo $t = 2.2$.

::: theorem thm:pmc-cycloid (Le equazioni della cicloide)
Dopo che la ruota ha girato dell'angolo $t$, il punto si trova in
$$ x = r(t - \sin t), \qquad y = r(1 - \cos t). $$
:::

::: proof
Sia $T$ il punto in cui la ruota tocca il terreno e $C$ il suo centro. Per la @prop:rad-arc-sector, l'arco $TP$ della circonferenza ha lunghezza $rt$. Poiché la ruota non slitta, anche $OT$ ha lunghezza $rt$, quindi $T = (rt, 0)$ e $C = (rt, r)$.

All'inizio, il raggio $CP$ punta verso il basso, nella direzione $(0, -1)$. Rotolando verso destra, la ruota gira in senso orario, quindi dopo l'angolo $t$ il raggio $CP$ punta nella direzione di $(0, -1)$ ruotata in senso orario di $t$. Quella direzione è $(-\sin t, -\cos t)$. Quindi
$$ P = C + r(-\sin t, -\cos t) = (rt - r\sin t,\ r - r\cos t). $$
:::

::: figure fig:pmc-cycloid-derive {fig=s24-pmc-cycloid-derive width=0.85}
Come si ricava la cicloide con $r = 1$ e $t = 2.2$. Il terreno $OT$ e l'arco $TP$ della circonferenza (disegnati con linee spesse) hanno la stessa lunghezza $rt$. Il raggio $CP$ forma l'angolo $t$ con il raggio $CT$, rivolto verso il basso. Rispetto a $C$, il punto $P$ è più a sinistra di $r\sin t$ e più in basso di $r\cos t$ (qui $\cos t < 0$, quindi $P$ è sopra $C$).
:::

La formula si può verificare per alcuni angoli. Per $t = \frac{\pi}{2}$ la ruota ha compiuto un quarto di giro e $P$ si trova a sinistra del centro, alla distanza $r$: la formula dà $\left(r\left(\frac{\pi}{2} - 1\right), r\right)$, che è $r$ a sinistra di $C = \left(\frac{\pi r}{2}, r\right)$. Per $t = \pi$ dà $(\pi r, 2r)$, il punto più alto della ruota.

## La forma di un arco

Quando $t$ va da 0 a $2\pi$, il punto si alza da terra, raggiunge il punto più alto per $t = \pi$ e torna a terra per $t = 2\pi$. Quindi un arco della cicloide ha larghezza $2\pi r$, la circonferenza della ruota, e altezza $2r$, il diametro. Gli archi si ripetono: $x(t + 2\pi) = x(t) + 2\pi r$ e $y(t + 2\pi) = y(t)$. Tra un arco e l'altro la curva tocca terra in punti aguzzi, detti cuspidi, in $x = 0, \pm 2\pi r, \pm 4\pi r, \dots$.

::: example ex:pmc-reflector (Il catarifrangente)
Per la ruota di bicicletta dell'inizio del capitolo, $r = 0.35$ metri. Ogni arco è largo $2\pi \cdot 0.35 \approx 2.20$ metri e alto $0.70$ metri. Un quarto di giro dopo aver toccato la strada, il catarifrangente si trova in
$$ \left(0.35\left(\frac{\pi}{2} - 1\right),\ 0.35\right) \approx (0.20,\ 0.35), $$
solo 20 centimetri in avanti ma già 35 centimetri in alto. L'arco è ripido vicino alla strada e piatto vicino alla cima.
:::

La cicloide ha due misure celebri. L'area sotto un arco è $3\pi r^2$, tre volte l'area della ruota, e la lunghezza di un arco è $8r$, quattro volte il diametro. Furono trovate nel Seicento; N1 le dimostra entrambe con gli integrali, e le note raccontano la storia.

::: pitfall pit:pmc-radians (L'angolo $t$ è in radianti e non compare nella figura)
La condizione di rotolamento $OT = rt$ vale solo quando $t$ è in radianti. Inoltre $t$ è l'angolo di cui la ruota ha girato, l'angolo in $C$ nella @fig:pmc-cycloid-derive. Non è l'angolo della semiretta da $O$ a $P$, né un angolo che si possa leggere sulla curva.
:::

## Punti interni ed esterni alla circonferenza

Un catarifrangente fissato su un raggio della ruota, alla distanza $d$ dal centro, si muove allo stesso modo con $d$ al posto di $r$ nella parte rotante. Il centro è ancora in $(rt, r)$, quindi il punto si trova in
$$ x = rt - d\sin t, \qquad y = r - d\cos t. $$
Una curva così si chiama trocoide. La @fig:pmc-trochoids mostra i due tipi.

Se $d < r$, il punto è interno alla circonferenza. La sua quota $r - d\cos t$ resta compresa tra $r - d > 0$ e $r + d$, quindi non tocca mai il terreno e la curva è un'onda liscia. Se $d > r$, il punto è esterno alla circonferenza, come il bordino di una ruota di treno, che scende sotto il piano della rotaia per tenere il treno sui binari. In fondo a ogni giro il punto è sotto il terreno e la curva forma dei cappi.

::: figure fig:pmc-trochoids {fig=s24-pmc-trochoids width=0.95}
Due trocoidi con $r = 1$, per due giri della ruota. (a) $d = \frac{1}{2}$: un punto su un raggio della ruota descrive un'onda che non tocca mai il terreno. (b) $d = \frac{3}{2}$: un punto del bordino di una ruota di treno descrive dei cappi e scende sotto la rotaia in fondo a ogni giro.
:::

Su ogni cappio il punto si muove all'indietro, in direzione opposta al moto del treno. Per vedere questo vicino a $t = 0$, ricorda dal @thm:nfo-sinc che $\sin t \approx t$ per $t$ piccolo. Allora $x \approx rt - dt = (r - d)t$, che è negativo per $t > 0$ piccolo quando $d > r$. Quindi, mentre il treno avanza, la parte più bassa del bordino si muove all'indietro. La @sec:pmc-speed rende preciso il significato di «si muove all'indietro», con una velocità.

::: check chk:pmc-cycloid
1. Una ruota di raggio 2 ha girato di $\frac{\pi}{2}$. Dove si trova il punto della cicloide?
2. A quali istanti il punto della cicloide è sul terreno, e dove?
3. Una ruota di raggio 0.3 metri rotola finché il catarifrangente, partito dal punto più basso, raggiunge per la prima volta il punto più alto. Di quanto si è spostata la ruota?
4. Per quali valori di $t$ il punto della cicloide si trova alla quota $r$, cioè all'altezza del centro?
:::
