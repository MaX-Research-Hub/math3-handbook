---
title: Tangente e arcotangente
source: content/N1-calculus/16-elementary-functions/07-elem-tan-arctan.md
source_hash: "ba733b56"
translator: agent
reviewed_by: ""
---

La tangente è la pendenza della retta dall'origine al punto $(\cos t, \sin t)$ della circonferenza. È definita dove il coseno non è zero.

::: definition def:tan (Tangente)
La **tangente** è la funzione $\tan x = \dfrac{\sin x}{\cos x}$, per ogni numero reale $x$ con $\cos x \ne 0$, cioè $x \ne \pi/2 + k\pi$.
:::

Per l'@eq:elem-periodic, $\tan(x + \pi) = (-\sin x)/(-\cos x) = \tan x$, quindi la tangente ha periodo $\pi$. La studiamo su un periodo, $(-\pi/2, \pi/2)$. Per la regola del quoziente e la @prop:sin-sq-add-cos-sq,
$$ \tan' x = \frac{\cos x \cos x - \sin x \cdot (-\sin x)}{\cos^2 x} = \frac{1}{\cos^2 x} = 1 + \tan^2 x . $$ {#eq:elem-tan-derivative}
Quindi $\tan' > 0$ e la tangente è strettamente crescente su $(-\pi/2, \pi/2)$. Al crescere di $x \to \pi/2$ da sinistra, $\sin x \to 1$ e $\cos x \to 0$ assumendo valori positivi, quindi $\tan x \to \infty$; nello stesso modo $\tan x \to -\infty$ per $x \to -\pi/2$ da destra. Per il @thm:intermediate-value l'immagine di $(-\pi/2, \pi/2)$ è tutto $\mathbb{R}$.

In $\pi/4$ il seno e il coseno coincidono: $\sin(\pi/4) = \cos(\pi/4 - \pi/2) = \cos(-\pi/4) = \cos(\pi/4)$, per l'@eq:elem-quarter-turn. Quindi $\tan(\pi/4) = 1$ e con la @prop:sin-sq-add-cos-sq si ha $\sin(\pi/4) = \cos(\pi/4) = 1/\sqrt 2$.

::: definition def:arctan (Arcotangente)
L'**arcotangente** $\arctan : \mathbb{R} \to (-\pi/2, \pi/2)$ è l'inversa della tangente su $(-\pi/2, \pi/2)$: $\arctan y$ è l'unico $x \in (-\pi/2, \pi/2)$ tale che $\tan x = y$.
:::

Per il @thm:continuous-inverse l'arcotangente è continua e strettamente crescente, e per il @thm:inverse-derivative e l'@eq:elem-tan-derivative,
$$ \arctan' y = \frac{1}{\tan'(\arctan y)} = \frac{1}{1 + y^2} . $$ {#eq:elem-arctan-derivative}
L'arcotangente è costruita dalle serie di $\sin$ e $\cos$, attraverso un quoziente e un'inversa, eppure la sua derivata è una semplice funzione razionale. Poiché $\arctan 0 = 0$, il @thm:ftc-second dà
$$ \arctan x = \int_0^x \frac{dt}{1 + t^2} . $$ {#eq:elem-arctan-integral}
In particolare $\arctan 1 = \pi/4$, quindi $\pi = 4 \int_0^1 dt/(1 + t^2)$. La @fig:elem-tan-arctan mostra le due funzioni. L'arcotangente tende a $\pm \pi/2$ per $\pm\infty$, perché la tangente tende a $\pm\infty$ per $\pm \pi/2$.

::: figure fig:elem-tan-arctan {fig=n1-tan-arctan width=1}
(a) La tangente su $(-\pi/2, \pi/2)$, con gli asintoti verticali $x = \pm\pi/2$ tratteggiati. (b) La sua inversa, l'arcotangente, su $[-6, 6]$, con gli asintoti orizzontali $y = \pm\pi/2$ tratteggiati. Ogni grafico è l'immagine simmetrica dell'altro rispetto alla retta $y = x$.
:::

## Una serie per $\pi$

L'integrale dell'@eq:elem-arctan-integral dà una serie per $\pi$. La somma geometrica finita $1 - q + q^2 - \dots + (-q)^{n-1} = (1 - (-q)^n)/(1 + q)$, con $q = t^2$, dà
$$ \frac{1}{1 + t^2} = \sum_{k=0}^{n-1} (-1)^k t^{2k} + \frac{(-1)^n t^{2n}}{1 + t^2} . $$ {#eq:elem-geometric-remainder}
Questa identità è esatta, per ogni $n$ e ogni $t$; non c'è nessuna serie infinita.

::: proposition prop:leibniz-pi (La serie di Leibniz)
$$ \frac{\pi}{4} = 1 - \frac13 + \frac15 - \frac17 + \cdots = \sum_{k=0}^\infty \frac{(-1)^k}{2k + 1} . $$
Più precisamente, la somma parziale $S_n = \sum_{k=0}^{n-1} (-1)^k/(2k + 1)$ soddisfa $|\pi/4 - S_n| \le 1/(2n + 1)$.
:::

::: proof
Integriamo l'@eq:elem-geometric-remainder da 0 a 1. Per l'@eq:elem-arctan-integral e $\int_0^1 t^{2k}\,dt = 1/(2k + 1)$,
$$ \frac\pi4 = S_n + (-1)^n \int_0^1 \frac{t^{2n}}{1 + t^2}\,dt . $$
Su $[0, 1]$ la funzione integranda è compresa tra 0 e $t^{2n}$, quindi per il @thm:integral-properties l'integrale è compreso tra 0 e $\int_0^1 t^{2n}\,dt = 1/(2n + 1)$. Questo tende a 0 per $n \to \infty$.
:::

::: lean prop:leibniz-pi
:::

La serie serve a poco per i calcoli. Il suo errore dopo $n$ termini è circa $1/(4n)$ in $\pi/4$, quindi circa $1/n$ in $\pi$, e ogni nuova cifra decimale di $\pi$ richiede dieci volte più termini. La @fig:elem-leibniz-partial-sums mostra il lento zigzag. I numeri $4 S_n$ sono:

| $n$ | 1 | 2 | 3 | 4 | 10 | 100 | 1000 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $4 S_n$ | 4 | 2.66667 | 3.46667 | 2.89524 | 3.04184 | 3.13159 | 3.14059 |
| $\pi - 4 S_n$ | $-0.858$ | $0.475$ | $-0.325$ | $0.246$ | $0.0998$ | $0.0100$ | $0.00100$ |

::: figure fig:elem-leibniz-partial-sums {fig=n1-leibniz-partial-sums width=0.8}
I numeri $4 S_n$ per $n = 1, \dots, 30$ (punti). Stanno una volta sopra e una volta sotto $\pi$ (tratteggiata), all'interno delle curve $\pi \pm 4/(2n + 1)$ della @prop:leibniz-pi, e la distanza si riduce come $1/n$.
:::

Lo stesso integrale con $x$ al posto di 1 dà $\arctan x = x - x^3/3 + x^5/5 - \cdots$ per $|x| \le 1$, e per $x$ piccolo questa serie converge in fretta. Poiché $\tan$ soddisfa una formula di addizione, $\pi/4$ è una somma di arcotangenti di numeri piccoli. Per esempio $\arctan \tfrac12 + \arctan \tfrac13 = \pi/4$, per l'@exr:elem-tan-addition. La formula di Machin $\pi/4 = 4 \arctan \tfrac15 - \arctan \tfrac1{239}$ dell'@alg:machin guadagna più di una cifra per termine.

::: check chk:elem-tan
1. Trova la derivata di $\arctan(1/x)$ per $x > 0$ e spiega il risultato con $\arctan(1/x) = \pi/2 - \arctan x$.
2. Quanti termini della serie di Leibniz servono nella @prop:leibniz-pi per un errore inferiore a $10^{-4}$ in $\pi/4$?
3. Calcola $\arctan \tfrac12 \approx \tfrac12 - \tfrac1{24} + \tfrac1{160}$ e stima l'errore.
:::
