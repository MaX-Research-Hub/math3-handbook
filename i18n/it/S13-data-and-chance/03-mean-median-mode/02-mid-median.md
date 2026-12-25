---
title: La mediana
source: content/S13-data-and-chance/03-mean-median-mode/02-mid-median.md
source_hash: "757a4f7f"
translator: agent
reviewed_by: ""
---

I sette amici di Mai le dicono quanti minuti hanno letto la sera prima: 12, 15, 9, 20, 14, 11 e 18. Lei vuole un solo numero per un «tempo tipico». Mette in ordine i tempi, dal più breve al più lungo: 9, 11, 12, 14, 15, 18, 20. Il tempo centrale è 14 minuti. Tre amici hanno letto meno, e tre hanno letto di più.

## Il valore centrale

::: definition def:mid-median (Mediana) {lean="none: the school name for the middle value of data in order, with the mean of the two middle values for an even number of values"}
Metti in ordine, dal più piccolo al più grande, i $n$ dati quantitativi. Quando $n$ è dispari, la **mediana** è il valore centrale, quello che occupa il posto $\dfrac{n + 1}{2}$. Quando $n$ è pari, la mediana è la media dei due valori centrali, che occupano i posti $\dfrac{n}{2}$ e $\dfrac{n}{2} + 1$.
:::

La @fig:mid-median mostra entrambi i casi. Con 7 valori, il posto centrale è $\dfrac{7 + 1}{2} = 4$, e la mediana è 14. Se un ottavo amico legge per 25 minuti, i due posti centrali sono 4 e 5, e la mediana è $(14 + 15) \div 2 = 14.5$.

::: figure fig:mid-median {fig=s13-mid-median width=0.95}
La mediana dei dati in ordine. (a) Con 7 valori, la mediana è il quarto valore, 14. (b) Con 8 valori, la mediana è la media del quarto e del quinto valore: 14.5.
:::

La mediana divide i dati in due metà. È la sua proprietà principale.

::: proposition prop:mid-half (La mediana divide i dati in due metà)
Al massimo metà dei dati è minore della mediana, e al massimo metà dei dati è maggiore della mediana.
:::

::: proof
Metti in ordine gli $n$ valori: $x_1 \leq x_2 \leq \cdots \leq x_n$. Sia $m$ la mediana.

Quando $n$ è dispari, $m$ è $x_p$ con $p = \dfrac{n + 1}{2}$. Un valore minore di $m$ viene prima del posto $p$, quindi ce ne sono al massimo $p - 1 = \dfrac{n - 1}{2}$. È meno della metà di $n$. Allo stesso modo, un valore maggiore di $m$ viene dopo il posto $p$, e ce ne sono al massimo $\dfrac{n - 1}{2}$.

Quando $n$ è pari, sia $p = \dfrac{n}{2}$. Allora $m$ è la media di $x_p$ e $x_{p+1}$, quindi $x_p \leq m \leq x_{p+1}$. Un valore minore di $m$ è minore di $x_{p+1}$, quindi viene prima del posto $p + 1$. Ci sono al massimo $p = \dfrac{n}{2}$ valori così. Allo stesso modo, un valore maggiore di $m$ viene dopo il posto $p$, e ce ne sono al massimo $\dfrac{n}{2}$.
:::

Quindi la mediana è un «centro» nel senso del contare: ha tanti valori a sinistra quanti a destra, o quasi. La media è un «centro» nel senso dell'equilibrio, come in S8.

## La mediana da una tabella delle frequenze

In una tabella delle frequenze, i valori sono già in ordine. Contiamo i posti, non le righe.

::: example ex:mid-goals-median (La mediana del numero di gol)
Trova la mediana dei gol nella @fig:mid-table.

Passo 1. Ci sono $n = 20$ partite, un numero pari. I due posti centrali sono 10 e 11.

Passo 2. Scendi lungo la tabella. Il valore 0 riempie i posti da 1 a 3. Il valore 1 riempie i posti da 4 a 9. Il valore 2 riempie i posti da 10 a 14.

Passo 3. I posti 10 e 11 contengono entrambi 2, quindi la mediana è $(2 + 2) \div 2 = 2$ gol.
:::

::: example ex:mid-not-median (Un controesempio: il centro della lista così com'è scritta)
Gli amici di Mai hanno dato i loro tempi nell'ordine 12, 15, 9, 20, 14, 11, 18. Il centro di questa lista è il quarto numero, 20. Ma 20 è il tempo più lungo, non quello centrale. La mediana è il centro dei dati in ordine. Senza ordinare, il «centro» dipende da chi ha parlato per primo.
:::

::: pitfall pit:mid-median-rows (La riga centrale di una tabella)
Ben trova la mediana della tabella dei gol prendendo la riga centrale, la riga dei 2 gol. Qui gli va bene per caso. Per una tabella con le righe 0: 10 partite, 1: 2 partite e 2: 1 partita, la riga centrale è 1. Ma la mediana è 0, perché 10 dei 13 valori sono 0. Conta i posti dei valori, non le righe.
:::

::: check chk:mid-median
1. Trova la mediana di 8, 3, 6, 10, 4.
2. Trova la mediana di 8, 3, 6, 10, 4, 7.
3. Una tabella delle frequenze dei numeri di scarpa dice: 36: 2 alunni, 37: 5, 38: 6, 39: 4, 40: 1. Trova la mediana.
4. La mediana di numeri interi può essere un numero che non è intero? Fai un esempio.
:::
