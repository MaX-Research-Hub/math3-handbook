---
title: Somme di simboli di Legendre e il minimo non residuo
source: content/T1-elementary-number-theory/03-quadratic-residues/06-qres-sums.md
source_hash: "b2a97a1a"
translator: agent
reviewed_by: ""
---

Metà degli elementi invertibili modulo $p$ sono residui, ma quale metà? La @fig:qres-runs mostra i residui modulo 101 come un codice a barre. Sembrano casuali, e gran parte della teoria dei numeri cerca di dare un senso preciso a questa frase. Questa sezione dimostra due conteggi esatti e una stima con strumenti elementari.

::: figure fig:qres-runs {fig=t1-qres-runs width=0.95}
I residui modulo 101: c'è una barra per ogni $a$ da 1 a 100 che è un residuo quadratico. Il disegno è simmetrico, poiché $-1$ è un residuo modulo 101. La sequenza più lunga di residui è $19, \dots, 25$.
:::

## Una somma lungo una parabola

::: proposition prop:qres-quadratic-sum (Somma lungo una parabola)
Sia $p$ un primo dispari e $p \nmid a$. Allora
$$
\sum_{x=0}^{p-1} \left(\frac{x^2 + a}{p}\right) = -1.
$$
:::

::: proof
Per ogni $x$, il numero di $y$ modulo $p$ tali che $y^2 \equiv x^2 + a$ è $1 + \left(\frac{x^2 + a}{p}\right)$. Quindi il numero $N$ di coppie $(x, y)$ con $y^2 - x^2 \equiv a$ è $p + S$, dove $S$ è la somma. Contiamo le coppie in altro modo. Poni $u = y - x$ e $v = y + x$. Poiché 2 è invertibile, le coppie $(x, y)$ e $(u, v)$ sono in corrispondenza biunivoca, e la condizione diventa $uv \equiv a$. Ognuno dei $p - 1$ elementi invertibili $u$ determina un $v$, mentre $u = 0$ non ne determina nessuno. Quindi $N = p - 1$ e $S = -1$.
:::

La somma di $p$ termini $\pm 1$ (con al più due zeri) è piccola quanto può essere. Quindi i valori di $x^2 + a$ sono quasi esattamente metà residui e metà non residui. L'@exr:qres-consecutive usa questa somma per contare le coppie $a, a + 1$ di residui consecutivi. Ce ne sono $(p - 4 - \left(\frac{-1}{p}\right))/4$, che dà 24 per $p = 101$, come nella @fig:qres-runs.

## Punti su una circonferenza

::: proposition prop:qres-circle-count (Punti su una circonferenza)
Sia $p$ un primo dispari e $p \nmid a$. La congruenza $x^2 + y^2 \equiv a \pmod p$ ha esattamente $p - \left(\frac{-1}{p}\right)$ soluzioni $(x, y)$.
:::

::: proof
Per ogni $x$ ci sono $1 + \left(\frac{a - x^2}{p}\right)$ valori di $y$. Per la @prop:qres-multiplicative, $\left(\frac{a - x^2}{p}\right) = \left(\frac{-1}{p}\right) \left(\frac{x^2 - a}{p}\right)$. Quindi il numero di soluzioni è
$$
p + \left(\frac{-1}{p}\right) \sum_{x=0}^{p-1} \left(\frac{x^2 - a}{p}\right) = p - \left(\frac{-1}{p}\right),
$$
per la @prop:qres-quadratic-sum con $-a$ al posto di $a$.
:::

Per $p = 13$ e $a = 1$ ci sono $13 - 1 = 12$ punti, mostrati nella @fig:qres-circle-points. Per $p = 7$ ce ne sono $7 + 1 = 8$. La circonferenza reale $x^2 + y^2 = 1$ ha infiniti punti, ma il conteggio modulo $p$ è vicino a $p$, il numero dei punti di una retta.

::: figure fig:qres-circle-points {fig=t1-qres-circle-points width=0.6}
Le dodici soluzioni di $x^2 + y^2 \equiv 1 \pmod{13}$ tra le 169 coppie $(x, y)$. Il disegno è simmetrico rispetto a $x \mapsto -x$, $y \mapsto -y$ e allo scambio tra $x$ e $y$.
:::

Ogni classe di resto $a$ è una somma di due quadrati modulo $p$, poiché $p - \left(\frac{-1}{p}\right) > 0$. Il Capitolo 6 pone la domanda più difficile per gli interi: quali $n$ sono somma di due quadrati $x^2 + y^2$ con $x, y \in \mathbb{Z}$?

## Il minimo non residuo

Sia $n_p$ il minimo non residuo quadratico modulo il primo dispari $p$. La @sec:qres-roots ha bisogno di un non residuo per avviare l'algoritmo di Tonelli-Shanks, e la ricerca $2, 3, 4, \dots$ si ferma a $n_p$. Quanto grande può essere $n_p$?

::: proposition prop:qres-least-nonresidue (Il minimo non residuo è piccolo)
Sia $p$ un primo dispari. Il minimo non residuo $n_p$ è un primo, e $n_p < \sqrt{p} + 1$.
:::

::: proof
Poni $n = n_p$. Allora $n > 1$. Se $n = bc$ con $1 < b, c < n$, allora $b$ e $c$ sono residui, e lo è anche $n$ per la @prop:qres-multiplicative. Quindi $n$ è un primo.

Sia $m$ il minor intero tale che $mn > p$. Allora $(m - 1) n < p < mn$, quindi $0 < mn - p < n$. Tutti i numeri positivi minori di $n$ sono residui, quindi $mn - p$ è un residuo, e lo è anche $mn \equiv mn - p$. Poiché $n$ è un non residuo, $m$ è un non residuo, e $m \geq n$. Quindi $p > (m - 1) n \geq (n - 1) n > (n - 1)^2$, e $n - 1 < \sqrt{p}$.
:::

La stima è debole. Per $p < 200$ il valore più grande del minimo non residuo è 7, per la prima volta con $p = 71$, e sotto 1000 il massimo è 13, con $p = 479$. L'@exr:qres-least-nonresidue-compute arriva a $10^6$. Vinogradov dimostrò nel 1919 che $n_p$ è minore di $p^{c}$ per ogni $c > 1/(2\sqrt{e}) \approx 0.303$ e per tutti i $p$ sufficientemente grandi. Burgess migliorò l'esponente portandolo a $1/(4\sqrt{e}) \approx 0.152$ nel 1957 [@burgess1957], e a dicembre 2026 non c'è una dimostrazione pubblicata su una rivista per nessun esponente migliore. Sotto l'ipotesi di Riemann generalizzata, Bach dimostrò che $n_p < 2 (\ln p)^2$ [@bach1990].

Nell'altra direzione, $n_p$ non è limitato. Siano $q_1, \dots, q_r$ i primi $r$ primi. Il Capitolo 4 mostra che ogni $q_i$ è un residuo modulo ogni primo $p \equiv 1 \pmod{8 q_1 \cdots q_r}$, e il Capitolo 10 mostra che questi primi esistono. Per essi, $n_p > q_r$.

::: check chk:qres-sums
1. Calcola $\sum_{x=0}^{6} \left(\frac{x^2 + 1}{7}\right)$ termine per termine e confronta con la @prop:qres-quadratic-sum.
2. Quante soluzioni ha $x^2 + y^2 \equiv 3 \pmod{11}$?
3. Trova $n_{23}$ e $n_{41}$, e verifica la stima della @prop:qres-least-nonresidue.
:::
