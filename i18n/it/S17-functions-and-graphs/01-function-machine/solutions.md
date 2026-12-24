---
title: Soluzioni
source: content/S17-functions-and-graphs/01-function-machine/solutions.md
source_hash: "8231fd64"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dom-machine
1. $f(x) = 3(x - 4)$. Quindi $f(0) = -12$ e $f(-1) = -15$. Da $3(x - 4) = 0$ si ottiene $x = 4$.
2. Solo (a) è una funzione. In (b) due frecce escono da 1. In (c) nessuna freccia esce da 2.
3. Da $5 - 2x = 11$ si ottiene $x = -3$. Per ogni $y$, l'ingresso $x = \frac{5 - y}{2}$ dà $f(x) = y$. Questo è la @prop:dom-linear-range con $m = -2$.
4. Sì. $(x - 1)(x + 1) + 1 = x^2 - 1 + 1 = x^2$ per ogni $x$, e i domini e i codomini coincidono.
:::

::: answer chk:dom-notation
1. $g(2) = -1$, $g(-2) = -1$, $g(0.5) = 2.75$ e $g(a - 1) = 3 - (a^2 - 2a + 1) = -a^2 + 2a + 2$.
2. $f(1 + 4) = f(5) = 15$, ma $f(1) + f(4) = 7 + 13 = 20$. La regola $2x + 5$ ha $c = 5 \ne 0$, quindi per la @prop:dom-additive la differenza è $-c = -5$ per ogni coppia.
3. $\frac{3(x + h)^2 - 3x^2}{h} = \frac{6xh + 3h^2}{h} = 6x + 3h$.
4. $3 - x^2 = -6$ dà $x^2 = 9$, quindi $x = 3$ oppure $x = -3$. L'equazione $3 - x^2 = 4$ dà $x^2 = -1$, che non ha soluzione reale, quindi nessun ingresso dà 4.
:::

::: answer chk:dom-graph
1. $f(1) = -1$, $f(-2) = 5$, $f(0) = -3$ e $f(-1) = -1$. Quindi $(1, -1)$, $(-2, 5)$ e $(-1, -1)$ appartengono al grafico, mentre $(0, 3)$ no.
2. La retta $x = 2$ non è un grafico: la retta verticale $x = 2$ la incontra in infiniti punti. La retta $y = 2$ è il grafico della funzione che vale 2 per ogni $x$.
3. No: la retta $x = 3$ incontra $y^2 = x + 1$ in $(3, 2)$ e $(3, -2)$. La metà inferiore supera il criterio. È il grafico di $x \mapsto -\sqrt{x + 1}$ con dominio $[-1, \infty)$.
4. Una soluzione. La retta orizzontale $y = 5$ incontra il grafico una sola volta, tra $x = 3$ e $x = 4$, perché $f(3) = 0$ e $f(4) = 7.5$.
:::

::: answer chk:dom-domain
1. (a) $(-2, 5]$ (b) $[0, \infty)$ (c) $(-\infty, -1)$.
2. (a) $2x + 1 \ne 0$: $\left(-\infty, -\frac12\right) \cup \left(-\frac12, \infty\right)$. (b) $2x - 6 \ge 0$: $[3, \infty)$. (c) $4 - x > 0$: $(-\infty, 4)$.
3. $x^2 - 9 = (x + 3)(x - 3) \ge 0$. Per la @prop:dom-two-factors, il dominio naturale è $(-\infty, -3] \cup [3, \infty)$.
4. La lunghezza è $12 - w$, quindi $A(w) = w(12 - w)$. Entrambi i lati devono essere positivi, quindi il dominio è $(0, 12)$.
:::

::: answer chk:dom-range
1. Per $-1 \le x \le 2$ si ottiene $-6 \le -3x \le 3$, quindi $-1 \le 5 - 3x \le 8$. Per $-1 \le y \le 8$ l'ingresso $x = \frac{5 - y}{3}$ appartiene a $[-1, 2]$. L'immagine è $[-1, 8]$.
2. Per la @prop:dom-quadratic-range l'immagine di $-2(x + 1)^2 + 7$ è $(-\infty, 7]$. Inoltre $x^2 + 6x = (x + 3)^2 - 9$, con immagine $[-9, \infty)$.
3. Per $-1 \le x \le 3$ si ottiene $0 \le x^2 \le 9$. Per $0 \le y \le 9$ l'ingresso $\sqrt{y}$ appartiene a $[0, 3]$. L'immagine è $[0, 9]$.
4. Risolvi $\frac{2x}{x + 3} = y$: $2x = yx + 3y$, quindi $x(2 - y) = 3y$. Per $y = 2$ si legge $0 = 6$, senza soluzione. Per $y \ne 2$, $x = \frac{3y}{2 - y}$, e $x = -3$ darebbe $3y = 3y - 6$, il che è falso. L'immagine è $(-\infty, 2) \cup (2, \infty)$.
:::

## Esercizi

::: solution exr:dom-which
(a) Una funzione: $1 \to 2$, $2 \to 4$, $3 \to 6$. L'immagine è $\{2, 4, 6\}$.

(b) Non è una funzione: l'ingresso 4 va sia a 2 sia a $-2$, e 1 va sia a 1 sia a $-1$.

(c) Una funzione: ogni giorno ha esattamente una temperatura massima. L'immagine è l'insieme delle sette temperature (più piccolo se due giorni hanno la stessa).

(d) Non è una funzione da $A$: l'elemento 3 non ha immagine.
:::

::: solution exr:dom-values
$f(0) = 1$, $f(-2) = 4 + 6 + 1 = 11$, $f\left(\frac12\right) = \frac14 - \frac32 + 1 = -\frac14$, $f(-a) = a^2 + 3a + 1$ e $f(a + 1) = a^2 + 2a + 1 - 3a - 3 + 1 = a^2 - a - 1$.
:::

::: solution exr:dom-on-graph
Sostituisci ogni $x$ in $x^3 - 2x$: $8 - 4 = 4$, $-1 + 2 = 1$, $0$, $-8 + 4 = -4$, $\frac18 - 1 = -\frac78$. Quindi $(2, 4)$, $(-2, -4)$ e $\left(\frac12, -\frac78\right)$ appartengono al grafico, mentre $(-1, -1)$ e $(0, -2)$ no.
:::

::: solution exr:dom-intervals
(a) $[-3, 2)$; $(-1, \infty)$; $(-\infty, 4]$; $(0, 1)$. (b) $-5 \le x \le 0$; $x > 2$; $x \le -1$; $-4 < x \le 4$.
:::

::: solution exr:dom-natural-basic
(a) $x \ne -3$: $(-\infty, -3) \cup (-3, \infty)$. (b) $4 - 2x \ge 0$, quindi $x \le 2$: $(-\infty, 2]$. (c) $x - 1 > 0$: $(1, \infty)$. (d) $x \ge 0$ e $x \ne 0$: $(0, \infty)$. (e) $x^2 + 4 \ge 4 > 0$, quindi non c'è nessuna condizione: $\mathbb{R}$.
:::

::: solution exr:dom-vlt
(a) Un grafico. (b) Non è un grafico: la retta $x = -2$ stessa lo incontra in infiniti punti. (c) Non è un grafico: $x = 0$ lo incontra in $(0, 1)$ e $(0, -1)$. (d) Un grafico. (e) Non è un grafico: $x = 0$ lo incontra in $(0, 1)$ e $(0, -1)$.
:::

::: solution exr:dom-substitute
$f(x + 1) = 2(x + 1)^2 - (x + 1) = 2x^2 + 3x + 1$. $f(2x) = 8x^2 - 2x$. $f(x - 1) = 2x^2 - 5x + 3$, quindi $f(x + 1) - f(x - 1) = 8x - 2$. Infine $2f(x) = 4x^2 - 2x$, e $8x^2 - 2x = 4x^2 - 2x$ vale solo se $4x^2 = 0$, cioè per $x = 0$.
:::

::: solution exr:dom-sum-rule
(a) $f(a + b) = a^2 + 2ab + b^2 + 1$ e $f(a) + f(b) = a^2 + b^2 + 2$. Sono uguali esattamente quando $2ab + 1 = 2$, cioè $2ab = 1$.

(b) $a = 1$, $b = \frac12$: $f\left(\frac32\right) = \frac{13}{4}$ e $f(1) + f\left(\frac12\right) = 2 + \frac54 = \frac{13}{4}$. Senza: $a = b = 1$, con $f(2) = 5$ e $f(1) + f(1) = 4$.
:::

::: solution exr:dom-difference
(a) $\frac{2xh + h^2 - 3h}{h} = 2x + h - 3$. (b) $\frac{5h}{h} = 5$, la pendenza della retta. (c) $\frac{1}{h}\left(\frac{1}{x + h} - \frac{1}{x}\right) = \frac{1}{h} \cdot \frac{x - (x + h)}{x(x + h)} = -\frac{1}{x(x + h)}$.
:::

::: solution exr:dom-natural-quadratic
(a) $(x - 2)(x - 3) \ge 0$: $(-\infty, 2] \cup [3, \infty)$, per la @prop:dom-two-factors. (b) $x^2 - x - 6 = (x - 3)(x + 2) \ne 0$: tutti i numeri reali tranne $-2$ e $3$, cioè $(-\infty, -2) \cup (-2, 3) \cup (3, \infty)$. (c) $x \ge -2$ e $x \ne 1$: $[-2, 1) \cup (1, \infty)$. (d) $9 - x^2 > 0$, cioè $(x + 3)(x - 3) < 0$: $(-3, 3)$.
:::

::: solution exr:dom-range-linear
(a) Per $-1 \le x \le 2$: $-3 \le 3x \le 6$, quindi $-5 \le 3x - 2 \le 4$. Per $-5 \le y \le 4$, l'ingresso $x = \frac{y + 2}{3}$ appartiene a $[-1, 2]$. L'immagine è $[-5, 4]$.

(b) Per $0 < x \le 5$: $-5 \le -x < 0$, quindi $-1 \le 4 - x < 4$. Per $-1 \le y < 4$, l'ingresso $x = 4 - y$ appartiene a $(0, 5]$. L'immagine è $[-1, 4)$. Il valore 4 manca, perché manca l'ingresso 0.

(c) Ogni valore è 7, quindi l'immagine è l'insieme $\{7\}$ con un solo elemento.
:::

::: solution exr:dom-range-quadratic
(a) $(x - 3)^2 + 1$: $[1, \infty)$. (b) $-(x - 1)^2 + 4$: $(-\infty, 4]$. (c) Su $[0, 4]$: $-3 \le x - 3 \le 1$, quindi $0 \le (x - 3)^2 \le 9$ e i valori appartengono a $[1, 10]$; per $1 \le y \le 10$ l'ingresso $3 - \sqrt{y - 1}$ appartiene a $[0, 3]$. L'immagine è $[1, 10]$. (d) Su $[4, 6]$: $1 \le x - 3 \le 3$, quindi i valori appartengono a $[2, 10]$; per $2 \le y \le 10$ l'ingresso $3 + \sqrt{y - 1}$ appartiene a $[4, 6]$. L'immagine è $[2, 10]$.
:::

::: solution exr:dom-equal
(a) Non uguali: $\frac{x^2}{x}$ non è definita in 0. (b) Non uguali: $f(-1) = 1$ e $g(-1) = -1$. (c) Uguali: $x^4 - 1 = (x^2 - 1)(x^2 + 1)$, e $x^2 + 1 \ne 0$, quindi entrambe hanno dominio $\mathbb{R}$ e gli stessi valori. (d) Uguali: $(-1)^{2n} = \left((-1)^2\right)^n = 1$.
:::

::: solution exr:dom-fence
(a) Il lato lungo il muro è $60 - 2x$ m, quindi $A(x) = x(60 - 2x)$. Entrambi i lati devono essere positivi: $x > 0$ e $60 - 2x > 0$. Il dominio è $(0, 30)$.

(b) $A(x) = -2x^2 + 60x = -2(x - 15)^2 + 450$. Quindi $A(x) \le 450$, e $A(x) > 0$ sul dominio. Per $0 < y \le 450$, l'ingresso $x = 15 - \sqrt{\frac{450 - y}{2}}$ soddisfa $A(x) = y$. Appartiene a $(0, 15]$, perché $\frac{450 - y}{2} < 225$. L'immagine è $(0, 450]$. L'area massima, 450 m$^2$, richiede $x = 15$, con 30 m lungo il muro.
:::

::: hint exr:dom-range-fraction
(a) Risolvi $\frac{2x - 1}{x + 1} = y$: $x(2 - y) = y + 1$. Il valore 2 manca, e $x = \frac{y + 1}{2 - y}$ non è mai $-1$. L'immagine è $(-\infty, 2) \cup (2, \infty)$. (b) $x^2 + 1 \ge 1$ dà $0 < f(x) \le 1$. Per $0 < y \le 1$, usa $x = \sqrt{\frac1y - 1}$. L'immagine è $(0, 1]$.
:::

::: hint exr:dom-range-disc
L'equazione $x + \frac1x = y$ diventa $x^2 - yx + 1 = 0$. La sua radice non è mai 0, perché il termine noto è 1. Il discriminante $y^2 - 4 = (y + 2)(y - 2)$ deve essere almeno 0. Il valore 2 si ottiene solo per $x = 1$, e $-2$ solo per $x = -1$.
:::

::: hint exr:dom-count
(a) Ci sono $2 \cdot 2 \cdot 2 = 8$ terne, da $(0, 0, 0)$ a $(1, 1, 1)$. (b) Tutte tranne $(0, 0, 0)$ e $(1, 1, 1)$: 6. (c) Ciascuno dei $m$ ingressi ha $n$ scelte per la sua immagine, e le scelte sono libere.
:::

::: hint exr:dom-equation
(a) $f(-x) + 2f(x) = -3x$. (b) Scrivi $u = f(x)$ e $v = f(-x)$: $u + 2v = 3x$ e $2u + v = -3x$. Allora $u = -3x$, quindi $f(x) = -3x$. Verifica: $-3x + 2 \cdot 3x = 3x$.
:::

::: hint exr:dom-count-solutions
Le soluzioni di $x^2 = c$ sono $\pm\sqrt{c}$ per $c \ge 0$, e contano solo quelle in $[-1, 2]$. Nessuna soluzione per $c < 0$ e per $c > 4$. Una soluzione per $c = 0$ e per $1 < c \le 4$. Due soluzioni per $0 < c \le 1$.
:::

::: hint exr:dom-dirichlet
(a) $0$, $1$, $0$, $1$. Ogni numero reale è o razionale o irrazionale, ma non entrambi, quindi ogni ingresso ha esattamente un'uscita. L'immagine è $\{0, 1\}$. (b) Se $x$ è razionale, lo è anche $x + r$. Se $x$ è irrazionale, lo è anche $x + r$, per il fatto dato. (c) $D(x)$ vale 0 o 1, ed entrambi sono razionali. (d) Ogni retta verticale incontra il grafico esattamente una volta. Su qualunque intervallo, il grafico ha punti all'altezza 0 e all'altezza 1 vicini quanto si vuole, quindi nessuna retta tracciata a matita può mostrarlo.
:::
