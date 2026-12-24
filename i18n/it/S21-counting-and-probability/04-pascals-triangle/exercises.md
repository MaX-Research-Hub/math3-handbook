---
title: Esercizi
source: content/S21-counting-and-probability/04-pascals-triangle/exercises.md
source_hash: "203f2a7a"
translator: agent
reviewed_by: ""
---

::: exercise exr:pas-rows-eight {level=1}
Scrivi le righe 8 e 9 del triangolo di Tartaglia a partire dalla riga 7 della @fig:pas-opening. Usa solo addizioni.
:::

::: exercise exr:pas-read {level=1}
Leggi nel triangolo i valori di $\binom{7}{3}$, $\binom{8}{2}$, $\binom{9}{8}$ e $\binom{6}{6}$.
:::

::: exercise exr:pas-rule-use {level=1}
$\binom{15}{6} = 5005$ e $\binom{15}{7} = 6435$. Trova $\binom{16}{7}$ e $\binom{16}{9}$.
:::

::: exercise exr:pas-small-grids {level=1}
Quanti cammini su reticolo vanno da $(0, 0)$ a $(6, 1)$? Quanti vanno da $(0, 0)$ a $(3, 4)$?
:::

::: exercise exr:pas-sum-rows {level=1}
Trova la somma della riga 10 e la somma della riga 12 del triangolo.
:::

::: exercise exr:pas-hockey-check {level=1}
Verifica con i numeri del triangolo che $1 + 5 + 15 + 35 = \binom{8}{5}$. Quali coefficienti binomiali sono i quattro numeri a sinistra?
:::

::: exercise exr:pas-through-point {level=2}
Quanti cammini su reticolo vanno da $(0, 0)$ a $(6, 4)$? Quanti passano per $(3, 2)$?
:::

::: exercise exr:pas-avoid {level=2}
Quanti cammini su reticolo da $(0, 0)$ a $(4, 4)$ non passano per il punto $(2, 2)$?
:::

::: exercise exr:pas-find-n {level=2}
Trova $n$ se $\binom{n}{2} = 45$. Trova $n$ se $\binom{n}{2} = 78$.
:::

::: exercise exr:pas-twice {level=2}
Applica due volte la regola di Tartaglia per dimostrare che
$$ \binom{n}{k} = \binom{n - 2}{k - 2} + 2 \binom{n - 2}{k - 1} + \binom{n - 2}{k} $$
per $2 \le k \le n - 2$. Verifica per $n = 6$ e $k = 3$.
:::

::: exercise exr:pas-fifty {level=2}
Usa l'identità della mazza da hockey per calcolare $1 + 2 + 3 + \dots + 50$ e $\binom{3}{3} + \binom{4}{3} + \dots + \binom{10}{3}$.
:::

::: exercise exr:pas-space {level=2}
Nello spazio, un cammino va da $(0, 0, 0)$ a $(2, 2, 2)$. Ogni passo aggiunge 1 a una delle tre coordinate. Quanti cammini ci sono?
:::

::: exercise exr:pas-oranges {level=3}
Un negozio impila le arance a piramide con una base triangolare, come nell'@ex:pas-pyramid. La piramide ha 10 strati. Quante arance contiene?
:::

::: exercise exr:pas-increase {level=3}
Dimostra che
$$ \frac{\binom{n}{k}}{\binom{n}{k - 1}} = \frac{n - k + 1}{k} $$
per $1 \le k \le n$. Ricavane che i numeri della riga $n$ crescono fino a metà riga e poi decrescono.
:::

::: exercise exr:pas-squares {level=3}
(a) Verifica che $m^2 = 2 \binom{m}{2} + \binom{m}{1}$ per ogni numero intero $m \ge 2$.

(b) Usa l'identità della mazza da hockey per dimostrare che
$$ 1^2 + 2^2 + \dots + n^2 = 2 \binom{n + 1}{3} + \binom{n + 1}{2} = \frac{n (n + 1) (2n + 1)}{6}. $$

(c) Calcola $1^2 + 2^2 + \dots + 10^2$.
:::

::: exercise exr:pas-fibonacci {level=3}
Per $n \ge 0$, sia $f(n)$ la somma dei numeri $\binom{n - j}{j}$ per $j = 0, 1, 2, \dots$ con $j \le n - j$. Per esempio $f(4) = \binom{4}{0} + \binom{3}{1} + \binom{2}{2} = 5$. Questi numeri si trovano su una linea obliqua nel triangolo.

(a) Calcola $f(0), f(1), \dots, f(6)$.

(b) Usa la regola di Tartaglia per dimostrare che $f(n) = f(n - 1) + f(n - 2)$ per $n \ge 2$. Quindi i numeri $f(n)$ sono i [[fibonacci-sequence|numeri di Fibonacci]].
:::

::: exercise exr:pas-squares-sum {level=4}
Dimostra che
$$ \binom{n}{0}^2 + \binom{n}{1}^2 + \dots + \binom{n}{n}^2 = \binom{2n}{n}. $$
Conta i cammini su reticolo da $(0, 0)$ a $(n, n)$ e dividili secondo il punto in cui incontrano la retta $x + y = n$.
:::

## Parliamone

1. Per trovare $\binom{20}{10}$ puoi sommare le righe fino alla riga 20, oppure puoi usare la formula del @thm:cmb-formula. Quale metodo è più veloce a mano? Qual è più facile per un programma al calcolatore?
2. La regola di Tartaglia ha una dimostrazione per conteggio e una dimostrazione algebrica. Quale ti fa capire di più? Quale è più facile da controllare?
3. Progetto. Scrivi le righe da 0 a 15 del triangolo su carta quadrettata, oppure usa un foglio di calcolo. Colora i numeri dispari. Descrivi il disegno che vedi e prevedi quello delle righe da 16 a 31.
