---
title: Traslazione della parabola
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/02-par-shifts.md
source_hash: "4c5a3f71"
translator: agent
reviewed_by: ""
---

Il grafico di $y = x^2 + 3$ è il grafico di $y = x^2$ traslato di 3 unità verso l'alto: sopra ogni $x$, il valore è 3 in più. Qual è il grafico di $y = (x - 3)^2$? I suoi valori sono quelli di $x^2$, ma spostati di 3 posti: il valore di $(x - 3)^2$ in $x = 5$ è il valore di $x^2$ in $x = 2$.

## In alto e in basso, a sinistra e a destra

| $x$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|---|---|---|---|---|---|---|---|
| $y = (x - 3)^2$ | 9 | 4 | 1 | 0 | 1 | 4 | 9 |

La tabella di $y = (x - 3)^2$ è la tabella di $y = x^2$ spostata di 3 unità a destra. Il vertice è in $x = 3$, non in $x = 0$ (@fig:par-shifts).

::: figure fig:par-shifts {fig=s15-par-shifts width=1}
(a) Il grafico di $y = x^2 + 3$ è il grafico di $y = x^2$ traslato di 3 unità verso l'alto. (b) Il grafico di $y = (x - 3)^2$ è il grafico di $y = x^2$ traslato di 3 unità a destra. Le frecce mostrano dove vanno i punti $(-1, 1)$, $(0, 0)$ e $(2, 4)$.
:::

Lo dimostriamo seguendo ogni punto. Prendi un punto $(u, u^2)$ del grafico di $y = x^2$. Spostalo di 3 unità a destra: va in $(u + 3, u^2)$. Questo punto appartiene al grafico di $y = (x - 3)^2$, perché $\big((u + 3) - 3\big)^2 = u^2$. Viceversa, ogni punto $(x, y)$ del grafico di $y = (x - 3)^2$ proviene dal punto $(x - 3, y)$ di $y = x^2$. Quindi il grafico traslato è esattamente il nuovo grafico, e nient'altro.

::: pitfall pit:par-shift-direction
Il grafico di $y = (x - 3)^2$ si sposta a destra, e quello di $y = (x + 3)^2$ a sinistra. Il segno meno corrisponde a uno spostamento a destra. Controlla con il vertice: $(x - 3)^2 = 0$ per $x = 3$, a destra di 0.
:::

## La forma del vertice

Le traslazioni verso l'alto e a destra insieme ci danno il quadro generale.

::: definition def:par-vertex-form (Forma del vertice)
La **forma del vertice** di una funzione quadratica è $f(x) = a(x - h)^2 + k$, con numeri $a \ne 0$, $h$ e $k$.
:::

È la forma del quadrato completo del Capitolo 7. Il nome deriva dalla proposizione seguente.

::: proposition prop:par-vertex-form (Il grafico della forma del vertice)
Sia $a \ne 0$. Il grafico di $y = a(x - h)^2 + k$ è il grafico di $y = ax^2$ traslato di $h$ unità a destra e di $k$ unità verso l'alto. È una parabola con vertice $(h, k)$ e asse di simmetria $x = h$. Ha la concavità rivolta verso l'alto se $a > 0$ e verso il basso se $a < 0$.
:::

::: proof
Prendi un punto $(u, au^2)$ del grafico di $y = ax^2$. Si sposta in $(u + h, au^2 + k)$. Questo punto appartiene al nuovo grafico, perché $a\big((u + h) - h\big)^2 + k = au^2 + k$. Viceversa, un punto $(x, y)$ del nuovo grafico viene dal punto $(x - h, y - k)$, e $y - k = a(x - h)^2$, quindi quel punto appartiene al grafico di $y = ax^2$. Quindi il nuovo grafico è proprio il grafico traslato.

La traslazione porta il vertice $(0, 0)$ di $y = ax^2$ in $(h, k)$ e l'asse $x = 0$ nella retta $x = h$. In formule: per ogni $t$,
$$ f(h + t) = at^2 + k = a(-t)^2 + k = f(h - t), $$
quindi i punti alla stessa distanza $t$ dai due lati di $x = h$ hanno la stessa altezza. Se $a > 0$, allora $f(x) - k = a(x - h)^2 \ge 0$, con uguaglianza solo in $x = h$, quindi $(h, k)$ è il punto più basso. Se $a < 0$, la stessa differenza è $\le 0$, e $(h, k)$ è il punto più alto.
:::

::: example ex:par-read-vertex
Leggi il vertice, l'asse e la concavità.

(a) $y = 2(x - 1)^2 - 3$: vertice $(1, -3)$, asse $x = 1$, concavità verso l'alto.

(b) $y = -(x + 2)^2 + 4$: qui $x + 2 = x - (-2)$, quindi $h = -2$. Vertice $(-2, 4)$, asse $x = -2$, concavità verso il basso.

(c) $y = \frac{1}{2}x^2 - 5$: qui $h = 0$. Vertice $(0, -5)$, asse $x = 0$, concavità verso l'alto.

(d) $y = 3(x - 4)^2$: qui $k = 0$. Vertice $(4, 0)$, asse $x = 4$, concavità verso l'alto. Il vertice sta sull'asse $x$.
:::

La @fig:par-vertex-form mostra la parabola del punto (a) con il vertice, l'asse e due punti speculari.

::: figure fig:par-vertex-form {fig=s15-par-vertex-form width=0.75}
Il grafico di $y = 2(x - 1)^2 - 3$, con il vertice $(1, -3)$ e l'asse tratteggiato $x = 1$. I punti $(0, -1)$ e $(2, -1)$ si trovano alla stessa altezza sui due lati dell'asse. Il grafico interseca l'asse $x$ in $1 \pm \sqrt{1.5}$.
:::

La forma del vertice dà anche le intersezioni con gli assi. In (a), in $x = 0$: $y = 2 \cdot 1 - 3 = -1$. Per le intersezioni con l'asse $x$ risolvi $2(x - 1)^2 - 3 = 0$: $(x - 1)^2 = \frac{3}{2}$, quindi $x = 1 \pm \sqrt{1.5}$, cioè circa $-0.22$ e $2.22$. In (b), $-(x + 2)^2 + 4 = 0$ dà $(x + 2)^2 = 4$, quindi $x = 0$ oppure $x = -4$.

## Dalla figura all'equazione

Se conosciamo il vertice e un altro punto, conosciamo la parabola.

::: example ex:par-from-vertex
Una parabola ha vertice $(3, -2)$ e passa per $(5, 6)$. Trova la sua equazione.

Per la @prop:par-vertex-form, $y = a(x - 3)^2 - 2$ per un opportuno valore di $a$. Il punto $(5, 6)$ dà $6 = a \cdot 4 - 2$, quindi $a = 2$. L'equazione è $y = 2(x - 3)^2 - 2$, che sviluppata diventa $y = 2x^2 - 12x + 16$.
:::

::: example ex:par-arch
L'arcata di un ponte ha la forma di una parabola. È larga 20 m a livello dell'acqua e alta 5 m in mezzo. Quanto è alta a 4 m da un estremo?

Metti l'origine al centro della linea dell'acqua. Il vertice è $(0, 5)$ e l'arcata incontra l'acqua in $(-10, 0)$ e $(10, 0)$. Quindi $y = a x^2 + 5$, e $0 = 100a + 5$ dà $a = -\frac{1}{20}$. A 4 m dall'estremo, $x = 6$: $y = -\frac{36}{20} + 5 = 3.2$. Lì l'arcata è alta 3.2 m.
:::

La scelta dell'origine ha reso il lavoro più breve. Con l'origine a un estremo, il vertice sarebbe stato $(10, 5)$, e l'equazione $y = -\frac{1}{20}(x - 10)^2 + 5$ dà la stessa altezza 3.2 in $x = 4$.

::: check chk:par-shifts
1. Trova il vertice, l'asse e il verso di concavità: (a) $y = (x - 5)^2 + 1$ (b) $y = -3(x + 1)^2$ (c) $y = 4 - x^2$.
2. Il grafico di $y = x^2$ viene traslato di 2 unità a sinistra e di 3 verso il basso. Scrivi l'equazione del nuovo grafico.
3. Una parabola ha vertice $(-1, 4)$ e passa per $(1, 0)$. Trova la sua equazione.
4. Trova le intersezioni con l'asse $x$ di $y = (x - 2)^2 - 9$.
:::
