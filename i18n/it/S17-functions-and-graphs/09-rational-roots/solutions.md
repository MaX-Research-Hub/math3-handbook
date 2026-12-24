---
title: Soluzioni
source: content/S17-functions-and-graphs/09-rational-roots/solutions.md
source_hash: "a47c3a90"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rrt-integer
1. Una radice intera divide 6, quindi è uno tra $\pm 1$, $\pm 2$, $\pm 3$ e $\pm 6$. I valori in $-1$, 2 e 3 sono $-1 - 4 - 1 + 6 = 0$, $8 - 16 + 2 + 6 = 0$ e $27 - 36 + 3 + 6 = 0$. Quindi le radici sono $-1$, 2 e 3, e non ce ne sono altre, poiché il grado è 3. Infatti $x^3 - 4x^2 + x + 6 = (x + 1)(x - 2)(x - 3)$.
2. No. Una radice intera divide il termine noto $-10$, e 4 non divide $-10$.
3. Una radice intera è uno tra $\pm 1$ e $\pm 3$. I valori sono $f(1) = 3$, $f(-1) = 3$, $f(3) = 27$ e $f(-3) = -21$. Nessuno è 0.
:::

::: answer chk:rrt-theorem
1. Il numeratore divide 2 e il denominatore divide 3, quindi i candidati sono $\pm 1$, $\pm 2$, $\pm\frac{1}{3}$ e $\pm\frac{2}{3}$. Il valore in $\frac{1}{3}$ è $\frac{3}{27} - \frac{1}{9} + 2 - 2 = 0$. Raccogliendo si ottiene $3x^3 - x^2 + 6x - 2 = x^2(3x - 1) + 2(3x - 1) = (3x - 1)\left(x^2 + 2\right)$. Il fattore $x^2 + 2$ non ha radici, quindi $\frac{1}{3}$ è l'unica radice razionale.
2. Il numeratore divide 10 e il denominatore divide 6. Quindi $\frac{5}{3}$ e $\frac{5}{6}$ possono essere radici. La frazione $\frac{2}{5}$ non può esserlo, poiché 5 non divide 6, e $\frac{1}{4}$ non può esserlo, poiché 4 non divide 6.
3. Il polinomio è monico, quindi per il @cor:rrt-monic una radice razionale è $\pm 1$. Ma $f(1) = 1 + 3 + 7 - 1 = 10$ e $f(-1) = 1 + 3 - 7 - 1 = -4$.
:::

::: answer chk:rrt-search
1. I candidati sono $\pm 1$, $\pm 2$, $\pm\frac{1}{3}$ e $\pm\frac{2}{3}$. Il valore in $-1$ è $-3 - 4 + 5 + 2 = 0$. La regola di Ruffini per $x + 1$ dà $3, -7, 2, 0$, e $3x^2 - 7x + 2 = (3x - 1)(x - 2)$. Quindi $3x^3 - 4x^2 - 5x + 2 = (x + 1)(3x - 1)(x - 2)$, con radici $-1$, $\frac{1}{3}$ e 2.
2. Nessun coefficiente è negativo, quindi per la @prop:rrt-positive (a) non esiste una radice positiva.
3. I candidati sono $\pm 1$ e $\pm 2$, con valori $f(1) = -1$, $f(-1) = 5$, $f(2) = 2$ e $f(-2) = 2$. Non esiste una radice razionale, quindi per la @prop:rrt-cubic-factor un prodotto di questo tipo non esiste.
:::

::: answer chk:rrt-irrational
1. $\sqrt{12}$ è irrazionale, poiché $9 < 12 < 16$. $\sqrt[3]{27} = 3$ è razionale. $\sqrt[3]{30}$ è irrazionale, poiché $27 < 30 < 64$. $\sqrt[4]{16} = 2$ è razionale.
2. Da $x - 1 = \sqrt{3}$ si ricava $(x - 1)^2 = 3$, quindi $1 + \sqrt{3}$ è una radice di $x^2 - 2x - 2$. Prima dimostrazione: i candidati sono $\pm 1$ e $\pm 2$, con valori $-3$, 1, $-2$ e 6, quindi non esiste una radice razionale. Seconda dimostrazione: $\sqrt{3}$ è irrazionale per il @thm:rrt-roots, e per la @prop:rrt-sum-rational la somma con 1 è irrazionale.
3. $\sqrt{3} \cdot \sqrt{12} = \sqrt{36} = 6$ è razionale. Ma $\sqrt{3} + \sqrt{12} = \sqrt{3} + 2\sqrt{3} = 3\sqrt{3}$ è irrazionale per la @prop:rrt-sum-rational.
:::

::: answer chk:rrt-cubics
1. $(t + 1)^3 - 3(t + 1)^2 + 4(t + 1) - 2 = t^3 + t$. La sua unica radice reale è $t = 0$, poiché $t^3 + t = t\left(t^2 + 1\right)$. Quindi $x = 1$ è una radice, e l'unica radice reale.
2. $D = 2^2 + (-2)^3 = -4 < 0$, quindi il teorema non si applica. I candidati sono $\pm 1$, $\pm 2$ e $\pm 4$, e $8 - 12 + 4 = 0$, quindi 2 è una radice.
3. $\left(1 + \sqrt{2}\right)^3 = 1 + 3\sqrt{2} + 6 + 2\sqrt{2} = 7 + 5\sqrt{2}$, e nello stesso modo $\left(1 - \sqrt{2}\right)^3 = 7 - 5\sqrt{2}$. Qui $D = 49 + 1 = 50$ e $\sqrt{50} = 5\sqrt{2}$. Quindi la formula dà $\left(1 + \sqrt{2}\right) + \left(1 - \sqrt{2}\right) = 2$. Verifica: $8 + 6 - 14 = 0$.
:::

## Esercizi

::: solution exr:rrt-integer-candidates
(a) I candidati sono $\pm 1$, $\pm 2$, $\pm 3$ e $\pm 6$. I valori in 1, 3 e $-2$ sono $1 - 2 - 5 + 6 = 0$, $27 - 18 - 15 + 6 = 0$ e $-8 - 8 + 10 + 6 = 0$. Quindi le radici sono 1, 3 e $-2$, e il polinomio è $(x - 1)(x - 3)(x + 2)$.

(b) I candidati sono $\pm 1$, $\pm 2$ e $\pm 4$. I valori in 1, 2 e $-2$ sono 0. Quindi le radici sono 1, 2 e $-2$. Raccogliendo si conferma: $x^2(x - 1) - 4(x - 1) = (x - 1)(x - 2)(x + 2)$.
:::

::: solution exr:rrt-list
(a) I candidati sono $\pm 1$, $\pm 3$, $\pm\frac{1}{2}$ e $\pm\frac{3}{2}$. Nessuno degli otto valori è 0. Per esempio, $f(1) = 4$ e $f\left(-\frac{3}{2}\right) = -\frac{9}{4}$. Non esiste una radice razionale.

(b) I candidati sono $\pm 1$, $\pm 2$, $\pm\frac{1}{3}$ e $\pm\frac{2}{3}$. Le radici sono $-2$ e $\frac{1}{3}$, e $3x^2 + 5x - 2 = (x + 2)(3x - 1)$.

(c) I candidati sono $\pm 1$, $\pm\frac{1}{2}$ e $\pm\frac{1}{4}$. Una radice dovrebbe soddisfare $x^3 = \frac{1}{4}$. I cubi dei candidati sono $\pm 1$, $\pm\frac{1}{8}$ e $\pm\frac{1}{64}$, quindi non esiste una radice razionale.
:::

::: solution exr:rrt-check-root
(a) $3 \cdot \frac{8}{27} - 2 \cdot \frac{4}{9} + 3 \cdot \frac{2}{3} - 2 = \frac{8}{9} - \frac{8}{9} + 2 - 2 = 0$. Raccogliendo si ottiene $x^2(3x - 2) + (3x - 2) = (3x - 2)\left(x^2 + 1\right)$.

(b) La frazione $\frac{3}{2}$ è ridotta ai minimi termini, e il suo denominatore 2 non divide il coefficiente direttore 3.
:::

::: solution exr:rrt-factor
I candidati sono $\pm 1$, $\pm 2$ e $\pm\frac{1}{2}$. Il valore in 2 è $16 - 12 - 6 + 2 = 0$. La regola di Ruffini per $x - 2$ dà $2, 1, -1, 0$, e $2x^2 + x - 1 = (2x - 1)(x + 1)$. Quindi $2x^3 - 3x^2 - 3x + 2 = (x - 2)(x + 1)(2x - 1)$.
:::

::: solution exr:rrt-no-rational
(a) Il polinomio è monico, quindi gli unici candidati sono $\pm 1$. I valori sono $f(1) = 3$ e $f(-1) = -1$.

(b) $f(-1) = -1 < 0$ e $f(0) = 1 > 0$. Il grafico non ha interruzioni, quindi attraversa l'asse delle $x$ tra $-1$ e 0. Per il punto (a), questa radice è irrazionale.
:::

::: solution exr:rrt-sqrt-irrational
Il numero $\sqrt{5}$ è una radice del polinomio monico $x^2 - 5$. Per il @cor:rrt-monic, una radice razionale è uno tra $\pm 1$ e $\pm 5$. I loro quadrati sono 1 e 25, non 5. Quindi $\sqrt{5}$ è irrazionale. Nello stesso modo, $\sqrt[3]{3}$ è una radice di $x^3 - 3$, i cui candidati sono $\pm 1$ e $\pm 3$. I loro cubi sono $\pm 1$ e $\pm 27$, non 3.
:::

::: solution exr:rrt-solve-cubic
I candidati sono $\pm 1$, $\pm 3$, $\pm\frac{1}{2}$ e $\pm\frac{3}{2}$. Il valore in $-1$ è $-2 - 5 + 4 + 3 = 0$. La regola di Ruffini per $x + 1$ dà $2, -7, 3, 0$, e $2x^2 - 7x + 3 = (2x - 1)(x - 3)$. Le soluzioni sono $-1$, $\frac{1}{2}$ e 3.
:::

::: solution exr:rrt-quartic
Il polinomio è monico, quindi i candidati sono i divisori di 6. Il valore in 1 è $1 + 1 - 7 - 1 + 6 = 0$, e la regola di Ruffini dà il quoziente $g(x) = x^3 + 2x^2 - 5x - 6$. Qui $g(1) = -8$, ma $g(-1) = -1 + 2 + 5 - 6 = 0$. La divisione per $x + 1$ dà $x^2 + x - 6 = (x + 3)(x - 2)$. Quindi
$$ x^4 + x^3 - 7x^2 - x + 6 = (x - 1)(x + 1)(x - 2)(x + 3), $$
con radici 1, $-1$, 2 e $-3$.
:::

::: solution exr:rrt-mixed
I candidati sono $\pm 1$ e $\pm 3$. I valori in $\pm 1$ sono $1 - 4 + 3 = 0$, e i valori in $\pm 3$ sono $81 - 36 + 3 = 48$. Ponendo $y = x^2$ il polinomio diventa $y^2 - 4y + 3 = (y - 1)(y - 3)$. Quindi $x^4 - 4x^2 + 3 = (x - 1)(x + 1)\left(x^2 - 3\right)$. Le radici reali sono $\pm 1$, che sono razionali, e $\pm\sqrt{3}$, che sono irrazionali per il @thm:rrt-roots.
:::

::: solution exr:rrt-fractions-coeff
Moltiplica per 2: il polinomio $2x^3 + x^2 - 5x + 2$ ha le stesse radici. I suoi candidati sono $\pm 1$, $\pm 2$ e $\pm\frac{1}{2}$. Il valore in 1 è $2 + 1 - 5 + 2 = 0$. La regola di Ruffini dà $2, 3, -2, 0$, e $2x^2 + 3x - 2 = (2x - 1)(x + 2)$. Le radici sono 1, $\frac{1}{2}$ e $-2$.
:::

::: solution exr:rrt-parameter
Il polinomio è monico, quindi una radice razionale è un intero che divide 2: uno tra $\pm 1$ e $\pm 2$. In 1 il valore è $3 + k$, in $-1$ è $1 - k$, in 2 è $10 + 2k$, e in $-2$ è $-6 - 2k$. Questi sono 0 per $k = -3$, $k = 1$, $k = -5$ e $k = -3$. Quindi $k \in \{-5, -3, 1\}$, con la radice 2 per $k = -5$, le radici 1 e $-2$ per $k = -3$, e la radice $-1$ per $k = 1$.
:::

::: solution exr:rrt-depress
(a) $(t - 1)^3 + 3(t - 1)^2 - 2 = \left(t^3 - 3t^2 + 3t - 1\right) + \left(3t^2 - 6t + 3\right) - 2 = t^3 - 3t$.

(b) $t^3 - 3t = t\left(t^2 - 3\right)$ ha radici 0 e $\pm\sqrt{3}$. Con $x = t - 1$, le soluzioni sono $-1$ e $-1 \pm \sqrt{3}$.
:::

::: solution exr:rrt-irrational-sum
(a) $\left(1 + \sqrt{2}\right)^2 - 2\left(1 + \sqrt{2}\right) - 1 = 3 + 2\sqrt{2} - 2 - 2\sqrt{2} - 1 = 0$.

(b) I candidati del polinomio monico $x^2 - 2x - 1$ sono $\pm 1$, con valori $-2$ e 2. Quindi non esiste una radice razionale, e $1 + \sqrt{2}$ è irrazionale. Seconda dimostrazione: $\sqrt{2}$ è irrazionale, e per la @prop:rrt-sum-rational la somma di $\sqrt{2}$ con il numero razionale 1 è irrazionale.
:::

::: solution exr:rrt-cardano-clean
Qui $\frac{q}{2} = -13$ e $\frac{p}{3} = 3$, quindi $D = 169 + 27 = 196$ e $\sqrt{D} = 14$. La formula dà
$$ t_0 = \sqrt[3]{13 + 14} + \sqrt[3]{13 - 14} = \sqrt[3]{27} + \sqrt[3]{-1} = 3 - 1 = 2. $$
Verifica: $8 + 18 - 26 = 0$. Poiché $D > 0$, per la @prop:rrt-one-root 2 è l'unica radice reale. Direttamente: $t^3 + 9t - 26 = (t - 2)\left(t^2 + 2t + 13\right)$, e il polinomio di secondo grado ha discriminante $4 - 52 < 0$.
:::

::: solution exr:rrt-parity
(a) Scrivi $f(x) = \sum a_kx^k$. Allora $f(a) - f(b) = \sum a_k\left(a^k - b^k\right)$. Per l'indicazione, ogni differenza $a^k - b^k$ è $a - b$ moltiplicato per un intero. Quindi $a - b$ divide la somma.

(b) Sia $r$ un intero. Se $r$ è pari, allora $r - 0$ è pari, e per la (a) divide $f(r) - f(0)$. Quindi $f(r) - f(0)$ è pari, e $f(r)$ è dispari come $f(0)$. Se $r$ è dispari, allora $r - 1$ è pari, e nello stesso modo $f(r)$ è dispari come $f(1)$. Un numero dispari non è 0, quindi $r$ non è una radice.

(c) $f(0) = 7$ e $f(1) = 11$ sono dispari. Per la (b) non esiste una radice intera.
:::

::: hint exr:rrt-cardano-sum
Sia $u = \sqrt[3]{2 + \sqrt{5}}$ e $v = \sqrt[3]{2 - \sqrt{5}}$. Allora $u^3 + v^3 = 4$ e $uv = \sqrt[3]{4 - 5} = -1$. Per $t = u + v$ si ottiene $t^3 = u^3 + v^3 + 3uv\,t = 4 - 3t$, quindi $t$ è una radice di $t^3 + 3t - 4$. Questo è $(t - 1)\left(t^2 + t + 4\right)$, e il polinomio di secondo grado non ha radici reali, poiché $1 - 16 < 0$. Quindi $t = 1$.
:::

::: hint exr:rrt-monic-trick
(a) $4f(x) = 8x^3 + 4x^2 + 4x - 4 = (2x)^3 + (2x)^2 + 2(2x) - 4$.

(b) Il polinomio in $y$ è monico, quindi una radice razionale divide 4. Il valore in $y = 1$ è $1 + 1 + 2 - 4 = 0$, e $y^3 + y^2 + 2y - 4 = (y - 1)\left(y^2 + 2y + 4\right)$, dove il polinomio di secondo grado non ha radici reali. Quindi $y = 1$, e $x = \frac{1}{2}$ è l'unica radice razionale di $f$. Infatti $f(x) = (2x - 1)\left(x^2 + x + 1\right)$.

(c) Per $f(x) = a_nx^n + \cdots + a_0$, moltiplica per $a_n^{n-1}$. Il termine $a_kx^k$ diventa $a_ka_n^{n-1-k}\,(a_nx)^k$, e il termine direttivo diventa $(a_nx)^n$. Quindi ponendo $y = a_nx$ si ottiene un polinomio monico in $y$ con coefficienti interi. Le sue radici razionali sono intere, e le radici razionali di $f$ sono questi interi divisi per $a_n$.
:::

::: hint exr:rrt-negative-d
(a) La radice 4 e il quoziente $x^2 + 4x + 1$ danno le radici 4 e $-2 \pm \sqrt{3}$, come nell'@ex:rrt-negative-d.

(b) $(2 + i)^3 = 8 + 12i + 6i^2 + i^3 = 8 + 12i - 6 - i = 2 + 11i$. Sostituisci $i$ con $-i$ per l'altro.

(c) Qui $-\frac{q}{2} = 2$, quindi la formula dà $\sqrt[3]{2 + 11i} + \sqrt[3]{2 - 11i}$. Per la (b) si può prendere $(2 + i) + (2 - i) = 4$, la radice razionale.
:::

::: hint exr:rrt-sum-sqrt
Sia $\alpha = \sqrt{2} + \sqrt{5}$. Allora $\alpha^2 = 7 + 2\sqrt{10}$, quindi $\left(\alpha^2 - 7\right)^2 = 40$, e $\alpha$ è una radice di $x^4 - 14x^2 + 9$. I candidati sono $\pm 1$, $\pm 3$ e $\pm 9$, con valori $-4$, $-36$ e 5436. Quindi non esiste una radice razionale, e $\alpha$ è irrazionale.
:::

::: solution exr:rrt-theodorus
(a) Per tutti i $n$ da 2 a 17 esclusi 4, 9 e 16, cioè per $n = 2, 3, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 17$.

(b) Per il @thm:rrt-roots, $\sqrt{n}$ è un intero o irrazionale. È un intero esattamente quando $n$ è un quadrato perfetto. Gli unici quadrati tra 2 e 17 sono 4, 9 e 16.

(c) Supponi che $\sqrt{3} = \frac{p}{q}$ con $p$ e $q$ numeri interi primi tra loro. Allora $p^2 = 3q^2$, quindi il primo 3 divide $p \cdot p$, e per la @prop:prm-euclid divide $p$. Scrivi $p = 3k$. Allora $9k^2 = 3q^2$, quindi $q^2 = 3k^2$, e nello stesso modo 3 divide $q$. Quindi 3 è un divisore comune di $p$ e $q$, una contraddizione.

(d) Da $p^2 = 4q^2$ si ricava $p = 2k$ e poi $q^2 = k^2$, e nulla impone a $q$ di essere pari. Infatti $\sqrt{4} = \frac{2}{1}$.
:::
