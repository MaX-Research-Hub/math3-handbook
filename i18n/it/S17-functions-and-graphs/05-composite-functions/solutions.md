---
title: Soluzioni
source: content/S17-functions-and-graphs/05-composite-functions/solutions.md
source_hash: "1bce0ee2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fcomp-row
1. $f(3) = 1$, quindi $(g \circ f)(3) = g(1) = 2$. $g(3) = 12$, quindi $(f \circ g)(3) = f(12) = 19$. $(g \circ f)(x) = (2x - 5)^2 + (2x - 5) = 4x^2 - 18x + 20$.
2. $f \circ f$: $1 \mapsto 3$, $2 \mapsto 3$, $3 \mapsto 3$, $4 \mapsto 2$. $g \circ g$: $1 \mapsto 4$, $2 \mapsto 4$, $3 \mapsto 1$, $4 \mapsto 4$.
3. $(g \circ f)(2) = g(3) = 1$ e $(f \circ g)(4) = f(2) = 3$.
4. $f(3x) - 1 = \big(s_{-1} \circ (f \circ m_3)\big)(x)$.
:::

::: answer chk:fcomp-order
1. $(f \circ g)(x) = 2(x - 3) = 2x - 6$ e $(g \circ f)(x) = 2x - 3$. Non coincidono per nessun $x$, poiché $-6 \ne -3$.
2. Sì. $b(c - 1) = 3 \cdot (-3) = -9$ e $d(a - 1) = (-3) \cdot 3 = -9$. Entrambe le composizioni valgono $-8x - 9$.
3. $(h \circ g \circ f)(x) = \frac{1}{(x + 1)^2}$ per $x \ne -1$, e $(f \circ g \circ h)(x) = \frac{1}{x^2} + 1$ per $x \ne 0$.
:::

::: answer chk:fcomp-domain
1. $9 - x^2 \ge 0$ dà $[-3, 3]$. $x^2 - 9 \ne 0$ dà tutti gli $x$ tranne $\pm 3$.
2. Il dominio è $[1, \infty)$ e lì $(g \circ f)(x) = (x - 1) + 1 = x$. Il grafico è la semiretta $y = x$ a partire dal punto $(1, 1)$ verso destra.
3. La funzione interna $x^2 + 16$ ha immagine $[16, \infty)$, quindi l'immagine è $[4, \infty)$. Per $x^4 - 2x^2$, poni $u = x^2 \ge 0$ e $g(u) = (u - 1)^2 - 1$. Il vertice $u = 1$ si raggiunge per $x = \pm 1$, quindi l'immagine è $[-1, \infty)$.
:::

::: answer chk:fcomp-split
1. $f(x) = 3x - 2$ e $g(u) = \sqrt u$; $f(x) = x^2 + 1$ e $g(u) = u^3$; $f(x) = x + 5$ e $g(u) = \frac2u$.
2. $B(x) = x + 1$ e $A(u) = -2u + 3$.
3. $(u - 1)(u - 9) = 0$ dà $x = \pm 1$ e $x = \pm 3$. $(u + 2)(u - 1) = 0$ dà solo $u = 1$, poiché $u = x^2 \ge 0$, quindi $x = \pm 1$.
:::

::: answer chk:fcomp-iterate
1. $f^2(x) = 3 - (3 - x) = x$. Quindi ogni iterata pari è l'identità, e $f^{100}(5) = 5$.
2. $x^2 - 6 = x$ dà $(x - 3)(x + 2) = 0$, quindi 3 e $-2$. $\frac x4 + 3 = x$ dà $x = 4$.
3. $p = \frac{2}{1 - 1/3} = 3$, e $f^n(0) = 3 + \frac{0 - 3}{3^n} = 3 - \frac{3}{3^n}$.
:::

## Esercizi

::: solution exr:fcomp-values
(a) $g(5) = 26$ (b) $f(10) = 19$ (c) $f(5) = 9$ (d) $g(2) = 5$ (e) $f(5) = 9$ (f) $g(-1) = 2$
:::

::: solution exr:fcomp-formulas
$(g \circ f)(x) = (3x + 2)^2 - 1 = 9x^2 + 12x + 3$. $(f \circ g)(x) = 3(x^2 - 1) + 2 = 3x^2 - 1$. $(f \circ f)(x) = 3(3x + 2) + 2 = 9x + 8$. $(g \circ g)(x) = (x^2 - 1)^2 - 1 = x^4 - 2x^2$.
:::

::: solution exr:fcomp-table
(a) $g \circ f$: $1 \mapsto 3$, $2 \mapsto 2$, $3 \mapsto 1$, $4 \mapsto 4$. $f \circ g$: $1 \mapsto 1$, $2 \mapsto 2$, $3 \mapsto 4$, $4 \mapsto 3$. $f \circ f$: $1 \mapsto 4$, $2 \mapsto 3$, $3 \mapsto 2$, $4 \mapsto 1$.

(b) $f \circ f$ scambia 1 con 4 e 2 con 3. Quindi $f^4 = (f \circ f) \circ (f \circ f)$ riporta ogni $x$ a sé stesso: $f^4(x) = x$ per $x = 1, 2, 3, 4$.
:::

::: solution exr:fcomp-graph-read
$(f \circ g)(0) = f(4) = 2$, $(f \circ g)(4) = f(2) = 3$, $(g \circ f)(2) = g(3) = 1$, $(f \circ f)(0) = f(1) = 2$ e $(g \circ g)(1) = g(2) = 0$.
:::

::: solution exr:fcomp-fixed
(a) $x^2 - 2x = x$ dà $x(x - 3) = 0$: 0 e 3. (b) $3x - 4 = x$ dà 2. (c) $\frac1x = x$ dà $x^2 = 1$: $-1$ e 1. (d) $x^3 = x$ dà $x(x - 1)(x + 1) = 0$: $-1$, 0 e 1.
:::

::: solution exr:fcomp-iterate-values
(a) $f(2) = 4$, $f^2(2) = f(4) = 10$ e $f^3(2) = f(10) = 28$.

(b) $f^2(x) = 3(3x - 2) - 2 = 9x - 8$ e $f^3(x) = 3(9x - 8) - 2 = 27x - 26$. Ma $\big(f(x)\big)^2 = 9x^2 - 12x + 4$, una funzione diversa: per $x = 0$ la prima vale $-8$ e la seconda vale 4.
:::

::: solution exr:fcomp-domain
(a) $(g \circ f)(x) = \frac{1}{\sqrt x - 4}$. Serve $x \ge 0$ e $\sqrt x \ne 4$, quindi il dominio è $[0, 16) \cup (16, \infty)$. $(f \circ g)(x) = \sqrt{\frac{1}{x - 4}}$. Serve $x \ne 4$ e $\frac{1}{x - 4} \ge 0$, quindi il dominio è $(4, \infty)$.

(b) $(g \circ f)(x) = (\sqrt{x - 1})^2 = x - 1$ con dominio $[1, \infty)$. $(f \circ g)(x) = \sqrt{x^2 - 1}$ con dominio $|x| \ge 1$, cioè $(-\infty, -1] \cup [1, \infty)$.
:::

::: solution exr:fcomp-decompose
(a) $f(x) = x^2 - 3x$ e $g(u) = u^4$. (b) $f(x) = 5 - 2x$ e $g(u) = \sqrt u$. (c) $f(x) = x^2 + 1$ e $g(u) = \frac{1}{u^3}$. (d) $f(x) = x + 1$ e $g(u) = u^2 + 3u - 2$. (e) $f(x) = x - 2$, $g(u) = 1 + u^2$ e $h(v) = \sqrt v$, quindi la funzione è $h \circ g \circ f$. Sono possibili anche altre risposte.
:::

::: solution exr:fcomp-commute
(a) Per la @prop:fcomp-linear-commute con $a = 2$ e $b = 1$, la condizione è $1 \cdot (c - 1) = d \cdot 1$, quindi $d = c - 1$. Le funzioni sono $g(x) = cx + c - 1$ per ogni $c$, per esempio $3x + 2$ e $-x - 2$.

(b) $g(-1) = -c + c - 1 = -1$. Il motivo: supponiamo che $g$ commuti con $f$. Allora $f(g(-1)) = g(f(-1)) = g(-1)$, poiché $f(-1) = -1$. Quindi $g(-1)$ è un punto fisso di $f$. Per il @thm:fcomp-linear-iterate l'unico punto fisso di $f$ è $-1$, quindi $g(-1) = -1$.
:::

::: solution exr:fcomp-range
(a) La funzione interna $x^2 + 9$ ha immagine $[9, \infty)$, quindi l'immagine è $[3, \infty)$.

(b) La funzione interna $x^2 + 4$ ha immagine $[4, \infty)$. Per $u \ge 4$ si ha $0 < \frac1u \le \frac14$, e ogni $y$ in $\left(0, \frac14\right]$ è $\frac1u$ con $u = \frac1y \ge 4$. L'immagine è $\left(0, \frac14\right]$.

(c) Con $u = x^2 \ge 0$, la funzione esterna è $u^2 - 4u + 1 = (u - 2)^2 - 3$. Il vertice $u = 2$ si raggiunge per $x = \pm\sqrt 2$, e ogni $u \ge 0$ compare. Quindi l'immagine è $[-3, \infty)$.

(d) Con $u = x^2 \ge 0$, la funzione esterna è $(u + 2)^2 - 3$. Per $u \ge 0$ vale almeno $4 - 3 = 1$, e ogni $y \ge 1$ si raggiunge per $u = \sqrt{y + 3} - 2 \ge 0$. L'immagine è $[1, \infty)$.
:::

::: solution exr:fcomp-solve
(a) Poni $u = x^2 + x$. Allora $u^2 - 8u + 12 = (u - 2)(u - 6) = 0$. L'equazione $x^2 + x = 2$ dà $(x - 1)(x + 2) = 0$, e $x^2 + x = 6$ dà $(x - 2)(x + 3) = 0$. Le soluzioni sono $-3$, $-2$, 1 e 2.

(b) $(u - 9)(u + 2) = 0$ con $u = x^2$. La radice $u = -2$ è fuori portata, e $x^2 = 9$ dà $x = \pm 3$.

(c) Il dominio è $x \ge 0$. Poni $u = \sqrt x$, quindi $x = u^2$ e $u^2 - 5u + 6 = (u - 2)(u - 3) = 0$. Allora $\sqrt x = 2$ oppure $\sqrt x = 3$, quindi $x = 4$ oppure $x = 9$. Verifica: $4 - 10 + 6 = 0$ e $9 - 15 + 6 = 0$.
:::

::: solution exr:fcomp-parity
(a) Per ogni $x$, $(g \circ f)(-x) = g(f(-x)) = g(-f(x)) = g(f(x)) = (g \circ f)(x)$. Il secondo passo usa che $f$ è dispari, e il terzo che $g$ è pari.

(b) $(g \circ f)(x) = |x^3| - 1 = |x|^3 - 1$, e $|-x|^3 - 1 = |x|^3 - 1$. Quindi è pari.

(c) $(g \circ f)(x) = x^3 + 1$. Il suo valore in $-1$ è 0. È diverso dal valore in 1, che è 2, e anche da $-2$. Quindi non è né pari né dispari.
:::

::: solution exr:fcomp-linear-iterate
(a) $p = \frac{4}{1 - 1/3} = 6$.

(b) Per il @thm:fcomp-linear-iterate, $f^n(0) - 6 = \frac{0 - 6}{3^n}$, quindi $f^n(0) = 6 - \frac{6}{3^n}$.

(c) Serve $\frac{6}{3^n} < 0.01$, cioè $3^n > 600$. Poiché $3^5 = 243$ e $3^6 = 729$, il più piccolo $n$ è 6.
:::

::: solution exr:fcomp-tank
(a) $f(w) = 0.9w + 50$. Il punto fisso è $p = \frac{50}{1 - 0.9} = 500$.

(b) $f^n(300) - 500 = 0.9^n (300 - 500)$, quindi dopo $n$ settimane la vasca contiene $500 - 200 \cdot 0.9^n$ litri. Per $n = 4$: $500 - 200 \cdot 0.6561 = 368.78$ litri.

(c) Serve $200 \cdot 0.9^n < 50$, cioè $0.9^n < 0.25$. Ora $0.9^{13} = 0.254\dots$ e $0.9^{14} = 0.228\dots$, quindi la risposta è 14 settimane.
:::

::: hint exr:fcomp-inner
(a) $2f(x) + 3 = 4x^2 + 1$ dà $f(x) = 2x^2 - 1$. (b) Scrivi il membro di destra in termini di $u = 2x + 3$: $4x^2 + 12x + 10 = (2x + 3)^2 + 1$, quindi $f(u) = u^2 + 1$. (c) No. Confronta $x = 2$ e $x = -2$: entrambi danno $f(4)$.
:::

::: hint exr:fcomp-involution
(a) Moltiplica numeratore e denominatore di $f(f(x))$ per $x - 1$. Verifica anche che $f(x) \ne 1$ per ogni $x$, così che $f(f(x))$ sia definita. (b) $f(f(x)) = a^2 x + ab + b$. Serve $a^2 = 1$ e $b(a + 1) = 0$. Le risposte sono $f(x) = x$ e $f(x) = -x + b$ per ogni $b$.
:::

::: hint exr:fcomp-cycle
(a) 2 e $-1$. (b) Sviluppa entrambi i membri: ciascuno vale $x^4 - 4x^2 - x + 2$. (c) Le radici di $x^2 + x - 1$ sono $\frac{-1 \pm \sqrt 5}{2}$. Usa $x^2 = 1 - x$ per queste radici per calcolare $f(x) = -1 - x$.
:::

::: hint exr:fcomp-heron
(a) Scrivi $f(x) - \sqrt 2 = \frac{x^2 + 2 - 2\sqrt 2\, x}{2x}$. (b) Il membro di destra in (a) è almeno 0. (c) Tutti gli $x_n$ sono maggiori di 1, quindi $x_{n + 1} - \sqrt 2 < \frac{(x_n - \sqrt 2)^2}{2}$. Parti da $x_1 - \sqrt 2 < 0.09$.
:::

::: hint exr:fcomp-nested-abs
(a) Ogni passo è una traslazione o una simmetria del Capitolo 2 e del Capitolo 4. L'ultimo grafico ha zeri $\pm 2$ e 0 e massimi $(\pm 1, 1)$. (b) Risolvi dall'esterno verso l'interno: $\big||x| - 1\big| - 1 = \pm\frac12$, poi $|x| - 1 = \pm\frac32$ o $\pm\frac12$. Ci sono sei soluzioni: $\pm\frac12$, $\pm\frac32$ e $\pm\frac52$.
:::

::: hint exr:fcomp-dedekind
(a) Ci sono $N + 1$ voci e solo $N$ elementi. (b) Prendi $i < j$ da (a). Se $i \ge 1$, l'iniettività applicata a $f\big(f^{i - 1}(x)\big) = f\big(f^{j - 1}(x)\big)$ abbassa entrambi gli indici di 1. Ripeti fino a $i = 0$, e poni $k = j - i$. (c) Per ogni $x$, scegli $k_x$ da (b), e sia $m$ il prodotto di tutti i $k_x$. (d) La funzione con $f(1) = f(2) = f(3) = 1$.
:::
