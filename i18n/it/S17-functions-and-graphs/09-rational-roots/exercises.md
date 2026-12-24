---
title: Esercizi
source: content/S17-functions-and-graphs/09-rational-roots/exercises.md
source_hash: "274dcc4d"
translator: agent
reviewed_by: ""
---

::: exercise exr:rrt-integer-candidates {level=1}
Elenca gli interi che possono essere radici, poi trova tutte le radici.

(a) $x^3 - 2x^2 - 5x + 6$ (b) $x^3 - x^2 - 4x + 4$
:::

::: exercise exr:rrt-list {level=1}
Elenca le radici candidate di ogni polinomio. Poi trova le radici razionali, se ce ne sono.

(a) $2x^3 - x + 3$ (b) $3x^2 + 5x - 2$ (c) $4x^3 - 1$
:::

::: exercise exr:rrt-check-root {level=1}
(a) Dimostra che $\frac{2}{3}$ è una radice di $3x^3 - 2x^2 + 3x - 2$, e scomponi questo polinomio.

(b) Spiega senza fare un calcolo perché $\frac{3}{2}$ non è una radice.
:::

::: exercise exr:rrt-factor {level=1}
Scomponi $2x^3 - 3x^2 - 3x + 2$ in fattori di grado 1 a coefficienti interi.
:::

::: exercise exr:rrt-no-rational {level=1}
(a) Dimostra che $x^3 + x + 1$ non ha radici razionali.

(b) Dimostra che ha una radice tra $-1$ e 0.
:::

::: exercise exr:rrt-sqrt-irrational {level=1}
Dimostra che $\sqrt{5}$ e $\sqrt[3]{3}$ sono irrazionali. Usa i candidati di $x^2 - 5$ e di $x^3 - 3$.
:::

::: exercise exr:rrt-solve-cubic {level=2}
Risolvi $2x^3 - 5x^2 - 4x + 3 = 0$.
:::

::: exercise exr:rrt-quartic {level=2}
Trova tutte le radici di $x^4 + x^3 - 7x^2 - x + 6$, e scomponi il polinomio.
:::

::: exercise exr:rrt-mixed {level=2}
Trova tutte le radici reali di $x^4 - 4x^2 + 3$. Quali di esse sono razionali?
:::

::: exercise exr:rrt-fractions-coeff {level=2}
Trova le radici di $x^3 + \frac{1}{2}x^2 - \frac{5}{2}x + 1$. Suggerimento: prima trasformalo in un polinomio a coefficienti interi.
:::

::: exercise exr:rrt-parameter {level=2}
Per quali interi $k$ il polinomio $x^3 + kx + 2$ ha una radice razionale? Per ciascuno di questi $k$, indica la radice.
:::

::: exercise exr:rrt-depress {level=2}
(a) Sostituisci $x = t - 1$ in $x^3 + 3x^2 - 2$, e mostra che ottieni $t^3 - 3t$.

(b) Risolvi $x^3 + 3x^2 - 2 = 0$.
:::

::: exercise exr:rrt-irrational-sum {level=2}
(a) Dimostra che $1 + \sqrt{2}$ è una radice di $x^2 - 2x - 1$.

(b) Dimostra che $1 + \sqrt{2}$ è irrazionale in due modi: con i candidati di questo polinomio, e con la @prop:rrt-sum-rational.
:::

::: exercise exr:rrt-cardano-clean {level=2}
Usa la formula di Cardano per $t^3 + 9t - 26$. Mostra che dà un intero, e che questo intero è l'unica radice reale.
:::

::: exercise exr:rrt-parity {level=3}
Sia $f$ un polinomio a coefficienti interi.

(a) Dimostra che $a - b$ divide $f(a) - f(b)$ per tutti gli interi $a$ e $b$. Suggerimento: $a^k - b^k = (a - b)\left(a^{k-1} + a^{k-2}b + \cdots + b^{k-1}\right)$.

(b) Dimostra: se $f(0)$ e $f(1)$ sono entrambi dispari, allora $f$ non ha radici intere.

(c) Dimostra che $x^5 + 3x + 7$ non ha radici intere, senza un elenco di candidati.
:::

::: exercise exr:rrt-cardano-sum {level=3}
Dimostra che
$$ \sqrt[3]{2 + \sqrt{5}} + \sqrt[3]{2 - \sqrt{5}} = 1. $$
Suggerimento: trova una cubica ridotta che ha questo numero come radice.
:::

::: exercise exr:rrt-monic-trick {level=3}
Sia $f(x) = 2x^3 + x^2 + x - 1$.

(a) Poni $y = 2x$, e mostra che $4f(x) = y^3 + y^2 + 2y - 4$.

(b) Trova le radici razionali di $y^3 + y^2 + 2y - 4$, e da esse le radici razionali di $f$.

(c) Spiega come questo trucco trasforma ogni polinomio a coefficienti interi in uno monico.
:::

::: exercise exr:rrt-negative-d {level=3}
Sia $f(x) = x^3 - 15x - 4$, come nell'@ex:rrt-negative-d.

(a) Trova tutte e tre le radici di $f$.

(b) Supponi che esista un numero $i$ con $i^2 = -1$, e che si possa calcolare con $i$ secondo le regole abituali. Mostra che $(2 + i)^3 = 2 + 11i$ e $(2 - i)^3 = 2 - 11i$.

(c) Scrivi $\sqrt{-121} = 11i$ nella formula di Cardano. Quale radice di $f$ ottieni?
:::

::: exercise exr:rrt-sum-sqrt {level=3}
Trova un polinomio di grado 4 a coefficienti interi che abbia la radice $\sqrt{2} + \sqrt{5}$. Dimostra che $\sqrt{2} + \sqrt{5}$ è irrazionale.
:::

::: exercise exr:rrt-theodorus {level=4 source=oconnor1999th}
Nel dialogo *Teeteto*, Platone riferisce che Teodoro di Cirene dimostrò che le radici quadrate di 3, 5 e così via fino a 17 sono irrazionali. Con le parole di quell'epoca, queste lunghezze sono incommensurabili con l'unità.

(a) Per quali numeri interi $n$ da 2 a 17 il numero $\sqrt{n}$ è irrazionale?

(b) Dimostra la tua risposta al punto (a) con il @thm:rrt-roots.

(c) Dimostra che $\sqrt{3}$ è irrazionale senza il teorema delle radici razionali. Usa una frazione $\frac{p}{q}$ nei minimi termini e la @prop:prm-euclid, come nella dimostrazione per $\sqrt{2}$ in F1.

(d) Perché la dimostrazione del punto (c) non funziona per $\sqrt{4}$?
:::

## Parliamone

1. Un tuo amico dice: «Il teorema delle radici razionali dà le radici di un polinomio.» Che cosa dà, e che cosa non dà?
2. Quali polinomi hanno un elenco breve di candidati, e quali un elenco lungo? Confronta $x^3 + 5x - 1$ con $12x^3 + 5x - 30$.
3. Confronta la dimostrazione che $\sqrt{2}$ è irrazionale in F1 con quella della Sezione 4. Quale è più facile da adattare a $\sqrt[3]{7}$?
4. Per una cubica, quando è meglio cercare radici razionali e quando è meglio usare la formula di Cardano?
