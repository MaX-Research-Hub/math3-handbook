---
title: Esercizi
source: content/S17-functions-and-graphs/04-absolute-value-functions/exercises.md
source_hash: "be934467"
translator: agent
reviewed_by: ""
---

::: exercise exr:abs-evaluate {level=1}
Calcola.

(a) $|-7|$ (b) $|3 - 8|$ (c) $|-2| \cdot |5|$ (d) $|2 - \pi|$ (e) $|-3| - |-5|$ (f) $|(-3) - (-5)|$
:::

::: exercise exr:abs-without-bars {level=1}
Scrivi ogni espressione senza barre, in due casi: $|x + 3|$ e $|5 - 2x|$.
:::

::: exercise exr:abs-sentences {level=1}
Scrivi ogni frase con un valore assoluto.

(a) Il numero $x$ dista 4 unità da 7. (b) Il numero $x$ dista meno di 1 unità da $-3$. (c) Il numero $x$ dista almeno 2 unità da 0.5.
:::

::: exercise exr:abs-corners {level=1}
Per ogni grafico indica lo spigolo, la direzione di apertura e l'immagine.

(a) $y = |x + 4|$ (b) $y = -|x - 1| + 3$ (c) $y = 2|x| - 5$ (d) $y = |3x - 6|$
:::

::: exercise exr:abs-basic-solve {level=1}
Risolvi.

(a) $|x - 5| = 2$ (b) $|x + 2| \le 3$ (c) $|2x| > 6$ (d) $|x - 1| = 0$ (e) $|x| = -1$
:::

::: exercise exr:abs-floor-values {level=1}
Calcola $\lfloor 2.5 \rfloor$, $\lfloor -2.5 \rfloor$, $\lfloor -0.01 \rfloor$, $\lfloor \sqrt{10} \rfloor$, $\lceil -1.5 \rceil$ e $\lceil 4 \rceil$.
:::

::: exercise exr:abs-solve-cases {level=2}
Risolvi per casi e verifica ogni soluzione.

(a) $|x - 3| = 2x$ (b) $|2x + 1| = x + 5$
:::

::: exercise exr:abs-closer {level=2}
Risolvi $|x - 2| < |x + 4|$ in due modi: con le distanze ed elevando al quadrato entrambi i membri.
:::

::: exercise exr:abs-sum-graph {level=2}
Sia $f(x) = |x| + |x - 4|$.

(a) Scrivi $f$ a tratti e disegna il suo grafico.

(b) Risolvi $f(x) = 6$, $f(x) = 4$ e $f(x) = 3$.
:::

::: exercise exr:abs-three-pieces {level=2}
Sia
$$f(x) = \begin{cases} x + 3 & \text{se } x < -1, \\ x^2 + 1 & \text{se } -1 \le x \le 1, \\ 4 - 2x & \text{se } x > 1. \end{cases}$$
(a) Calcola $f(-3)$, $f(-1)$, $f(0)$, $f(1)$ e $f(3)$.

(b) Disegna il grafico. I tratti si uniscono?

(c) Trova l'immagine di $f$.
:::

::: exercise exr:abs-find-v {level=2}
Un grafico della forma $y = a|x - h| + k$ ha lo spigolo in $(-1, 3)$ e passa per $(1, -1)$. Trova $a$, $h$ e $k$, e trova le radici.
:::

::: exercise exr:abs-fold-ex {level=2}
Disegna i grafici di $y = |x^2 - 2x - 3|$ e $y = x^2 - 2|x| - 3$. Indica le radici e i punti di minimo o di massimo che non stanno sull'asse $x$.
:::

::: exercise exr:abs-floor-eq {level=2}
Risolvi.

(a) $\left\lfloor \frac x2 \right\rfloor = 3$ (b) $\left\lfloor x + \frac12 \right\rfloor = 4$ (c) $\lfloor x \rfloor^2 = 4$
:::

::: exercise exr:abs-parking {level=2}
Un parcheggio chiede 3 per ogni ora iniziata, ma non più di 15 per una giornata. Sia $P(t)$ la tariffa per $t$ ore, con $0 < t \le 24$.

(a) Calcola $P(0.5)$, $P(2)$, $P(2.1)$, $P(4.5)$ e $P(10)$.

(b) Scrivi $P(t)$ con la parte intera superiore e il $\min$. Da quale momento in poi la tariffa resta a 15?

(c) Disegna il grafico di $P$ per $0 < t \le 6$.
:::

::: exercise exr:abs-reverse {level=3}
Dimostra che $\big||a| - |b|\big| \le |a - b|$ per tutti i numeri reali $a$ e $b$. Usalo per dimostrare che l'immagine di $|x| - |x - 2|$ è contenuta in $[-2, 2]$.
:::

::: exercise exr:abs-ceiling {level=3}
La parte intera superiore $\lceil x \rceil$ è il più piccolo numero intero maggiore o uguale a $x$.

(a) Dimostra che $\lceil x \rceil = -\lfloor -x \rfloor$ per ogni reale $x$.

(b) Dimostra che $\lceil x \rceil = \lfloor x \rfloor + 1$ quando $x$ non è intero.
:::

::: exercise exr:abs-min-sum {level=3}
Trova il valore minimo di $S(x) = |x - 1| + |x - 2| + |x - 6|$ e il valore di $x$ in cui viene raggiunto. Dimostra la risposta in due modi: a tratti e con la disuguaglianza triangolare.
:::

::: exercise exr:abs-hermite {level=3}
Dimostra che $\lfloor x \rfloor + \left\lfloor x + \frac12 \right\rfloor = \lfloor 2x \rfloor$ per ogni numero reale $x$.
:::

::: exercise exr:abs-write-abs {level=3}
(a) Sia $c(x) = 0$ per $x < 0$, $c(x) = x$ per $0 \le x \le 2$ e $c(x) = 2$ per $x > 2$. Dimostra che $c(x) = \frac{|x| - |x - 2| + 2}{2}$.

(b) La funzione a tenda è $T(x) = 1 - |x|$ per $|x| \le 1$ e $T(x) = 0$ per $|x| > 1$. Dimostra che $T(x) = \frac{|x + 1| - 2|x| + |x - 1|}{2}$.
:::

::: exercise exr:abs-gauss {level=4 source=miller2026fn}
La funzione parte intera ha una lunga storia nella teoria dei numeri. Gauss usò la parentesi $[x]$ per indicarla nel 1808, e Iverson introdusse il simbolo $\lfloor x \rfloor$ e il nome inglese «floor» nel 1962. Questo esercizio conta i fattori 2 e 5 in $100! = 1 \cdot 2 \cdot 3 \cdots 100$.

(a) Spiega perché il numero di fattori 2 in $100!$ è $\left\lfloor \frac{100}{2} \right\rfloor + \left\lfloor \frac{100}{4} \right\rfloor + \left\lfloor \frac{100}{8} \right\rfloor + \dots$, e calcolalo.

(b) Quanti zeri ha $100!$ alla fine?

(c) Dimostra che $\left\lfloor \frac{\lfloor x \rfloor}{n} \right\rfloor = \left\lfloor \frac xn \right\rfloor$ per ogni reale $x$ e ogni intero positivo $n$. Usalo per spiegare perché $\left\lfloor \frac{\lfloor 100/2 \rfloor}{2} \right\rfloor = \left\lfloor \frac{100}{4} \right\rfloor$.
:::

## Parliamone

1. Il valore assoluto è una distanza da 0, e $|a - b|$ è una distanza tra due numeri. Quali altre regole di questo capitolo puoi spiegare con le distanze sulla retta dei numeri?
2. Perché il grafico di $|x|$ ha uno spigolo, mentre quello di $x^2$ ha un fondo arrotondato? Confronta i valori delle due funzioni vicino a $x = 0$.
3. In una risoluzione per casi, un caso può dare un numero che non è soluzione. Perché succede, e come può un grafico avvertirti?
4. Trova regole della vita quotidiana che sono funzioni definite a tratti o funzioni a gradini: prezzi, imposte, voti o tariffe postali. Quali di queste hanno salti, e dove?
