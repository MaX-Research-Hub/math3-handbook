---
title: Esercizi
source: content/S17-functions-and-graphs/12-sign-charts/exercises.md
source_hash: "06249816"
translator: agent
reviewed_by: ""
---

::: exercise exr:sgn-product-sign {level=1}
Trova il segno di ogni numero senza fare il calcolo.

(a) $(-3)(-4)(-5) \cdot 2$ (b) $\frac{(-1.5)^4 \cdot (-2)}{-7}$ (c) $\frac{(7 - 9)(3 - 8)}{1 - 4}$
:::

::: exercise exr:sgn-chart-basic {level=1}
Costruisci uno schema dei segni e risolvi la disequazione.

(a) $(x - 1)(x + 4) > 0$ (b) $x(x - 2)(x + 3) \le 0$ (c) $(2 - x)(x + 5) \ge 0$
:::

::: exercise exr:sgn-poly-factored {level=1}
Risolvi ogni disequazione. Fai attenzione alle potenze pari.

(a) $(x + 2)^2(x - 1) > 0$ (b) $(x - 3)^2(x + 1) \le 0$ (c) $x^2(x - 4)^3 \ge 0$
:::

::: exercise exr:sgn-quotient-basic {level=1}
Risolvi ogni disequazione.

(a) $\frac{x - 3}{x + 1} < 0$ (b) $\frac{2x + 1}{x - 2} \ge 0$
:::

::: exercise exr:sgn-abs-basic {level=1}
Risolvi ogni disequazione con la @prop:abs-basic.

(a) $\lvert x - 3 \rvert < 5$ (b) $\lvert 2x + 1 \rvert \ge 3$
:::

::: exercise exr:sgn-domain-basic {level=1}
Trova il dominio naturale di ogni formula.

(a) $\sqrt{x^2 - 9}$ (b) $\frac{1}{\sqrt{x - x^2}}$
:::

::: exercise exr:sgn-poly-cubic {level=2}
Scomponi il membro di sinistra e risolvi la disequazione.

(a) $x^3 - 7x + 6 < 0$ (b) $2x^3 + 3x^2 - 8x + 3 \ge 0$
:::

::: exercise exr:sgn-poly-quartic {level=2}
Risolvi $x^4 - 5x^2 + 4 \le 0$. Suggerimento: prima scomponi $x^4 - 5x^2 + 4$ come polinomio in $x^2$.
:::

::: exercise exr:sgn-no-root-factor {level=2}
Risolvi ogni disequazione. Ogni membro di sinistra ha un fattore di secondo grado senza radici.

(a) $x^3 > 8$ (b) $x^4 + x^2 - 2 \le 0$
:::

::: exercise exr:sgn-rational-move {level=2}
Risolvi ogni disequazione. Non moltiplicare per un'espressione di segno sconosciuto.

(a) $\frac{x + 1}{x - 2} \le 3$ (b) $\frac{1}{x - 1} < \frac{2}{x + 2}$
:::

::: exercise exr:sgn-rational-repeated {level=2}
Risolvi $\frac{(x - 1)^2}{x(x - 3)} \ge 0$. Quale soluzione è facile da perdere?
:::

::: exercise exr:sgn-abs-two {level=2}
Risolvi $\lvert x - 1 \rvert + \lvert x + 2 \rvert < 5$. Spezza la retta in $-2$ e 1, come nella @prop:abs-sum-pieces.
:::

::: exercise exr:sgn-sqrt-ineq {level=2}
Risolvi ogni disequazione con la @prop:sgn-sqrt.

(a) $\sqrt{x + 3} < x - 3$ (b) $\sqrt{4 - x} > x - 2$
:::

::: exercise exr:sgn-graphs-above {level=2}
Dove il grafico di $y = x^3$ sta sopra il grafico di $y = x^2 + 2x$? Dove i due grafici si incontrano?
:::

::: exercise exr:sgn-box-design {level=3}
Da un foglio di cartone di 24 cm per 9 cm, ritagliamo un quadrato di lato $x$ cm in ogni angolo e ripieghiamo i bordi per ottenere una scatola aperta.

(a) Dimostra che il volume è $V(x) = x(24 - 2x)(9 - 2x)$ cm³, per $0 < x < 4.5$.

(b) Dimostra che $V(x) - 200 = 2(x - 2)^2(2x - 25)$.

(c) Trova il volume massimo della scatola e il valore di $x$ che lo dà.
:::

::: exercise exr:sgn-parameter {level=3}
(a) Per quali valori di $k$ si ha $x^2 + kx + 4 > 0$ per ogni $x$?

(b) Per quali valori di $k$ si ha $kx^2 + 4x + k < 0$ per ogni $x$?
:::

::: exercise exr:sgn-means-apply {level=3}
(a) Dimostra che $\frac{a}{b} + \frac{b}{a} \ge 2$ per tutti i numeri positivi $a$ e $b$. Quando vale l'uguaglianza?

(b) Verifica che $x^3 - 12x + 16 = (x - 2)^2(x + 4)$. Poi dimostra che $x^2 + \frac{16}{x} \ge 12$ per ogni $x > 0$.
:::

::: exercise exr:sgn-abs-quadratic {level=3}
Risolvi $\lvert x^2 - 4 \rvert < 3x$. Suggerimento: prima spiega perché ogni soluzione è positiva.
:::

::: exercise exr:sgn-sum-fractions {level=3}
Risolvi $\frac{1}{x} + \frac{1}{x - 1} + \frac{1}{x - 2} > 0$.
:::

::: exercise exr:sgn-three-means {level=4 source=rusczyk2008}
Questo esercizio dimostra una disuguaglianza tra tre medie e la usa per una scatola.

(a) Verifica che per tutti i numeri $a$, $b$ e $c$,
$$ a^3 + b^3 + c^3 - 3abc = \frac{1}{2}(a + b + c)\left[(a - b)^2 + (b - c)^2 + (c - a)^2\right]. $$

(b) Deduci che $a^3 + b^3 + c^3 \ge 3abc$ per tutti gli $a, b, c \ge 0$. Poi poni $a = \sqrt[3]{u}$, $b = \sqrt[3]{v}$, $c = \sqrt[3]{w}$, e dimostra che $\frac{u + v + w}{3} \ge \sqrt[3]{uvw}$ per tutti gli $u, v, w \ge 0$.

(c) Da un foglio di cartone quadrato di lato 12 cm, ritagliamo un quadrato di lato $x$ cm in ogni angolo e pieghiamo i bordi per ottenere una scatola aperta. Il suo volume è $x(12 - 2x)^2$. Scrivi $x(12 - 2x)^2 = \frac{1}{4} \cdot 4x \cdot (12 - 2x) \cdot (12 - 2x)$ e usa il punto (b) per dimostrare che il volume è al massimo 128 cm³. Per quale $x$ vale 128 cm³?
:::

## Parliamone

1. Un tuo amico dice: «Per risolvere $f(x) > 0$, provo un punto in ogni intervallo.» Quando è corretto? E perché non servono punti di prova quando $f$ è un prodotto di fattori di primo grado?
2. Perché uno zero del denominatore non sta mai nell'insieme delle soluzioni, nemmeno con $\ge$?
3. Confronta i due strumenti della Sezione 4, distinzione in casi ed elevamento al quadrato. Quale scegli per $\lvert x - 1 \rvert < \lvert 2x + 4 \rvert$, e quale per $\lvert x - 1 \rvert < 2x + 4$?
4. Nell'@ex:sgn-box abbiamo trovato il volume massimo senza un grafico. Che cosa ci ha detto il fattore $(x - 2)^2$ e perché la sua potenza è pari?
