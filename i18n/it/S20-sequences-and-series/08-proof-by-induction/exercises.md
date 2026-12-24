---
title: Esercizi
source: content/S20-sequences-and-series/08-proof-by-induction/exercises.md
source_hash: "ffea05a5"
translator: agent
reviewed_by: ""
---

::: exercise exr:dmn-write {level=1}
Per ciascun enunciato, scrivi per esteso $P(1)$, $P(n)$ e $P(n + 1)$. (a) $1 + 5 + 9 + \dots + (4n - 3) = n(2n - 1)$. (b) $7^n - 1$ è divisibile per 6. (c) $3^n \ge 2n + 1$.
:::

::: exercise exr:dmn-three-step {level=1}
Dimostra per induzione che $1 + 4 + 7 + \dots + (3n - 2) = \frac{n(3n - 1)}{2}$ per ogni numero intero $n \ge 1$.
:::

::: exercise exr:dmn-product {level=1}
Calcola $\left(1 + \frac11\right)\left(1 + \frac12\right)\left(1 + \frac13\right)$, indovina una formula per il prodotto di $n$ fattori di questo tipo e dimostrala per induzione.
:::

::: exercise exr:dmn-find-error {level=1}
Linh vuole dimostrare che $2 + 4 + \dots + 2n = n(n + 1)$. Il suo passo dice: «$2 + 4 + \dots + 2n + 2(n + 1) = (n + 1)(n + 2)$. Sottrai $2(n + 1)$ da entrambi i membri: $2 + 4 + \dots + 2n = (n + 1)(n + 2) - 2(n + 1) = n(n + 1)$, che è vero.» Che cosa c'è di sbagliato? Scrivi un passo corretto.
:::

::: exercise exr:dmn-neighbours {level=2}
Dimostra che $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}$ per ogni $n \ge 1$.
:::

::: exercise exr:dmn-guess-thirds {level=2}
Calcola $S_n = \frac1{1 \cdot 4} + \frac1{4 \cdot 7} + \dots + \frac1{(3n - 2)(3n + 1)}$ per $n = 1, 2, 3$. Indovina una formula, come nell'@ex:dmn-guess, e dimostrala per induzione.
:::

::: exercise exr:dmn-six {level=2}
Dimostra che $n^3 + 5n$ è divisibile per 6 per ogni $n \ge 1$. Puoi usare il fatto che $n(n + 1)$ è pari.
:::

::: exercise exr:dmn-cubes {level=2}
Dimostra che $2^n > n^3$ è falso per $n = 9$ e vero per $n = 10$. Dimostra che è vero per ogni $n \ge 10$. Usa $\left(\frac{n + 1}{n}\right)^3 < 2$ per $n \ge 10$.
:::

::: exercise exr:dmn-recursive {level=2}
Una successione ha $a_1 = 2$ e $a_{n + 1} = 3a_n - 2$ per $n \ge 1$. Calcola $a_2, a_3, a_4$. Indovina una formula della forma $a_n = 3^{n - 1} + c$ e dimostrala per induzione.
:::

::: exercise exr:dmn-fib-bound {level=2}
Dimostra che $F_n < 2^n$ per ogni $n \ge 1$, dove $F_n$ sono i numeri di Fibonacci. Usa due passi base, $n = 1$ e $n = 2$, e un passo da $n$ e $n + 1$ a $n + 2$.
:::

::: exercise exr:dmn-lines {level=2}
Disegna $n$ rette nel piano in modo che non ce ne siano due parallele né tre che passino per lo stesso punto. Dimostra che dividono il piano in $1 + \frac{n(n + 1)}{2}$ regioni. Nel passo, conta i pezzi in cui le rette vecchie dividono la nuova retta.
:::

::: exercise exr:dmn-coins {level=2}
Le monete valgono 3 e 5. Dimostra che ogni importo intero da 8 in su si può pagare con queste monete. Usa il @thm:dmn-strong con tre passi base, 8, 9 e 10, e passa da $n - 2$ a $n + 1$.
:::

::: exercise exr:dmn-binary {level=3}
Dimostra che ogni numero intero $n \ge 1$ è una somma di potenze distinte di 2, per esempio $13 = 8 + 4 + 1$. Usa il @thm:dmn-strong e la più grande potenza di 2 minore o uguale a $n$.
:::

::: exercise exr:dmn-fib-add {level=3}
Fissiamo $m \ge 1$ e poniamo $F_0 = 0$. Dimostra che $F_{m + n} = F_{m - 1}F_n + F_m F_{n + 1}$ per ogni $n \ge 1$. Prima verifica l'uguaglianza per $m = 3$ e $n = 4$.
:::

::: exercise exr:dmn-all-equal {level=3}
Trova l'errore. «Sia $P(n)$: se $a$ e $b$ sono numeri interi $\ge 1$ e il maggiore di essi è $n$, allora $a = b$. $P(1)$ è vero, poiché allora $a = b = 1$. Supponiamo $P(n)$ e sia il maggiore tra $a$ e $b$ uguale a $n + 1$. Allora il maggiore tra $a - 1$ e $b - 1$ è $n$, quindi $a - 1 = b - 1$ per $P(n)$, e quindi $a = b$. Quindi tutti i numeri interi sono uguali.»
:::

::: exercise exr:dmn-squares-bound {level=3}
Prova a dimostrare per induzione che $1 + \frac14 + \frac19 + \dots + \frac1{n^2} < 2$ e osserva perché il passo non funziona. Poi dimostra l'enunciato più forte $1 + \frac14 + \dots + \frac1{n^2} \le 2 - \frac1n$ per ogni $n \ge 1$.
:::

## Parliamone

1. Perché per i domino servono tutte e due le condizioni? Immagina una fila di domino per un enunciato falso con passo base vero, e per uno con passo induttivo vero.
2. L'induzione dimostra una formula ma non la trova. Da dove sono venute le formule di questo capitolo?
3. Nell'@exr:dmn-squares-bound l'enunciato più forte è più facile da dimostrare di quello più debole. Com'è possibile?
