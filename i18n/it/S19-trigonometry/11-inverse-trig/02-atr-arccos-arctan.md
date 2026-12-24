---
title: L'arcocoseno e l'arcotangente
source: content/S19-trigonometry/11-inverse-trig/02-atr-arccos-arctan.md
source_hash: "2e972b21"
translator: agent
reviewed_by: ""
---

Per il coseno e la tangente usiamo lo stesso metodo. L'unica domanda è quale parte del dominio mantenere.

## L'arcocoseno

Il coseno non è crescente su $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$: assume il valore $\frac12$ sia in $-\frac{\pi}{3}$ sia in $\frac{\pi}{3}$. Su $[0, \pi]$, il coseno decresce da 1 a $-1$ (@exr:wav-cos-decreasing). Quindi lì assume ogni valore di $[-1, 1]$ esattamente una volta.

::: definition def:atr-arccosine (Arcocoseno)
Sia $y$ un numero con $-1 \le y \le 1$. L'**arcocoseno** di $y$, scritto $\arccos y$, è l'angolo $x$ tale che
$$ 0 \le x \le \pi \qquad \text{e} \qquad \cos x = y . $$
La funzione $\arccos$ ha dominio $[-1, 1]$ e immagine $[0, \pi]$.
:::

L'angolo $\arccos y$ è il valore principale delle soluzioni di $\cos x = y$. Il grafico dell'arcocoseno è nella @fig:atr-graphs (a).

::: example ex:atr-arccos (Valori dell'arcocoseno)
$\arccos\frac12 = \frac{\pi}{3}$ e $\arccos 0 = \frac{\pi}{2}$. Inoltre $\arccos\left(-\frac{\sqrt3}{2}\right) = \frac{5\pi}{6}$, poiché $\frac{5\pi}{6}$ appartiene a $[0, \pi]$ e il suo coseno è $-\frac{\sqrt3}{2}$. L'arcocoseno di un numero negativo è un angolo ottuso, mai uno negativo.
:::

È per questo che con la calcolatrice si trova un angolo ottuso di un triangolo a partire dal coseno, non dal seno. Il teorema del coseno del Capitolo 4 dà il coseno di un angolo di un triangolo, e il suo arcocoseno è l'angolo, acuto o ottuso. Il seno di un angolo ottuso è anche il seno di un angolo acuto, quindi l'arcoseno non può distinguerli.

::: proposition prop:atr-arccos-neg (L'arcocoseno di un numero negativo)
Per ogni $y$ in $[-1, 1]$, $\arccos(-y) = \pi - \arccos y$.
:::

::: proof
Sia $x = \arccos y$, con $0 \le x \le \pi$. Allora $0 \le \pi - x \le \pi$, e $\cos(\pi - x) = -\cos x = -y$ (@thm:uci-symmetry). Quindi $\pi - x$ è l'arcocoseno di $-y$.
:::

## L'arcotangente

La tangente cresce nell'intervallo aperto $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ e lì assume ogni valore reale, per il @thm:wav-tangent del Capitolo 7. Quindi ogni numero reale è la tangente di un solo angolo di questo intervallo.

::: definition def:atr-arctan (Arcotangente)
Sia $y$ un numero reale. L'**arcotangente** di $y$, scritta $\arctan y$, è l'angolo $x$ tale che
$$ -\frac{\pi}{2} < x < \frac{\pi}{2} \qquad \text{e} \qquad \tan x = y . $$
La funzione $\arctan$ ha dominio $\mathbb{R}$ e immagine $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$.
:::

Il grafico dell'arcotangente è nella @fig:atr-graphs (b). Gli asintoti verticali della tangente diventano le rette orizzontali $y = \pm\frac{\pi}{2}$. Il grafico si avvicina sempre più a queste rette, ma non le raggiunge mai. L'arcotangente è una funzione dispari, come l'arcoseno: $\arctan(-y) = -\arctan y$.

::: figure fig:atr-graphs {fig=s19-atr-graphs width=1}
(a) Il grafico di $y = \arccos x$. Decresce da $\pi$ in $x = -1$ a 0 in $x = 1$. (b) Il grafico di $y = \arctan x$. Cresce e resta compreso tra le rette tratteggiate $y = -\frac{\pi}{2}$ e $y = \frac{\pi}{2}$.
:::

::: example ex:atr-arctan (Valori dell'arcotangente)
$\arctan 1 = \frac{\pi}{4}$, $\arctan\sqrt3 = \frac{\pi}{3}$ e $\arctan\left(-\frac{1}{\sqrt3}\right) = -\frac{\pi}{6}$. Con una calcolatrice, $\arctan 100 \approx 1.5608$, un po' meno di $\frac{\pi}{2} \approx 1.5708$.
:::

::: example ex:atr-slope (L'angolo di una strada)
Un cartello stradale indica che una strada sale di 12 m ogni 100 m di distanza orizzontale. La pendenza è $0.12$, quindi la strada forma l'angolo $\arctan 0.12 \approx 6.84^\circ$ con l'orizzontale. Per una retta di pendenza $m$, il Capitolo 5 dà l'angolo di inclinazione $\alpha$ con $\tan\alpha = m$ (@prop:uci-slope). Per $m \ge 0$ questo angolo è $\arctan m$. Per $m < 0$ è $\pi + \arctan m$, poiché l'angolo di inclinazione appartiene a $[0, \pi)$.
:::

::: check chk:atr-arccos-arctan
1. Trova $\arccos\left(-\frac12\right)$, $\arccos\frac{\sqrt2}{2}$ e $\arctan(-1)$.
2. Perché $\arccos\left(\cos\left(-\frac{\pi}{3}\right)\right)$ non è uguale a $-\frac{\pi}{3}$? Trova il suo valore.
3. Un triangolo ha lati 4, 5 e 7. Trova il suo angolo massimo con il teorema del coseno e l'arcocoseno.
:::
