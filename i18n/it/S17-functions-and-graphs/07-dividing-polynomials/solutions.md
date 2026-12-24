---
title: Soluzioni
source: content/S17-functions-and-graphs/07-dividing-polynomials/solutions.md
source_hash: "1f4ddc4e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pdiv-long
1. I passi danno $x$, con resto parziale $2x + 10$, e poi 2, con resto parziale 0. Il quoziente è $x + 2$ e il resto è 0.
2. Il quoziente è $x^2 + 3x + 2$ e il resto è 5. Verifica: $(x - 1)\left(x^2 + 3x + 2\right) + 5 = x^3 + 2x^2 - x + 3$.
3. Ogni potenza richiede la propria colonna. Senza gli zeri, il $-8$ finisce in una colonna sbagliata.
4. No. La parte $x^2$ ha grado 2, che non è minore del grado 1 di $x + 1$. Un ulteriore passo di divisione dà $x^2 = (x + 1)(x - 1) + 1$, quindi $x^3 + 2x^2 = (x + 1)\left(x^2 + x - 1\right) + 1$.
:::

::: answer chk:pdiv-theorem
1. Sì: il resto 0 è ammesso. Il quoziente è $x$ e il resto è 0, quindi $x^3 + x$ è divisibile per $x^2 + 1$.
2. $\left(x^2 - 1\right)\left(x^2 + 1\right) = x^4 - 1$, quindi $x^4 + 3 = \left(x^2 - 1\right)\left(x^2 + 1\right) + 4$. Quindi il quoziente è $x^2 + 1$ e il resto è 4.
3. Per la @prop:pdiv-quotient-degree, il grado è $7 - 3 = 4$ e il coefficiente direttore è $\frac{6}{2} = 3$.
4. Sì per $x^2 + 1$, poiché il grado 1 è minore di 2. No per $x - 1$, poiché il resto di una divisione per $x - 1$ è 0 oppure ha grado 0.
:::

::: answer chk:pdiv-synthetic
1. La riga superiore è $1, 4, -3, -10$ e $a = 2$. La riga inferiore è $1$, $4 + 2 = 6$, $-3 + 12 = 9$, $-10 + 18 = 8$. Il quoziente è $x^2 + 6x + 9$ e il resto è 8.
2. Il numero $-5$, poiché $x + 5 = x - (-5)$.
3. La riga superiore è $2, 0, -1, 3$ e $a = -1$. La riga inferiore è $2, -2, 1, 2$. Il quoziente è $2x^2 - 2x + 1$ e il resto è 2.
4. Dividi per $x - \frac{1}{3}$: la riga inferiore è $3$, $5 + 1 = 6$, $-2 + 2 = 0$. Quindi $Q = 3x + 6$ e $r = 0$. Per la @prop:pdiv-linear-divisor, il quoziente per $3x - 1$ è $\frac{1}{3}Q = x + 2$, e il resto è 0: $3x^2 + 5x - 2 = (3x - 1)(x + 2)$.
:::

::: answer chk:pdiv-fractions
1. $\frac{3}{x + 1}$ e $\frac{x^2}{x^3 - 1}$ sono proprie. $\frac{x + 1}{x + 3}$ non lo è, poiché numeratore e denominatore hanno lo stesso grado. Neanche $\frac{5}{1}$ è propria: entrambi i gradi sono 0.
2. $3x + 7 = 3(x + 2) + 1$, quindi $\frac{3x + 7}{x + 2} = 3 + \frac{1}{x + 2}$ per $x \ne -2$.
3. $x^3 + x = x\left(x^2 + 1\right) + 0$, quindi $\frac{x^3 + x}{x^2 + 1} = x$ per ogni $x$. La parte propria è 0.
4. $\frac{2n + 3}{n + 1} = 2 + \frac{1}{n + 1}$. Questo è un numero intero esattamente quando $n + 1$ vale 1 oppure $-1$, cioè $n = 0$ oppure $n = -2$. I valori sono 3 e 1.
:::

::: answer chk:pdiv-gcd
1. $x^2 + x - 2 = 1 \cdot \left(x^2 - 1\right) + (x - 1)$, e $x^2 - 1 = (x + 1)(x - 1) + 0$. Quindi il MCD è $x - 1$.
2. Con lo stesso metodo: $x^2 - 5x + 6 = 1 \cdot \left(x^2 - 7x + 12\right) + (2x - 6)$, e $x^2 - 7x + 12 = (x - 3)(x - 4)$ è divisibile per $2x - 6 = 2(x - 3)$. Quindi il MCD è $x - 3$ e l'unica radice comune è 3.
3. Vero, per la @prop:pdiv-common-roots: una radice comune sarebbe una radice del MCD, cioè di 1, che non ha radici.
4. No. È un divisore comune di grado massimo, ma non è monico. Il MCD è $x - 1$.
:::

## Esercizi

::: solution exr:pdiv-long-basic
(a) $x^2 + 8x + 15 = (x + 3)(x + 5)$: il quoziente è $x + 5$ e il resto è 0.

(b) I passi danno $x^2$, poi $-2x$, poi 3: il quoziente è $x^2 - 2x + 3$ e il resto è 1.

(c) Scrivi $2x^3 + x^2 + 0x - 5$. I resti parziali sono $5x^2 + 0x - 5$, poi $10x - 5$, poi 15. Il quoziente è $2x^2 + 5x + 10$ e il resto è 15.

(d) Scrivi $x^3 + 0x^2 + 0x + 27$. Il quoziente è $x^2 - 3x + 9$ e il resto è 0, quindi $x^3 + 27 = (x + 3)\left(x^2 - 3x + 9\right)$.
:::

::: solution exr:pdiv-synthetic-basic
(a) Riga superiore $1, -4, 1, 6$, $a = 2$: riga inferiore $1, -2, -3, 0$. Il quoziente è $x^2 - 2x - 3$ e il resto è 0.

(b) Riga superiore $2, 0, -1, 0, 3$, $a = -1$: riga inferiore $2, -2, 1, -1, 4$. Il quoziente è $2x^3 - 2x^2 + x - 1$ e il resto è 4.

(c) Riga superiore $1, 0, 0, 0, 0, -1$, $a = 1$: riga inferiore $1, 1, 1, 1, 1, 0$. Il quoziente è $x^4 + x^3 + x^2 + x + 1$ e il resto è 0.
:::

::: solution exr:pdiv-check
$(x - 1)\left(3x^2 + x + 2\right) = 3x^3 + x^2 + 2x - 3x^2 - x - 2 = 3x^3 - 2x^2 + x - 2$, e $-2 - 3 = -5$. Il quoziente è $3x^2 + x + 2$ e il resto è $-3$. Il motivo è l'unicità nel @thm:pdiv-division, poiché $-3$ ha grado 0, minore di 1.
:::

::: solution exr:pdiv-which-remainder
Il divisore ha grado 2, quindi un resto è 0 oppure ha grado 0 oppure 1. Quindi (a), (b) e (d) possono essere resti. (c) ed (e) non possono.
:::

::: solution exr:pdiv-proper-form
(a) $x^2 + 3x + 5 = (x + 1)(x + 2) + 3$, quindi la frazione è $x + 2 + \dfrac{3}{x + 1}$.

(b) La regola di Ruffini con $x - 3$ applicata a $2, -1, 0$ dà $2, 5, 15$. Quindi la frazione è $2x + 5 + \dfrac{15}{x - 3}$.

(c) $x^3 + 2 = \left(x^2 + 1\right)x + (2 - x)$, quindi la frazione è $x + \dfrac{2 - x}{x^2 + 1}$.
:::

::: solution exr:pdiv-degrees
(a) Per la @prop:pdiv-quotient-degree, il quoziente ha grado $9 - 4 = 5$ e coefficiente direttore $\frac{6}{3} = 2$.

(b) Il resto è 0 oppure ha grado 0, 1, 2 oppure 3.

(c) Il grado 9 di $p$ è minore di 10, quindi il quoziente è 0 e il resto è $p$.
:::

::: solution exr:pdiv-quadratic-divisor
(a) Scrivi $x^4 + 2x^3 + 0x^2 - x + 1$. Prima $x^2$: sottrai $x^4 + x^3 - x^2$ e ottieni $x^3 + x^2 - x + 1$. Poi $x$: sottrai $x^3 + x^2 - x$ e ottieni 1. Il quoziente è $x^2 + x$ e il resto è 1. Verifica: $\left(x^2 + x - 1\right)\left(x^2 + x\right) + 1 = x^4 + 2x^3 - x + 1$.

(b) Prima $2x$: sottrai $2x^3 + 2x^2 + 2x$ e ottieni $-x^2 - 2x + 3$. Poi $-1$: sottrai $-x^2 - x - 1$ e ottieni $-x + 4$. Il quoziente è $2x - 1$ e il resto è $4 - x$.
:::

::: solution exr:pdiv-linear-divisor
(a) Dividi per $x - \frac{1}{2}$: riga superiore $4, -2, 6, -1$, riga inferiore $4, 0, 6, 2$. Quindi $Q = 4x^2 + 6$ e $r = 2$. Il quoziente per $2x - 1$ è $\frac{1}{2}Q = 2x^2 + 3$, e il resto è 2.

(b) Dividi per $x + \frac{1}{2}$, con $a = -\frac{1}{2}$: riga superiore $2, -3, 4$, riga inferiore $2, -4, 6$. Quindi $Q = 2x - 4$ e $r = 6$. Il quoziente per $2x + 1$ è $x - 2$, e il resto è 6.
:::

::: solution exr:pdiv-two-ways
Divisione tra polinomi: i resti parziali sono $2x^2 + 3x + 5$, $x + 5$ e 4. Regola di Ruffini con $a = -1$: riga superiore $1, 3, 3, 5$, riga inferiore $1, 2, 1, 4$. Sviluppo: $(x + 1)^3 = x^3 + 3x^2 + 3x + 1$, quindi $x^3 + 3x^2 + 3x + 5 = (x + 1)(x + 1)^2 + 4$. Tutti e tre i metodi danno il quoziente $x^2 + 2x + 1$ e il resto 4. Lo sviluppo qui è il più rapido, perché il polinomio è vicino a un cubo perfetto.
:::

::: solution exr:pdiv-find-k
(a) Riga superiore $1, k, -4, 12$ e $a = 2$. La riga inferiore è $1$, $k + 2$, $-4 + 2(k + 2) = 2k$, e $12 + 4k$. Il resto $12 + 4k$ è 0 per $k = -3$.

(b) Per $k = -3$ la riga inferiore è $1, -1, -6, 0$. Quindi $x^3 - 3x^2 - 4x + 12 = (x - 2)\left(x^2 - x - 6\right) = (x - 2)(x - 3)(x + 2)$.
:::

::: solution exr:pdiv-integer-values
$n^2 + 2n + 5 = (n + 1)^2 + 4$, quindi per $n \ne -1$ la frazione è $n + 1 + \dfrac{4}{n + 1}$. È un numero intero esattamente quando $n + 1$ divide 4, cioè $n + 1 \in \{1, -1, 2, -2, 4, -4\}$. Quindi $n \in \{0, -2, 1, -3, 3, -5\}$. Per $n = -1$ la frazione non ha valore.
:::

::: solution exr:pdiv-gcd-compute
(a) $x^3 - 1 = x\left(x^2 - 1\right) + (x - 1)$, e $x^2 - 1 = (x + 1)(x - 1) + 0$. Il MCD è $x - 1$.

(b) $x^4 - 1 = (x - 2)\left(x^3 + 2x^2 + 2x + 1\right) + \left(2x^2 + 3x + 1\right)$. Poi, $x^3 + 2x^2 + 2x + 1 = \left(\frac{1}{2}x + \frac{1}{4}\right)\left(2x^2 + 3x + 1\right) + \frac{3}{4}(x + 1)$. Sostituiamo $\frac{3}{4}(x + 1)$ con $x + 1$. Allora $2x^2 + 3x + 1 = (x + 1)(2x + 1) + 0$. Il massimo comun divisore è $x + 1$.
:::

::: solution exr:pdiv-common-root
La differenza è $\left(x^3 - 3x + 2\right) - \left(x^3 - x^2 - x + 1\right) = x^2 - 2x + 1$, quindi la prima divisione ha quoziente 1 e resto $x^2 - 2x + 1$. Poi, $x^3 - x^2 - x + 1 = (x + 1)\left(x^2 - 2x + 1\right) + 0$. Quindi il MCD è $x^2 - 2x + 1 = (x - 1)^2$. La sua unica radice è 1, quindi per la @prop:pdiv-common-roots l'unica radice comune è 1.
:::

::: solution exr:pdiv-close-line
(a) Lo scarto è $\frac{2}{x - 1}$, che è positivo per $x > 1$. È minore di $0.01$ esattamente quando $x - 1 > 200$, cioè $x > 201$.

(b) $\frac{2x + 3}{x + 1} - 2 = \frac{1}{x + 1}$, che è positivo per $x > -1$. È minore di $0.001$ esattamente quando $x + 1 > 1000$, cioè $x > 999$.
:::

::: hint exr:pdiv-same-remainder
Scrivi $p = d\,q_1 + r_1$ e $s = d\,q_2 + r_2$. Allora $p - s = d\,(q_1 - q_2) + (r_1 - r_2)$, e $r_1 - r_2$ è 0 oppure ha grado minore del grado di $d$. Per l'unicità nel @thm:pdiv-division, $r_1 - r_2$ è il resto di $p - s$. Quindi $p - s$ è divisibile per $d$ esattamente quando $r_1 - r_2 = 0$.
:::

::: solution exr:pdiv-high-power
Con $y = x^2$, il polinomio $x^{100} - 1 = y^{50} - 1$ è divisibile per $y - 1 = x^2 - 1$. Quindi $x^{100} = \left(x^2 - 1\right)Q(x) + 1$ per un opportuno polinomio $Q$. Il resto è 1. Poi $x^{101} = \left(x^2 - 1\right)x\,Q(x) + x$, quindi il resto di $x^{101}$ è $x$.
:::

::: solution exr:pdiv-find-ab
La divisione tra polinomi di $x^4 + 0x^3 + ax^2 + 0x + b$ per $x^2 + x + 1$ dà i termini $x^2$, $-x$ e $a$ del quoziente, e i resti parziali $-x^3 + (a - 1)x^2 + b$, poi $ax^2 + x + b$, poi $(1 - a)x + (b - a)$. La divisione non lascia resto esattamente quando $1 - a = 0$ e $b - a = 0$. Quindi $a = 1$ e $b = 1$.
:::

::: solution exr:pdiv-combination
(a) $x^2 + 1 = (x + 1)(x - 1) + 2$. Quindi $2 = \left(x^2 + 1\right) - (x - 1)(x + 1)$, e
$$ 1 = \tfrac{1}{2}\left(x^2 + 1\right) - \tfrac{1}{2}(x - 1)(x + 1). $$
Quindi vanno bene $u(x) = \frac{1}{2}$ e $v(x) = -\frac{1}{2}(x - 1)$.

(b) In una radice comune $a$, il membro di sinistra di (a) sarebbe $u(a) \cdot 0 + v(a) \cdot 0 = 0$, non 1.
:::

::: solution exr:pdiv-proper-bound
(a) $(|x| - 1)^2 \ge 0$ dà $x^2 - 2|x| + 1 \ge 0$, quindi $x^2 + 1 \ge 2|x|$. Dividi per $2\left(x^2 + 1\right) > 0$: $\frac{|x|}{x^2 + 1} \le \frac{1}{2}$.

(b) Per $x \ne 0$, $x^2 + 1 > x^2$, quindi $\frac{|x|}{x^2 + 1} < \frac{|x|}{x^2} = \frac{1}{|x|}$. Per $|x| > 100$ questo è minore di $\frac{1}{100}$.
:::

::: solution exr:pdiv-cube-trick
Poiché $x^3 - 1 = (x - 1)\left(x^2 + x + 1\right)$ e $y^k - 1$ è divisibile per $y - 1$, ogni $x^{3k} - 1$ è divisibile per $x^2 + x + 1$. Ora scrivi
$$ x^{100} = x\left(x^{99} - 1\right) + x, \quad x^{50} = x^2\left(x^{48} - 1\right) + x^2, \quad x^{10} = x\left(x^9 - 1\right) + x. $$
Poiché 99, 48 e 9 sono multipli di 3, le parentesi sono divisibili per $x^2 + x + 1$. Quindi
$$ x^{100} + x^{50} + x^{10} + 1 = (\text{un multiplo di } x^2 + x + 1) + x + x^2 + x + 1 = (\text{un multiplo di } x^2 + x + 1) + \left(x^2 + x + 1\right) + x. $$
Il resto è $x$, poiché il suo grado 1 è minore di 2.
:::
