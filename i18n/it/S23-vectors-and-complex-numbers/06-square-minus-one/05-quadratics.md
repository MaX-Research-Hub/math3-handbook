---
title: Radici quadrate ed equazioni di secondo grado
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/05-quadratics.md
source_hash: "74dd4c1c"
translator: agent
reviewed_by: ""
---

L'equazione $z^2 = -9$ non ha soluzioni reali. In $\mathbb{C}$ ne ha due: $(3i)^2 = 9i^2 = -9$ e $(-3i)^2 = 9i^2 = -9$. Non ce ne sono altre. Se $z^2 = -9$, allora $z^2 - (3i)^2 = 0$, quindi $(z - 3i)(z + 3i) = 0$. Un prodotto di due numeri complessi è 0 solo quando uno di essi è 0. Infatti, se $uv = 0$ e $u \ne 0$, allora $v = \frac{1}{u}\,uv = 0$. Perciò $z = 3i$ oppure $z = -3i$.

## Radici quadrate di numeri negativi

::: definition def:cx-sqrt-negative (Radice quadrata di un numero negativo)
Per un numero reale $a > 0$,
$$ \sqrt{-a} = i\sqrt{a}. $$
:::

::: lean def:cx-sqrt-negative
:::

Quindi $\sqrt{-9} = 3i$, $\sqrt{-121} = 11i$ e $\sqrt{-2} = i\sqrt{2}$. Il numero $\sqrt{-a}$ è una soluzione di $z^2 = -a$, e $-\sqrt{-a} = -i\sqrt{a}$ è l'altra. È la stessa scelta che si fa per i numeri positivi: $\sqrt{9}$ è 3, e l'altra soluzione di $x^2 = 9$ è $-3$.

La regola $\sqrt{a}\sqrt{b} = \sqrt{ab}$ dei volumi precedenti è dimostrata solo per $a, b \ge 0$. Vale anche quando uno dei due numeri è negativo. Quando entrambi sono negativi, non vale.

::: pitfall pit:cx-root-product (Il prodotto di due radici quadrate di numeri negativi)
$\sqrt{-4} \cdot \sqrt{-9}$ è $-6$, non $6$. Per la @def:cx-sqrt-negative,
$$ \sqrt{-4} \cdot \sqrt{-9} = 2i \cdot 3i = 6i^2 = -6, \qquad \text{ma} \qquad \sqrt{(-4)(-9)} = \sqrt{36} = 6. $$
Perciò $\sqrt{a}\sqrt{b} = \sqrt{ab}$ è falso quando $a$ e $b$ sono entrambi negativi. Prima di calcolare con $\sqrt{-a}$, scrivilo come $i\sqrt{a}$.
:::

## Equazioni di secondo grado

La formula risolutiva delle equazioni di secondo grado dei volumi precedenti risolve $az^2 + bz + c = 0$ quando il [discriminante]{.idx} $D = b^2 - 4ac$ è 0 o positivo. Con i numeri complessi funziona anche per $D$ negativo.

::: theorem thm:cx-quadratic (Equazioni di secondo grado con discriminante negativo)
Siano $a$, $b$ e $c$ numeri reali con $a \ne 0$, e sia $D = b^2 - 4ac < 0$. Allora l'equazione $az^2 + bz + c = 0$ ha esattamente due soluzioni complesse,
$$ z = \frac{-b + i\sqrt{-D}}{2a} \qquad \text{e} \qquad z = \frac{-b - i\sqrt{-D}}{2a}, $$ {#eq:cx-quadratic-formula}
e sono coniugate tra loro.
:::

::: proof
Completiamo il quadrato, come per i numeri reali:
$$ az^2 + bz + c = a\left[\left(z + \frac{b}{2a}\right)^2 - \frac{D}{4a^2}\right]. $$
Poniamo $w = z + \frac{b}{2a}$ e $r = \frac{\sqrt{-D}}{2a}$, un numero reale. Allora $\frac{D}{4a^2} = -r^2 = (ir)^2$. Poiché $a \ne 0$, l'equazione vale esattamente quando $w^2 - (ir)^2 = 0$, cioè quando $(w - ir)(w + ir) = 0$. Perciò $w = ir$ oppure $w = -ir$, e $z = -\frac{b}{2a} \pm ir$. Questi sono i due numeri dell'@eq:cx-quadratic-formula. Hanno la stessa parte reale $-\frac{b}{2a}$ e parti immaginarie opposte, quindi sono coniugati. Poiché $r \ne 0$, sono distinti.
:::

::: lean thm:cx-quadratic
:::

Perciò in $\mathbb{C}$ ogni equazione di secondo grado a coefficienti reali ha soluzioni: due reali quando $D > 0$, una soluzione reale doppia quando $D = 0$, e una coppia di coniugati quando $D < 0$ (@fig:cx-parabolas).

::: figure fig:cx-parabolas {fig=s23-cx-parabolas width=0.95}
Le parabole $y = x^2 - 2x + c$ con i loro vertici. (a) Per $c = -3$ il grafico incontra l'asse $x$ in $-1$ e $3$. (b) Per $c = 1$ tocca l'asse in $1$. (c) Per $c = 5$ non incontra l'asse, e le soluzioni di $x^2 - 2x + 5 = 0$ sono $1 \pm 2i$. La parte reale 1 è l'ascissa del vertice, e il vertice ha altezza $4 = 2^2$.
:::

::: example ex:cx-quadratic
Risolvi $z^2 - 2z + 5 = 0$. Qui $D = 4 - 20 = -16$ e $\sqrt{16} = 4$, quindi
$$ z = \frac{2 \pm 4i}{2} = 1 \pm 2i. $$
Verifica: $(1 + 2i)^2 - 2(1 + 2i) + 5 = (-3 + 4i) - 2 - 4i + 5 = 0$. Per $2z^2 + 2z + 1 = 0$ si ottiene $D = 4 - 8 = -4$ e $z = \frac{-2 \pm 2i}{4} = -\frac{1}{2} \pm \frac{1}{2}i$.
:::

Le formule di Viète restano valide. Se $z_1$ e $z_2$ sono le soluzioni di $az^2 + bz + c = 0$, allora $az^2 + bz + c = a(z - z_1)(z - z_2)$, quindi $z_1 + z_2 = -\frac{b}{a}$ e $z_1 z_2 = \frac{c}{a}$. Per una coppia di coniugati $p \pm qi$, la somma è $2p$ e il prodotto è $p^2 + q^2$, per la @prop:cx-conj-rules.

::: example ex:cx-from-roots
Trova un'equazione di secondo grado a coefficienti reali che abbia come soluzione $3 + i$. L'altra soluzione deve essere il coniugato $3 - i$. La somma è 6 e il prodotto è $9 + 1 = 10$, quindi $z^2 - 6z + 10 = 0$.
:::

## Radici quadrate di un numero complesso

Ogni numero complesso ha radici quadrate, non solo i numeri reali negativi. Le troviamo con l'@eq:cx-equal.

::: example ex:cx-sqrt-3-4i
Trova tutti i $z$ tali che $z^2 = 3 + 4i$. Poniamo $z = x + yi$ con $x$ e $y$ reali. Allora $z^2 = (x^2 - y^2) + 2xyi$, e deve essere
$$ x^2 - y^2 = 3, \qquad xy = 2. $$
Le soluzioni sono i punti d'incontro di due curve (@fig:cx-sqrt-curves). Dalla seconda equazione, $x \ne 0$ e $y = \frac{2}{x}$. Sostituisci nella prima: $x^2 - \frac{4}{x^2} = 3$, quindi $x^4 - 3x^2 - 4 = 0$, e $(x^2 - 4)(x^2 + 1) = 0$. Poiché $x$ è reale, $x^2 + 1 > 0$, quindi $x^2 = 4$. Allora $x = 2$, $y = 1$ oppure $x = -2$, $y = -1$. Le radici quadrate di $3 + 4i$ sono $2 + i$ e $-2 - i$. Verifica: $(2 + i)^2 = 4 + 4i + i^2 = 3 + 4i$.
:::

::: figure fig:cx-sqrt-curves {fig=s23-cx-sqrt-curves width=0.5}
Le curve $x^2 - y^2 = 3$ e $xy = 2$ si incontrano in due punti, $(2, 1)$ e $(-2, -1)$. Danno le due radici quadrate $2 + i$ e $-2 - i$ di $3 + 4i$.
:::

Lo stesso metodo trova le due radici quadrate di ogni numero complesso diverso da 0 (@exr:cx-sqrt-general). Con queste radici la formula risolutiva funziona anche per le equazioni a coefficienti complessi (@exr:cx-complex-coefficients). Il Capitolo 7 dà un modo più rapido di trovare $x$ e $y$, e il Capitolo 11 mostra che ogni equazione polinomiale di qualsiasi grado ha una soluzione complessa ([[fundamental-theorem-of-algebra>|teorema fondamentale dell'algebra]]).

::: check chk:cx-quadratics
1. Risolvi $z^2 = -25$ e $z^2 + 8 = 0$.
2. Risolvi $z^2 + 4z + 13 = 0$.
3. Trova un'equazione di secondo grado a coefficienti reali che abbia come soluzione $2 - 5i$.
4. Il prodotto $\sqrt{-2} \cdot \sqrt{-8}$ è uguale a 4?
:::
