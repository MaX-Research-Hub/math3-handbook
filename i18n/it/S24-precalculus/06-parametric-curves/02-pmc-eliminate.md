---
title: "Dalle equazioni parametriche a un'unica equazione"
source: content/S24-precalculus/06-parametric-curves/02-pmc-eliminate.md
source_hash: "af71c499"
translator: agent
reviewed_by: ""
---

Le equazioni parametriche dicono dove si trova il punto a ogni istante. Spesso vogliamo anche vedere la traiettoria come una curva di tipo noto, data da un'unica equazione in $x$ e $y$. Per trovarla, eliminiamo $t$.

::: definition def:pmc-eliminate (Eliminazione del parametro)
**Eliminare il parametro** di una curva parametrica $x = f(t)$, $y = g(t)$ significa trovare un'equazione in $x$ e $y$, senza $t$, soddisfatta da ogni punto della curva.
:::

Ci sono due metodi comuni. Se una delle equazioni si può risolvere rispetto a $t$, la si sostituisce nell'altra. Se $t$ compare dentro un seno e un coseno, si usa un'identità come $\cos^2 t + \sin^2 t = 1$.

## Risolvere rispetto al parametro

::: example ex:pmc-line (Una retta)
Per $x = 1 + 2t$, $y = 3 - t$, la seconda equazione dà $t = 3 - y$. Allora $x = 1 + 2(3 - y) = 7 - 2y$, cioè
$$ x + 2y = 7. $$
È la retta della @sec:pmc-motion. Ogni punto della retta viene raggiunto, poiché ogni $y$ reale corrisponde a un $t = 3 - y$.
:::

::: example ex:pmc-sideways (Una parabola coricata)
Per $x = t^2$, $y = 2t$, la seconda equazione dà $t = \frac{y}{2}$, quindi
$$ x = \frac{y^2}{4}, \qquad\text{cioè}\qquad y^2 = 4x. $$
Questa è una parabola che si apre verso destra, con vertice nell'origine. Non è il grafico di una funzione di $x$, ma è il grafico di una funzione di $y$. Ogni suo punto viene raggiunto, poiché ogni numero reale $y$ è $2t$ per $t = \frac{y}{2}$.
:::

## Usare un'identità

Per $x = 3\cos t$, $y = 2\sin t$ si ha $\cos t = \frac{x}{3}$ e $\sin t = \frac{y}{2}$. L'identità $\cos^2 t + \sin^2 t = 1$ elimina $t$ e dà l'ellisse $\frac{x^2}{9} + \frac{y^2}{4} = 1$, come nella @sec:pmc-motion. Allo stesso modo, spostando il centro si ottengono ogni circonferenza e ogni ellisse con assi orizzontale e verticale.

::: proposition prop:pmc-standard (Parametrizzazioni standard)
(a) Il segmento da $P = (p_1, p_2)$ a $Q = (q_1, q_2)$ è la traiettoria
$$ x = (1 - t)p_1 + tq_1, \qquad y = (1 - t)p_2 + tq_2, \qquad 0 \le t \le 1. $$
(b) La circonferenza di centro $(h, k)$ e raggio $r$ è la traiettoria $x = h + r\cos t$, $y = k + r\sin t$, $0 \le t < 2\pi$.

(c) L'ellisse $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$ è la traiettoria $x = h + a\cos t$, $y = k + b\sin t$, $0 \le t < 2\pi$.
:::

::: proof
(a) In forma vettoriale, il punto è $(1 - t)\mathbf{p} + t\mathbf{q} = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$. Questa è la retta per $P$ con vettore direzione $\mathbf{q} - \mathbf{p}$, e $0 \le t \le 1$ dà il tratto da $P$ (per $t = 0$) a $Q$ (per $t = 1$).

(c) Il punto soddisfa $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = \cos^2 t + \sin^2 t = 1$. Viceversa, se $(x, y)$ sta sull'ellisse, allora il punto $\left(\frac{x - h}{a}, \frac{y - k}{b}\right)$ sta sulla circonferenza goniometrica, quindi è $(\cos t, \sin t)$ per un unico $t$ con $0 \le t < 2\pi$. La parte (b) è la parte (c) con $a = b = r$.
:::

Per $t = \frac{1}{2}$, la parte (a) dà il punto medio $\left(\frac{p_1 + q_1}{2}, \frac{p_2 + q_2}{2}\right)$, e per $t = \frac{1}{3}$ il punto che si trova a un terzo del percorso da $P$ a $Q$.

L'iperbole richiede un'altra identità. Dividendo $\cos^2 t + \sin^2 t = 1$ per $\cos^2 t$ si ottiene $1 + \tan^2 t = \frac{1}{\cos^2 t}$. Quindi il punto
$$ x = \frac{1}{\cos t}, \qquad y = \tan t, \qquad -\frac{\pi}{2} < t < \frac{\pi}{2} $$
soddisfa $x^2 - y^2 = 1$. Su questo intervallo $\cos t > 0$, quindi $x \ge 1$, e il punto percorre il ramo destro dell'iperbole della @sec:con-hyperbola, dal basso verso l'alto. L'@exr:con-hyperbola-param dava un altro modo di percorrere lo stesso ramo.

## Che cosa può perdere l'eliminazione

::: pitfall pit:pmc-lost (Controlla gli intervalli di $x$ e $y$)
Eliminare $t$ produce un'equazione soddisfatta dalla curva, ma il punto può percorrere solo una parte della curva data da quell'equazione. Prendi $x = \sin^2 t$, $y = \cos^2 t$. Sommando si ottiene $x + y = 1$, una retta. Ma $x = \sin^2 t$ è sempre compreso tra 0 e 1, quindi il punto non lascia mai il segmento da $(0, 1)$ a $(1, 0)$; si muove avanti e indietro lungo di esso, come mostra la @fig:pmc-lost. Allo stesso modo $x = t^2$, $y = t^4$ dà $y = x^2$, ma $x = t^2 \ge 0$, quindi il punto percorre solo la metà destra della parabola. Dopo aver eliminato, trova sempre i valori che $x$ e $y$ possono assumere.
:::

::: figure fig:pmc-lost {fig=s24-pmc-lost width=0.85}
Due curve che percorrono solo una parte della curva ottenuta eliminando $t$ (tratteggiata). (a) $x = \sin^2 t$, $y = \cos^2 t$ resta sul segmento di $x + y = 1$ tra gli assi. (b) $x = t^2$, $y = t^4$ percorre solo la metà destra di $y = x^2$.
:::

Ecco un altro esempio, che incontriamo di nuovo nella @sec:pmc-lissajous.

::: example ex:pmc-double (Una parabola dalla duplicazione)
Elimina $t$ da $x = \cos t$, $y = \cos 2t$. La formula di duplicazione $\cos 2t = 2\cos^2 t - 1$ dà
$$ y = 2x^2 - 1. $$
Poiché $x = \cos t$ è compreso tra $-1$ e 1, la curva percorre solo l'arco di questa parabola con $-1 \le x \le 1$. Quando $t$ va da 0 a $\pi$, il punto scende da $(1, 1)$ al vertice $(0, -1)$ e risale fino a $(-1, 1)$. Poi torna indietro per la stessa strada.
:::

::: check chk:pmc-eliminate
1. Elimina $t$ da $x = 2t + 1$, $y = 4t - 3$.
2. Elimina $t$ da $x = \sqrt{t}$, $y = t + 1$, e di' quale parte della curva viene percorsa.
3. Quale curva è $x = 2 + 3\cos t$, $y = -1 + 3\sin t$?
4. Scrivi le equazioni parametriche del segmento da $(1, 2)$ a $(4, 8)$. Quale punto si trova a un terzo del percorso?
:::
