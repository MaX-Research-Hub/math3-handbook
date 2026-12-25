---
title: "Coniche con un fuoco nel polo"
source: content/S24-precalculus/07-polar-curves/05-plr-conics.md
source_hash: "f48abb65"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 una conica era l'insieme dei punti $P$ tali che $PF = e \cdot d(P, \ell)$, per un fuoco $F$, una direttrice $\ell$ e l'eccentricità $e > 0$ (@def:fdx-conic). La distanza $PF$ è una coordinata polare se si pone il polo in $F$. Nella @sec:fdx-eccentricity abbiamo trovato l'equazione $r = \frac{ep}{1 - e\cos\theta}$. Ora che $r$ può essere negativo, possiamo dire esattamente quali punti dà.

## Un'equazione per tre curve

::: theorem thm:plr-conic (L'equazione polare di una conica)
Prendiamo come polo $O$ il fuoco e come direttrice la retta $x = -p$ con $p > 0$, e sia $e > 0$. La conica con questo fuoco, questa direttrice e questa eccentricità è la curva polare
$$ r = \frac{ep}{1 - e\cos\theta}, $$
per gli angoli $\theta$ con $e\cos\theta \neq 1$. Se $e \le 1$, il raggio $r$ è positivo per tutti questi angoli. Se $e > 1$, i punti con $r > 0$ formano il ramo dell'iperbole dalla parte del fuoco, e i punti con $r < 0$ formano l'altro ramo.
:::

::: proof
Sia $P = (x, y)$ e sia $(s, \varphi)$ un qualsiasi nome di $P$. Allora $PF = |s|$ e $x = s\cos\varphi$, e la distanza da $P$ alla direttrice è $|x + p|$. Il nome soddisfa l'equazione esattamente quando $s(1 - e\cos\varphi) = ep$, cioè quando
$$ s = e(s\cos\varphi + p) = e(x + p). $$
Se questo vale, allora $PF = |s| = e|x + p|$, quindi $P$ appartiene alla conica. Viceversa, sia $P$ un punto della conica, quindi $|s| = e|x + p|$. Il fuoco non appartiene alla conica, quindi $s \neq 0$, e allora $x + p \neq 0$. I due nomi $(s, \varphi)$ e $(-s, \varphi + \pi)$ di $P$ danno lo stesso $x$, e uno di essi ha il raggio con lo stesso segno di $x + p$. Quel nome soddisfa $s = e(x + p)$, e quindi l'equazione.

La dimostrazione mostra anche che il segno di $r$ è il segno di $x + p$. Quindi un punto con $r > 0$ si trova dal lato $x > -p$ della direttrice, dove sta il fuoco, e un punto con $r < 0$ dal lato opposto. Sia $e \le 1$ e supponiamo che un punto della conica abbia $x + p < 0$. Allora $x < -p < 0$, e
$$ PF = e|x + p| \le |x + p| = -x - p < -x \le PF, $$
che è impossibile. Quindi per $e \le 1$ ogni punto ha $r > 0$. Per $e > 1$, si presentano entrambi i segni, per $\theta = \pi$ e per $\theta = 0$. Per il @thm:fdx-eccentricity la conica è un'iperbole, e i suoi due rami stanno sui due lati della direttrice.
:::

La @fig:plr-conic-derive mostra le due distanze della dimostrazione per un punto di un'ellisse.

::: figure fig:plr-conic-derive {fig=s24-plr-conic-derive width=0.6}
L'ellisse $r = \frac{3/2}{1 - \frac{1}{2}\cos\theta}$, con il fuoco $F$ nel polo e la direttrice $x = -3$. Il punto $P$ per $\theta = \frac{\pi}{3}$ ha $PF = r = 2$, e la sua distanza dalla direttrice è $r\cos\theta + p = 1 + 3 = 4$, il doppio.
:::

::: example ex:plr-half (L'ellisse del Capitolo 5)
Nell'@ex:fdx-half il fuoco era $(0, 0)$, la direttrice $x = -3$ e $e = \frac{1}{2}$. Quindi $ep = \frac{3}{2}$, e l'ellisse è
$$ r = \frac{3/2}{1 - \frac{1}{2}\cos\theta} = \frac{3}{2 - \cos\theta}. $$
Per $\theta = 0$, $r = 3$, e per $\theta = \pi$, $r = 1$: i vertici sono $(3, 0)$ e $(-1, 0)$, quindi $2a = 4$, come là. Per $\theta = \frac{\pi}{2}$, $r = \frac{3}{2}$: la corda per il fuoco perpendicolare all'asse ha lunghezza $2ep = 3$.
:::

L'equazione contiene tutte e tre le coniche. La @fig:plr-conics le disegna per una stessa direttrice. Il denominatore $1 - e\cos\theta$ è almeno $1 - e$. Per $e < 1$ non è mai 0, quindi $r$ resta compreso tra $\frac{ep}{1 + e}$ e $\frac{ep}{1 - e}$, e la curva è chiusa. Per $e = 1$ il denominatore è 0 solo per $\theta = 0$, e la parabola si apre verso destra. Per $e > 1$ il denominatore è 0 nei due angoli con $\cos\theta = \frac{1}{e}$. Vicino a questi angoli $|r|$ cresce senza limite, e nell'@exr:plr-asymptotes dimostriamo che questi due angoli danno le direzioni degli asintoti.

::: figure fig:plr-conics {fig=s24-plr-conics width=0.95}
Le coniche $r = \frac{ep}{1 - e\cos\theta}$ con il fuoco $F$ nel polo e la direttrice $x = -1$. (a) L'ellisse con $e = \frac{1}{2}$ e la parabola con $e = 1$. (b) L'iperbole con $e = 2$. Il ramo attorno a $F$ viene da $r > 0$, e il ramo più scuro da $r < 0$, per $-\frac{\pi}{3} < \theta < \frac{\pi}{3}$. Le linee tratteggiate sono gli asintoti.
:::

::: pitfall pit:plr-directrix-side (Dove si trova la direttrice?)
Molti libri pongono la direttrice a destra, $x = p$, e allora l'equazione è $r = \frac{ep}{1 + e\cos\theta}$. Una direttrice $y = \pm p$ dà $\sin\theta$ al posto di $\cos\theta$. Prima di usare una formula, verificala per un angolo. Nella nostra forma, $\theta = \pi$ dà il vertice tra il fuoco e la direttrice.
:::

## Orbite

Per la prima legge di Keplero, un pianeta si muove su un'ellisse con il Sole in un fuoco. Poniamo il Sole nel polo e scriviamo l'orbita con il suo semiasse maggiore $a$ e la sua eccentricità $e$.

::: proposition prop:plr-orbit (L'equazione polare di un'orbita)
L'ellisse con semiasse maggiore $a$, eccentricità $e < 1$, un fuoco nel polo e la direttrice a sinistra è
$$ r = \frac{a(1 - e^2)}{1 - e\cos\theta}. $$
La distanza dal fuoco è minima per $\theta = \pi$, dove vale $a(1 - e)$, e massima per $\theta = 0$, dove vale $a(1 + e)$.
:::

::: proof
Per il @thm:plr-conic l'ellisse è $r = \frac{ep}{1 - e\cos\theta}$, e $r$ è minima quando $\cos\theta$ è minimo, per $\theta = \pi$, e massima per $\theta = 0$. Questi due punti sono i vertici sull'asse, sui due lati del fuoco, quindi la lunghezza dell'asse è
$$ 2a = \frac{ep}{1 + e} + \frac{ep}{1 - e} = \frac{2ep}{1 - e^2}. $$
Quindi $ep = a(1 - e^2)$, e le due distanze sono $\frac{a(1 - e^2)}{1 + e} = a(1 - e)$ e $\frac{a(1 - e^2)}{1 - e} = a(1 + e)$.
:::

::: example ex:plr-halley (Quando la cometa di Halley è vicina al Sole?)
La cometa di Halley ha $a = 17.8$ ua e $e = 0.967$, quindi $a(1 - e^2) \approx 17.8 \times 0.0649 \approx 1.155$, e la sua orbita è
$$ r = \frac{1.155}{1 - 0.967\cos\theta}. $$
La cometa è più vicina al Sole della Terra, che dista 1 ua, quando $r < 1$, cioè quando $1 - 0.967\cos\theta > 1.155$, ossia $\cos\theta < -0.160$. Questo vale per $99.2^\circ < \theta < 260.8^\circ$. Quindi la cometa è dentro l'orbita della Terra mentre percorre circa $162^\circ$ attorno al Sole, quasi mezzo giro. Eppure ci passa meno di tre mesi dei suoi 75 anni.
:::

L'ultima osservazione viene dalla seconda legge di Keplero: il segmento dal Sole al pianeta spazza aree uguali in tempi uguali. In un tempo breve il pianeta percorre un piccolo angolo $\Delta\theta$, e il segmento spazza un sottile settore di area circa $\frac{1}{2}r^2\Delta\theta$. Se le aree sono uguali, l'angolo è piccolo dove $r$ è grande. Quindi un pianeta si muove più velocemente attorno al Sole quando è più vicino, come nella @fig:plr-kepler. La Terra, con $e = 0.0167$, a inizio gennaio si muove più velocemente che a inizio luglio di un fattore $\left(\frac{1 + e}{1 - e}\right)^2 \approx 1.07$.

::: figure fig:plr-kepler {fig=s24-plr-kepler width=0.45}
La seconda legge di Keplero per un'orbita con $e = \frac{1}{2}$, con il Sole $S$ nel polo. I due settori colorati hanno la stessa area, quindi il pianeta li attraversa nello stesso tempo. Vicino al Sole il settore è corto e largo, lontano è lungo e stretto.
:::

::: check chk:plr-conics
1. Scrivi $r = \frac{6}{2 - \cos\theta}$ nella forma del @thm:plr-conic. Trova $e$ e $p$, e di' che conica è.
2. Trova in coordinate cartesiane i vertici dell'iperbole $r = \frac{4}{1 - 3\cos\theta}$. Quale di essi ha $r$ negativo?
3. Marte ha $a = 227.9$ milioni di km e $e = 0.093$. Scrivi la sua orbita nella forma della @prop:plr-orbit.
:::
