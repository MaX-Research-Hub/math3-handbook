---
title: Esercizi
source: content/F1-proofs/07-induction/exercises.md
source_hash: "3cda1791"
translator: agent
reviewed_by: ""
---

::: exercise exr:ind-closed-sums {level=1}
Dimostra ogni formula per induzione, per ogni $n \geq 1$. Verificala prima per $n = 1, 2, 3$.

1. $1^2 + 2^2 + \dots + n^2 = \dfrac{n(n + 1)(2n + 1)}{6}$.
2. $1^3 + 2^3 + \dots + n^3 = \left( \dfrac{n(n + 1)}{2} \right)^2$.
3. $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \dfrac{n(n + 1)(n + 2)}{3}$.
:::

::: exercise exr:ind-telescoping {level=1}
Calcola $\sum_{i=1}^{n} \frac{1}{i(i + 1)}$ per $n = 1, 2, 3, 4$. Indovina una formula e dimostrala per induzione.
:::

::: exercise exr:ind-divisibility {level=1}
Dimostra per induzione che per ogni $n \in \mathbb{N}$:

1. 5 divide $6^n - 1$;
2. 9 divide $10^n - 1$;
3. 6 divide $n^3 - n$. (Nel passo induttivo, sviluppa $(k + 1)^3 - (k + 1)$ e usa il fatto che $k(k + 1)$ è pari.)
:::

::: exercise exr:ind-compute-notation {level=1}
1. Calcola $\sum_{i=1}^{5} (2i - 1)$, $\sum_{i=0}^{4} 2^i$ e $\prod_{i=1}^{5} 2$.
2. Calcola $\prod_{i=2}^{n} \left( 1 - \frac{1}{i} \right)$ per $n = 2, 3, 4, 5$. Indovina una formula e dimostrala per induzione a partire da $n = 2$.
3. Calcola $7!/5!$ e $10!/(8! \, 2!)$ senza calcolare i fattoriali.
:::

::: exercise exr:ind-pascal-rows {level=1}
1. Scrivi le righe 8, 9 e 10 del triangolo di Pascal usando la regola di Pascal, e verifica $\binom{10}{4}$ con la formula fattoriale.
2. Sviluppa $(2x - 1)^5$ con il @thm:binomial-theorem.
3. Trova il coefficiente di $x^3$ in $(1 + x)^{12}$.
:::

::: exercise exr:ind-two-pow-square {level=2}
1. Per quali $n \in \{0, 1, \dots, 6\}$ vale $2^n > n^2$?
2. Dimostra che $2^n > n^2$ per ogni $n \geq 5$. Nel passo induttivo serve $2k^2 > (k + 1)^2$, cioè $k^2 > 2k + 1$; dimostra prima questa per $k \geq 5$.
:::

::: exercise exr:ind-bernoulli-more {level=2}
1. Dimostra che $(1 + x)^n \geq 1 + nx + \frac{n(n - 1)}{2} x^2$ per ogni numero reale $x \geq 0$ e ogni $n \in \mathbb{N}$.
2. Usa la @prop:bernoulli-inequality per dimostrare che $\left(1 - \frac{1}{2n}\right)^n \geq \frac{1}{2}$ per ogni $n \geq 1$.
3. Usa il punto 1 per dimostrare che $2^n > \frac{n^2}{4}$ per ogni $n$.
:::

::: exercise exr:ind-power-laws {level=2}
Usa solo la definizione ricorsiva $x^0 = 1$, $x^{k+1} = x^k \cdot x$, e le regole aritmetiche dei numeri reali.

1. Dimostra $x^{m+n} = x^m x^n$ per ogni $m, n \in \mathbb{N}$, per induzione su $n$ con $m$ fissato.
2. Dimostra $(x^m)^n = x^{mn}$ per induzione su $n$.
3. Dimostra $(xy)^n = x^n y^n$.
:::

::: exercise exr:ind-sqrt-three {level=2}
Adatta l'@ex:ind-sqrt-two per dimostrare che $\sqrt{3}$ non è razionale. Prendi il più piccolo $b \geq 1$ tale che $b\sqrt{3} = a \in \mathbb{N}$, e usa $b' = a - b$. Mostra che $0 < b' < b$ e che $b'\sqrt{3} = 3b - a$. Dove la dimostrazione usa $1 < \sqrt{3} < 2$?
:::

::: exercise exr:ind-hockey-stick {level=2}
Dimostra che $\sum_{i=k}^{n} \binom{i}{k} = \binom{n + 1}{k + 1}$ per $0 \leq k \leq n$, per induzione su $n$ a partire da $n = k$. Segna i numeri della somma per $k = 2$ e $n = 6$ nella @fig:pascal-triangle, e spiega il nome «hockey stick» (bastone da hockey).
:::

::: exercise exr:ind-find-flaw {level=2}
Trova l'errore in questa dimostrazione secondo cui tutti i numeri naturali sono uguali. «Sia $P(n)$ l'enunciato: per ogni $a, b \in \mathbb{N}$ con $\max(a, b) = n$, si ha $a = b$. Se $\max(a, b) = 0$, allora $a = b = 0$. Supponi $P(k)$, e sia $\max(a, b) = k + 1$. Allora $\max(a - 1, b - 1) = k$, quindi $a - 1 = b - 1$ per $P(k)$, e dunque $a = b$.»
:::

::: exercise exr:ind-lean-even-sum {level=2 lean=true}
Copia la dimostrazione `odd_sum` della @sec:induction-in-lean e cambia solo il suo enunciato, per dimostrare in Lean che $2 + 4 + \dots + 2n = n(n + 1)$:

```lean
theorem even_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 2) = n * (n + 1) := by
  sorry
```

Quale obiettivo chiude `ring` nel passo induttivo?
:::

::: exercise exr:ind-fib-calls-compute {level=2 compute=true}
Usa le funzioni Go `FibRec` e `FibIter` della @sec:recursive-definitions.

1. Per $n = 0, 1, \dots, 30$, stampa $F_n$ e il numero di chiamate di `FibRec`, e verifica la @prop:ind-fib-calls.
2. Misura il tempo di `FibRec(35)` e di `FibIter(35)`. Usa la @prop:fibonacci-bound e il rapporto $F_{n+1} / F_n \approx 1.618$ per prevedere come cresce il tempo di `FibRec(n)` con $n$.
3. Scrivi una funzione Go ricorsiva che elenchi le mosse del rompicapo dei dischi della @sec:recursive-definitions, e verifica che effettua $2^n - 1$ mosse per $n \leq 20$.
:::

::: exercise exr:ind-tromino-count {level=3}
1. Segui la dimostrazione della @prop:ind-tromino per ricoprire la scacchiera 8 per 8 senza il quadratino in riga 3 e colonna 6. Disegna il ricoprimento.
2. Sia $t_n$ il numero di tromini nel ricoprimento della scacchiera $2^n$ per $2^n$. Scrivi una ricorsione per $t_n$, e dimostra che $t_n = (4^n - 1)/3$ per induzione.
3. Una scacchiera 6 per 6 senza un quadratino ha 35 quadratini. Spiega perché la dimostrazione non funziona in questo caso, e perché non si può ricoprire con tromini.
:::

::: exercise exr:ind-stamps-three-five {level=3}
1. Quali importi da 1 a 15 centesimi si possono pagare con francobolli da 3 e 5 centesimi?
2. Dimostra per induzione forte che ogni importo $n \geq 8$ si può pagare. Quanti casi base servono, e perché?
3. Dai una seconda dimostrazione per induzione ordinaria: mostra come trasformare i francobolli per $k$ centesimi in francobolli per $k + 1$ centesimi. Usa due casi: c'è un francobollo da 5 centesimi, oppure ci sono almeno tre francobolli da 3 centesimi.
:::

::: exercise exr:ind-fibonacci-identities {level=3}
Dimostra per i numeri di Fibonacci:

1. $F_1 + F_2 + \dots + F_n = F_{n+2} - 1$ per ogni $n \in \mathbb{N}$.
2. $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$ per ogni $n \geq 1$ (identità di Cassini).
3. $F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$ per ogni $m \geq 1$ e $n \in \mathbb{N}$, per induzione su $n$.
4. $F_{2n} = F_n (F_{n+1} + F_{n-1})$ per ogni $n \geq 1$. Deducine che $F_n$ divide $F_{2n}$.
:::

::: exercise exr:ind-binet {level=3}
Sia $\varphi = \frac{1 + \sqrt{5}}{2}$ e $\psi = \frac{1 - \sqrt{5}}{2}$.

1. Mostra che $\varphi^2 = \varphi + 1$ e $\psi^2 = \psi + 1$.
2. Dimostra per induzione forte che $F_n = \dfrac{\varphi^n - \psi^n}{\sqrt{5}}$ per ogni $n \in \mathbb{N}$.
3. Dimostra che $F_n \geq \varphi^{n-2}$ per ogni $n \geq 1$.
:::

::: exercise exr:ind-binary-unique {level=3}
L'@ex:ind-powers-of-two mostra che ogni $n \geq 1$ è una somma di potenze distinte di 2. Dimostra che la somma è unica: se $2^{a_1} + \dots + 2^{a_r} = 2^{b_1} + \dots + 2^{b_s}$ con $a_1 > \dots > a_r$ e $b_1 > \dots > b_s$, allora $r = s$ e $a_i = b_i$ per ogni $i$. Usa l'induzione forte sul valore della somma, e prima dimostra che $2^0 + 2^1 + \dots + 2^{m-1} < 2^m$.
:::

::: exercise exr:ind-lean-geometric {level=3 lean=true}
La @sec:induction-in-lean dimostra somme con `Finset.sum_range_succ`. Dimostra in Lean il caso $r = 3$ della @prop:finite-geometric-sum, senza divisione:

```lean
theorem geom_three (n : ℕ) :
    2 * (∑ i ∈ Finset.range n, 3 ^ i) + 1 = 3 ^ n := by
  sorry
```

Nel passo induttivo, riscrivi con `Finset.sum_range_succ` e `pow_succ`, poi riscrivi con l'ipotesi induttiva da destra a sinistra, `← ih`. Spiega che cosa fa questa ultima riscrittura all'obiettivo prima che `ring` lo chiuda.
:::

::: exercise exr:ind-am-gm {level=4 source=cauchy1821}
La disuguaglianza tra media aritmetica e media geometrica dice: per numeri reali positivi $x_1, \dots, x_n$,
$$ \sqrt[n]{x_1 x_2 \cdots x_n} \leq \frac{x_1 + x_2 + \dots + x_n}{n} . $$
Cauchy la dimostrò nel 1821 con un'induzione che procede in avanti e all'indietro.

1. Dimostra il caso $n = 2$, partendo da $(\sqrt{x_1} - \sqrt{x_2})^2 \geq 0$.
2. In avanti: dimostra che il caso $n$ implica il caso $2n$. Applica il caso $n$ a $x_1, \dots, x_n$ e a $x_{n+1}, \dots, x_{2n}$, poi applica il caso 2 alle due medie. Deduci il caso $n = 2^m$ per ogni $m$.
3. All'indietro: dimostra che il caso $n$ implica il caso $n - 1$, per $n \geq 3$. Applica il caso $n$ a $x_1, \dots, x_{n-1}$ e $x_n = A$, dove $A$ è la media di $x_1, \dots, x_{n-1}$.
4. Spiega perché i punti 2 e 3 insieme dimostrano la disuguaglianza per ogni $n \geq 1$.
:::

## Parliamone

- Le tessere della @fig:dominoes sono un'immagine dell'induzione. Dove l'immagine smette di funzionare? Pensa a una fila infinita e a che cosa significa «tutti cadono».
- L'induzione ordinaria, l'induzione forte e il buon ordinamento dimostrano le stesse cose. Quale ti sembra la più naturale, e perché una dimostrazione potrebbe essere più chiara in una forma che nell'altra?
- Un computer può verificare una formula per il primo milione di valori di $n$. Perché non è una dimostrazione? Ricorda il polinomio $n^2 + n + 41$ della @sec:natural-numbers.
- La funzione ricorsiva per $F_n$ è corretta ma lenta. Basta che un programma sia corretto? Che cosa dovrebbe dire in più una dimostrazione su un programma?
