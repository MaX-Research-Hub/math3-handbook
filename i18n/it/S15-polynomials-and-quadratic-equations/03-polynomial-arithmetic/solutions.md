---
title: Soluzioni
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/solutions.md
source_hash: "3c88d4e3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:poly-monomials
1. $-x^4$ è un monomio di grado 4. $\frac{x}{5} = \frac{1}{5}x$ è un monomio di grado 1. $\sqrt{3}\,x^2$ è un monomio di grado 2. $\frac{5}{x} = 5x^{-1}$ non è un monomio, e $x^2 - 1$ è una somma di due monomi.
2. $7x^2y^5$ ha grado $2 + 5 = 7$, e $-y$ ha grado 1.
3. $\left(-3x^2\right)\left(4x^5\right) = -12x^7$, $\left(2x^3\right)^3 = 8x^9$ e $\frac{15x^6}{5x^2} = 3x^4$.
4. $6x^3 - 2x^3 + x^3 = 5x^3$. La somma $6x^3 + 2x^2$ non si può scrivere in forma più breve, perché i monomi non sono simili.
:::

::: answer chk:poly-polynomials
1. $4 - x + 3x^2 - 2x^2 + x = x^2 + 4$. Il grado è 2, il coefficiente direttore è 1 e il termine noto è 4.
2. $\frac{x^2 - 4}{2} = \frac{1}{2}x^2 - 2$ è un polinomio. $\frac{2}{x^2 - 4}$ non lo è, perché la lettera è al denominatore.
3. Per ogni $k \ne 1$. Con $k = 1$ il polinomio è $3x - 2$, che è di primo grado.
4. $p(0) = 5$, $p(2) = 8 - 4 + 5 = 9$ e $p(-1) = -1 + 2 + 5 = 6$.
:::

::: answer chk:poly-adding
1. La somma è $4x^3 + x^2 - 3$. La differenza è $4x^3 - x + 2 - x^2 - x + 5 = 4x^3 - x^2 - 2x + 7$.
2. Il segno meno deve cambiare tutti e tre i termini di $2x^2 - x + 1$: $x^2 - 3x - 2x^2 + x - 1 = -x^2 - 2x - 1$.
3. Qualsiasi grado da 0 a 5, oppure $p + q = 0$. Il grado è 5 a meno che i coefficienti direttori non diano 0.
4. $q = (x + 4) - \left(3x^2 - x\right) = -3x^2 + 2x + 4$.
:::

::: answer chk:poly-multiplying
1. $-4x^3 + 12x^2 - 8x$ e $2x^2 + 6x - 5x - 15 = 2x^2 + x - 15$.
2. Le sei celle sono $x^3$, $x^2$, $-x^2$, $-x$, $2x$ e $2$. Il prodotto è $x^3 + x + 2$.
3. Il grado è $3 + 2 = 5$, il coefficiente direttore è $2 \cdot 3 = 6$ e il termine noto è $(-1) \cdot 5 = -5$.
4. Sì: $(x - 1)(x + 1) = x^2 + x - x - 1 = x^2 - 1$.
:::

::: answer chk:poly-place-value
1. $4x^3 + 0x^2 + 2x + 7 = 4x^3 + 2x + 7$.
2. $(x + 4)(x + 5) = x^2 + 9x + 20$. Con $x = 10$: $14 \cdot 15 = 100 + 90 + 20 = 210$.
3. Con $x = 1$: $(-1) \cdot 7 = -7$ e $1 - 8 = -7$. Con $x = -1$: $(-3) \cdot 3 = -9$ e $-1 - 8 = -9$. Entrambi i controlli sono superati.
4. La somma delle cifre è 21, e 21 dà resto 3. Quindi 123456 dà resto 3.
:::

## Esercizi

::: solution exr:poly-classify
(a) Un polinomio di grado 3 con coefficiente direttore 5. (b) $\frac{1}{4}x + 1$ è un polinomio di grado 1 con coefficiente direttore $\frac{1}{4}$. (c) Non è un polinomio: $\frac{4}{x} = 4x^{-1}$. (d) Non è un polinomio: in $2^x$ la lettera è nell'esponente. (e) Un polinomio di grado 2 con coefficiente direttore $\sqrt{5}$. (f) $(x + 1) - x = 1$ è un polinomio di grado 0 con coefficiente direttore 1.
:::

::: solution exr:poly-standard
(a) $x^2 - 6x + 7$: grado 2, coefficiente direttore 1, termine noto 7.

(b) $-x^4 + 5$: grado 4, coefficiente direttore $-1$, termine noto 5.

(c) $x^2 - 6x + 9$: grado 2, coefficiente direttore 1, termine noto 9.

(d) $2x^3 - 3x^3 + x = -x^3 + x$: grado 3, coefficiente direttore $-1$, termine noto 0.
:::

::: solution exr:poly-values
$p(0) = -3$, $p(1) = 2 - 1 + 4 - 3 = 2$, $p(-1) = -2 - 1 - 4 - 3 = -10$, $p(2) = 16 - 4 + 8 - 3 = 17$ e $p\!\left(\frac{1}{2}\right) = \frac{1}{4} - \frac{1}{4} + 2 - 3 = -1$. La forma annidata è $\left((2x - 1)x + 4\right)x - 3$. Con $x = 2$: $2 \cdot 2 - 1 = 3$, poi $3 \cdot 2 + 4 = 10$, poi $10 \cdot 2 - 3 = 17$.
:::

::: solution exr:poly-add-subtract
$p + q = 4x^2 + 2x - 5$. $p - q = 3x^2 - 2x + 1 - x^2 - 4x + 6 = 2x^2 - 6x + 7$. $q - p = -(p - q) = -2x^2 + 6x - 7$. $2p - 3q = 6x^2 - 4x + 2 - 3x^2 - 12x + 18 = 3x^2 - 16x + 20$.
:::

::: solution exr:poly-multiply
(a) $-6x^4 + 3x^3 - 15x^2$.

(b) $x^2 - 2x + 7x - 14 = x^2 + 5x - 14$.

(c) $8x^2 - 4x - 6x + 3 = 8x^2 - 10x + 3$.

(d) Le nove celle danno $x^4 + x^3 - x^2 - 3x^3 - 3x^2 + 3x + 2x^2 + 2x - 2 = x^4 - 2x^3 - 2x^2 + 5x - 2$.

(e) $x^5 + 3x^3 - x^3 - 3x + 2x^2 + 6 = x^5 + 2x^3 + 2x^2 - 3x + 6$.
:::

::: solution exr:poly-degree-quick
Per la @prop:poly-degree-product, e poiché il termine noto di un prodotto è il prodotto dei termini noti:

(a) grado 3, coefficiente direttore 6, termine noto $-5$.

(b) grado 10, coefficiente direttore 1, termine noto 1.

(c) $(1 - x)^3$ ha grado 3 e coefficiente direttore $(-1)^3 = -1$. Quindi il prodotto ha grado 5, coefficiente direttore $-2$ e termine noto $1 \cdot 3 = 3$.

(d) grado 4, coefficiente direttore 1, termine noto 0.
:::

::: solution exr:poly-box
(a) La base è $40 - 2x$ per $25 - 2x$ e l'altezza è $x$. Per prima cosa $(40 - 2x)(25 - 2x) = 1000 - 80x - 50x + 4x^2 = 4x^2 - 130x + 1000$. Poi $V = x\left(4x^2 - 130x + 1000\right) = 4x^3 - 130x^2 + 1000x$.

(b) Tutte le lunghezze devono essere positive: $x > 0$ e $25 - 2x > 0$. Quindi $0 < x < 12.5$.

(c) $V(2) = 1512$, $V(4) = 2176$, $V(5) = 2250$, $V(6) = 2184$ e $V(8) = 1728$. Tra questi tagli, $x = 5$ dà la scatola più grande, con $2250$ cm³.
:::

::: solution exr:poly-frame
Con la cornice, il quadro è largo $x + 6$ cm e alto $x + 2 + 3 = x + 5$ cm. L'area della cornice è
$$ (x + 6)(x + 5) - x(x + 2) = x^2 + 11x + 30 - x^2 - 2x = 9x + 30 \text{ cm}^2. $$
Il grado è 1. Entrambe le aree sono polinomi di secondo grado con coefficiente direttore 1, quindi i termini in $x^2$ si annullano (@prop:poly-degree-sum).
:::

::: solution exr:poly-error
(a) Il secondo prodotto va sottratto tutto insieme: $-(x^2 - x - 6) = -x^2 + x + 6$. Il risultato corretto è $2x^2 - 7x - 4 - x^2 + x + 6 = x^2 - 6x + 2$.

(b) $\left(3x^2\right)^2 = 9x^4$ e $2x \cdot 4x = 8x^2$. Il risultato corretto è $9x^4 + 8x^2$.

(c) La somma è $6$, quindi il suo grado è 0. I coefficienti direttori 1 e $-1$ danno somma 0.
:::

::: solution exr:poly-compare
(a) $(x + 3)(ax + b) = ax^2 + (3a + b)x + 3b$. Confrontiamo i coefficienti: $a = 2$, $3b = -3$ e $3a + b = 5$. Quindi $a = 2$ e $b = -1$, e la terza equazione è verificata: $6 - 1 = 5$. Il numero $c$ non compare.

(b) $(x - 1)\left(x^2 + ax + b\right) = x^3 + (a - 1)x^2 + (b - a)x - b$. Confrontiamo i coefficienti con $x^3 + c$: $a - 1 = 0$, $b - a = 0$ e $-b = c$. Quindi $a = 1$, $b = 1$ e $c = -1$.
:::

::: solution exr:poly-three
(a) $(x + 1)(x + 2) = x^2 + 3x + 2$, e $\left(x^2 + 3x + 2\right)(x + 3) = x^3 + 6x^2 + 11x + 6$.

(b) Un prodotto di quattro fattori dà $x^2$ quando prendiamo $x$ da due fattori e il numero dagli altri due. I numeri degli altri due fattori si moltiplicano. Quindi il coefficiente è la somma dei prodotti di due tra i numeri 1, 2, 3, 4: $1 \cdot 2 + 1 \cdot 3 + 1 \cdot 4 + 2 \cdot 3 + 2 \cdot 4 + 3 \cdot 4 = 35$.
:::

::: solution exr:poly-mental
$(2x + 7)(3x + 8) = 6x^2 + 37x + 56$. Con il riporto a $x = 10$: $6x^2 + 42x + 6$, poi $10x^2 + 2x + 6$. Quindi $27 \cdot 38 = 1026$. Prova del nove: 27 dà resto 0, quindi il prodotto deve dare resto 0, e $1 + 0 + 2 + 6 = 9$ dà resto 0.

$\left(x^2 + 3\right)\left(x^2 + 7\right) = x^4 + 10x^2 + 21$. Con il riporto: $x^4 + 10x^2 + 2x + 1$, poi $x^4 + x^3 + 0x^2 + 2x + 1$. Quindi $103 \cdot 107 = 11021$. Prova del nove: $4 \cdot 8 = 32$ dà resto 5, e $1 + 1 + 0 + 2 + 1 = 5$.
:::

::: solution exr:poly-check
(a) Le prove con $x = 1$ ($4 \cdot 7 = 28$) e $x = -1$ ($2 \cdot 13 = 26$) sono superate. Lo sviluppo è corretto: la griglia dà $x^3 - 3x^2 + 9x + 3x^2 - 9x + 27 = x^3 + 27$.

(b) Con $x = 1$: $1$ e $3$. Quindi è sbagliato. Il prodotto corretto è $4x^2 - 4x + 1$.

(c) Le prove con $x = 1$ (entrambi i membri valgono 0) e $x = 2$ ($1 \cdot 4 \cdot (-1) = -4$ e $8 - 8 - 10 + 6 = -4$) sono superate. Lo sviluppo è corretto: $(x^2 + x - 2)(x - 3) = x^3 - 2x^2 - 5x + 6$.
:::

::: solution exr:poly-degree-question
$p + q$ e $p - q$ hanno grado 4, per la @prop:poly-degree-sum, poiché $4 \ne 2$. $pq$ ha grado $4 + 2 = 6$ e $p^2 = pp$ ha grado $4 + 4 = 8$, per la @prop:poly-degree-product. Non ci sono altri casi.
:::

::: hint exr:poly-equal-quadratic
Guarda $d = p - q$. Il suo valore è 0 per ogni numero. Se $d \ne 0$, il suo grado è 0, 1 o 2 (@prop:poly-degree-sum). Dimostra che in ogni caso $d$ vale 0 per al massimo due numeri. Quindi $d = 0$, e tutti i suoi coefficienti sono 0.
:::

::: hint exr:poly-four-consecutive
(a) I risultati sono 25, 121 e 361. (b) Sviluppa entrambi i membri. A sinistra, moltiplica prima $n(n + 3) = n^2 + 3n$ e $(n + 1)(n + 2) = n^2 + 3n + 2$. Entrambi i membri valgono $n^4 + 6n^3 + 11n^2 + 6n + 1$.
:::

::: hint exr:poly-eleven
(a) $10 = 11 - 1$. Guarda $10^k - (-1)^k$, e scrivi $10^{k+1} - (-1)^{k+1} = 10\left(10^k - (-1)^k\right) + 11 \cdot (-1)^k$. (b) $N = p(10)$ e la somma alternata è $p(-1)$, quindi $N - p(-1)$ è una somma di termini $a_k\left(10^k - (-1)^k\right)$. (c) $2 - 8 + 0 - 8 + 1 - 9 = -22$ è divisibile per 11, quindi 918082 è divisibile per 11. Infatti $918082 = 11 \cdot 83462$.
:::

::: hint exr:poly-coefficient
Un prodotto dà $x^2$ quando gli esponenti dei termini scelti hanno somma 2. Per il quadrato: $x^2 \cdot 1$, $1 \cdot x^2$ e $x \cdot x$, quindi il coefficiente è 3. Per il cubo: un fattore dà $x^2$ e gli altri due danno 1 (3 modi), oppure due fattori danno $x$ e il terzo dà 1 (3 modi). Il coefficiente è 6.
:::

::: hint exr:poly-zero-product
Da $pq = pr$ si ottiene $pq - pr = 0$, quindi $p(q - r) = 0$. Poiché $p \ne 0$, il @cor:poly-product-nonzero dà $q - r = 0$.
:::

::: hint exr:poly-even-coefficients
(a) La somma dei coefficienti è $p(1) = 2^4 = 16$. (b) Scrivi $E$ per la somma dei coefficienti delle potenze pari e $O$ per quelle dispari. Allora $p(1) = E + O$ e $p(-1) = E - O$. Qui $p(-1) = 6^4 = 1296$, quindi $E = \frac{16 + 1296}{2} = 656$.
:::
