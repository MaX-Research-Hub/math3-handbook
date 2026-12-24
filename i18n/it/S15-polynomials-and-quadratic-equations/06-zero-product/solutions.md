---
title: Soluzioni
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/solutions.md
source_hash: "ca4e1276"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:zp-property
1. $x + 3 = 0$ oppure $x - 8 = 0$, quindi $x = -3$ oppure $x = 8$. Poi $4x - 1 = 0$ oppure $2x + 5 = 0$, quindi $x = \frac{1}{4}$ oppure $x = -\frac{5}{2}$.
2. Per il @cor:zp-three-factors, $5 = 0$ oppure $x = 0$ oppure $x + 9 = 0$. Il fattore 5 non è mai 0, quindi le radici sono 0 e $-9$.
3. $x = 2$ oppure $x = -1$ oppure $x = 6$.
4. Prendi $a = 0$ e $b = 3$. Allora $ab = 0$, ma $b$ non è 0. La proprietà dice «uno dei due», non «entrambi».
:::

::: answer chk:zp-quadratic
1. $2x^2 - x = 3$, quindi $2x^2 - x - 3 = 0$, con $a = 2$, $b = -1$ e $c = -3$.
2. No. $x^2 - 4x + 4 = x^2 + 1$ dà $-4x + 3 = 0$, che è un'equazione di primo grado. La sua soluzione è $x = \frac{3}{4}$.
3. $(x + 5)(x - 2) = 0$, quindi $x = -5$ oppure $x = 2$. Poi $3x^2 - 12 = 3(x - 2)(x + 2) = 0$, quindi $x = 2$ oppure $x = -2$.
4. $1 - 4 + 3 = 0$, quindi $-1$ è una radice. $1 + 4 + 3 = 8$, quindi 1 non è una radice.
:::

::: answer chk:zp-pitfalls
1. Manca la radice 0. Lo studente ha diviso per $x$, ma $x$ può essere 0. Scrivi $x^2 - 5x = x(x - 5) = 0$ per ottenere entrambe le radici, 0 e 5.
2. Per la @prop:zp-cancel, $x = 3$ oppure $x + 4 = 0$. Quindi $x = 3$ oppure $x = -4$.
3. $x^2 + x - 2 = 4$, quindi $x^2 + x - 6 = (x + 3)(x - 2) = 0$. Le radici sono $-3$ e 2. Verifica: $(-4) \cdot (-1) = 4$ e $1 \cdot 4 = 4$.
4. Eleva al quadrato: $x^2 = x + 6$, quindi $(x - 3)(x + 2) = 0$. Per $x = 3$, $\sqrt{9} = 3$, quindi 3 è una radice. Per $x = -2$, $\sqrt{4} = 2$, che non è $-2$. Quindi $-2$ non va e l'unica radice è 3.
:::

::: answer chk:zp-problems
1. Sia $x$ la larghezza in m. Allora $x(x + 3) = 40$, quindi $x^2 + 3x - 40 = (x + 8)(x - 5) = 0$. La larghezza è positiva, quindi $x = 5$. I lati sono 5 m e 8 m.
2. $x + x^2 = 42$, quindi $x^2 + x - 42 = (x + 7)(x - 6) = 0$. I numeri sono 6 e $-7$. Verifica: $6 + 36 = 42$ e $-7 + 49 = 42$.
3. $20t - 5t^2 = 20$ dà $t^2 - 4t + 4 = (t - 2)^2 = 0$. Quindi $t = 2$ e basta. Questo è il punto più alto della curva nella @fig:zp-throw.
:::

::: answer chk:zp-higher
1. $2x^3 - 18x = 2x(x^2 - 9) = 2x(x - 3)(x + 3)$, quindi le radici sono 0, 3 e $-3$.
2. $x^2(x + 1) - 4(x + 1) = (x + 1)(x - 2)(x + 2)$, quindi le radici sono $-1$, 2 e $-2$.
3. $(x - 3)(x + 4) = 0$, che è $x^2 + x - 12 = 0$.
4. $(3x - 2)(x - 1) = 0$, che è $3x^2 - 5x + 2 = 0$.
:::

## Esercizi

::: solution exr:zp-solve-factored
1. $x = 7$ oppure $x = -1$.
2. $x = 0$ oppure $x = -\frac{5}{2}$.
3. $3x - 4 = 0$, quindi $x = \frac{4}{3}$ è l'unica radice.
4. $x = -2$, $x = 2$ oppure $x = \frac{1}{5}$.
:::

::: solution exr:zp-is-quadratic
1. Di secondo grado: $2x^2 - 8 = 0$, con $a = 2$, $b = 0$ e $c = -8$.
2. Non di secondo grado: i termini $x^2$ si annullano e $-3x - 1 = 0$ è di primo grado. La sua soluzione è $-\frac{1}{3}$.
3. Di secondo grado: $2x^2 - x - 1 = 0$, con $a = 2$, $b = -1$ e $c = -1$.
4. Di secondo grado: $-x^2 - 3x + 5 = 0$, con $a = -1$, $b = -3$ e $c = 5$. Moltiplica per $-1$ per ottenere la forma equivalente $x^2 + 3x - 5 = 0$.
:::

::: solution exr:zp-roots-check
(a) $9 - 15 + 6 = 0$, quindi 3 è una radice. $4 + 10 + 6 = 20$, quindi $-2$ non è una radice.

(b) $x^3 - 2x^2 - 3x = x(x - 3)(x + 1)$. Quindi $-1$, 0 e 3 sono radici, mentre 2 non lo è: $8 - 8 - 6 = -6$.
:::

::: solution exr:zp-factor-basic
$(x - 3)(x - 4) = 0$ dà 3 e 4. $(x + 5)(x - 4) = 0$ dà $-5$ e 4. $(x - 3)(x + 3) = 0$ dà 3 e $-3$. $(x + 3)^2 = 0$ dà solo $-3$.
:::

::: solution exr:zp-common-factor
$4x(x - 3) = 0$ dà 0 e 3. $5x(x + 3) = 0$ dà 0 e $-3$. $x(x - 1) = 0$ dà 0 e 1.
:::

::: solution exr:zp-graph-read
(a) Il grafico interseca l'asse $x$ in $-2$ e 3. Verifica: $4 + 2 - 6 = 0$ e $9 - 3 - 6 = 0$.

(b) $x^2 - 4 = (x - 2)(x + 2) = 0$, quindi il grafico interseca l'asse $x$ in $(-2, 0)$ e $(2, 0)$.
:::

::: solution exr:zp-standard-then-factor
1. $(2x - 1)(x - 3) = 0$, quindi $x = \frac{1}{2}$ oppure $x = 3$.
2. $3x^2 + x - 2 = (3x - 2)(x + 1) = 0$, quindi $x = \frac{2}{3}$ oppure $x = -1$.
3. $x^2 + x - 12 = (x + 4)(x - 3) = 0$, quindi $x = -4$ oppure $x = 3$.
4. $x^2 - x - 6 = 14$, quindi $x^2 - x - 20 = (x - 5)(x + 4) = 0$, e $x = 5$ oppure $x = -4$.
:::

::: solution exr:zp-find-error
Per $x = 7$ il prodotto è $6 \cdot 11 = 66$, quindi 7 è sbagliato. Per $x = 2$ il prodotto è $1 \cdot 6 = 6$, quindi 2 è giusto.

Nel modo corretto: $x^2 + 3x - 4 = 6$, quindi $x^2 + 3x - 10 = (x + 5)(x - 2) = 0$, e le radici sono $-5$ e 2. Verifica: $(-6) \cdot (-1) = 6$.

Il numero 2 è giusto per fortuna: con $x = 2$ un fattore è 6 e l'altro è 1. In generale il metodo non funziona (@pit:zp-not-zero).
:::

::: solution exr:zp-divide-error
Per la @prop:zp-cancel, $x(x + 3) = 5(x + 3)$ dà $x = 5$ oppure $x = -3$. Dividere per $x + 3$ fa perdere $-3$.

$2x^3 - 8x = 2x(x - 2)(x + 2) = 0$ dà 0, 2 e $-2$. Dividere per $x$ fa perdere 0.
:::

::: solution exr:zp-sqrt-eq
Primo: $x^2 = x + 12$, quindi $(x - 4)(x + 3) = 0$. Verifica: $\sqrt{16} = 4$, quindi 4 è una radice. Ma $\sqrt{9} = 3$, non $-3$, quindi $-3$ non va. L'unica radice è 4.

Secondo: $(x + 1)^2 = x + 7$, quindi $x^2 + x - 6 = (x + 3)(x - 2) = 0$. Verifica: per $x = 2$, $3 = \sqrt{9}$, quindi 2 è una radice. Per $x = -3$, il membro di sinistra è $-2$ e quello di destra è $\sqrt{4} = 2$, quindi $-3$ non va. L'unica radice è 2.
:::

::: solution exr:zp-consecutive-odd
Siano $n$ e $n + 2$ i due numeri. Allora $n^2 + 2n - 143 = (n + 13)(n - 11) = 0$, quindi $n = 11$ oppure $n = -13$. Le coppie sono 11 e 13, oppure $-13$ e $-11$.
:::

::: solution exr:zp-garden
La lunghezza e la larghezza hanno somma 13. Sia $x$ la larghezza in m; allora la lunghezza è $13 - x$ m e $x(13 - x) = 40$. Quindi $x^2 - 13x + 40 = (x - 5)(x - 8) = 0$. Il giardino è lungo 8 m e largo 5 m. La radice 8 dà lo stesso rettangolo, ruotato.
:::

::: solution exr:zp-from-roots
1. $(x - 3)(x + 2) = 0$, che è $x^2 - x - 6 = 0$.
2. $x(x - 5) = 0$, che è $x^2 - 5x = 0$.
3. $(2x + 1)(x - 4) = 0$, che è $2x^2 - 7x - 4 = 0$.
4. $(x + 3)^2 = 0$, che è $x^2 + 6x + 9 = 0$.

Ogni multiplo non nullo di queste equazioni va bene (@prop:zp-given-roots).
:::

::: solution exr:zp-cubic-group
$x^2(x + 3) - 4(x + 3) = (x + 3)(x - 2)(x + 2) = 0$ dà $-3$, 2 e $-2$.

$x^4 - 10x^2 + 9 = (x^2 - 1)(x^2 - 9) = (x - 1)(x + 1)(x - 3)(x + 3) = 0$ dà $1$, $-1$, 3 e $-3$.
:::

::: hint exr:zp-throw-model
Nel punto (a) porta tutti i termini da una parte e dividi per 5. Nel punto (b), la palla si trova alla stessa altezza 0 a $t = 0$ e al tempo del punto (a) quando torna giù.
:::

::: solution exr:zp-throw-model
(a) $5t^2 - 25t + 30 = 0$, quindi $t^2 - 5t + 6 = (t - 2)(t - 3) = 0$. La palla è alta 30 m dopo 2 secondi e dopo 3 secondi. Con $h = 0$, $5t(5 - t) = 0$, quindi torna giù dopo 5 secondi.

(b) Il punto più alto sta a metà tra 0 e 5, a $t = 2.5$. Lì $h = 62.5 - 31.25 = 31.25$ m. La palla sale a 31.25 m, quindi non può raggiungere i 35 m.
:::

::: hint exr:zp-other-root
Sostituisci $x = 2$ nell'equazione per trovare $b$. Per il secondo modo, due radici diverse $r$ e $s$ soddisfano $r + s = -\frac{b}{a}$.
:::

::: solution exr:zp-other-root
$8 + 2b - 6 = 0$, quindi $b = -1$. Scomponendo, $2x^2 - x - 6 = (2x + 3)(x - 2)$, quindi l'altra radice è $-\frac{3}{2}$. Con la somma delle radici dell'@eq:zp-sum-of-roots, $2 + s = \frac{1}{2}$, quindi di nuovo $s = -\frac{3}{2}$.
:::

::: hint exr:zp-square-of-quadratic
Con $A = x^2 - 5x$ e $B = 6$ ottieni due equazioni di secondo grado.
:::

::: solution exr:zp-square-of-quadratic
Per la @prop:zp-squaring, $x^2 - 5x = 6$ oppure $x^2 - 5x = -6$. La prima dà $(x - 6)(x + 1) = 0$, quindi 6 e $-1$. La seconda dà $(x - 2)(x - 3) = 0$, quindi 2 e 3. Ci sono quattro radici: $-1$, 2, 3 e 6.

Questo non contraddice la @prop:zp-at-most-two. Quando sviluppi, l'equazione ha il termine $x^4$, quindi non è di secondo grado e la proposizione non si applica.
:::

::: hint exr:zp-clock
Nel punto (b) eleva al quadrato ciascuna delle dodici ore dell'orologio. Nel punto (c) trova il passaggio della dimostrazione che usa il @thm:zp-zero-product.
:::

::: solution exr:zp-clock
(a) Per esempio $3 \cdot 4 = 12$, $2 \cdot 6 = 12$ e $6 \cdot 6 = 36$, che sull'orologio sono tutti 0.

(b) I quadrati sull'orologio sono $0, 1, 4, 9, 4, 1, 0, 1, 4, 9, 4, 1$ per $x = 0, 1, \ldots, 11$. Quindi $x \cdot x = x$ esattamente per $x = 0$, 1, 4 e 9: quattro radici.

(c) La dimostrazione arriva a $(r - s)(a(r + s) + b) = 0$ con $r - s \ne 0$, e poi usa la legge di annullamento del prodotto per concludere che il secondo fattore è 0. Sull'orologio questo passaggio non funziona. Per esempio, con $r = 4$ e $s = 0$ in $x^2 - x = 0$, il prodotto è $4 \cdot 3 = 12$, che sull'orologio è 0, ma nessuno dei due fattori è 0.
:::

::: hint exr:zp-babylonian
Nel punto (b) chiama la radice quadrata $m$, così che $m^2 = \frac{d^2}{4} + A$. Allora $x + d = m + \frac{d}{2}$ e puoi usare la differenza di due quadrati.
:::

::: solution exr:zp-babylonian
(a) $x(x + 7) = 60$, quindi $x^2 + 7x - 60 = (x + 12)(x - 5) = 0$. La larghezza è positiva, quindi è 5, e la lunghezza è 12.

(b) Sia $m = \sqrt{\frac{d^2}{4} + A}$ e $x = m - \frac{d}{2}$.

| Passaggio | Motivo |
|---|---|
| $x + d = m + \frac{d}{2}$ | aggiungi $d$ a $x = m - \frac{d}{2}$ |
| $x(x + d) = (m - \frac{d}{2})(m + \frac{d}{2})$ | sostituisci le due espressioni |
| $= m^2 - \frac{d^2}{4}$ | differenza di due quadrati |
| $= \frac{d^2}{4} + A - \frac{d^2}{4} = A$ | definizione di $m$ |

Quindi $x$ è una radice di $x(x + d) = A$.

(c) Lo stesso calcolo con $x = -m - \frac{d}{2}$ dà $x + d = -m + \frac{d}{2}$, e $x(x + d) = m^2 - \frac{d^2}{4} = A$. Per la tavoletta questa radice è $-8.5 - 3.5 = -12$. È negativa, e il lato di un rettangolo è positivo, quindi non risponde al problema.
:::
