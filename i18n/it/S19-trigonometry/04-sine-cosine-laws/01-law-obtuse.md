---
title: "Seno e coseno di un angolo ottuso"
source: content/S19-trigonometry/04-sine-cosine-laws/01-law-obtuse.md
source_hash: "8f4ba616"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 il seno di un angolo era il rapporto tra due lati di un triangolo rettangolo. Un triangolo rettangolo non ha angoli ottusi, quindi questa definizione si ferma a $90^\circ$. Ma un triangolo può avere un angolo ottuso, e i teoremi di questo capitolo hanno bisogno del suo seno e del suo coseno. In questa sezione descriviamo i rapporti con le coordinate, e poi la stessa descrizione vale fino a $180^\circ$.

## Un punto sul secondo lato

Poni un angolo $\theta$ con il vertice nell'origine $O$ e con un lato lungo il semiasse positivo delle $x$. Ruota l'altro lato in senso antiorario, in modo che finisca al di sopra dell'asse delle $x$. Sia $P = (x, y)$ un punto su questo secondo lato, alla distanza $r = OP > 0$ da $O$.

::: definition def:law-obtuse (Seno, coseno e tangente fino a $180^\circ$)
Sia $0^\circ < \theta < 180^\circ$ e sia $P = (x, y)$ un punto sul secondo lato di $\theta$, come sopra, con $r = OP$. Allora
$$ \sin \theta = \frac{y}{r}, \qquad \cos \theta = \frac{x}{r}, \qquad \tan \theta = \frac{y}{x} \quad \text{quando } x \ne 0 . $$
:::

I valori non dipendono dalla scelta di $P$. Un altro punto dello stesso lato è $P' = (kx, ky)$ con $k > 0$, alla distanza $kr$, e il fattore $k$ si semplifica in ogni rapporto.

Per un angolo acuto, la definizione dà i rapporti del Capitolo 1. Sia $Q = (x, 0)$. Il triangolo $OQP$ ha l'angolo retto in $Q$ e l'angolo $\theta$ in $O$. Il suo lato opposto a $\theta$ è $y$, il suo lato adiacente a $\theta$ è $x$ e la sua ipotenusa è $r$. Quindi $\frac{y}{r}$, $\frac{x}{r}$ e $\frac{y}{x}$ sono il seno, il coseno e la tangente della @def:rtt-trig.

Per $\theta = 90^\circ$, il secondo lato è il semiasse positivo delle $y$, e possiamo prendere $P = (0, 1)$. Quindi $\sin 90^\circ = 1$ e $\cos 90^\circ = 0$, e la tangente di $90^\circ$ non è definita.

Per un angolo ottuso, $P$ si trova a sinistra dell'asse delle $y$, quindi $x < 0$ (@fig:law-obtuse). Il punto è comunque sopra l'asse delle $x$, quindi $y > 0$.

::: figure fig:law-obtuse {fig=s19-law-obtuse width=0.6}
Un angolo ottuso $\theta$ e un punto $P(x, y)$ sul suo secondo lato, con $x < 0$. L'immagine simmetrica $P'(-x, y)$ rispetto all'asse delle $y$ giace sul secondo lato dell'angolo acuto $180^\circ - \theta$.
:::

Quindi per ogni angolo compreso tra $0^\circ$ e $180^\circ$:

1. $\sin \theta > 0$;
2. $\cos \theta > 0$ per un angolo acuto, $\cos 90^\circ = 0$ e $\cos \theta < 0$ per un angolo ottuso;
3. $\sin^2 \theta + \cos^2 \theta = 1$, poiché $x^2 + y^2 = r^2$ per la formula della distanza (@cor:pyt-distance).

## Angoli supplementari

L'immagine simmetrica nella @fig:law-obtuse dà i valori di un angolo ottuso a partire dai valori di un angolo acuto.

::: proposition prop:law-supplement (Angoli supplementari)
Per $0^\circ < \theta < 180^\circ$,
$$ \sin(180^\circ - \theta) = \sin \theta, \qquad \cos(180^\circ - \theta) = -\cos \theta , $$
e $\tan(180^\circ - \theta) = -\tan \theta$ quando $\theta \ne 90^\circ$.
:::

::: proof
Sia $P = (x, y)$ un punto sul secondo lato di $\theta$ e sia $P' = (-x, y)$ la sua immagine simmetrica rispetto all'asse delle $y$. La riflessione conserva le lunghezze, quindi $OP' = OP = r$. Conserva anche gli angoli e scambia i due semiassi delle $x$. Quindi l'angolo tra $OP'$ e il semiasse positivo delle $x$ è uguale all'angolo tra $OP$ e il semiasse negativo delle $x$. L'angolo $\theta$ e quest'angolo formano l'angolo piatto sull'asse delle $x$, quindi quest'angolo è $180^\circ - \theta$. Quindi $P'$ giace sul secondo lato di $180^\circ - \theta$, e
$$ \sin(180^\circ - \theta) = \frac{y}{r} = \sin \theta, \qquad \cos(180^\circ - \theta) = \frac{-x}{r} = -\cos \theta . $$
La tangente è il quoziente dei due.
:::

::: example ex:law-exact (Valori esatti degli angoli ottusi)
Per la @prop:law-supplement e i valori del Capitolo 2:

| $\theta$ | $120^\circ$ | $135^\circ$ | $150^\circ$ |
| --- | --- | --- | --- |
| $\sin \theta$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ |
| $\cos \theta$ | $-\frac12$ | $-\frac{\sqrt2}{2}$ | $-\frac{\sqrt3}{2}$ |
| $\tan \theta$ | $-\sqrt3$ | $-1$ | $-\frac{\sqrt3}{3}$ |

Ad esempio, $\sin 120^\circ = \sin 60^\circ$ e $\cos 120^\circ = -\cos 60^\circ$. Una calcolatrice in modalità gradi dà gli stessi valori: $\cos 120^\circ = -0.5$.
:::

## Un seno, due angoli

Per la @prop:law-supplement, gli angoli $30^\circ$ e $150^\circ$ hanno lo stesso seno $\frac12$. In generale, ogni valore $s$ con $0 < s < 1$ è il seno di due angoli compresi tra $0^\circ$ e $180^\circ$: un angolo acuto $\theta$ e l'angolo ottuso $180^\circ - \theta$. Una calcolatrice dà solo l'angolo acuto.

::: pitfall pit:law-one-sine (Il seno non determina l'angolo)
Se $\sin B = 0.8$ in un triangolo, allora $B \approx 53.13^\circ$ oppure $B \approx 126.87^\circ$. Entrambi sono possibili, finché non controlli gli altri elementi del triangolo. La Sezione 4 mostra quando il secondo angolo dà un secondo triangolo.
:::

Il coseno non ha questo problema.

::: proposition prop:law-cosine-fixes (Il coseno determina l'angolo)
Se $0^\circ < \alpha < \beta < 180^\circ$, allora $\cos \alpha > \cos \beta$. Quindi due angoli diversi compresi tra $0^\circ$ e $180^\circ$ hanno coseni diversi.
:::

::: proof
Se entrambi gli angoli sono acuti, allora $90^\circ - \alpha > 90^\circ - \beta$, quindi $\cos \alpha = \sin(90^\circ - \alpha) > \sin(90^\circ - \beta) = \cos \beta$ per la @prop:rtt-complement e la @prop:rtt-increasing. Se $\alpha$ è acuto e $\beta \ge 90^\circ$, allora $\cos \alpha > 0 \ge \cos \beta$. Se $\alpha \ge 90^\circ$, poni $\alpha' = 180^\circ - \beta$ e $\beta' = 180^\circ - \alpha$. Allora $0^\circ < \alpha' < \beta' \le 90^\circ$, e i primi due casi danno $\cos \alpha' > \cos \beta'$. Per la @prop:law-supplement questo dice $-\cos \beta > -\cos \alpha$, e quindi $\cos \alpha > \cos \beta$.
:::

Quindi quando conosciamo il coseno di un angolo di un triangolo, conosciamo l'angolo. Un coseno negativo significa un angolo ottuso.

::: check chk:law-obtuse
1. Calcola esattamente $\sin 135^\circ$ e $\cos 150^\circ$.
2. Sapendo che $\sin 25^\circ \approx 0.4226$ e $\cos 25^\circ \approx 0.9063$, trova $\sin 155^\circ$ e $\cos 155^\circ$.
3. Trova tutti gli angoli compresi tra $0^\circ$ e $180^\circ$ con $\sin \theta = \frac{\sqrt2}{2}$ e tutti quelli con $\cos \theta = -\frac12$.
:::
