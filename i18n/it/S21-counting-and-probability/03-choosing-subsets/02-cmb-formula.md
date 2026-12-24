---
title: "Il numero delle combinazioni"
source: content/S21-counting-and-probability/03-choosing-subsets/02-cmb-formula.md
source_hash: "a78abeab"
translator: agent
reviewed_by: ""
---

Quando l'ordine non conta, scegliamo un sottoinsieme.

::: definition def:cmb-combination (Combinazione e coefficiente binomiale)
Sia $S$ un insieme di $n$ oggetti e sia $0 \le k \le n$. Il numero dei sottoinsiemi di $S$ con $k$ elementi si scrive $\binom{n}{k}$ e si legge «$n$ su $k$».
:::

Un sottoinsieme di $k$ elementi di $S$ è una **combinazione** di $k$ oggetti di $S$. Il numero $\binom{n}{k}$ è un **coefficiente binomiale**. Il nome viene dal Capitolo 5, dove questi numeri sono i coefficienti delle potenze del binomio $a + b$ (@thm:bnt-binomial).

Per esempio, le combinazioni di 2 oggetti di $\{A, B, C, D\}$ sono
$$ \{A, B\}, \ \{A, C\}, \ \{A, D\}, \ \{B, C\}, \ \{B, D\}, \ \{C, D\}, $$
quindi $\binom{4}{2} = 6$. Alcuni valori si vedono subito. C'è un solo sottoinsieme senza elementi, l'insieme vuoto, quindi $\binom{n}{0} = 1$. C'è un solo sottoinsieme con tutti gli $n$ elementi, quindi $\binom{n}{n} = 1$. Ci sono $n$ sottoinsiemi con un elemento, quindi $\binom{n}{1} = n$.

## La formula

::: theorem thm:cmb-formula (Numero di combinazioni)
Sia $0 \le k \le n$. Allora
$$ \binom{n}{k} = \frac{n (n - 1) \cdots (n - k + 1)}{k!} = \frac{n!}{k! \, (n - k)!}. $$
:::

::: proof
Contiamo in due modi le disposizioni di $k$ oggetti tra $n$. Per il @thm:pmn-some ce ne sono $\frac{n!}{(n - k)!}$.

Possiamo anche costruire ogni disposizione in due passi. Prima scegliamo l'insieme dei suoi $k$ oggetti: ci sono $\binom{n}{k}$ modi. Poi mettiamo in ordine i $k$ oggetti di questo insieme: ci sono $k!$ modi, per il @thm:pmn-orders. Ogni disposizione si ottiene da un solo insieme e da un solo ordine. Per il @thm:mpr-product ci sono $\binom{n}{k} \cdot k!$ disposizioni. Quindi
$$ \binom{n}{k} \cdot k! = \frac{n!}{(n - k)!}. $$
Dividiamo per $k!$. La prima forma del teorema segue dalla prima forma del @thm:pmn-some nello stesso modo.
:::

Per il primo club del capitolo, $\binom{10}{3} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 120$. Per calcolare $\binom{n}{k}$ a mano, usa la prima forma: scrivi $k$ fattori a partire da $n$ sopra la linea di frazione e $k!$ sotto, poi semplifica.

::: example ex:cmb-hands (Mani di carte)
Un mazzo ha 52 carte. Una mano di 5 carte è un insieme di 5 carte, perché non conta l'ordine in cui ricevi le carte. Quindi ci sono
$$ \binom{52}{5} = \frac{52 \cdot 51 \cdot 50 \cdot 49 \cdot 48}{5 \cdot 4 \cdot 3 \cdot 2 \cdot 1} = 2\,598\,960 $$
mani.
:::

::: example ex:cmb-lottery (Una lotteria)
In una lotteria, un giocatore segna 6 numeri tra 1 e 45. L'ordine in cui li segna non conta. Quindi ci sono $\binom{45}{6} = 8\,145\,060$ schedine diverse. Solo una ha tutti e 6 i numeri estratti.
:::

## Una seconda dimostrazione per corrispondenza

C'è un secondo modo di vedere la formula. Numera gli $n$ oggetti da 1 a $n$. Per ogni sottoinsieme, scrivi una stringa di $n$ lettere: la lettera $j$ è S se l'oggetto $j$ appartiene al sottoinsieme, e N se non ci appartiene. Questa è la corrispondenza della @sec:mpr-words. Un sottoinsieme di $k$ elementi dà una stringa con $k$ lettere S e $n - k$ lettere N, e ogni stringa così fatta viene da un solo sottoinsieme.

Per esempio, con 10 persone, il comitato formato dalle persone 2, 5 e 9 dà la stringa NSNNSNNNSN. Quindi i comitati di 3 persone tra 10 corrispondono alle stringhe con tre S e sette N. Per il @thm:pmn-repeats ci sono $\frac{10!}{3! \, 7!} = 120$ stringhe di questo tipo. In generale si ritrova $\binom{n}{k} = \frac{n!}{k! \, (n - k)!}$.

La corrispondenza funziona anche in senso inverso. Una stringa di $n$ lettere con $k$ lettere S è determinata quando si conoscono le $k$ posizioni delle lettere S. Ci sono $\binom{n}{k}$ modi per scegliere queste posizioni.

::: pitfall pit:cmb-no-cancel (Non calcolare i fattoriali grandi)
Per calcolare $\binom{52}{5}$, Sam digita $52!$ sulla calcolatrice, e la calcolatrice mostra un errore. Il numero $52!$ ha 68 cifre. I fattoriali $47!$ e $52!$ hanno in comune il fattore $47!$, che è enorme. Semplificalo prima e usa la prima forma del @thm:cmb-formula.
:::

::: check chk:cmb-formula
1. Elenca le combinazioni di 3 oggetti da $\{A, B, C, D\}$. Quante sono?
2. Calcola $\binom{8}{3}$ e $\binom{12}{2}$.
3. In quanti modi un'insegnante può scegliere 4 dei 20 studenti di una classe per una gita?
4. Quale sottoinsieme di $\{1, 2, \dots, 6\}$ corrisponde alla stringa SNNSSN? Quale stringa corrisponde a $\{2, 3\}$?
:::
