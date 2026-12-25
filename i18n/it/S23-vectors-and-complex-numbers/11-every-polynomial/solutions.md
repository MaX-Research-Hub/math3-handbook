---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/solutions.md
source_hash: "53143097"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fta-polynomials
1. Il grado è $2 + 1 = 3$ e il coefficiente direttore è $1 \cdot 2 = 2$.
2. $(1 + i)^2 - 2(1 + i) + 2 = 2i - 2 - 2i + 2 = 0$, quindi sì. Poiché $z^2 - 2z + 2 = (z - 1)^2 + 1 = (z - 1 - i)(z - 1 + i)$, si ha $q(z) = z - 1 + i$.
3. $z^3 + 4z = z(z^2 + 4) = z(z - 2i)(z + 2i)$.
:::

::: answer chk:fta-fundamental
1. $2 + i$, per il @thm:fta-conjugate-roots.
2. Le radici di $z^2 + 2z + 5$ sono $-1 \pm 2i$, quindi $z^2 + 2z + 5 = (z + 1 - 2i)(z + 1 + 2i)$. Inoltre $x^3 - 8 = (x - 2)(x^2 + 2x + 4)$ e $x^2 + 2x + 4$ ha $b^2 - 4d = -12 < 0$.
3. No. La terza radice, contata con la molteplicità, non può essere una radice non reale, perché il suo coniugato sarebbe una quarta radice. Quindi è reale. Allora o c'è una terza radice reale, oppure una delle due radici reali ha molteplicità $2$.
:::

::: answer chk:fta-winding
1. $M = |1| + |-3| = 4$ e $|a_2| = 1$. Qualsiasi $R > 4$ va bene, per esempio $R = 5$.
2. $L = |a_1| + |a_2| = 0 + 1 = 1$, e $r L = 1 < 3 = |a_0|$. Per il @lem:fta-small il numero di avvolgimento è $0$.
3. Tre, se nessuna radice sta sulle due circonferenze: $4$ radici sono dentro $|z| = 2$, e una di queste è dentro $|z| = 1$.
:::

::: answer chk:fta-vieta
1. La somma è $-\frac{-2}{1} = 2$ e il prodotto è $(-1)^4\,\frac{5}{1} = 5$.
2. $(z - 1)(z + 1)(z - 2i) = (z^2 - 1)(z - 2i) = z^3 - 2iz^2 - z + 2i$.
3. $b = -(3 + i + 1 - 2i) = -4 + i$ e $c = (3 + i)(1 - 2i) = 3 - 6i + i + 2 = 5 - 5i$.
:::

## Esercizi

::: solution exr:fta-degree
(a) Grado $4$, coefficiente direttore $3$, termine noto $2$. (b) $(z - i)^3 = z^3 - 3iz^2 - 3z + i$: grado $3$, coefficiente direttore $1$, termine noto $i$. (c) I termini di grado $2$ si cancellano, quindi il polinomio è $5z - 1$: grado $1$, coefficiente direttore $5$, termine noto $-1$. (d) $(2z + i)(iz - 1) = 2iz^2 - 3z - i$: grado $2$, coefficiente direttore $2i$, termine noto $-i$.
:::

::: solution exr:fta-is-root
(a) $i^3 - i^2 + i - 1 = -i + 1 + i - 1 = 0$: sì. (b) $(1 + i)^2 = 2i$, e $2i - 2 - 2i + 2 = 0$: sì. (c) $(-1 + i)^2 = -2i$, e $-2i - 2 + 2i - 2 = -4$: no. (d) $(2i)^4 = 16$: sì.
:::

::: solution exr:fta-factor
(a) $(z - 3i)(z + 3i)$. (b) Il discriminante è $-4$, con radici quadrate $\pm 2i$. Quindi le radici sono $\frac{4 \pm 2i}{2} = 2 \pm i$ e i fattori sono $(z - 2 - i)(z - 2 + i)$. (c) $z^4 - 16 = (z^2 - 4)(z^2 + 4) = (z - 2)(z + 2)(z - 2i)(z + 2i)$. (d) $z^3 + z^2 + z + 1 = (z + 1)(z^2 + 1) = (z + 1)(z - i)(z + i)$.
:::

::: solution exr:fta-conjugate-given
I coefficienti sono reali, quindi $1 - 2i$ è una radice per il @thm:fta-conjugate-roots. La somma delle radici è $-\frac{-3}{1} = 3$, quindi la terza radice è $3 - (1 + 2i) - (1 - 2i) = 1$. Verifica: $1 - 3 + 7 - 5 = 0$.
:::

::: solution exr:fta-sum-product
(a) Somma $3 + i$, prodotto $4$. (b) Somma $-\frac{-4}{2} = 2$, prodotto $(-1)^3\,\frac{6}{2} = -3$. (c) Somma $0$, prodotto $(-1)^5 \cdot (-1) = 1$.
:::

::: solution exr:fta-build-roots
(a) $(z - 2)(z - i)(z + i) = (z - 2)(z^2 + 1) = z^3 - 2z^2 + z - 2$.

(b) $(z - i)(z - 2 - i) = z^2 - (2 + 2i)\,z + i(2 + i) = z^2 - (2 + 2i)\,z + (-1 + 2i)$.

(c) Con coefficienti reali, anche $-3i$ deve essere una radice. Quindi il polinomio è $(z - 1)(z^2 + 9) = z^3 - z^2 + 9z - 9$.
:::

::: solution exr:fta-multiplicity
$1 - 3 + 2 = 0$. Scrivi $z^3 - 3z + 2 = (z^3 - 1) - 3(z - 1) = (z - 1)(z^2 + z + 1 - 3) = (z - 1)(z^2 + z - 2)$, e $z^2 + z - 2 = (z - 1)(z + 2)$. Quindi $z^3 - 3z + 2 = (z - 1)^2(z + 2)$. La radice $1$ ha molteplicità $2$ e $-2$ ha molteplicità $1$. La somma $1 + 1 - 2 = 0$ è coerente con $-\frac{a_2}{a_3} = 0$.
:::

::: solution exr:fta-real-sixth
Le radici seste dell'unità sono $\pm 1$, $\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$ e $-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$. Per l'@eq:fta-real-quadratic la prima coppia non reale dà $x^2 - x + 1$ e la seconda dà $x^2 + x + 1$. Quindi
$$ x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1). $$
:::

::: solution exr:fta-odd
(a) $x^4 + 1$, oppure $(x^2 + 1)^2$.

(b) Per il @cor:fta-real-factors, $5$ è il numero di fattori $x - r$ più il doppio del numero di fattori di secondo grado. Quindi il numero di fattori $x - r$ è dispari: $1$, $3$ oppure $5$. Ciascun fattore $x - r$ dà una radice reale, contata con la molteplicità, e i fattori di secondo grado non ne danno nessuna.
:::

::: solution exr:fta-symmetric
Per il @thm:fta-vieta, $z_1 + z_2 + z_3 = 2$, $z_1 z_2 + z_1 z_3 + z_2 z_3 = 3$ e $z_1 z_2 z_3 = 4$. Come nell'@ex:fta-sum-squares, $z_1^2 + z_2^2 + z_3^2 = 2^2 - 2 \cdot 3 = -2$. Il quadrato di un numero reale non è negativo, quindi se tutte e tre le radici fossero reali, la somma sarebbe almeno $0$.
:::

::: solution exr:fta-two-circles
Per $r = 1$: $L = |a_1| + |a_2| = 1$ e $1 \cdot 1 < 2 = |a_0|$, quindi il numero di avvolgimento è $0$. Per $R = 3$: $M = |a_0| + |a_1| = 2$, e $3 > 1$, $3 > 2$, quindi il numero di avvolgimento è $2$. Le radici $\pm\sqrt{2}\,i$ hanno modulo $\sqrt{2}$, compreso tra $1$ e $3$: nessuna radice è dentro la circonferenza piccola, e tutte e due sono dentro quella grande.
:::

::: solution exr:fta-unity-vieta
La somma è $e_2$ per le radici di $z^5 - 1$. Per il @thm:fta-vieta vale $(-1)^2\,\frac{a_3}{a_5} = 0$.
:::

::: hint exr:fta-diagonals
Scrivi $z^{n - 1} + z^{n - 2} + \dots + z + 1$ come prodotto di fattori di grado $1$ e poni $z = 1$.
:::

::: solution exr:fta-diagonals
Sia $q(z) = z^{n - 1} + \dots + z + 1$. Allora $z^n - 1 = (z - 1)\,q(z)$. Per $k = 1, \dots, n - 1$ si ha $(\omega^k - 1)\,q(\omega^k) = 0$ e $\omega^k \ne 1$, quindi $q(\omega^k) = 0$. Quindi $q$ ha le $n - 1$ radici distinte $\omega, \dots, \omega^{n - 1}$. Ha grado $n - 1$ e coefficiente direttore $1$, quindi per il @cor:fta-linear-factors
$$ q(z) = (z - \omega)(z - \omega^2) \cdots (z - \omega^{n - 1}). $$
Poni $z = 1$: $n = (1 - \omega)(1 - \omega^2) \cdots (1 - \omega^{n - 1})$. Prendi il modulo di entrambi i membri.
:::

::: hint exr:fta-equal
Guarda le radici di $p - q$.
:::

::: solution exr:fta-equal
Sia $d = p - q$. I suoi coefficienti sono le differenze dei coefficienti di $p$ e $q$, e $d(c) = 0$ per $n + 1$ numeri $c$ distinti. Supponiamo che $d$ non sia il polinomio nullo. Se $d$ è costante, non è $0$ e non ha radici. Altrimenti $d$ ha grado compreso tra $1$ e $n$ e per il @cor:fta-at-most-n ha al massimo $n$ radici. In entrambi i casi si contraddice l'esistenza di $n + 1$ radici. Quindi $d$ è il polinomio nullo e $p$ e $q$ hanno gli stessi coefficienti.
:::

::: hint exr:fta-root-bound
Supponi che $|c|$ sia maggiore del valore indicato e usa la prima parte della dimostrazione del @lem:fta-large con $R = |c|$.
:::

::: solution exr:fta-root-bound
Sia $R = |c|$ e supponi che $R > 1$ e $R > \frac{M}{|a_n|}$. La dimostrazione del @lem:fta-large dà $|p(c) - a_n c^n| < |a_n c^n|$. Se $p(c) = 0$, ciò significa $|a_n c^n| < |a_n c^n|$, il che è falso. Quindi nessuna radice ha modulo maggiore del valore indicato. Per $z^3 - z + 1$ si ha $M = 1 + 1 = 2$ e il valore è $2$. Le radici hanno moduli $1.32$ e $0.87$.
:::

::: hint exr:fta-cubes
Ogni radice soddisfa $z_j^3 = z_j - 1$. Per la seconda somma, scrivila con denominatore comune.
:::

::: solution exr:fta-cubes
Per il @thm:fta-vieta, $e_1 = 0$, $e_2 = -1$ e $e_3 = (-1)^3 \cdot 1 = -1$. Sommando $z_j^3 = z_j - 1$ per $j = 1, 2, 3$: la somma dei cubi è $e_1 - 3 = -3$. Inoltre,
$$ \frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3} = \frac{z_2 z_3 + z_1 z_3 + z_1 z_2}{z_1 z_2 z_3} = \frac{e_2}{e_3} = 1. $$
Nessuna radice è $0$, perché $e_3 \ne 0$.
:::

::: hint exr:fta-real-roots-pair
Usa due volte la parte finale della dimostrazione del @cor:fta-real-factors: se un polinomio reale è un polinomio reale di secondo grado moltiplicato per $t$, allora $t$ ha coefficienti reali.
:::

::: solution exr:fta-real-roots-pair
Sia $s(z) = (z - c)(z - \overline{c}) = z^2 - 2\operatorname{Re} c\; z + |c|^2$, un polinomio reale di secondo grado. Scrivi $p(z) = (z - c)^2\,q(z)$. Per il @thm:fta-conjugate-roots, $p(\overline{c}) = 0$. Poiché $\overline{c} \ne c$, il fattore $(\overline{c} - c)^2$ non è $0$, quindi $q(\overline{c}) = 0$ e $q(z) = (z - \overline{c})\,q_1(z)$. Quindi $p = s\,t$ con $t(z) = (z - c)\,q_1(z)$. Come nella dimostrazione del @cor:fta-real-factors, $t$ ha coefficienti reali. Ora $t(c) = 0$, quindi $t(\overline{c}) = 0$ per il @thm:fta-conjugate-roots, e nello stesso modo $t = s\,t_1$ con $t_1$ reale. Quindi $p = s^2\,t_1$ e il grado di $p$ è almeno $4$.
:::

::: hint exr:fta-min-modulus
Poni $z = c + h$ e sviluppa: $p(c + h) = p(c) + b_k h^k + b_{k + 1}h^{k + 1} + \dots + b_n h^n$, dove $b_k$ è il primo coefficiente dopo $p(c)$ che non è $0$. Per il Capitolo 10 esiste un numero $u$ con $u^k = -\frac{p(c)}{b_k}$. Prova con $h = t\,u$ per un numero reale $t > 0$ piccolo.
:::

::: solution exr:fta-min-modulus
Il polinomio $p(c + h)$ nella variabile $h$ ha grado $n$ e coefficiente direttore $a_n \ne 0$, quindi qualche $b_k$ con $k \ge 1$ non è $0$. Scegli $u$ come nel suggerimento. Per $0 < t \le 1$,
$$ p(c + tu) = p(c) - p(c)\,t^k + t^{k + 1}\left(b_{k + 1}u^{k + 1} + b_{k + 2}u^{k + 2}\,t + \dots\right). $$
Sia $C = |b_{k + 1}|\,|u|^{k + 1} + \dots + |b_n|\,|u|^n$. Per la disuguaglianza triangolare,
$$ |p(c + tu)| \le |p(c)|\,(1 - t^k) + C\,t^{k + 1} = |p(c)| - t^k\left(|p(c)| - C\,t\right). $$
Se inoltre $C\,t < |p(c)|$, il secondo membro è minore di $|p(c)|$. Quindi $z = c + tu$ va bene per $t$ piccolo. Per un teorema di N3, *Analisi reale*, $|p|$ ha un valore minimo sul piano. Per questo esercizio quel valore è $0$, e si ritrova il @thm:fta-fundamental.
:::

::: hint exr:fta-real-enough
Il coefficiente di $z^m$ in $p\,\overline{p}$ è $\sum_{j + k = m} a_j\,\overline{a_k}$. Per la seconda parte, usa la dimostrazione del @thm:fta-conjugate-roots: $\overline{p}(c) = \overline{p(\overline{c})}$.
:::

::: solution exr:fta-real-enough
Il coniugato di $\sum_{j + k = m} a_j\,\overline{a_k}$ è $\sum_{j + k = m} \overline{a_j}\,a_k$. È la stessa somma con gli indici $j$ e $k$ scambiati. Quindi ogni coefficiente di $p\,\overline{p}$ è uguale al proprio coniugato, ed è reale.

Sia $p$ di grado $n \ge 1$ a coefficienti complessi. Allora $p\,\overline{p}$ ha coefficienti reali e grado $2n \ge 1$, quindi ha una radice complessa $c$ per l'ipotesi. Allora $p(c)\,\overline{p}(c) = 0$. Se $p(c) = 0$, abbiamo finito. Altrimenti $\overline{p}(c) = 0$. Passiamo ai coniugati come nella dimostrazione del @thm:fta-conjugate-roots: $\overline{p}(c) = \overline{p(\overline{c})}$. Quindi $p(\overline{c}) = 0$ e $\overline{c}$ è una radice di $p$.
:::
