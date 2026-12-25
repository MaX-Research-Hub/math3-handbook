---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/solutions.md
source_hash: "c6bae97a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cx-cubic
1. $p = 9$ e $q = 28$, quindi $\frac{q^2}{4} - \frac{p^3}{27} = 196 - 27 = 169$ e la sua radice quadrata è 13. I valori di $t$ sono $14 + 13 = 27$ e $14 - 13 = 1$, con le radici cubiche 3 e 1, quindi $x = 3 + 1 = 4$. Verifica: $64 = 36 + 28$.
2. Per $x^3 = 6x + 2$ il numero è $1 - 8 = -7$, che è negativo. Per $x^3 = 3x + 5$ è $\frac{25}{4} - 1 = \frac{21}{4}$, che è positivo. Solo la prima equazione richiede la radice quadrata di un numero negativo.
3. $1 + 2\sqrt{-1} + \left(\sqrt{-1}\right)^2 = 2\sqrt{-1}$.
:::

::: answer chk:cx-numbers
1. $-2$ e $5$; $7$ e $0$; $0$ e $-1$; $\frac{1}{2}$ e $-\frac{3}{2}$.
2. $0 + 4i$ e $-\frac{1}{3}i$ sono puramente immaginari, $\pi$ è reale, e $2 - i$ non è né l'uno né l'altro.
3. $2x = 6$ e $x + y = 1$, quindi $x = 3$ e $y = -2$.
:::

::: answer chk:cx-arithmetic
1. $2 + 3i$, $4 - 7i$, e $-3 + 15i + 2i - 10i^2 = 7 + 17i$.
2. $i^7 = i^4 i^3 = -i$, $i^{100} = (i^4)^{25} = 1$, e $i^{2027} = -i$ perché $2027 = 4 \cdot 506 + 3$.
3. $(1 - i)^2 = 1 - 2i + i^2 = -2i$ e $(1 - i)^4 = (-2i)^2 = -4$.
:::

::: answer chk:cx-conjugate
1. $4 + 7i$, $3i$ e $6$.
2. $25 + 4 = 29$.
3. $\frac{(2 + 3i)(1 - i)}{2} = \frac{2 - 2i + 3i - 3i^2}{2} = \frac{5}{2} + \frac{1}{2}i$. Verifica: $\left(\frac{5}{2} + \frac{1}{2}i\right)(1 + i) = \frac{5}{2} + \frac{5}{2}i + \frac{1}{2}i - \frac{1}{2} = 2 + 3i$. E $\frac{1}{3 - 4i} = \frac{3 + 4i}{25}$.
:::

::: answer chk:cx-quadratics
1. $z = \pm 5i$, e $z = \pm i\sqrt{8} = \pm 2\sqrt{2}\,i$.
2. $D = 16 - 52 = -36$, quindi $z = \frac{-4 \pm 6i}{2} = -2 \pm 3i$.
3. L'altra soluzione è $2 + 5i$. La somma è 4 e il prodotto è $4 + 25 = 29$, quindi $z^2 - 4z + 29 = 0$.
4. No. $\sqrt{-2} \cdot \sqrt{-8} = i\sqrt{2} \cdot i\sqrt{8} = i^2 \sqrt{16} = -4$.
:::

## Esercizi

::: solution exr:cx-parts
(a) $6$ e $-1$, né l'uno né l'altro. (b) $-4$ e $0$, reale. (c) $0$ e $7$, puramente immaginario. (d) $\frac{2}{3}$ e $\frac{1}{3}$, né l'uno né l'altro. (e) $i^2 = -1$, quindi $-1$ e $0$, reale. (f) $0$ e $0$, reale. Non è puramente immaginario, perché la sua parte immaginaria è 0.
:::

::: solution exr:cx-compute
(a) $6 - 2i$. (b) $2 + 4i$. (c) $8 - 12i + 2i - 3i^2 = 11 - 10i$. (d) $1 + 4i + 4i^2 = -3 + 4i$. (e) $4 - i^2 = 5$. (f) $i - i^2 = 1 + i$. (g) $(1 + i)^2 (1 + i) = 2i(1 + i) = -2 + 2i$.
:::

::: solution exr:cx-powers
(a) $i^9 = i^8 \cdot i = i$. (b) $i^{15} = i^{12} \cdot i^3 = -i$. (c) $42 = 4 \cdot 10 + 2$, quindi $i^{42} = -1$. (d) $(-i)^5 = -i^5 = -i$. (e) Due giri completi del ciclo, ciascuno con somma $i - 1 - i + 1 = 0$, quindi la somma è 0. (f) $i^3 = -i$, e $\frac{1}{-i} = i$ perché $(-i) \cdot i = 1$.
:::

::: solution exr:cx-conjugates
$\overline{z} = 2 + 5i$, $\overline{w} = -1 - 3i$, $z\overline{z} = 4 + 25 = 29$, $z + \overline{z} = 4$ e $z - \overline{z} = -10i$. Inoltre, $zw = -2 + 6i + 5i - 15i^2 = 13 + 11i$, quindi $\overline{zw} = 13 - 11i$. Anche $\overline{z}\,\overline{w} = (2 + 5i)(-1 - 3i) = -2 - 6i - 5i - 15i^2 = 13 - 11i$. I due risultati sono uguali, come dice la @prop:cx-conj-rules (c).
:::

::: solution exr:cx-solve-simple
(a) $\pm 4i$. (b) $\pm i\sqrt{7}$. (c) $\pm 3i$. (d) $D = 4 - 8 = -4$, quindi $z = \frac{-2 \pm 2i}{2} = -1 \pm i$.
:::

::: solution exr:cx-root-pitfall
(a) $\sqrt{-3} \cdot \sqrt{-12} = i\sqrt{3} \cdot i\sqrt{12} = i^2 \sqrt{36} = -6$, ma $\sqrt{(-3)(-12)} = \sqrt{36} = 6$.

(b) $\sqrt{-3} \cdot \sqrt{12} = i\sqrt{36} = 6i$, e $\sqrt{-36} = 6i$. I due valori coincidono.

(c) La regola non vale nel punto (a), perché entrambi i numeri sotto le radici sono negativi, e i due fattori $i$ danno $i^2 = -1$.
:::

::: solution exr:cx-divide
(a) $\frac{(1 + 3i)(1 + i)}{2} = \frac{1 + i + 3i + 3i^2}{2} = \frac{-2 + 4i}{2} = -1 + 2i$. Verifica: $(-1 + 2i)(1 - i) = -1 + i + 2i - 2i^2 = 1 + 3i$.

(b) $\frac{(4 - 2i)(-i)}{i \cdot (-i)} = -4i + 2i^2 = -2 - 4i$.

(c) $\frac{5(2 + i)}{5} = 2 + i$.

(d) $\frac{(2 + i)(3 - 4i)}{25} = \frac{6 - 8i + 3i - 4i^2}{25} = \frac{10 - 5i}{25} = \frac{2}{5} - \frac{1}{5}i$.
:::

::: solution exr:cx-equal-solve
(a) $2x - y = 1$ e $x + y = 5$. Sommando: $3x = 6$, quindi $x = 2$ e $y = 3$.

(b) $x + yi = \frac{7 + 4i}{1 + 2i} = \frac{(7 + 4i)(1 - 2i)}{5} = \frac{7 - 14i + 4i - 8i^2}{5} = \frac{15 - 10i}{5} = 3 - 2i$, quindi $x = 3$ e $y = -2$.
:::

::: solution exr:cx-real-condition
$(1 + ti)(2 + i) = 2 + i + 2ti + ti^2 = (2 - t) + (1 + 2t)i$. È reale quando $1 + 2t = 0$, cioè $t = -\frac{1}{2}$, e allora vale $\frac{5}{2}$. È puramente immaginario quando $2 - t = 0$ e $1 + 2t \ne 0$, cioè $t = 2$, e allora vale $5i$.
:::

::: solution exr:cx-quadratics
(a) $D = 36 - 52 = -16$, quindi $z = \frac{6 \pm 4i}{2} = 3 \pm 2i$.

(b) $D = 4 - 12 = -8$, quindi $z = \frac{2 \pm i\sqrt{8}}{6} = \frac{1 \pm i\sqrt{2}}{3}$.

(c) $D = 1 - 4 = -3$, quindi $z = \frac{-1 \pm i\sqrt{3}}{2}$. La somma è $-1 = -\frac{b}{a}$, e il prodotto è $\frac{1}{4} + \frac{3}{4} = 1 = \frac{c}{a}$.
:::

::: solution exr:cx-from-roots
(a) L'altra soluzione è $-1 - 4i$. La somma è $-2$ e il prodotto è $1 + 16 = 17$, quindi $z^2 + 2z + 17 = 0$.

(b) La somma è 0 e il prodotto è $-4i^2 = 4$, quindi $z^2 + 4 = 0$.

(c) No. Con coefficienti reali, o entrambe le soluzioni sono reali, oppure il discriminante è negativo e le soluzioni sono coniugate. Il numero $i$ non è reale, quindi l'altra soluzione deve essere $\overline{i} = -i$, non $1 + i$.
:::

::: solution exr:cx-sqrt
Per $-5 + 12i$: $x^2 - y^2 = -5$ e $xy = 6$. Con $y = \frac{6}{x}$ si ottiene $x^4 + 5x^2 - 36 = 0$, quindi $(x^2 + 9)(x^2 - 4) = 0$ e $x^2 = 4$. Le radici sono $2 + 3i$ e $-2 - 3i$. Verifica: $(2 + 3i)^2 = 4 + 12i - 9 = -5 + 12i$.

Per $2i$: $x^2 - y^2 = 0$ e $xy = 1$. Quindi $y = x$ oppure $y = -x$, e $xy = 1 > 0$ esclude $y = -x$. Allora $x^2 = 1$, e le radici sono $1 + i$ e $-1 - i$. Verifica: $(1 + i)^2 = 2i$.
:::

::: solution exr:cx-false-proof
Il terzo passo, $\sqrt{-1} \cdot \sqrt{-1} = \sqrt{(-1)(-1)}$, è sbagliato. Usa la regola $\sqrt{a}\sqrt{b} = \sqrt{ab}$ con $a$ e $b$ entrambi negativi, e in quel caso la regola non vale (@pit:cx-root-product). Il valore corretto è $\sqrt{-1} \cdot \sqrt{-1} = i \cdot i = -1$.
:::

::: solution exr:cx-cardano-use
$p = 6$ e $q = 6$, quindi $\frac{q^2}{4} - \frac{p^3}{27} = 9 - 8 = 1$. I valori di $t$ sono $3 + 1 = 4$ e $3 - 1 = 2$, quindi $x = \sqrt[3]{4} + \sqrt[3]{2}$. Verifica: $uv = \sqrt[3]{8} = 2$, quindi $3uv = 6$, e $u^3 + v^3 = 4 + 2 = 6$. Sviluppando $(u + v)^3$ nella Sezione 1, $x^3 = 3uv \cdot x + (u^3 + v^3) = 6x + 6$.
:::

::: solution exr:cx-bombelli-other
$x^3 - 15x - 4 = (x - 4)(x^2 + 4x + 1)$. L'equazione $x^2 + 4x + 1 = 0$ ha $D = 16 - 4 = 12$, quindi $x = \frac{-4 \pm \sqrt{12}}{2} = -2 \pm \sqrt{3}$. Questi sono gli altri due punti in cui il grafico della @fig:cx-opening interseca l'asse $x$, vicino a $-3.73$ e $-0.27$.
:::

::: hint exr:cx-associative
Calcola prima $zw$ e moltiplica per $u$, poi calcola prima $wu$. Ogni parte del risultato è una somma di quattro prodotti di tre lettere.
:::

::: solution exr:cx-associative
$zw = (ac - bd) + (ad + bc)i$, quindi
$$ (zw)u = (ace - bde - adf - bcf) + (acf - bdf + ade + bce)i. $$
$wu = (ce - df) + (cf + de)i$, quindi
$$ z(wu) = (ace - adf - bcf - bde) + (acf + ade + bce - bdf)i. $$
Le parti reali hanno gli stessi quattro termini, e allo stesso modo le parti immaginarie.
:::

::: hint exr:cx-sqrt-general
Per il punto (a), le due equazioni reali sono $x^2 - y^2 = a$ e $2xy = b$. Calcola $(x^2 + y^2)^2 = (x^2 - y^2)^2 + (2xy)^2$.
:::

::: solution exr:cx-sqrt-general
(a) $(x^2 + y^2)^2 = (x^2 - y^2)^2 + 4x^2 y^2 = a^2 + b^2$. Poiché $x^2 + y^2 \ge 0$, si ottiene $x^2 + y^2 = \sqrt{a^2 + b^2}$.

(b) Sommiamo e sottraiamo $x^2 - y^2 = a$:
$$ x^2 = \frac{\sqrt{a^2 + b^2} + a}{2}, \qquad y^2 = \frac{\sqrt{a^2 + b^2} - a}{2}. $$
Poiché $b \ne 0$, $\sqrt{a^2 + b^2} > |a|$, quindi entrambi sono positivi. Ci sono due scelte per $x$, e per ciascuna scelta $y = \frac{b}{2x}$ è determinato. Questo dà esattamente due radici quadrate, $x + yi$ e $-x - yi$, che sono opposte. Ciascuna è una radice quadrata: la sua $x$ e la sua $y$ soddisfano $2xy = b$, e $x^2 - y^2 = a$ per le due formule.

(c) Per $3 + 4i$: $\sqrt{9 + 16} = 5$, quindi $x^2 = 4$ e $y^2 = 1$. Con $x = 2$ si ottiene $y = \frac{4}{4} = 1$. Le radici sono $\pm(2 + i)$, come nell'@ex:cx-sqrt-3-4i.
:::

::: hint exr:cx-complex-coefficients
Completa il quadrato: $\left(z - \frac{3}{2}\right)^2 = \frac{-3 + 4i}{4}$. Trova le radici quadrate di $-3 + 4i$ come nell'@ex:cx-sqrt-3-4i.
:::

::: solution exr:cx-complex-coefficients
$z^2 - 3z + (3 - i) = \left(z - \frac{3}{2}\right)^2 - \frac{9}{4} + 3 - i$, quindi l'equazione è $\left(z - \frac{3}{2}\right)^2 = \frac{-3 + 4i}{4}$. Per $(x + yi)^2 = -3 + 4i$ servono $x^2 - y^2 = -3$ e $xy = 2$, quindi $x^4 + 3x^2 - 4 = 0$, $(x^2 + 4)(x^2 - 1) = 0$, e le radici sono $\pm(1 + 2i)$. Quindi $z - \frac{3}{2} = \pm\frac{1 + 2i}{2}$, e $z = 2 + i$ oppure $z = 1 - i$. Verifica con le formule di Viète: la somma è 3, e $(2 + i)(1 - i) = 2 - 2i + i - i^2 = 3 - i$. Le soluzioni non sono coniugate. Il @thm:cx-quadratic non si applica, perché il coefficiente $3 - i$ non è reale.
:::

::: hint exr:cx-depress
Per il punto (c), sviluppa solo i termini con $y^2$. Vengono da $\left(y - \frac{b}{3}\right)^3$ e da $b\left(y - \frac{b}{3}\right)^2$.
:::

::: solution exr:cx-depress
(a) $(y + 2)^3 - 6(y + 2)^2 + 9(y + 2) - 4 = (y^3 + 6y^2 + 12y + 8) - (6y^2 + 24y + 24) + (9y + 18) - 4 = y^3 - 3y - 2$. Quindi l'equazione è $y^3 = 3y + 2$.

(b) $p = 3$ e $q = 2$, quindi $\frac{q^2}{4} - \frac{p^3}{27} = 1 - 1 = 0$. Entrambi i valori di $t$ sono 1, quindi $y = 1 + 1 = 2$ e $x = 4$. Verifica: $64 - 96 + 36 - 4 = 0$.

(c) $\left(y - \frac{b}{3}\right)^3$ ha il termine in $y^2$ pari a $3 \cdot y^2 \cdot \left(-\frac{b}{3}\right) = -by^2$, e $b\left(y - \frac{b}{3}\right)^2$ ha il termine in $y^2$ pari a $by^2$. I termini $cx$ e $d$ non producono alcun $y^2$. Quindi i termini in $y^2$ si cancellano.
:::

::: hint exr:cx-conj-poly
Per la @prop:cx-conj-rules (c), il coniugato di una potenza è la potenza del coniugato. Il coniugato di un numero reale è il numero stesso.
:::

::: solution exr:cx-conj-poly
(a) Per la @prop:cx-conj-rules (c) e (d), $\overline{z^3} = \overline{z}^3$, $\overline{bz^2} = \overline{b}\,\overline{z}^2 = b\overline{z}^2$, $\overline{cz} = c\overline{z}$ e $\overline{d} = d$. Il coniugato di una somma è la somma dei coniugati, quindi $\overline{p(z)} = \overline{z}^3 + b\overline{z}^2 + c\overline{z} + d = p(\overline{z})$.

(b) Se $p(z) = 0$, allora $p(\overline{z}) = \overline{0} = 0$.

(c) $(1 + i)^2 = 2i$ e $(1 + i)^3 = -2 + 2i$, quindi $p(1 + i) = (-2 + 2i) - 8i + (6 + 6i) - 4 = 0$. Per il punto (b), anche $1 - i$ è una soluzione. Le due insieme danno il fattore $(z - 1 - i)(z - 1 + i) = z^2 - 2z + 2$, e $z^3 - 4z^2 + 6z - 4 = (z^2 - 2z + 2)(z - 2)$. Le soluzioni sono $1 + i$, $1 - i$ e $2$.
:::

::: hint exr:cx-z-squared-conj
Scrivi $z = x + yi$ e confronta le parti: $x^2 - y^2 = x$ e $2xy = -y$. La seconda equazione dà $y = 0$ oppure $x = -\frac{1}{2}$. Ci sono quattro soluzioni. Tre di queste ricompaiono nel Capitolo 10.
:::
