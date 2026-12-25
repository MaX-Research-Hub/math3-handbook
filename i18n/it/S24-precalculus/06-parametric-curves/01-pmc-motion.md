---
title: "Punti in movimento"
source: content/S24-precalculus/06-parametric-curves/01-pmc-motion.md
source_hash: "6a5dcd2b"
translator: agent
reviewed_by: ""
---

Una nave su una carta nautica, una palla in aria e un catarifrangente su una ruota sono punti in movimento. A ogni istante il punto ha due coordinate, e ogni coordinata è un numero che varia nel tempo. Quindi il movimento è descritto da due funzioni del tempo, una per $x$ e una per $y$. È l'idea di tutto il capitolo.

## La definizione

::: definition def:pmc-curve (Curva parametrica)
Siano $I$ un intervallo e $f$ e $g$ due funzioni definite su $I$. La **curva parametrica** data da
$$ x = f(t), \qquad y = g(t), \qquad t \in I, $$
associa a ogni numero $t$ di $I$ il punto $P(t) = \big(f(t), g(t)\big)$. La variabile $t$ è il parametro, e le due equazioni sono le equazioni parametriche della curva. L'insieme di tutti i punti $P(t)$ è la traiettoria della curva.
:::

Spesso pensiamo a $t$ come al tempo e a $P(t)$ come alla posizione di un punto mobile nell'istante $t$. Allora la traiettoria è la scia che il punto lascia dietro di sé, come nella fotografia del catarifrangente. Al crescere di $t$, il punto percorre la traiettoria in un verso preciso, che indichiamo con delle frecce.

Hai incontrato il primo esempio in S23. La retta per il punto $A$ con vettore direzione $\mathbf{d}$ è l'insieme dei punti $\mathbf{r} = \mathbf{a} + t\mathbf{d}$, per la @def:line-vector-equation. Con $A = (1, 3)$ e $\mathbf{d} = (2, -1)$ le equazioni parametriche sono
$$ x = 1 + 2t, \qquad y = 3 - t. $$
Per $t = 0$ il punto si trova in $A$, e ogni unità di tempo lo sposta del vettore $(2, -1)$.

Il secondo esempio è la circonferenza goniometrica. Per la @prop:uci-point, il punto della circonferenza goniometrica corrispondente all'angolo $t$ è $(\cos t, \sin t)$. Quindi
$$ x = \cos t, \qquad y = \sin t, \qquad 0 \le t < 2\pi $$
percorre una volta la circonferenza goniometrica in senso antiorario, a partire da $(1, 0)$. Qui $t$ è sia un tempo sia un angolo, misurato in radianti. La circonferenza di raggio $r$ centrata nell'origine è $x = r\cos t$, $y = r\sin t$.

Dilatando la circonferenza si ottiene un'ellisse. Il punto $x = 3\cos t$, $y = 2\sin t$ soddisfa
$$ \frac{x^2}{9} + \frac{y^2}{4} = \cos^2 t + \sin^2 t = 1, $$
quindi appartiene all'ellisse con semiassi 3 e 2 della @sec:con-ellipse. La @fig:pmc-circle-ellipse confronta le due curve. Ogni punto dell'ellisse sta sulla stessa verticale di un punto della circonferenza di raggio 3, a due terzi della sua altezza.

::: figure fig:pmc-circle-ellipse {fig=s24-pmc-circle-ellipse width=0.9}
(a) La circonferenza goniometrica $x = \cos t$, $y = \sin t$, con i punti per $t = 0, \frac{\pi}{6}, \frac{2\pi}{6}, \dots$; la freccia indica il verso. (b) L'ellisse $x = 3\cos t$, $y = 2\sin t$. Un segmento verticale tratteggiato unisce ogni suo punto al punto $(3\cos t, 3\sin t)$ della circonferenza tratteggiata di raggio 3.
:::

Anche ogni grafico è una curva parametrica. Il grafico di $y = h(x)$ è la curva $x = t$, $y = h(t)$: il punto si muove verso destra a velocità costante, e la sua altezza è data da $h$. Quindi le curve parametriche comprendono tutti i grafici dei capitoli precedenti, e molti altri.

## Disegnare da una tabella

Per disegnare una curva parametrica senza computer, costruisci una tabella di $t$, $x$ e $y$, segna i punti e uniscili nell'ordine di $t$.

::: example ex:pmc-table (Una curva che attraversa sé stessa)
Disegna $x = t^2$, $y = t^3 - 3t$ per $-2 \le t \le 2$. La tabella è
$$ \begin{array}{c|ccccc} t & -2 & -1 & 0 & 1 & 2 \\ \hline x & 4 & 1 & 0 & 1 & 4 \\ y & -2 & 2 & 0 & -2 & 2 \end{array} $$
Il punto parte da $(4, -2)$, va in alto a sinistra passando per $(1, 2)$, scende nell'origine e fino a $(1, -2)$, e poi risale fino a $(4, 2)$. La @fig:pmc-plot mostra il risultato. Sostituendo $t$ con $-t$ $x$ non cambia e $y$ cambia segno, quindi la traiettoria è simmetrica rispetto all'asse $x$.

La traiettoria attraversa sé stessa sull'asse $x$. Lì $y = t^3 - 3t = t(t^2 - 3) = 0$, quindi $t = 0$ oppure $t = \pm\sqrt{3}$. Sia $t = -\sqrt{3}$ sia $t = \sqrt{3}$ danno il punto $(3, 0)$: il punto ci passa due volte, in due istanti diversi.
:::

::: figure fig:pmc-plot {fig=s24-pmc-plot width=0.5}
La curva $x = t^2$, $y = t^3 - 3t$ con i punti della tabella. Le frecce indicano il verso al crescere di $t$. La curva passa due volte per il punto $(3, 0)$, per $t = -\sqrt{3}$ e per $t = \sqrt{3}$.
:::

La curva dell'@ex:pmc-table non è il grafico di una funzione di $x$: sopra $x = 1$ ha due punti, $(1, 2)$ e $(1, -2)$. Le equazioni parametriche disegnano queste curve senza difficoltà, perché non chiedono mai $y$ come funzione di $x$.

Per sapere quando la curva passa per un dato punto, risolvi tutte e due le equazioni. Per il punto $(1, 2)$, l'equazione $t^2 = 1$ dà $t = 1$ oppure $t = -1$. Solo $t = -1$ dà anche $y = 2$, quindi la curva ci passa una volta sola, per $t = -1$.

## Una traiettoria, molte curve

Curve parametriche diverse possono avere la stessa traiettoria. Le curve
$$ x = \cos t,\ y = \sin t \qquad\text{e}\qquad x = \cos 2t,\ y = \sin 2t \qquad (0 \le t < 2\pi) $$
hanno entrambe come traiettoria la circonferenza goniometrica. La prima la percorre una volta; la seconda va a velocità doppia, quindi la percorre due volte. La curva $x = \cos t$, $y = -\sin t$ la percorre una volta nel verso opposto, cioè in senso orario. Invece $x = \cos t$, $y = \sin t$ per $0 \le t \le \pi$ copre solo la metà superiore.

::: pitfall pit:pmc-path (Una curva è più della sua traiettoria)
La traiettoria è l'insieme dei punti e dimentica il tempo. Due curve con la stessa traiettoria possono partire da punti diversi, procedere in versi diversi, muoversi a velocità diverse oppure compiere più giri. Quando una domanda chiede dove si trova il punto a un dato istante, o con quale velocità si muove, la traiettoria da sola non può rispondere. Tieni le equazioni parametriche.
:::

::: check chk:pmc-motion
1. Disegna $x = t - 1$, $y = t^2$ per $t = -2, -1, 0, 1, 2$. Quale curva è?
2. Dove si trova il punto dell'@ex:pmc-table per $t = 3$?
3. Per quali valori di $t$ il punto dell'@ex:pmc-table passa per $(4, -2)$?
4. Scrivi le equazioni parametriche della circonferenza di raggio 2 centrata nell'origine, percorsa una volta in senso orario a partire da $(2, 0)$.
:::
