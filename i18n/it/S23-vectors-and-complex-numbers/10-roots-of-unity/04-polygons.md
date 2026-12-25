---
title: Poligoni regolari
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/04-polygons.md
source_hash: "1ae87cd8"
translator: agent
reviewed_by: ""
---

Le radici dell'unità danno poligoni regolari con centro $0$ e un vertice in $1$. Un poligono regolare in un disegno può avere il centro in qualsiasi punto e può essere ruotato in qualsiasi modo. Con i numeri complessi bastano una sottrazione e una moltiplicazione.

## Un poligono dal centro e da un vertice

Sia dato un poligono regolare con $n$ lati, centro $c$ e vertice $v$. Trasliamo il piano di $-c$, così che il centro vada in $0$ e il vertice vada in $v - c$. Ora i vertici sono le radici $n$-esime di $(v - c)^n$ e per il @thm:uni-nth-roots sono $(v - c)\,\omega^k$. Trasliamo di nuovo, di $c$. I vertici del poligono, in ordine antiorario, sono
$$ c + (v - c)\,\omega^k, \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-polygon}

::: example ex:uni-square-centre
Un quadrato ha centro $c = 1 + i$ e vertice $3 + i$. Trova gli altri vertici.

Qui $n = 4$, $\omega = i$ e $v - c = 2$. Per l'@eq:uni-polygon i vertici sono $1 + i + 2i^k$:
$$ 3 + i, \qquad 1 + 3i, \qquad -1 + i, \qquad 1 - i. $$
Ogni freccia dal centro a un vertice è la freccia precedente ruotata di $90^\circ$, cioè moltiplicata per $i$ (@fig:unity-square-centre).
:::

::: figure fig:unity-square-centre {fig=s23-unity-square-centre width=0.5}
Il quadrato con centro $c = 1 + i$ e vertice $3 + i$. La freccia da $c$ al vertice successivo è la freccia da $c$ a $3 + i$ moltiplicata per $i$.
:::

## Lati che ruotano

Percorri in senso antiorario un poligono regolare con $n$ lati. A ogni vertice giri a sinistra dello stesso angolo, e dopo $n$ svolte ti trovi di nuovo nella direzione iniziale. Quindi ogni svolta è di $\frac{2\pi}{n}$ e ogni lato, come freccia, è il lato precedente moltiplicato per $\omega$. Per i vertici $a_0, a_1, \dots, a_{n - 1}$ in ordine antiorario,
$$ a_{k + 1} - a_k = \omega\,(a_k - a_{k - 1}). $$
Per un triangolo questa regola dà un criterio con una sola equazione.

::: proposition prop:uni-equilateral (Triangoli equilateri)
Siano $a$ e $b$ numeri complessi distinti, sia $c$ un numero complesso e sia $\omega = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}$. Il triangolo con vertici $a$, $b$, $c$ in ordine antiorario è equilatero esattamente quando
$$ a + \omega b + \omega^2 c = 0. $$ {#eq:uni-equilateral}
:::

::: proof
Mostriamo prima che il triangolo è equilatero e antiorario esattamente quando $c - b = \omega\,(b - a)$. Se il triangolo è equilatero e antiorario, allora in $b$ il percorso che viene da $a$ gira a sinistra di $\frac{2\pi}{3}$ (@fig:unity-equilateral), e i lati hanno la stessa lunghezza. Quindi $c - b$ è $b - a$ ruotato di $\frac{2\pi}{3}$, cioè $\omega\,(b - a)$. Viceversa, sia $c - b = \omega\,(b - a)$. Allora $|c - b| = |b - a|$ e il percorso gira a sinistra in $b$. Per il @thm:uni-sum-zero, $1 + \omega = -\omega^2$, quindi
$$ a - c = -(b - a) - (c - b) = -(1 + \omega)(b - a) = \omega^2\,(b - a), $$
e anche $|a - c| = |b - a|$. Quindi i tre lati sono tutti uguali.

In secondo luogo, $c - b = \omega\,(b - a)$ equivale a $\omega a - (1 + \omega)\,b + c = 0$, cioè $\omega a + \omega^2 b + c = 0$. Moltiplichiamo per $\omega^2 \ne 0$ e usiamo $\omega^3 = 1$ e $\omega^4 = \omega$: si ottiene $a + \omega b + \omega^2 c = 0$.
:::

::: lean prop:uni-equilateral
:::

::: figure fig:unity-equilateral {fig=s23-unity-equilateral width=0.55}
Un triangolo equilatero $a$, $b$, $c$ in ordine antiorario. A ogni vertice il percorso gira a sinistra di $\frac{2\pi}{3}$, quindi ogni lato è il lato precedente moltiplicato per $\omega$.
:::

::: example ex:uni-third-vertex
Troviamo il punto $c$ tale che $0$, $2$, $c$ sia un triangolo equilatero in ordine antiorario.

Per la dimostrazione della @prop:uni-equilateral, $c = b + \omega\,(b - a)$ con $a = 0$ e $b = 2$. Quindi
$$ c = 2 + 2\omega = 2 + 2\left(-\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right) = 1 + \sqrt{3}\,i. $$
L'altezza di un triangolo equilatero di lato $2$ è $\sqrt{3}$, il che è coerente.
:::

::: pitfall pit:uni-orientation (Due triangoli su un lato)
Due triangoli equilateri hanno il lato da $a$ a $b$: uno da ogni parte della retta $ab$. La formula $c = b + \omega\,(b - a)$ dà quello a sinistra della freccia da $a$ a $b$, con $a$, $b$, $c$ in ordine antiorario. L'altro è $c' = b + \overline{\omega}\,(b - a)$. Una verifica con l'@eq:uni-equilateral deve prendere i vertici in ordine antiorario; nell'altro ordine, usa $a + \omega c + \omega^2 b = 0$.
:::

## Il pentagono regolare

Il valore di $\cos 72^\circ$ dall'@eq:uni-cos72 dà il lato del pentagono regolare nella circonferenza goniometrica.

::: example ex:uni-pentagon-side
Sia $\omega = \cos 72^\circ + i\sin 72^\circ$ e sia $s = |1 - \omega|$ il lato del pentagono regolare delle radici quinte dell'unità. Allora
$$ s^2 = (1 - \omega)(1 - \overline{\omega}) = 1 - (\omega + \overline{\omega}) + \omega\overline{\omega} = 2 - 2\cos 72^\circ = 2 - \frac{\sqrt{5} - 1}{2} = \frac{5 - \sqrt{5}}{2}. $$
Quindi $s = \sqrt{\frac{5 - \sqrt{5}}{2}} \approx 1.176$ (@fig:unity-pentagon).
:::

::: figure fig:unity-pentagon {fig=s23-unity-pentagon width=0.5}
Il pentagono regolare delle radici quinte dell'unità. Il piede della perpendicolare da $\omega$ all'asse reale si trova in $\cos 72^\circ = \frac{\sqrt{5} - 1}{4}$, e il lato è $s = \sqrt{(5 - \sqrt{5})/2}$.
:::

::: remark rem:uni-construct (Riga e compasso)
Il numero $\frac{\sqrt{5} - 1}{4}$ si ottiene da numeri interi con le quattro operazioni e una radice quadrata. Lunghezze di questo tipo si possono costruire con riga e compasso. Quindi il pentagono regolare si può costruire con questi strumenti: segna $\cos 72^\circ$ sull'asse reale e sali fino alla circonferenza goniometrica. Da studente, prima del 1798, Gauss scoprì che anche $\cos\frac{2\pi}{17}$ richiede solo radici quadrate, quindi si può costruire anche il poligono regolare di 17 lati [@oconnor1996b]. Per altri numeri di lati, come 7, non si può fare [@stillwell2010]. La dimostrazione richiede l'algebra di un volume successivo.
:::

::: check chk:uni-polygons
1. Un quadrato ha centro $0$ e vertice $1 + 2i$. Trova gli altri vertici.
2. Usa l'@eq:uni-equilateral per stabilire se $0$, $2$, $1 + \sqrt{3}\,i$ è un triangolo equilatero.
3. Un triangolo equilatero ha centro $0$ e vertice $2i$. Trova gli altri vertici.
:::
