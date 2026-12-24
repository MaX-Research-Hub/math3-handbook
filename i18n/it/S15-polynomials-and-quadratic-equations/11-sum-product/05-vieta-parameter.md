---
title: "Equazioni con un parametro"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/05-vieta-parameter.md
source_hash: "f7085e85"
translator: agent
reviewed_by: ""
---

In molti problemi c'è un'equazione con una lettera $m$ nei coefficienti, come $x^2 - 2(m + 1)x + m^2 + 3 = 0$. La lettera $m$ è un parametro, come in S11: per ogni valore di $m$ si ottiene un'equazione. Il problema chiede i valori di $m$ per cui le radici hanno una certa proprietà. In questa sezione risolviamo questi problemi con le formule di Viète tenendo d'occhio il discriminante.

## Un metodo

Un problema con un parametro si risolve in tre passi.

1. Trova i valori di $m$ per cui l'equazione è di secondo grado e ammette radici: $a \ne 0$ e $D \ge 0$ (oppure $D > 0$ quando il problema chiede due radici distinte).
2. Scrivi la condizione sulle radici con $S$ e $P$, quindi con $m$. Risolvi rispetto a $m$.
3. Tieni solo i valori di $m$ del passo 2 che soddisfano il passo 1.

La @fig:vieta-family mostra perché il passo 1 è importante. Per alcuni valori del parametro la parabola non incontra l'asse $x$ e l'equazione non ha radici.

::: figure fig:vieta-family {fig=s15-vieta-family width=0.8}
Le parabole $y = x^2 - 2(m + 1)x + m^2 + 3$ per $m = 0, 1, 2, 3$. Per $m = 0$ il grafico non incontra l'asse $x$. Per $m = 1$ tocca l'asse nella radice doppia 2. Per $m = 2$ e $m = 3$ ci sono due radici.
:::

::: example ex:vieta-parameter
Per quali valori di $m$ l'equazione $x^2 - 2(m + 1)x + m^2 + 3 = 0$ ha radici $r$ e $s$ con $r^2 + s^2 = 22$?

Passo 1. Qui $a = 1 \ne 0$ e $b = -2(m + 1)$ è pari, quindi usiamo il discriminante ridotto (@def:qf-reduced):
$$ D' = (m + 1)^2 - (m^2 + 3) = 2m - 2. $$
Le radici esistono esattamente quando $2m - 2 \ge 0$, cioè quando $m \ge 1$.

Passo 2. Per il @thm:vieta-formulas, $S = 2(m + 1)$ e $P = m^2 + 3$. Quindi
$$ r^2 + s^2 = S^2 - 2P = 4(m + 1)^2 - 2(m^2 + 3) = 2m^2 + 8m - 2. $$
La condizione $2m^2 + 8m - 2 = 22$ diventa $m^2 + 4m - 12 = 0$, cioè $(m + 6)(m - 2) = 0$. Quindi $m = 2$ oppure $m = -6$.

Passo 3. Solo $m = 2$ soddisfa $m \ge 1$. Verifica: per $m = 2$ l'equazione è $x^2 - 6x + 7 = 0$, con radici $3 \pm \sqrt2$, e $(3 + \sqrt2)^2 + (3 - \sqrt2)^2 = 2(9 + 2) = 22$. La risposta è $m = 2$.
:::

::: pitfall pit:vieta-forget-discriminant (La condizione dimenticata)
Nell'@ex:vieta-parameter, il valore $m = -6$ soddisfa l'equazione del passo 2. Ma per $m = -6$ l'equazione $x^2 + 10x + 39 = 0$ ha $D' = 25 - 39 < 0$ e nessuna radice. Le formule del passo 2 descrivono allora radici che non esistono. Fai sempre il passo 3.
:::

## Una radice è assegnata

::: example ex:vieta-given-root
Il numero 3 è una radice di $x^2 + mx - 12 = 0$. Trova $m$ e l'altra radice.

Il prodotto delle radici è $-12$, quindi l'altra radice è $-12 \div 3 = -4$. La somma delle radici è $3 + (-4) = -1 = -m$, dunque $m = 1$. Verifica: $x^2 + x - 12 = (x - 3)(x + 4)$.
:::

## Una relazione tra le radici

::: example ex:vieta-twice
Trova $k$ tale che una radice di $x^2 - 6x + k = 0$ sia il doppio dell'altra.

Siano $s$ e $2s$ le radici. La loro somma è $3s = 6$, quindi $s = 2$ e le radici sono 2 e 4. Il loro prodotto è $k = 8$. Verifica: $x^2 - 6x + 8 = (x - 2)(x - 4)$.
:::

::: example ex:vieta-opposite
Per quali valori di $m$ l'equazione $(m - 1)x^2 + 2x + m + 3 = 0$ ha due radici di segno opposto?

Passo 1. L'equazione è di secondo grado quando $m \ne 1$. Per il punto 1 della @prop:vieta-signs non serve il discriminante: se $P < 0$, le due radici esistono.

Passo 2. Le radici hanno segno opposto esattamente quando $P = \frac{m + 3}{m - 1} < 0$. Un rapporto è negativo quando numeratore e denominatore hanno segno opposto. Qui $m + 3 > m - 1$, quindi serve $m + 3 > 0$ e $m - 1 < 0$, cioè $-3 < m < 1$.

Passo 3. Tutti questi valori soddisfano $m \ne 1$. La risposta è $-3 < m < 1$.
:::

## La differenza tra le radici

::: example ex:vieta-gap
Per quali valori di $k$ le radici di $x^2 + kx + 6 = 0$ distano esattamente 1?

Per la @prop:vieta-distance, $(r - s)^2 = D = k^2 - 24$. La condizione $|r - s| = 1$ significa $(r - s)^2 = 1$, quindi $k^2 = 25$ e $k = 5$ oppure $k = -5$. Per entrambi i valori $D = 1 > 0$. Verifica: $x^2 + 5x + 6 = (x + 2)(x + 3)$ e $x^2 - 5x + 6 = (x - 2)(x - 3)$.
:::

::: check chk:vieta-parameter
1. Il numero $-2$ è una radice di $x^2 - 5x + q = 0$. Trova $q$ e l'altra radice.
2. Trova $k$ tale che una radice di $x^2 - 12x + k = 0$ sia il triplo dell'altra.
3. Per quali valori di $m$ l'equazione $x^2 - 2x + m = 0$ ha due radici di segno opposto? Per quali valori di $m$ ha due radici positive distinte?
4. Per quali valori di $m$ l'equazione $x^2 - 2mx + m^2 - 4 = 0$ ha radici $r$ e $s$ con $r^2 + s^2 = 26$?
:::
