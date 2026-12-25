---
title: Divisori e rettangoli
source: content/S4-big-numbers/08-factors-and-multiples/02-fmul-rectangles.md
source_hash: "0cfc894a"
translator: agent
reviewed_by: ""
---

In S3, Capitolo 4, hai incontrato i [[factor|fattori]]: in $3 \times 4 = 12$ i fattori sono 3 e 4. I numeri che possono fare da fattori in una moltiplicazione che dà 12 si chiamano divisori di 12. Ora trovi tutti i divisori di un numero con i rettangoli.

## I rettangoli di 24

Le 24 sedie di Kim si possono disporre in righe uguali in più modi. Pensa a ogni sedia come a una tessera quadrata. Allora ogni modo di disporre le sedie in righe uguali è un rettangolo di 24 tessere. La @fig:s4-fmul-rectangles mostra tutti i rettangoli.

::: figure fig:s4-fmul-rectangles {fig=s4-fmul-rectangles width=0.95}
Tutti i rettangoli di 24 tessere: 1 riga di 24, 2 righe di 12, 3 righe di 8 e 4 righe di 6.
:::

Ogni rettangolo dà una moltiplicazione: $1 \times 24$, $2 \times 12$, $3 \times 8$ e $4 \times 6$. Il numero delle righe e il numero di tessere in una riga sono i divisori di 24. Quindi i divisori di 24 sono 1, 2, 3, 4, 6, 8, 12 e 24.

Un divisore di 24 divide 24 senza resto. È un fattore di 24, cioè uno dei numeri di una moltiplicazione che dà 24. Le 5 righe di Ben non andavano bene, perché $24 \div 5 = 4$ resto 4. Quindi 5 non è un divisore di 24.

## Coppie di divisori

Due numeri che, moltiplicati, danno 24 sono una **coppia di divisori** di 24. Le coppie di divisori di 24 sono 1 e 24, 2 e 12, 3 e 8, e 4 e 6. Ogni coppia di divisori corrisponde a un rettangolo. Se giri il rettangolo di 4 righe di 6, ottieni 6 righe di 4. È lo stesso rettangolo, quindi 6 e 4 sono la stessa coppia di 4 e 6.

## Una moltiplicazione, due parole

La moltiplicazione $4 \times 6 = 24$ dice due cose:

- 4 e 6 sono divisori di 24;
- 24 è un multiplo di 4 e un multiplo di 6.

Quindi se 6 è un divisore di 24, allora 24 è un multiplo di 6. Il divisore è il numero più piccolo e il multiplo è il più grande, a meno che non siano lo stesso numero.

::: example ex:fmul-twenty (I rettangoli di 20)
Trova tutti i rettangoli di 20 tessere e tutti i divisori di 20.

*Risposta.* Prova con 1 riga, 2 righe, 3 righe, e così via. 1 riga di 20 va bene. 2 righe di 10 vanno bene. 3 righe no, perché $20 \div 3 = 6$ resto 2. 4 righe di 5 vanno bene. Il numero successivo, 5, è già nella coppia 4 e 5. Quindi i rettangoli sono $1 \times 20$, $2 \times 10$ e $4 \times 5$. I divisori di 20 sono 1, 2, 4, 5, 10 e 20.
:::

::: pitfall pit:fmul-long-row (Non dimenticare la riga lunga)
Lan elenca i divisori di 24 come 2, 3, 4, 6, 8 e 12. Ha dimenticato la riga lunga, $1 \times 24$. I numeri 1 e 24 sono sempre divisori di 24. Ogni numero naturale più grande di 1 ha almeno due divisori: 1 e il numero stesso.
:::

::: check chk:fmul-rectangles
1. Scrivi tutte le coppie di divisori di 15.
2. 7 è un divisore di 24? Spiega perché.
3. Un rettangolo di 30 tessere ha 5 righe. Quante tessere ci sono in ogni riga? Scrivi una coppia di divisori di 30.
:::
