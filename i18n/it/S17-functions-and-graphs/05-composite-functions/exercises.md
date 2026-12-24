---
title: Esercizi
source: content/S17-functions-and-graphs/05-composite-functions/exercises.md
source_hash: "724ccdcc"
translator: agent
reviewed_by: ""
---

::: exercise exr:fcomp-values {level=1}
Siano $f(x) = 2x - 1$ e $g(x) = x^2 + 1$. Calcola.

(a) $(g \circ f)(3)$ (b) $(f \circ g)(3)$ (c) $(f \circ f)(3)$ (d) $(g \circ g)(1)$ (e) $(f \circ g)(-2)$ (f) $(g \circ f)(0)$
:::

::: exercise exr:fcomp-formulas {level=1}
Siano $f(x) = 3x + 2$ e $g(x) = x^2 - 1$. Trova le formule di $g \circ f$, $f \circ g$, $f \circ f$ e $g \circ g$. Sviluppa ogni formula.
:::

::: exercise exr:fcomp-table {level=1}
Le funzioni $f$ e $g$ su $\{1, 2, 3, 4\}$ hanno questi valori.

| $x$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $f(x)$ | 3 | 1 | 4 | 2 |
| $g(x)$ | 2 | 4 | 3 | 1 |

(a) Costruisci le tabelle di $g \circ f$, $f \circ g$ e $f \circ f$.

(b) Trova $f^4(x)$ per ogni $x$.
:::

::: exercise exr:fcomp-graph-read {level=1}
Usa i grafici della @fig:fcomp-read. Trova $(f \circ g)(0)$, $(f \circ g)(4)$, $(g \circ f)(2)$, $(f \circ f)(0)$ e $(g \circ g)(1)$.
:::

::: exercise exr:fcomp-fixed {level=1}
Trova tutti i punti fissi.

(a) $f(x) = x^2 - 2x$ (b) $f(x) = 3x - 4$ (c) $f(x) = \frac1x$ (d) $f(x) = x^3$
:::

::: exercise exr:fcomp-iterate-values {level=1}
Sia $f(x) = 3x - 2$.

(a) Calcola $f(2)$, $f^2(2)$ e $f^3(2)$.

(b) Trova le formule di $f^2(x)$ e $f^3(x)$. Confronta $f^2(x)$ con $\big(f(x)\big)^2$.
:::

::: exercise exr:fcomp-domain {level=2}
Trova $g \circ f$ e $f \circ g$ con i rispettivi domini.

(a) $f(x) = \sqrt x$ e $g(x) = \frac{1}{x - 4}$

(b) $f(x) = \sqrt{x - 1}$ e $g(x) = x^2$
:::

::: exercise exr:fcomp-decompose {level=2}
Scrivi ogni funzione come $g \circ f$ in modo che né $f$ né $g$ sia l'identità. Nel punto (e), usa tre macchine.

(a) $(x^2 - 3x)^4$ (b) $\sqrt{5 - 2x}$ (c) $\frac{1}{(x^2 + 1)^3}$ (d) $(x + 1)^2 + 3(x + 1) - 2$ (e) $\sqrt{1 + (x - 2)^2}$
:::

::: exercise exr:fcomp-commute {level=2}
(a) Trova tutte le funzioni lineari $g(x) = cx + d$ che commutano con $f(x) = 2x + 1$.

(b) Dimostra che ciascuna di loro ha il punto fisso $-1$. Spiegalo con il @thm:fcomp-linear-iterate.
:::

::: exercise exr:fcomp-range {level=2}
Trova l'immagine.

(a) $\sqrt{x^2 + 9}$ (b) $\frac{1}{x^2 + 4}$ (c) $x^4 - 4x^2 + 1$ (d) $x^4 + 4x^2 + 1$
:::

::: exercise exr:fcomp-solve {level=2}
Risolvi.

(a) $(x^2 + x)^2 - 8(x^2 + x) + 12 = 0$ (b) $x^4 - 7x^2 - 18 = 0$ (c) $x - 5\sqrt x + 6 = 0$
:::

::: exercise exr:fcomp-parity {level=2}
(a) Sia $f$ dispari e $g$ pari, entrambe con dominio $\mathbb{R}$. Dimostra che $g \circ f$ è pari.

(b) Verifica il punto (a) con $f(x) = x^3$ e $g(x) = |x| - 1$.

(c) Sia $f(x) = x^3$ e $g(x) = x + 1$. $g \circ f$ è pari, dispari o nessuna delle due?
:::

::: exercise exr:fcomp-linear-iterate {level=2}
Sia $f(x) = \frac x3 + 4$.

(a) Trova il punto fisso di $f$.

(b) Trova una formula per $f^n(0)$.

(c) Trova il più piccolo $n$ tale che $|f^n(0) - 6| < 0.01$.
:::

::: exercise exr:fcomp-tank {level=2}
Una vasca da giardino contiene 300 litri d'acqua. Ogni settimana il 10% dell'acqua evapora e poi entrano 50 litri di acqua piovana.

(a) Scrivi la macchina $f$ che trasforma la quantità all'inizio di una settimana nella quantità all'inizio della settimana successiva. Trova il suo punto fisso.

(b) Trova una formula per la quantità dopo $n$ settimane e calcolala per $n = 4$.

(c) Dopo quante settimane la vasca contiene per la prima volta più di 450 litri?
:::

::: exercise exr:fcomp-inner {level=3}
Sia $g(x) = 2x + 3$.

(a) Trova $f$ tale che $g(f(x)) = 4x^2 + 1$ per ogni $x$.

(b) Trova $f$ tale che $f(g(x)) = 4x^2 + 12x + 10$ per ogni $x$.

(c) Esiste una funzione $f$ con dominio $[0, \infty)$ tale che $f(x^2) = x$ per ogni $x$ reale?
:::

::: exercise exr:fcomp-involution {level=3}
(a) Sia $f(x) = \frac{x + 1}{x - 1}$ per $x \ne 1$. Dimostra che $f(f(x)) = x$ per ogni $x \ne 1$.

(b) Trova tutte le funzioni lineari $f(x) = ax + b$ con $f \circ f = \mathrm{id}$.
:::

::: exercise exr:fcomp-cycle {level=3}
Sia $f(x) = x^2 - 2$.

(a) Trova i punti fissi di $f$.

(b) Dimostra che $f(f(x)) - x = (x^2 - x - 2)(x^2 + x - 1)$.

(c) Trova i due numeri $x$ tali che $f(f(x)) = x$ e $f(x) \ne x$. Dimostra che $f$ trasforma ciascuno di essi nell'altro.
:::

::: exercise exr:fcomp-heron {level=3}
Sia $f(x) = \frac12\left(x + \frac2x\right)$ per $x > 0$.

(a) Dimostra che $f(x) - \sqrt 2 = \frac{(x - \sqrt 2)^2}{2x}$.

(b) Dimostra che $f(x) \ge \sqrt 2$ per ogni $x > 0$.

(c) Sia $x_1 = 1.5$ e $x_{n + 1} = f(x_n)$. Dimostra che $0 \le x_3 - \sqrt 2 < 0.00001$.
:::

::: exercise exr:fcomp-nested-abs {level=3}
(a) Disegna i grafici di $y = |x| - 1$, $y = \big||x| - 1\big|$, $y = \big||x| - 1\big| - 1$ e $y = \Big|\big||x| - 1\big| - 1\Big|$, uno dopo l'altro.

(b) Risolvi $\Big|\big||x| - 1\big| - 1\Big| = \frac12$.
:::

::: exercise exr:fcomp-dedekind {level=4 source=miller2026fn}
Nel 1888 Richard Dedekind descrisse una funzione come un'applicazione di un insieme in un insieme e introdusse la composizione delle applicazioni e le applicazioni iniettive. Un'applicazione è iniettiva quando ingressi diversi danno uscite diverse. Sia $S$ un insieme finito con $N$ elementi e sia $f$ una funzione da $S$ a $S$.

(a) Sia $x \in S$. Dimostra che la lista $x, f(x), f^2(x), \dots, f^N(x)$ contiene una ripetizione: $f^i(x) = f^j(x)$ per qualche $0 \le i < j \le N$.

(b) Sia $f$ iniettiva. Dimostra che $f^k(x) = x$ per qualche $k \ge 1$.

(c) Sia $f$ iniettiva. Dimostra che esiste un $m \ge 1$ tale che $f^m = \mathrm{id}$ su $S$.

(d) Fai un esempio di una funzione da $\{1, 2, 3\}$ a sé stessa per cui nessuna iterata $f^k$ con $k \ge 1$ è l'identità.
:::

## Parliamone

1. Trova esempi di macchine in fila nella vita quotidiana: una ricetta, un percorso con due autobus, o i tasti di una calcolatrice. L'ordine dei passi conta nei tuoi esempi?
2. Perché il dominio di $g \circ f$ dipende sia da $f$ sia da $g$, mentre il dominio di $f$ non dipende da $g$?
3. La stessa funzione può essere scomposta in macchine in modi diversi. Come scegli una scomposizione utile?
4. Nell'esempio del serbatoio, la quantità d'acqua si assesta intorno a 20 litri. Dove altro vedi una quantità che si stabilizza su un valore fisso? Che cosa determina la velocità con cui si stabilizza?
