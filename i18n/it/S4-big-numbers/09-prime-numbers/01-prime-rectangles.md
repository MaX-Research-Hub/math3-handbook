---
title: Numeri con un solo rettangolo
source: content/S4-big-numbers/09-prime-numbers/01-prime-rectangles.md
source_hash: "aaa51f03"
translator: agent
reviewed_by: ""
---

Prendi 12 tessere e forma un rettangolo. Puoi fare 1 riga di 12, 2 righe di 6 oppure 3 righe di 4. Puoi anche fare 4 righe di 3, ma è lo stesso rettangolo di 3 righe di 4 girato di un quarto, quindi lo contiamo una volta sola. La @fig:prime-rect-12 mostra i tre rettangoli.

::: figure fig:prime-rect-12 {fig=s4-prime-rect-12 width=1}
I tre rettangoli di 12 tessere: 1 riga di 12, 2 righe di 6 e 3 righe di 4.
:::

## Rettangoli e divisori

Ogni rettangolo dà una moltiplicazione: $1 \times 12 = 12$, $2 \times 6 = 12$ e $3 \times 4 = 12$. Il numero di righe e il numero di tessere in una riga sono divisori di 12. Ricorda dal Capitolo 8: un divisore di 12 è un numero naturale che divide 12 senza resto. Due divisori che, moltiplicati, danno 12 formano una coppia di divisori, e ogni coppia di divisori è un rettangolo.

Quindi i rettangoli mostrano tutti i divisori di 12: 1, 2, 3, 4, 6 e 12. Ogni rettangolo dà due divisori, le righe e la lunghezza di una riga. Con le tessere si vede senza fare nessuna divisione.

::: example ex:prime-factors-18 (I rettangoli di 18)
Trova tutti i rettangoli di 18 tessere e tutti i divisori di 18.

*Risposta.* Prova con 1 riga, 2 righe, 3 righe e così via. 1 riga di 18 va bene. 2 righe di 9 vanno bene, perché $2 \times 9 = 18$. 3 righe di 6 vanno bene. 4 righe no, perché $4 \times 4 = 16$ e $4 \times 5 = 20$. Nemmeno 5 righe vanno bene. 6 righe di 3 sono 3 righe di 6 girate, quindi possiamo fermarci. I rettangoli sono $1 \times 18$, $2 \times 9$ e $3 \times 6$, e i divisori sono 1, 2, 3, 6, 9 e 18.
:::

## Un solo rettangolo

Ora fai lo stesso per ogni numero da 1 a 12. La @fig:prime-table mostra tutti i rettangoli.

::: figure fig:prime-table {fig=s4-prime-table width=1}
I rettangoli da 1 a 12 tessere. I numeri colorati 2, 3, 5, 7 e 11 formano un solo rettangolo, una riga sola. Il numero 1 è una tessera sola.
:::

Alcuni numeri formano due o tre rettangoli. Invece 2, 3, 5, 7 e 11 ne formano solo uno: una riga sola. Questi numeri hanno solo due divisori, 1 e il numero stesso. Sette tessere possono formare solo 1 riga di 7, quindi i divisori di 7 sono 1 e 7.

Un **numero primo** è un numero naturale che ha esattamente due divisori: 1 e il numero stesso. Le sue tessere formano un solo rettangolo, una riga sola. Quindi 2, 3, 5, 7 e 11 sono numeri primi. Spesso, per far prima, diciamo «un primo».

Un **numero composto** è un numero naturale più grande di 1 che ha più di due divisori. Le sue tessere formano un rettangolo con 2 righe o più. Quindi 4, 6, 8, 9, 10 e 12 sono numeri composti. Un numero composto si scompone in un prodotto di due numeri più piccoli, come $9 = 3 \times 3$. Un numero primo non si scompone in questo modo.

::: example ex:prime-sort (Primo o composto?)
13 è primo o composto? E 15?

*Risposta.* Per 13, prova 2 righe, 3 righe, 4 righe, 5 righe e 6 righe. Ogni volta avanzano delle tessere: $13 = 2 \times 6 + 1$, $13 = 3 \times 4 + 1$, e così via. Poi, per 7 righe di 2 servirebbero 14 tessere, che sono troppe. Quindi con 7 righe o più ogni riga può avere 1 tessera sola, ed è la riga lunga girata. Quindi 13 forma solo 1 riga di 13, e i suoi divisori sono 1 e 13. È primo. Per 15, 3 righe di 5 vanno bene, perché $3 \times 5 = 15$. Quindi 15 ha i divisori 1, 3, 5 e 15. È composto.
:::

## E il numero 1?

Anche una tessera sola forma un rettangolo: un quadratino. Allora 1 è un numero primo? No. Il numero 1 ha un solo divisore, il numero 1 stesso. Un numero primo deve avere esattamente due divisori, due numeri diversi, e 1 non li ha. Quindi 1 non è primo e non è nemmeno composto. Sta in un gruppo tutto suo.

::: pitfall pit:prime-one (1 non è un primo)
Kim dice che 1 è primo, perché non ha divisori oltre a 1 e sé stesso. Ma per 1, «1 e sé stesso» è lo stesso numero, quindi 1 ha un solo divisore. Un primo ha esattamente due divisori diversi. Il più piccolo primo è 2.
:::

Quindi ogni numero naturale più grande di 1 è primo oppure composto. Forma un solo rettangolo, oppure più di uno.

::: check chk:prime-rectangles
1. Disegna tutti i rettangoli di 10 tessere. Scrivi i divisori di 10.
2. Quali di questi numeri sono primi: 4, 5, 9, 11?
3. Perché 1 non è un numero primo?
:::
