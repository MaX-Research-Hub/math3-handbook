---
title: Soluzioni
source: content/S17-functions-and-graphs/08-remainder-factor/solutions.md
source_hash: "e8fd9ca2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rft-remainder
1. Per $x - 2$: $16 - 12 + 5 = 9$. Per $x + 2$: anche il valore in $-2$ è $16 - 12 + 5 = 9$, poiché compaiono solo potenze pari.
2. Il valore in $-1$: $1 + 1 + 1 = 3$.
3. La radice di $3x - 2$ è $\frac{2}{3}$, e $3 \cdot \frac{4}{9} - \frac{2}{3} + 2 = \frac{4}{3} - \frac{2}{3} + 2 = \frac{8}{3}$.
4. Il valore in 2 è $4 + 2k - 3 = 1 + 2k$. Da $1 + 2k = 7$ si ricava $k = 3$.
:::

::: answer chk:rft-factor
1. Il valore in 2 è $8 - 12 + 4 = 0$, quindi $x - 2$ è un fattore. Il valore in $-1$ è $-1 - 3 + 4 = 0$, quindi anche $x + 1$ è un fattore. Infatti $x^3 - 3x^2 + 4 = (x + 1)(x - 2)^2$.
2. Il valore in 1 è $1 - 7 + 6 = 0$. La regola di Ruffini con $x - 1$ dà la riga inferiore $1, 1, -6, 0$, quindi $x^3 - 7x + 6 = (x - 1)\left(x^2 + x - 6\right) = (x - 1)(x - 2)(x + 3)$.
3. Il valore in 1 è $1 + k + k - 6 = 2k - 5$. È 0 solo per $k = \frac{5}{2}$.
4. Per il @cor:rft-distinct-roots, $(x - 3)(x + 1) = x^2 - 2x - 3$ è un fattore.
:::

::: answer chk:rft-at-most-n
1. Al massimo sei. Per esempio, $x^6 + 1$ non ha radici, poiché $x^6 + 1 \ge 1$.
2. $x^3 - 4x = x(x - 2)(x + 2)$, con radici 0, 2 e $-2$. Il grado è 3, quindi per il @thm:rft-at-most-n non ce ne sono altre.
3. Ha quattro radici, più di 3. Per il @cor:rft-zero, $p$ è il polinomio nullo.
4. No. Per il @cor:rft-horizontal la retta incontra il grafico di una cubica al massimo tre volte.
:::

::: answer chk:rft-identity
1. Confrontando i coefficienti di $x^2$: $a = 1$. In $x = 2$: $c = 4 - 2 + 1 = 3$. I coefficienti di $x$ danno $-4a + b = -1$, quindi $b = 3$.
2. Sì: sono 0 oppure di grado al massimo 4 e coincidono in cinque numeri, quindi sono uguali per il @thm:rft-identity. Quattro numeri non bastano. Per esempio, $x^4$ e $x^4 + x(x - 1)(x - 2)(x - 3)$ coincidono in 0, 1, 2, 3 ma sono diversi.
3. Serve $3 = A(x + 3) + Bx$. In $x = 0$: $A = 1$. In $x = -3$: $3 = -3B$, quindi $B = -1$.
:::

::: answer chk:rft-interpolate
1. La retta per i due punti ha pendenza $\frac{10 - 4}{3 - 1} = 3$, quindi è $y = 4 + 3(x - 1) = 3x + 1$.
2. Si parte da 3. Poi $3 + bx$ con $3 + b = 2$ dà $b = -1$. Poi $3 - x + c\,x(x - 1)$ con $3 - 2 + 2c = 3$ dà $c = 1$. Il polinomio è $3 - x + x(x - 1) = x^2 - 2x + 3$.
3. Il polinomio $2x - 1$. Ha grado 1, che non supera 3, e assume i valori giusti, quindi per l'unicità nel @thm:rft-interpolation è il polinomio interpolante.
4. I due punti hanno la stessa prima coordinata e seconde coordinate diverse. Un polinomio ha un solo valore in 2.
:::

## Esercizi

::: solution exr:rft-remainder-basic
(a) $8 - 4 + 5 = 9$. (b) $-1 + 2 + 5 = 6$. (c) $1 + 1 + 1 + 1 + 1 = 5$. (d) Per il @cor:rft-linear, il valore in $\frac{1}{2}$: $2 \cdot \frac{1}{8} - \frac{1}{2} + 4 = \frac{1}{4} - \frac{1}{2} + 4 = \frac{15}{4}$.
:::

::: solution exr:rft-factor-check
(a) $p(1) = 1 - 3 + 2 = 0$, $p(-1) = -1 + 3 + 2 = 4$, $p(2) = 8 - 6 + 2 = 4$, $p(-2) = -8 + 6 + 2 = 0$.

(b) Per il teorema di Ruffini, $x - 1$ e $x + 2$ sono fattori, mentre $x + 1$ e $x - 2$ non lo sono.

(c) Per il @cor:rft-distinct-roots, $(x - 1)(x + 2) = x^2 + x - 2$ è un fattore. La divisione tra polinomi dà $x^3 - 3x + 2 = \left(x^2 + x - 2\right)(x - 1)$, quindi $p(x) = (x - 1)^2(x + 2)$.
:::

::: solution exr:rft-root-count
(a) No. Per il @thm:rft-at-most-n ha al massimo quattro radici distinte.

(b) Per esempio, $x^3 + x = x\left(x^2 + 1\right)$ ha solo la radice 0, e $x^4 - 1 = (x - 1)(x + 1)\left(x^2 + 1\right)$ ha solo le radici 1 e $-1$.

(c) Ha tre radici, più di 2. Per il @cor:rft-zero, $p$ è il polinomio nullo.
:::

::: solution exr:rft-compare
Sviluppa: $a(x - 1)^2 + b(x - 1) + c = a\,x^2 + (b - 2a)\,x + (a - b + c)$. Per il @thm:rft-identity, $a = 3$, $b - 2a = -5$ e $a - b + c = 3$. Quindi $a = 3$, $b = 1$ e $c = 1$. Verifica in $x = 2$: il membro di sinistra è $3 + 1 + 1 = 5$, e quello destro è $12 - 10 + 3 = 5$.
:::

::: solution exr:rft-factor-cubic
Sia $p(x) = x^3 + 2x^2 - 5x - 6$. Allora $p(-1) = -1 + 2 + 5 - 6 = 0$. La regola di Ruffini con $x + 1$ dà la riga inferiore $1, 1, -6, 0$, quindi $p(x) = (x + 1)\left(x^2 + x - 6\right) = (x + 1)(x - 2)(x + 3)$.
:::

::: solution exr:rft-interpolate-line
(a) Si aggiunge un punto alla volta. Si parte da 0. Poi $bx$ con $b = 1$. Poi $x + c\,x(x - 1)$ con $2 + 2c = 4$, quindi $c = 1$. Il polinomio è $x + x(x - 1) = x^2$.

(b) Si parte da 2. Poi $2 + b(x - 1)$ con $2 + b = 5$, quindi $b = 3$. Poi $2 + 3(x - 1) + c(x - 1)(x - 2)$ con $2 + 6 + 2c = 10$, quindi $c = 1$. Il polinomio è $2 + 3(x - 1) + (x - 1)(x - 2) = x^2 + 1$.
:::

::: solution exr:rft-find-k
(a) Il resto è il valore in $-2$: $-8 + 4k + 2 + 2 = 4k - 4$. Da $4k - 4 = 4$ si ricava $k = 2$.

(b) Il valore in 1 deve essere 0: $1 + k - 1 + 2 = k + 2 = 0$, quindi $k = -2$.
:::

::: solution exr:rft-two-unknowns
Per il teorema di Ruffini, i valori in 1 e $-2$ sono 0:
$$ 1 + a + b - 6 = 0, \qquad -8 + 4a - 2b - 6 = 0. $$
Quindi $a + b = 5$ e $2a - b = 7$. Sommando le due equazioni si ottiene $3a = 12$, quindi $a = 4$ e $b = 1$. Il polinomio $x^3 + 4x^2 + x - 6$ ha il fattore $(x - 1)(x + 2) = x^2 + x - 2$, e la divisione tra polinomi dà il quoziente $x + 3$. Quindi $x^3 + 4x^2 + x - 6 = (x - 1)(x + 2)(x + 3)$.
:::

::: solution exr:rft-two-remainders
Il divisore ha grado 2, quindi $p(x) = (x - 1)(x + 2)\,q(x) + cx + d$. Per il teorema del resto, $p(1) = 2$ e $p(-2) = -1$. In 1 e $-2$ il prodotto è 0, quindi $c + d = 2$ e $-2c + d = -1$. Sottraendo le due equazioni si ottiene $3c = 3$, quindi $c = 1$ e $d = 1$. Il resto è $x + 1$.
:::

::: solution exr:rft-powers
(a) Il valore in $-1$ è $-1 + 1 = 0$, quindi $x + 1$ è un fattore. Applicando la regola di Ruffini con $x + 1$ alla riga $1, 0, 0, 0, 0, 1$ si ottiene la riga inferiore $1, -1, 1, -1, 1, 0$. Il quoziente è $x^4 - x^3 + x^2 - x + 1$.

(b) No. Il valore in $-1$ è $1 + 1 = 2$, che non è 0.

(c) Il valore di $x^n - 1$ in 1 è 0, quindi $x^n - 1 = (x - 1)\,q(x)$. Il divisore $x - 1$ è monico e tutti i coefficienti sono interi, quindi per la @prop:pdiv-integer il quoziente $q$ ha coefficienti interi. In $x = 8$: $8^n - 1 = 7\,q(8)$, e $q(8)$ è un intero.
:::

::: solution exr:rft-horizontal
(a) $x^3 - 3x = x\left(x^2 - 3\right)$ è 0 in 0, $\sqrt{3}$ e $-\sqrt{3}$. I punti sono $(0, 0)$, $(\sqrt{3}, 0)$ e $(-\sqrt{3}, 0)$.

(b) $(x + 1)^2(x - 2) = \left(x^2 + 2x + 1\right)(x - 2) = x^3 - 3x - 2$. La retta $y = 2$ incontra il grafico dove $x^3 - 3x - 2 = 0$, cioè in $x = -1$ e $x = 2$. Quindi incontra il grafico due volte.

(c) Il grado è 3, quindi per il @cor:rft-horizontal ogni retta orizzontale incontra il grafico al massimo tre volte.
:::

::: solution exr:rft-shift-form
Poni $t = x - 1$, quindi $x = t + 1$. Allora
$$ (t + 1)^3 - 2(t + 1) + 1 = t^3 + 3t^2 + 3t + 1 - 2t - 2 + 1 = t^3 + 3t^2 + t. $$
Per il @thm:rft-identity, $a = 1$, $b = 3$, $c = 1$ e $d = 0$. Il numero $d$ è il valore in 1. Poiché $d = 0$, il teorema di Ruffini dice che $x - 1$ è un fattore: $x^3 - 2x + 1 = (x - 1)\left((x - 1)^2 + 3(x - 1) + 1\right)$.
:::

::: solution exr:rft-partial
(a) Serve $2 = A(x + 1) + B(x - 1)$. Per il @thm:rft-identity questa uguaglianza vale per ogni $x$. In $x = 1$: $2 = 2A$, quindi $A = 1$. In $x = -1$: $2 = -2B$, quindi $B = -1$.

(b) Da (a), $\frac{2}{n^2 - 1} = \frac{1}{n - 1} - \frac{1}{n + 1}$. Nella somma per $n = 2, \ldots, 10$, ogni $\frac{1}{k}$ con $3 \le k \le 9$ compare una volta con $+$ e una volta con $-$. Ciò che resta è
$$ 1 + \frac{1}{2} - \frac{1}{10} - \frac{1}{11} = \frac{72}{55}. $$
:::

::: solution exr:rft-sequence
(a) Per l'@exr:rft-interpolate-line (b), il polinomio è $x^2 + 1$.

(b) Sì: $4^2 + 1 = 17$ e $5^2 + 1 = 26$.

(c) Per esempio, $x^2 + 1 + (x - 1)(x - 2)(x - 3)(x - 4)(x - 5)$. Il prodotto è 0 nelle prime cinque posizioni, quindi i cinque termini sono gli stessi. In 6 il valore è $37 + 120 = 157$, non $37$.
:::

::: solution exr:rft-sum-coefficients
(a) Per $p(x) = a_nx^n + \cdots + a_1x + a_0$ si ottiene $p(1) = a_n + \cdots + a_1 + a_0$, perché ogni potenza di 1 è 1.

(b) La somma di tutti i coefficienti è $p(1) = 1^{10} = 1$. In $-1$, ogni potenza pari mantiene il segno e ogni potenza dispari lo cambia. Quindi $p(1) + p(-1)$ è il doppio della somma $E$ dei coefficienti delle potenze pari. Qui $p(-1) = 3^{10} = 59049$, quindi $E = \frac{1 + 59049}{2} = 29525$.
:::

::: hint exr:rft-three-values
Guarda $q(x) = p(x) - x$. Ha grado 3, coefficiente direttore 1 e radici 1, 2, 3. Per il @cor:rft-distinct-roots, $q(x) = (x - 1)(x - 2)(x - 3)$. Quindi $p(4) = 3 \cdot 2 \cdot 1 + 4 = 10$.
:::

::: solution exr:rft-periodic
Da $p(x + 1) = p(x)$ si ottiene $p(1) = p(0)$, $p(2) = p(1) = p(0)$, e per induzione $p(k) = p(0)$ per ogni numero intero $k \ge 0$. Sia $q(x) = p(x) - p(0)$. Allora $q$ ha radici $0, 1, 2, \ldots$, cioè infinite radici. Se $q$ non fosse il polinomio nullo, avrebbe un grado $n$ e al massimo $n$ radici, per il @thm:rft-at-most-n. Quindi $q$ è il polinomio nullo, e $p(x) = p(0)$ per ogni $x$.
:::

::: solution exr:rft-big-remainder
Poiché $x^2 - 3x + 2 = (x - 1)(x - 2)$, si scrive $x^{100} = (x - 1)(x - 2)\,q(x) + cx + d$. In $x = 1$: $c + d = 1$. In $x = 2$: $2c + d = 2^{100}$. Quindi $c = 2^{100} - 1$ e $d = 2 - 2^{100}$. Il resto è
$$ \left(2^{100} - 1\right)x + 2 - 2^{100}. $$
:::

::: hint exr:rft-no-quadratic
Per l'@exr:rft-interpolate-line (a), l'unico polinomio di grado al massimo 2 passante per i primi tre punti è $x^2$ (unicità nel @thm:rft-interpolation). In 3 dà 9, non 10. Per tutti e quattro i punti, aggiungi un multiplo di $x(x - 1)(x - 2)$: $x^2 + c\,x(x - 1)(x - 2)$ con $9 + 6c = 10$, quindi $c = \frac{1}{6}$. Il risultato è $\frac{x^3 + 3x^2 + 2x}{6} = \frac{x(x + 1)(x + 2)}{6}$.
:::

::: solution exr:rft-girard
(a) Sia $p(x) = x^4 - 4x^3 - 7x^2 + 34x - 24$. Allora $p(1) = 1 - 4 - 7 + 34 - 24 = 0$, $p(2) = 16 - 32 - 28 + 68 - 24 = 0$, $p(-3) = 81 + 108 - 63 - 102 - 24 = 0$ e $p(4) = 256 - 256 - 112 + 136 - 24 = 0$. Per il @cor:rft-distinct-roots, $p(x) = (x - 1)(x - 2)(x + 3)(x - 4)\,s(x)$. Entrambi i membri hanno grado 4 e coefficiente direttore 1, quindi $s = 1$. Per il @thm:rft-at-most-n non ci sono altre radici.

(b) La somma è $1 + 2 - 3 + 4 = 4$. I prodotti di due radici danno $2 - 3 + 4 - 6 + 8 - 12 = -7$. I prodotti di tre radici danno $-6 + 8 - 12 - 24 = -34$. Il prodotto di tutte e quattro è $-24$. I quattro numeri sono 4, $-7$, $-34$ e $-24$. I coefficienti di $x^3$, $x^2$, $x$ e 1 sono questi numeri con i segni $-, +, -, +$ davanti.

(c) Sviluppa $(x - a)(x - b)(x - c)(x - d)$. Per formare ogni termine si sceglie, in ogni fattore, $x$ oppure una radice cambiata di segno. Nei termini con $x^3$ si sceglie una sola radice, quindi il coefficiente di $x^3$ è $-(a + b + c + d)$. Allo stesso modo il coefficiente di $x^2$ è la somma dei prodotti di due radici. Il coefficiente di $x$ è la somma dei prodotti di tre radici cambiata di segno, e il termine noto è $abcd$. È la regolarità di (b), e il @thm:vieta-formulas di S15 ne è il caso di grado 2.
:::
