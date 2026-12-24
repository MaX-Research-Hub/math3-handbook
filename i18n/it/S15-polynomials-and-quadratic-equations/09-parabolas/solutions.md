---
title: Soluzioni
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/solutions.md
source_hash: "d9336f94"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:par-basic
1. (a) Quadratica, con $a = -1$, $b = 0$, $c = 3$. (b) $(x + 1)^2 - x^2 = 2x + 1$, quindi non è quadratica: è una funzione lineare. (c) $x(2x - 5) = 2x^2 - 5x$: quadratica, con $a = 2$, $b = -5$, $c = 0$.
2. I valori sono $-8$, $-2$, $0$, $-2$, $-8$. La parabola ha concavità rivolta verso il basso, perché $a = -\frac{1}{2} < 0$.
3. $y = 3x^2$, poi $y = -x^2$, poi $y = \frac{1}{3}x^2$. La larghezza dipende solo da $\lvert a \rvert$.
4. Sì, $2 \cdot (-5)^2 = 50$. Per simmetria anche $(5, 50)$ appartiene al grafico.
:::

::: answer chk:par-shifts
1. (a) Vertice $(5, 1)$, asse $x = 5$, concavità verso l'alto. (b) Vertice $(-1, 0)$, asse $x = -1$, concavità verso il basso. (c) $y = -(x - 0)^2 + 4$: vertice $(0, 4)$, asse $x = 0$, concavità verso il basso.
2. $y = (x + 2)^2 - 3$.
3. $y = a(x + 1)^2 + 4$, e per $x = 1$: $4a + 4 = 0$, quindi $a = -1$. L'equazione è $y = -(x + 1)^2 + 4$.
4. $(x - 2)^2 = 9$ dà $x - 2 = \pm 3$, quindi le intersezioni con l'asse $x$ sono $(5, 0)$ e $(-1, 0)$.
:::

::: answer chk:par-general
1. (a) $x = -4$, $y = 16 - 32 + 10 = -6$: vertice $(-4, -6)$, asse $x = -4$. (b) $x = 1$, $y = -1 + 2 + 3 = 4$: vertice $(1, 4)$, asse $x = 1$. (c) $x = \frac{3}{2}$, $y = \frac{9}{2} - 9 = -\frac{9}{2}$: vertice $\left(\frac32, -\frac92\right)$, asse $x = \frac32$.
2. Intersezione con l'asse $y$: $(0, -8)$. Poiché $x^2 - 2x - 8 = (x - 4)(x + 2)$, le intersezioni con l'asse $x$ sono $(4, 0)$ e $(-2, 0)$.
3. $a = 2 > 0$ e $D = 16 - 40 = -24 < 0$. È il disegno (c) della @fig:par-cases-up. Per la @prop:par-sign tutti i suoi valori sono positivi. Il suo vertice è $(-1, 3)$.
4. $-\frac{b}{2} = 3$ dà $b = -6$. L'altezza del vertice è $9 - 18 + 7 = -2$.
:::

::: answer chk:par-sketching
1. $y = x^2 + 4x = x(x + 4)$: concavità verso l'alto, vertice $(-2, -4)$, intersezioni $(0, 0)$ e $(-4, 0)$. $y = -x^2 + 4$: concavità verso il basso, vertice $(0, 4)$, che è anche l'intersezione con l'asse $y$, e intersezioni con l'asse $x$ $(-2, 0)$ e $(2, 0)$.
2. L'asse è $x = 3$, quindi l'immagine simmetrica di $(0, 2)$ è $(6, 2)$.
3. L'asse è $x = \frac{2 + 6}{2} = 4$. L'altezza è $-3 \cdot 2 \cdot (-2) = 12$, quindi il vertice è $(4, 12)$.
4. $x = \frac{1 + 9}{2} = 5$.
:::

::: answer chk:par-three-points
1. $c = 1$, $a + b = 1$, $a - b = 5$. Quindi $a = 3$, $b = -2$ e $y = 3x^2 - 2x + 1$.
2. No. I tre punti stanno sulla retta $y = 2x + 1$, quindi per la @prop:par-three-points l'unica funzione che li contiene ha $a = 0$.
3. $y = a(x - 2)^2 + 5$, e $4a + 5 = 1$ dà $a = -1$. Quindi $y = -(x - 2)^2 + 5 = -x^2 + 4x + 1$.
4. $h = -5(t - 1)^2 + 6.5$. L'altezza massima è 6.5 m, a $t = 1$ s. La palla tocca terra quando $(t - 1)^2 = 1.3$, quindi a $t = 1 + \sqrt{1.3} \approx 2.14$ s.
:::

## Esercizi

::: solution exr:par-read
(a) Vertice $(-2, -1)$, asse $x = -2$, concavità verso l'alto. (b) Vertice $(4, 0)$, asse $x = 4$, concavità verso il basso. (c) Vertice $(0, 5)$, asse $x = 0$, concavità verso l'alto. (d) Vertice $(1, 3)$, asse $x = 1$, concavità verso il basso.
:::

::: solution exr:par-vertex
(a) $(3, -4)$, asse $x = 3$. (b) $(-2, 5)$, asse $x = -2$. (c) $(-2, -5)$, asse $x = -2$. (d) $x = \frac{3}{4}$ e $y = 2 \cdot \frac{9}{16} - \frac{9}{4} + 1 = -\frac{1}{8}$. Il vertice è $\left(\frac34, -\frac18\right)$ e l'asse è $x = \frac34$.
:::

::: solution exr:par-intercepts
(a) $(0, 6)$; $(2, 0)$ e $(3, 0)$. (b) $(0, 8)$; $-x^2 + 2x + 8 = -(x - 4)(x + 2)$, quindi $(-2, 0)$ e $(4, 0)$. (c) $(0, 3)$; $D = 4 - 12 = -8 < 0$, quindi non ci sono intersezioni con l'asse $x$. (d) $(0, 1)$; $4x^2 - 4x + 1 = (2x - 1)^2$, quindi l'unica intersezione con l'asse $x$ è $\left(\frac12, 0\right)$.
:::

::: solution exr:par-sketch
(a) Concavità verso l'alto, vertice $(2, -4)$, asse $x = 2$, intersezioni $(0, 0)$ e $(4, 0)$. Il punto simmetrico dell'intercetta verticale è l'intercetta orizzontale $(4, 0)$, quindi aggiungi $(1, -3)$ e $(3, -3)$. (b) Concavità verso il basso, vertice $(1, 4)$, intersezioni $(-1, 0)$, $(3, 0)$ e $(0, 3)$, punto simmetrico $(2, 3)$. (c) Concavità verso l'alto, vertice $(-1, 1)$, $D = -8$, quindi nessuna intercetta orizzontale; intercetta verticale $(0, 3)$ e punto simmetrico $(-2, 3)$. (d) Concavità verso il basso, radici $-1$ e $5$, asse $x = 2$, vertice $(2, 9)$, intercetta verticale $(0, 5)$, punto simmetrico $(4, 5)$.
:::

::: solution exr:par-picture
(a) $a > 0$, $D = -3$: concavità verso l'alto, sopra l'asse $x$. (b) $a < 0$, $D = 25$: concavità verso il basso, due intersezioni con l'asse $x$. (c) $a > 0$, $D = 0$: concavità verso l'alto, il vertice $\left(\frac13, 0\right)$ sta sull'asse $x$. (d) $a < 0$, $D = -3$: concavità verso il basso, sotto l'asse $x$. (e) $a > 0$, $D = 4 + 2 = 6$: concavità verso l'alto, due intersezioni con l'asse $x$.
:::

::: solution exr:par-from-vertex
(a) $4a = 12$, quindi $y = 3x^2$. (b) $4a - 1 = 7$, quindi $y = 2(x - 3)^2 - 1$. (c) $4a + 4 = 0$, quindi $y = -(x + 2)^2 + 4$. (d) $9a - 9 = 0$, quindi $y = (x - 1)^2 - 9$. L'altra intersezione con l'asse $x$ è l'immagine simmetrica di 4 rispetto all'asse $x = 1$, cioè $-2$.
:::

::: solution exr:par-error
Lo studente ha omesso il segno meno: l'ascissa del vertice è $x = -\frac{b}{2a} = -\frac{8}{4} = -2$. Poi $y = 8 - 16 + 3 = -5$ e il vertice è $(-2, -5)$. Verifica: $2(x + 2)^2 - 5 = 2x^2 + 8x + 8 - 5 = 2x^2 + 8x + 3$.
:::

::: solution exr:par-from-roots
$y = a(x + 2)(x - 4)$ e per $x = 0$: $-8a = -16$, quindi $a = 2$. Quindi $y = 2(x + 2)(x - 4) = 2x^2 - 4x - 16$. L'asse è $x = 1$ e il vertice è $(1, 2 \cdot 3 \cdot (-3)) = (1, -18)$.
:::

::: solution exr:par-sign
(a) $x^2 - x - 6 = (x - 3)(x + 2)$. La parabola ha concavità verso l'alto e interseca l'asse $x$ in $-2$ e $3$. Sta sopra l'asse all'esterno delle radici: $x < -2$ oppure $x > 3$.

(b) $a = 2 > 0$ e $D = 9 - 40 = -31 < 0$. Per la @prop:par-sign il valore è positivo per ogni $x$.

(c) Qui $a = 1 > 0$. Se $D < 0$, tutti i valori sono positivi per la @prop:par-sign. Se $D \ge 0$, il polinomio ha una radice e il suo valore in quella radice è 0. Quindi serve $D = k^2 - 16 < 0$, cioè $-4 < k < 4$.
:::

::: solution exr:par-three
(a) $a - b + c = 0$, $a + b + c = 4$, $4a + 2b + c = 3$. Le prime due danno $b = 2$ e $a + c = 2$. La terza dà $4a + c = -1$. Quindi $a = -1$, $c = 3$ e $y = -x^2 + 2x + 3$.

(b) $c = -2$, $a + b = 3$, $9a + 3b = 3$. Quindi $a = -1$, $b = 4$ e $y = -x^2 + 4x - 2$. I punti $(1, 1)$ e $(3, 1)$ hanno la stessa altezza, quindi per la @prop:par-equal-values l'asse è $x = 2$. Verifica: $-\frac{b}{2a} = -\frac{4}{-2} = 2$.
:::

::: solution exr:par-move
Forma del vertice: $x^2 + 2x = (x + 1)^2 - 1$, con vertice $(-1, -1)$. Il nuovo vertice è $(2, 0)$, quindi $y = (x - 2)^2 = x^2 - 4x + 4$. Secondo metodo: $y = (x - 3)^2 + 2(x - 3) + 1 = x^2 - 6x + 9 + 2x - 6 + 1 = x^2 - 4x + 4$.
:::

::: solution exr:par-bridge
(a) Le radici sono $0$ e $40$, quindi $y = ax(x - 40)$. Il vertice sta a $x = 20$, quindi $a \cdot 20 \cdot (-20) = 10$ e $a = -\frac{1}{40}$. Quindi $y = -\frac{1}{40}x(x - 40) = x - \frac{x^2}{40}$.

(b) $y(5) = 5 - \frac{25}{40} = 4.375$ m. Per simmetria vale lo stesso a $x = 35$.

(c) $x - \frac{x^2}{40} = 7.5$ dà $x^2 - 40x + 300 = 0$, quindi $x = 10$ oppure $x = 30$. L'arcata è alta 7.5 m o più per $10 \le x \le 30$, su una larghezza di 20 m.
:::

::: solution exr:par-ball
Il vertice ha $t = -\frac{14}{2 \cdot (-5)} = 1.4$ s e $h = 2 + 19.6 - 9.8 = 11.8$ m. La palla tocca terra quando $5t^2 - 14t - 2 = 0$. Con la formula risolutiva ridotta si ottiene $t = \frac{7 \pm \sqrt{49 + 10}}{5}$. Il tempo è positivo, quindi $t = \frac{7 + \sqrt{59}}{5} \approx 2.94$ s.
:::

::: solution exr:par-galileo
(a) $y = 0.8 - 5 \cdot \frac{x^2}{4} = 0.8 - 1.25x^2$. Questa è una funzione quadratica di $x$, quindi la traiettoria è un arco di parabola. Il vertice è $(0, 0.8)$, il bordo del tavolo. La palla usa solo la metà con $x \ge 0$.

(b) $y = 0$ dà $x^2 = 0.64$, quindi $x = 0.8$ m. La radice negativa non ha significato in questo contesto.
:::

::: hint exr:par-vertex-locus
(a) $-\frac{b}{2a} = m$ e l'altezza è $m^2 - 2m^2 + 2m = -m^2 + 2m$. (b) Il vertice $(X, Y)$ ha $X = m$ e $Y = -m^2 + 2m$, quindi $Y = -X^2 + 2X$. (c) Scrivi $y = x^2 + 2m(1 - x)$. Per $x = 1$ il valore è 1 per ogni $m$, quindi tutte le parabole passano per $(1, 1)$.
:::

::: hint exr:par-increasing
Con la forma del vertice $f(x) = a(x - h)^2 + k$:
$$ f(q) - f(p) = a\bigl((q - h)^2 - (p - h)^2\bigr) = a(q - p)\bigl((q - h) + (p - h)\bigr). $$
Qui $a > 0$, $q - p > 0$, $q - h > 0$ e $p - h \ge 0$, quindi il prodotto è positivo. A sinistra di $h$: se $p < q \le h$, allora $f(p) > f(q)$ e $f$ decresce.
:::

::: hint exr:par-same-a
Sottrai le equazioni: $(b - b')x + (c - c') = 0$. Se $b \ne b'$, questa ha un'unica radice $x = \frac{c' - c}{b - b'}$ e determina un punto comune. Se $b = b'$, allora $c \ne c'$, perché le parabole sono diverse, e l'equazione $c - c' = 0$ non ha radici.
:::

::: hint exr:par-symmetric-points
$(-1, 4)$ e $(3, 4)$ hanno la stessa altezza, quindi l'asse è $x = 1$. Scrivi $y = a(x - 1)^2 + k$. Allora $4a + k = 4$ e $a + k = 1$, quindi $a = 1$, $k = 0$. Il vertice è $(1, 0)$.
:::

::: hint exr:par-integer-values
(a) Per la @prop:par-three-points, $f(x) = f(0) + \bigl(f(1) - f(0)\bigr)x + Ax(x - 1)$ per un numero $A$. Per $x = 2$: $f(2) = 2f(1) - f(0) + 2A$, quindi $2A$ è un intero. Per un intero $n$, uno tra $n$ e $n - 1$ è pari, quindi $\frac{n(n - 1)}{2}$ è un intero. Allora $An(n - 1) = 2A \cdot \frac{n(n - 1)}{2}$ è un intero. (b) $f(x) = \frac{x(x - 1)}{2} = \frac12 x^2 - \frac12 x$.
:::

::: hint exr:par-focus
(a) Il quadrato della distanza da $(x, x^2)$ a $F$ è $x^2 + \left(x^2 - \frac14\right)^2 = x^4 + \frac{x^2}{2} + \frac{1}{16} = \left(x^2 + \frac14\right)^2$. La distanza da $\ell$ è $x^2 + \frac14$. (b) Eleva al quadrato entrambe le distanze: $x^2 + \left(y - \frac14\right)^2 = \left(y + \frac14\right)^2$. Sviluppa e semplifica: $x^2 = y$. (c) $F_a = \left(0, \frac{1}{4a}\right)$ e $\ell_a$: $y = -\frac{1}{4a}.$ Lo stesso calcolo dà $x^2 + \left(ax^2 - \frac{1}{4a}\right)^2 = \left(ax^2 + \frac{1}{4a}\right)^2$.
:::
