---
title: Le equazioni fondamentali
source: content/S19-trigonometry/12-trig-equations/01-teq-basic.md
source_hash: "48ec2da8"
translator: agent
reviewed_by: ""
---

Un'**equazione goniometrica** è un'equazione in cui l'incognita compare dentro il seno, il coseno o la tangente, come in $\sin x = 0.3$ o $\cos 2x = \sin x$. In questa sezione risolviamo le tre equazioni fondamentali
$$ \sin x = a , \qquad \cos x = a , \qquad \tan x = a . $$
In questo capitolo, $x$ è in radianti e $k$ indica sempre un numero intero: $k = 0, \pm1, \pm2, \ldots$

## Il seno

Sulla circonferenza goniometrica, gli angoli con seno $a$ sono quelli che hanno il punto sulla retta $y = a$. Per $-1 < a < 1$ questa retta incontra la circonferenza in due punti, simmetrici rispetto all'asse $y$. Uno è il punto di $\alpha = \arcsin a$, l'altro è il punto di $\pi - \alpha$. La @fig:teq-circle (a) mostra i due punti.

::: figure fig:teq-circle {fig=s19-teq-circle width=0.9}
(a) La retta $y = a$ incontra la circonferenza goniometrica nei punti di $\alpha$ e $\pi - \alpha$. (b) La retta $x = a$ la incontra nei punti di $\beta$ e $-\beta$.
:::

::: theorem thm:teq-sine (Tutte le soluzioni di $\sin x = a$)
Sia $-1 \le a \le 1$ e sia $\alpha = \arcsin a$. Allora $\sin x = a$ esattamente quando
$$ x = \alpha + 2k\pi \qquad \text{oppure} \qquad x = \pi - \alpha + 2k\pi $$ {#eq:teq-sine}
per un numero intero $k$. Se $a > 1$ oppure $a < -1$, l'equazione non ha soluzioni.
:::

::: proof
I numeri nell'@eq:teq-sine sono soluzioni, poiché $\sin(\pi - \alpha) = \sin\alpha = a$ e il seno ha periodo $2\pi$.

Sia ora $x$ una soluzione qualsiasi. Esiste un intero $k$ tale che $y = x - 2k\pi$ appartiene all'intervallo $\left[-\frac{\pi}{2}, \frac{3\pi}{2}\right)$ e $\sin y = a$. Se $y \le \frac{\pi}{2}$, allora $y = \alpha$ per la definizione di arcoseno. Se $y > \frac{\pi}{2}$, allora $\pi - y$ appartiene a $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ e $\sin(\pi - y) = \sin y = a$. Quindi $\pi - y = \alpha$, cioè $y = \pi - \alpha$. In entrambi i casi $x = y + 2k\pi$ ha la forma nell'@eq:teq-sine.
:::

Le due liste di soluzioni costituiscono la **soluzione generale** dell'equazione: una formula, con un intero $k$, che dà ogni soluzione e nient'altro.

::: example ex:teq-half (L'equazione $\sin x = \frac12$)
Qui $\alpha = \arcsin\frac12 = \frac{\pi}{6}$. Quindi la soluzione generale è
$$ x = \frac{\pi}{6} + 2k\pi \qquad \text{oppure} \qquad x = \frac{5\pi}{6} + 2k\pi . $$
Per $k = 0$ si ottengono le due soluzioni $\frac{\pi}{6}$ e $\frac{5\pi}{6}$ in $[0, 2\pi)$. Per $k = -1$ si ottengono $-\frac{11\pi}{6}$ e $-\frac{7\pi}{6}$.
:::

::: example ex:teq-calculator (Un valore dalla calcolatrice)
Risolvi $\sin x = 0.3$. Una calcolatrice dà $\alpha = \arcsin 0.3 \approx 0.3047$. Quindi $x \approx 0.3047 + 2k\pi$ oppure $x \approx 2.8369 + 2k\pi$. In gradi, $x \approx 17.46^\circ + 360^\circ k$ oppure $x \approx 162.54^\circ + 360^\circ k$.
:::

::: pitfall pit:teq-one-family (La seconda lista)
La calcolatrice dà solo $\alpha$. Le soluzioni $\pi - \alpha + 2k\pi$ si perdono se ci si ferma a quel punto. Uno schizzo del seno e della retta $y = a$ mostra due soluzioni per ogni periodo, tranne quando $a = \pm1$.
:::

Per $a = 1$, $a = 0$ e $a = -1$ le due liste si possono scrivere come un'unica formula:
$$ \sin x = 1 \iff x = \frac{\pi}{2} + 2k\pi , \qquad \sin x = 0 \iff x = k\pi , \qquad \sin x = -1 \iff x = -\frac{\pi}{2} + 2k\pi . $$

## Il coseno

Gli angoli con coseno $a$ hanno il loro punto sulla retta $x = a$. Questa retta è verticale e i suoi due punti sulla circonferenza sono simmetrici rispetto all'asse $x$, come nella @fig:teq-circle (b). Quindi la seconda soluzione è $-\beta$ invece di $\pi - \beta$.

::: theorem thm:teq-cosine (Tutte le soluzioni di $\cos x = a$)
Sia $-1 \le a \le 1$ e sia $\beta = \arccos a$. Allora $\cos x = a$ esattamente quando
$$ x = \beta + 2k\pi \qquad \text{oppure} \qquad x = -\beta + 2k\pi , $$ {#eq:teq-cosine}
che scriviamo come $x = \pm\beta + 2k\pi$. Se $a > 1$ oppure $a < -1$, l'equazione non ha soluzioni.
:::

::: proof
Il coseno è pari, quindi $\cos(-\beta) = \cos\beta = a$, e il suo periodo è $2\pi$. Quindi i numeri nell'@eq:teq-cosine sono soluzioni. Sia $x$ una soluzione qualsiasi e scegli $k$ tale che $y = x - 2k\pi$ appartenga a $(-\pi, \pi]$. Se $y \ge 0$, allora $y = \beta$ per la definizione di arcocoseno. Se $y < 0$, allora $-y$ appartiene a $(0, \pi)$ e $\cos(-y) = a$, quindi $-y = \beta$.
:::

::: example ex:teq-cos (L'equazione $\cos x = -\frac12$)
Qui $\beta = \arccos\left(-\frac12\right) = \frac{2\pi}{3}$, e $x = \pm\frac{2\pi}{3} + 2k\pi$. In $[0, 2\pi)$ le soluzioni sono $\frac{2\pi}{3}$ e $-\frac{2\pi}{3} + 2\pi = \frac{4\pi}{3}$.
:::

## La tangente

La tangente ha periodo $\pi$ e su $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ assume ogni valore una sola volta (@thm:wav-tangent). Quindi una sola lista basta.

::: theorem thm:teq-tangent (Tutte le soluzioni di $\tan x = a$)
Per ogni numero reale $a$, $\tan x = a$ esattamente quando $x = \arctan a + k\pi$ per un numero intero $k$.
:::

::: proof
Questi numeri sono soluzioni, poiché la tangente ha periodo $\pi$. Se $\tan x = a$, scegli $k$ tale che $y = x - k\pi$ appartenga a $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right]$. Il valore $y = \frac{\pi}{2}$ non è possibile, poiché $\tan x$ esiste. Quindi $y$ appartiene a $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ e $\tan y = a$, quindi $y = \arctan a$.
:::

::: example ex:teq-tan (L'equazione $\tan x = -1$)
La soluzione generale è $x = -\frac{\pi}{4} + k\pi$. In $[0, 2\pi)$ le soluzioni sono $\frac{3\pi}{4}$ e $\frac{7\pi}{4}$, per $k = 1$ e $k = 2$.
:::

::: check chk:teq-basic
1. Trova la soluzione generale di $\cos x = \frac{\sqrt2}{2}$ e di $\tan x = \sqrt3$.
2. Trova la soluzione generale di $\sin x = -\frac{\sqrt3}{2}$ e le soluzioni in $[0, 2\pi)$.
3. Perché $\cos x = 1.5$ non ha soluzioni? Come lo mostra uno schizzo?
:::
