---
title: "Le righe del triangolo"
source: content/S21-counting-and-probability/04-pascals-triangle/01-pas-rows.md
source_hash: "f7786f7a"
translator: agent
reviewed_by: ""
---

Mettiamo i coefficienti binomiali in una tabella. Numeriamo le righe a partire da 0 e, in ogni riga, numeriamo le posizioni a partire da 0.

::: definition def:pas-triangle (Il triangolo di Tartaglia)
Il **triangolo di Tartaglia** è la tabella dei coefficienti binomiali in cui la riga $n$ contiene gli $n + 1$ numeri
$$ \binom{n}{0}, \ \binom{n}{1}, \ \binom{n}{2}, \ \dots, \ \binom{n}{n}. $$
Il numero nella posizione $k$ della riga $n$ è $\binom{n}{k}$. Scriviamo ogni riga sotto la precedente, con i centri di tutte le righe su una stessa linea verticale.
:::

Quindi la riga 0 è $\binom{0}{0} = 1$, la riga 1 è $1, 1$ e la riga 4 è $\binom{4}{0}, \dots, \binom{4}{4} = 1, 4, 6, 4, 1$. La @fig:pas-opening mostra le righe da 0 a 7. In quella figura abbiamo costruito le righe facendo somme. La @sec:pas-rule dimostra che le somme danno i coefficienti binomiali.

## Che cosa mostrano le righe

I fatti del Capitolo 3 diventano regolarità delle righe.

1. Ogni riga inizia e finisce con 1, perché $\binom{n}{0} = \binom{n}{n} = 1$. C'è un solo modo di non scegliere niente e un solo modo di scegliere tutti gli oggetti.
2. Ogni riga si legge allo stesso modo da sinistra a destra e da destra a sinistra, perché $\binom{n}{k} = \binom{n}{n - k}$ (@thm:cmb-symmetry). La linea verticale per il vertice è un asse di simmetria del triangolo.
3. Il numero nella posizione 1 della riga $n$ è $\binom{n}{1} = n$, cioè il numero della riga.
4. I numeri nella posizione 2 sono $\binom{2}{2}, \binom{3}{2}, \binom{4}{2}, \dots = 1, 3, 6, 10, 15, \dots$. Questi sono i [[triangle-number|numeri triangolari]], perché $\binom{n}{2} = \frac{n (n - 1)}{2}$.
5. La somma della riga $n$ è $2^n$ (@cor:cmb-sum).

::: example ex:pas-row-sums (Le somme delle righe)
Le somme delle righe da 0 a 6 sono
$$ 1, \quad 1 + 1 = 2, \quad 1 + 2 + 1 = 4, \quad 8, \quad 16, \quad 32, \quad 1 + 6 + 15 + 20 + 15 + 6 + 1 = 64. $$
Ogni somma è il doppio della somma precedente. La @sec:pas-rule spiega perché: ogni numero di una riga contribuisce a due numeri della riga successiva.
:::

::: example ex:pas-middle (Il centro di una riga)
La riga 8 è $1, 8, 28, 56, 70, 56, 28, 8, 1$. Ha 9 numeri, quindi ha un numero al centro, $\binom{8}{4} = 70$. La riga 7 ha 8 numeri, e al centro ci sono due numeri uguali, $\binom{7}{3} = \binom{7}{4} = 35$. In ogni riga i numeri crescono fino al centro e poi decrescono (@exr:pas-increase).
:::

::: pitfall pit:pas-count-from-zero (Le righe partono dalla riga 0)
La riga in cima è la riga 0 e la prima posizione di una riga è la posizione 0. Quindi la sesta riga dalla cima è la riga 5, e il terzo numero della riga 6 è $\binom{6}{2} = 15$, non $\binom{6}{3} = 20$. La riga $n$ ha $n + 1$ numeri.
:::

::: check chk:pas-rows
1. Scrivi la riga 6 con la formula del @thm:cmb-formula.
2. Quale riga ha 12 come secondo numero? Scrivi i primi tre numeri di quella riga.
3. Qual è la somma della riga 9?
4. In quali posizioni della riga 7 si trova il numero 21?
:::
