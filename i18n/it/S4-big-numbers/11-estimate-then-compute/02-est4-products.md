---
title: Stimare i prodotti
source: content/S4-big-numbers/11-estimate-then-compute/02-est4-products.md
source_hash: "c64abb1b"
translator: agent
reviewed_by: ""
---

Torna ora nel teatro della @fig:est4-opening, con 38 righe di 24 sedili. Puoi stimare $38 \times 24$ in due modi.

## Un prodotto tra due prodotti

38 sta tra 30 e 40. 24 sta tra 20 e 30. Quindi il rettangolo dei sedili sta tra altri due rettangoli. Guarda la @fig:est4-between.

::: figure fig:est4-between {fig=s4-est4-between width=0.7}
Tre rettangoli con lo stesso vertice. Il rettangolo 30 per 20 (600) sta dentro il rettangolo 38 per 24 (912), che sta dentro il rettangolo 40 per 30 (1200).
:::

Il rettangolo 30 per 20 ha $30 \times 20 = 600$ quadratini. Sta dentro il rettangolo 38 per 24. Il rettangolo 38 per 24 sta dentro il rettangolo 40 per 30, che ha $40 \times 30 = 1200$ quadratini. Quindi $38 \times 24$ è più di 600 e meno di 1200.

::: proposition prop:est4-between (Un prodotto sta tra due prodotti)
Se rendi più piccoli tutti e due i fattori di un prodotto, il prodotto diventa più piccolo. Se rendi più grandi tutti e due i fattori, il prodotto diventa più grande. Quindi $30 \times 20 = 600$ è meno di $38 \times 24$, e $40 \times 30 = 1200$ è più di $38 \times 24$.
:::

::: proof (Perché funziona)
Un prodotto è il numero di quadratini in un rettangolo, come in S3, Capitolo 9. Nella @fig:est4-between, il rettangolo 30 per 20 sta dentro il rettangolo 38 per 24, quindi ha meno quadratini. Il rettangolo 38 per 24 sta dentro il rettangolo 40 per 30, quindi ha meno quadratini di quello. Lo stesso vale per due rettangoli qualsiasi, se uno è più stretto e più basso dell'altro.
:::

I due prodotti 600 e 1200 sono sicuri, ma sono lontani tra loro. La risposta di Ben, 912, sta tra i due. La risposta di Lan, 9120, no: quindi è sbagliata.

## Arrotonda ogni numero

Per una stima più vicina, arrotonda ogni numero alla decina più vicina: 38 è vicino a 40, e 24 è vicino a 20. Allora $40 \times 20 = 800$, come ha trovato Kim. Il prodotto esatto è 912.

Per numeri più grandi, arrotonda ogni numero in modo che abbia una sola cifra diversa da 0. Così puoi moltiplicare a mente, come nel Capitolo 4.

::: example ex:est4-product (Stima un prodotto grande)
Un camion trasporta 27 casse. Ogni cassa contiene 4836 chiodi. Quanti chiodi trasporta circa il camion?

*Risposta.* 4836 è vicino a 5000, e 27 è vicino a 30. Quindi il camion trasporta circa $5000 \times 30 = 150\,000$ chiodi. Il prodotto esatto è $4836 \times 27 = 130\,572$.
:::

La stima non dà le cifre giuste del prodotto. Ma mostra che la risposta ha 6 cifre ed è poco sopra $100\,000$. Non è $13\,000$ e non è un milione.

::: pitfall pit:est4-count-zeros (Conta tutti gli zeri)
Ben stima $5000 \times 30$. Trova $5 \times 3 = 15$ e scrive $15\,000$. Ma 5000 ha tre zeri e 30 ne ha uno. Quindi dopo 15 servono quattro zeri: $5000 \times 30 = 150\,000$. Con uno zero in più o in meno la stima diventa dieci volte troppo grande o troppo piccola.
:::

::: check chk:est4-products
1. Tra quali due prodotti di decine sta $47 \times 33$?
2. Stima $47 \times 33$ arrotondando ogni numero alla decina più vicina.
3. Stima $612 \times 48$.
:::
