---
title: "Con che velocità si muove il punto?"
source: content/S24-precalculus/06-parametric-curves/05-pmc-speed.md
source_hash: "3718228e"
translator: agent
reviewed_by: ""
---

Una curva parametrica tiene conto del tempo, quindi possiamo chiederci con che velocità si muove il punto e in quale direzione. In S9 la velocità media era la distanza divisa per il tempo. Per un punto nel piano teniamo conto anche della direzione, e dividiamo lo spostamento per il tempo.

## Velocità media

Nell'intervallo di tempo da $t$ a $t + h$, il punto si muove da $P(t)$ a $P(t + h)$. La sua velocità media è il vettore
$$ \frac{P(t + h) - P(t)}{h} = \left(\frac{x(t + h) - x(t)}{h},\ \frac{y(t + h) - y(t)}{h}\right). $$
È diretto lungo la corda da $P(t)$ a $P(t + h)$, e la sua lunghezza è la lunghezza della corda divisa per il tempo.

::: definition def:pmc-velocity (Velocità e modulo della velocità)
Supponiamo che, quando $h$ si avvicina a 0, le due coordinate della velocità media si avvicinino ai numeri $u$ e $v$. Allora il vettore $(u, v)$ è la velocità del punto nell'istante $t$, e la sua lunghezza $\sqrt{u^2 + v^2}$ è il modulo della velocità.
:::

Le parole «si avvicina a» sono usate qui come nella @sec:new-from-old, dove $\frac{\sin x}{x}$ si avvicinava a 1. N1 le rende esatte. Per ora calcoliamo: facciamo diminuire $h$, semplifichiamo e vediamo quali numeri restano.

## Moto su una circonferenza

La @fig:pmc-secant mostra le velocità medie del punto $x = \cos t$, $y = \sin t$ per tre valori del passo temporale. Al diminuire di $h$, la corda ruota verso la retta tangente alla circonferenza, e la freccia si stabilizza.

::: figure fig:pmc-secant {fig=s24-pmc-secant width=0.6}
Velocità medie sulla circonferenza goniometrica in $t = 0.6$, per $h = 1.2$, $0.6$ e $0.3$: ogni freccia è la corda da $P(t)$ a $P(t + h)$ divisa per $h$. Al diminuire di $h$ le frecce ruotano verso la velocità $(-\sin t, \cos t)$ (spessa), che è tangente alla circonferenza.
:::

::: proposition prop:pmc-circle (La velocità su una circonferenza)
Il punto $x = r\cos\omega t$, $y = r\sin\omega t$, con $r > 0$ e $\omega > 0$, ha la velocità
$$ (-r\omega\sin\omega t,\ r\omega\cos\omega t) $$
nell'istante $t$. È perpendicolare al raggio, e il suo modulo è $r\omega$.
:::

::: proof
Supponiamo dapprima $r = \omega = 1$. Per la formula di addizione,
$$ \frac{\cos(t + h) - \cos t}{h} = -\sin t \cdot \frac{\sin h}{h} - \cos t \cdot \frac{1 - \cos h}{h}. $$
Quando $h$ tende a 0, $\frac{\sin h}{h}$ tende a 1 per il @thm:nfo-sinc. Inoltre $1 - \cos h = 2\sin^2\frac{h}{2}$, quindi
$$ \frac{1 - \cos h}{h} = \sin\frac{h}{2} \cdot \frac{\sin(h/2)}{h/2}, $$
che tende a $0 \cdot 1 = 0$. Quindi la prima coordinata tende a $-\sin t$. Allo stesso modo
$$ \frac{\sin(t + h) - \sin t}{h} = \cos t \cdot \frac{\sin h}{h} - \sin t \cdot \frac{1 - \cos h}{h} $$
tende a $\cos t$.

In generale, poniamo $s = \omega t$ e $k = \omega h$. Allora
$$ \frac{r\cos(\omega(t + h)) - r\cos\omega t}{h} = r\omega \cdot \frac{\cos(s + k) - \cos s}{k}, $$
e $k$ tende a 0 con $h$, quindi l'espressione tende a $-r\omega\sin s$. La seconda coordinata è analoga. Il prodotto scalare della velocità con il raggio $(r\cos s, r\sin s)$ è $-r^2\omega\cos s\sin s + r^2\omega\sin s\cos s = 0$, e la lunghezza della velocità è $r\omega\sqrt{\sin^2 s + \cos^2 s} = r\omega$.
:::

Il modulo $r\omega$ è quello della @prop:rad-speed, che l'aveva trovato dalla lunghezza di un arco di circonferenza. Ora conosciamo anche la direzione: lungo la retta tangente alla circonferenza, perpendicolare al raggio. Un sasso lanciato con una fionda vola via lungo questa retta.

## Una palla lanciata

Una palla viene lanciata da terra con velocità di modulo $v$, con un angolo $\alpha$ sopra l'orizzontale. La sua velocità iniziale è $(v\cos\alpha, v\sin\alpha)$. Se trascuriamo l'aria, il moto orizzontale mantiene la sua velocità, e la gravità fa scendere la quota di $\frac{1}{2}gt^2$ nell'intervallo di tempo $t$, dove $g \approx 9.8$ metri al secondo quadrato. Quindi
$$ x = vt\cos\alpha, \qquad y = vt\sin\alpha - \tfrac{1}{2}gt^2. $$
Queste sono le equazioni che trovò Galileo. La @fig:pmc-projectile le disegna per quattro angoli.

::: proposition prop:pmc-projectile (La traiettoria di una palla lanciata)
Sia $0 < \alpha < 90^\circ$. La palla si muove sulla parabola
$$ y = x\tan\alpha - \frac{g}{2v^2\cos^2\alpha}\,x^2, $$
con velocità $(v\cos\alpha,\ v\sin\alpha - gt)$ nell'istante $t$. Ricade alla distanza $R = \frac{v^2\sin 2\alpha}{g}$, che è massima per $\alpha = 45^\circ$, e sale alla quota $H = \frac{v^2\sin^2\alpha}{2g}$.
:::

::: proof
Eliminiamo $t$: dalla prima equazione $t = \frac{x}{v\cos\alpha}$, e sostituendo nella seconda si ottiene la parabola. Per la velocità, la prima coordinata della velocità media è $v\cos\alpha$ per ogni $h$. La seconda è
$$ \frac{v(t + h)\sin\alpha - \frac{1}{2}g(t + h)^2 - vt\sin\alpha + \frac{1}{2}gt^2}{h} = v\sin\alpha - gt - \tfrac{1}{2}gh, $$
che tende a $v\sin\alpha - gt$. La palla ricade quando $y = t\left(v\sin\alpha - \frac{1}{2}gt\right) = 0$ con $t > 0$, cioè in $t = \frac{2v\sin\alpha}{g}$. Allora $x = \frac{2v^2\sin\alpha\cos\alpha}{g} = \frac{v^2\sin 2\alpha}{g}$, per la formula di duplicazione. Questa è massima quando $\sin 2\alpha = 1$, cioè $\alpha = 45^\circ$. La palla è più alta quando la componente verticale della velocità è 0, in $t = \frac{v\sin\alpha}{g}$, a metà del tempo di volo, e lì $y = \frac{v^2\sin^2\alpha}{g} - \frac{v^2\sin^2\alpha}{2g} = \frac{v^2\sin^2\alpha}{2g}$.
:::

::: figure fig:pmc-projectile {fig=s24-pmc-projectile width=0.85}
Una palla lanciata a 20 metri al secondo con gli angoli $30^\circ$, $45^\circ$, $60^\circ$ e $75^\circ$. Con l'angolo $45^\circ$ arriva più lontano, a 40.8 metri. Con gli angoli $30^\circ$ e $60^\circ$ cade nello stesso punto, a 35.3 metri, perché $\sin 60^\circ = \sin 120^\circ$.
:::

## La ruota che rotola

Ora l'ultima domanda iniziale. Supponiamo che una ruota di raggio $r$ giri dell'angolo $t$ nel tempo $t$, così che il suo centro $(rt, r)$ si sposti verso destra con velocità $r$. Un punto del bordo si muove sulla cicloide del @thm:pmc-cycloid.

::: theorem thm:pmc-wheel (La velocità di un punto di una ruota che rotola)
Il punto $x = r(t - \sin t)$, $y = r(1 - \cos t)$ ha la velocità
$$ \big(r(1 - \cos t),\ r\sin t\big) $$
di modulo $2r\left|\sin\frac{t}{2}\right|$. La velocità è perpendicolare alla retta che unisce il punto al punto di contatto $T = (rt, 0)$, e il suo modulo è la distanza dal punto a $T$.
:::

::: proof
La velocità media è
$$ \left(r - r\cdot\frac{\sin(t + h) - \sin t}{h},\ -r\cdot\frac{\cos(t + h) - \cos t}{h}\right). $$
Per la dimostrazione della @prop:pmc-circle, i due quozienti tendono a $\cos t$ e $-\sin t$. Quindi la velocità è $(r - r\cos t, r\sin t)$. Il quadrato del suo modulo è
$$ r^2\left(1 - 2\cos t + \cos^2 t + \sin^2 t\right) = 2r^2(1 - \cos t) = 4r^2\sin^2\frac{t}{2}. $$
Il vettore da $T$ al punto è $(-r\sin t, r - r\cos t)$. Il suo prodotto scalare con la velocità è $-r^2\sin t(1 - \cos t) + r^2\sin t(1 - \cos t) = 0$, e il quadrato della sua lunghezza è $r^2\sin^2 t + r^2(1 - \cos t)^2 = 2r^2(1 - \cos t)$, lo stesso della velocità.
:::

La velocità del punto è la velocità $(r, 0)$ del centro più la velocità $(-r\cos t, r\sin t)$ della rotazione attorno al centro. In alto, per $t = \pi$, le due sono uguali e si sommano: il modulo è $2r$, il doppio della velocità della bicicletta. In basso, per $t = 0$, si cancellano: il punto che tocca la strada in quell'istante è fermo. Il teorema dice di più. A ogni istante la ruota gira attorno al suo punto di contatto, come se fosse incernierata lì. Ogni punto si muove perpendicolarmente alla retta che lo unisce a $T$, con una velocità proporzionale alla distanza da $T$. La @fig:pmc-wheel-velocity lo mostra.

::: figure fig:pmc-wheel-velocity {fig=s24-pmc-wheel-velocity width=0.75}
Le velocità di sette punti di una ruota che rotola, disegnate in scala ridotta, e la velocità del centro. Ogni freccia è perpendicolare alla linea tratteggiata dal punto di contatto $T$, e la sua lunghezza è proporzionale alla distanza da $T$. Il punto più alto si muove a velocità doppia rispetto al centro, e $T$ è fermo.
:::

Quindi le risposte alle domande iniziali sono queste. Il catarifrangente descrive archi larghi 2.2 metri e alti 0.7 metri. La sua velocità cambia di continuo: è 0 quando tocca la strada, e in alto è il doppio di quella della bicicletta. In una fotografia di una bicicletta in movimento i raggi nella parte alta della ruota sono sfocati, e quelli vicino alla strada sono nitidi.

::: pitfall pit:pmc-average (Una velocità media può nascondere il moto)
Su un giro completo di una circonferenza, il punto torna da dove è partito, quindi la sua velocità media è il vettore nullo, benché si sia mosso per tutto il tempo. La velocità media su un intervallo di tempo lungo dice poco sul moto in un dato istante. Ecco perché facciamo tendere $h$ a 0.
:::

::: check chk:pmc-speed
1. Trova la velocità media di $x = 2t$, $y = t^2$ da $t = 1$ a $t = 3$.
2. Trova la velocità di $x = 2t$, $y = t^2$ nell'istante $t$, e il suo modulo per $t = 1$.
3. Una palla viene lanciata a 30 metri al secondo con un angolo di $30^\circ$. Con $g = 9.8$, a che distanza ricade?
4. Una bicicletta procede a 5 metri al secondo. Con che velocità si muove il catarifrangente quando è alla stessa altezza del centro della ruota?
:::
