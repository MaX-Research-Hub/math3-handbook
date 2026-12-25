---
title: Il volume di una sfera
source: content/S12-geometry-and-transformations/12-cones-and-spheres/04-cone-sphere-volume.md
source_hash: "b484c56a"
translator: agent
reviewed_by: ""
---

Una palla non ha base, non ha vertice e non ha facce piane. Quindi le regole per prismi e piramidi non si applicano. Più di 2200 anni fa Archimede trovò un modo ingegnoso: confrontò una semisfera a un cilindro da cui è stato scavato un cono. In questa sezione seguiamo la sua idea.

## Sfere e semisfere

Una [[sphere|sfera]] con centro $O$ e raggio $r$ è il solido formato da tutti i punti la cui distanza da $O$ è al massimo $r$. La sua superficie è formata dai punti alla distanza esattamente $r$ da $O$. In parole semplici, una sfera è una palla.

Ogni piano passante per il centro taglia la sfera in due metà uguali. Ogni metà è una **semisfera**. Ha una faccia piana, un cerchio di raggio $r$, e una superficie curva. Una ciotola e una cupola sono semisfere.

## L'idea di Archimede

Metti una semisfera di raggio $r$ sulla sua faccia piana, come nella @fig:cone-archimedes (a). Accanto, metti un cilindro di raggio $r$ e altezza $r$. Scava un cono dal cilindro: il vertice del cono è al centro della base, e la sua base è la parte superiore del cilindro, come in (b).

::: figure fig:cone-archimedes {fig=s12-cone-archimedes width=0.95}
(a) Una semisfera di raggio $r$ poggia sulla sua faccia piana. (b) Un cilindro di raggio $r$ e altezza $r$, con un cono scavato al suo interno. Il vertice del cono è al centro della base. Un piano all'altezza $z$ taglia (a) secondo un cerchio e (b) secondo una corona circolare (in scuro).
:::

Entrambi i solidi hanno altezza $r$. Ora tagliali con un piano parallelo al pavimento all'altezza $z$. La @fig:cone-profile mostra i due solidi tagliati a metà per il centro e visti di lato, così possiamo misurare le sezioni.

::: figure fig:cone-profile {fig=s12-cone-profile width=0.75}
I due solidi della @fig:cone-archimedes tagliati a metà e visti di lato. (a) Metà del profilo della semisfera è un quarto di cerchio. All'altezza $z$ la sua sezione raggiunge $\sqrt{r^2 - z^2}$ dall'asse. (b) Il cilindro con il cono scavato è un quadrato meno un triangolo. All'altezza $z$ la sua sezione va da $z$ a $r$.
:::

::: proposition prop:cone-equal-cuts (Le sezioni di Archimede)
A ogni altezza $z$ con $0 \le z \le r$, il piano taglia la semisfera e il cilindro con il cono scavato in figure di uguale area,
$$\pi r^2 - \pi z^2.$$
:::

::: proof
La sezione della semisfera è un cerchio il cui centro sta sull'asse, all'altezza $z$ sopra il centro $O$. Chiamiamo il suo raggio $s$. Prendiamo un punto $P$ sul bordo di questo cerchio, come nella @fig:cone-profile (a). La distanza $OP$ è $r$, perché $P$ sta sulla superficie della sfera. Il triangolo con vertici $O$, $P$ e il centro del cerchio ha un angolo retto nel centro del cerchio. I suoi cateti sono $z$ e $s$, e la sua ipotenusa è $r$. Per il teorema di Pitagora (@thm:pyth-theorem), $s^2 + z^2 = r^2$, quindi $s^2 = r^2 - z^2$. Il cerchio ha area $\pi s^2 = \pi r^2 - \pi z^2$.

La sezione del cilindro è un cerchio di raggio $r$. La sezione del cono all'altezza $z$ è un cerchio di raggio $z$. Il cono cresce da un punto alla base fino al raggio $r$ all'altezza $r$. Quindi a ogni altezza il suo raggio è uguale all'altezza, come mostra la diagonale nella @fig:cone-profile (b). Quando togliamo il cono, la sezione è una corona circolare: il cerchio di raggio $r$ meno il cerchio di raggio $z$. La sua area è $\pi r^2 - \pi z^2$.
:::

## Il volume

Sopra l'altezza $r$ nessuno dei due solidi viene tagliato. Quindi il principio di Cavalieri dice che la semisfera ha lo stesso volume del cilindro con il cono scavato. Il cilindro ha volume $\pi r^2 \times r = \pi r^3$. Il cono ha volume $\frac{1}{3}\pi r^2 \times r = \frac{1}{3}\pi r^3$. Quindi la semisfera ha volume
$$\pi r^3 - \frac{1}{3}\pi r^3 = \frac{2}{3}\pi r^3.$$
Una sfera è fatta di due semisfere.

::: theorem thm:cone-sphere-volume (Il volume di una sfera)
Il **volume di una sfera** di raggio $r$ è
$$V = \frac{4}{3}\pi r^3.$$
Una semisfera di raggio $r$ ha volume $\frac{2}{3}\pi r^3$.
:::

::: proof
Per la @prop:cone-equal-cuts e il principio di Cavalieri, una semisfera ha il volume di un cilindro di raggio $r$ e altezza $r$, meno il cono con la stessa base e la stessa altezza. Cioè $\pi r^3 - \frac{1}{3}\pi r^3 = \frac{2}{3}\pi r^3$. Due semisfere formano la sfera, quindi $V = 2 \times \frac{2}{3}\pi r^3 = \frac{4}{3}\pi r^3$.
:::

Il raggio è elevato al cubo in questa formula, perché un volume ha tre lunghezze. Una palla di raggio 3 cm ha volume
$$V = \frac{4}{3} \times \pi \times 3^3 = \frac{4}{3} \times 27\pi = 36\pi \approx 113.1\ \text{cm}^3.$$

## Una sfera in un cilindro

Metti una palla di raggio $r$ nella scatola più piccola che la contiene, come nella @fig:cone-in-cylinder. La scatola è un cilindro di raggio $r$ e altezza $2r$. La palla tocca il fondo, il coperchio e il fianco tutto intorno.

::: figure fig:cone-in-cylinder {fig=s12-cone-in-cylinder width=0.4}
Una palla di raggio $r$ in un cilindro che la racchiude. Il cilindro ha raggio $r$ e altezza $2r$.
:::

Il cilindro ha volume $\pi r^2 \times 2r = 2\pi r^3$. La palla ha volume $\frac{4}{3}\pi r^3$, che è $\frac{2}{3}$ di $2\pi r^3$. Quindi la palla riempie i due terzi della scatola. Un cono nella stessa scatola, con la stessa base e la stessa altezza, ha volume $\frac{1}{3} \times 2\pi r^3 = \frac{2}{3}\pi r^3$. I volumi del cono, della palla e del cilindro stanno nel rapporto
$$\frac{2}{3}\pi r^3 : \frac{4}{3}\pi r^3 : 2\pi r^3 = 1 : 2 : 3.$$
Archimede dimostrò questo rapporto, e ne andava fiero.

::: example ex:cone-football (Un pallone da calcio)
Un pallone da calcio ha raggio 11 cm. Il suo volume è
$$V = \frac{4}{3} \times \pi \times 11^3 = \frac{4}{3} \times 1331\pi \approx 5575\ \text{cm}^3,$$
cioè circa 5.6 litri d'aria.
:::

::: example ex:cone-bowl (Una ciotola)
Una ciotola è una semisfera di raggio interno 6 cm. Contiene
$$V = \frac{2}{3} \times \pi \times 6^3 = \frac{2}{3} \times 216\pi = 144\pi \approx 452\ \text{cm}^3,$$
cioè un po' meno di mezzo litro.
:::

::: pitfall pit:cone-cube-radius (Eleva il raggio al cubo)
Ben trova il volume della palla di raggio 3 cm come $\frac{4}{3}\pi \times 3^2 = 12\pi$. Eleva il raggio al quadrato invece che al cubo. Un volume richiede tre lunghezze, quindi il raggio compare tre volte: $r^3 = r \times r \times r$. Inoltre, quando un problema dà il diametro di una palla, prima dividilo a metà.
:::

::: check chk:cone-sphere-volume
1. Calcola il volume di una palla di raggio 6 cm. Dai la risposta con $\pi$.
2. Una biglia di vetro ha diametro 2 cm. Calcola il suo volume con una cifra decimale.
3. Una cupola è una semisfera di raggio 10 m. Quanti metri cubi d'aria ci sono dentro?
:::
