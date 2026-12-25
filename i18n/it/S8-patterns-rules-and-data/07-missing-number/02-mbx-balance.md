---
title: Mantieni la bilancia in equilibrio
source: content/S8-patterns-rules-and-data/07-missing-number/02-mbx-balance.md
source_hash: "890b1c50"
translator: agent
reviewed_by: ""
---

La bilancia di Kim mostra che cosa significa il segno di uguale. Quando i due piatti hanno lo stesso peso, la bilancia è in equilibrio. Tutti i cubetti pesano uguale e ogni borsa contiene lo stesso numero segreto di cubetti. (Le borse vuote pesano quasi niente.)

Ora Kim mette 3 borse e 2 cubetti sciolti sul piatto sinistro, e 14 cubetti sul piatto destro. La bilancia è in equilibrio, come nella @fig:mbx-balance (a). Se una borsa contiene $\square$ cubetti, allora $3 \times \square + 2 = 14$. Ben toglie 2 cubetti da ogni lato, come in (b). Ogni lato è più leggero di 2 cubetti, quindi la bilancia resta in equilibrio, e $3 \times \square = 12$. Poi divide ogni lato in 3 parti uguali. Una borsa bilancia un terzo di 12 cubetti, che è 4 cubetti, come in (c). Quindi ogni borsa contiene 4 cubetti.

::: figure fig:mbx-balance {fig=s8-mbx-balance width=1}
Risolvi con una bilancia. (a) 3 borse e 2 cubetti bilanciano 14 cubetti. (b) Togli 2 cubetti da ogni lato: 3 borse bilanciano 12 cubetti. (c) Dividi ogni lato in 3 parti uguali: 1 borsa bilancia 4 cubetti.
:::

::: proposition prop:mbx-level (Mantieni la bilancia in equilibrio)
Quando i due lati sono uguali, restano uguali se:

- aggiungi lo stesso numero a entrambi i lati;
- togli lo stesso numero da entrambi i lati;
- moltiplichi entrambi i lati per lo stesso numero;
- dividi entrambi i lati per lo stesso numero, se non è 0.
:::

::: proof (Perché funziona)
I due lati sono lo stesso numero. Quando fai la stessa cosa allo stesso numero, ottieni sempre lo stesso risultato. Sulla bilancia, i due piatti restano con lo stesso peso se tutti e due guadagnano, o perdono, lo stesso peso.
:::

::: example ex:mbx-write (Da una bilancia a un'equazione)
Una bilancia ha 2 borse e 5 cubetti da una parte, e 17 cubetti dall'altra parte. L'equazione è $2 \times \square + 5 = 17$. Togli 5 da ogni lato: $2 \times \square = 12$. Fai la metà di ogni lato: $\square = 6$. Controlla: $2 \times 6 + 5 = 17$.
:::

::: example ex:mbx-both (Borse da entrambi i lati)
Sul piatto sinistro ci sono 5 borse e 1 cubetto. Sul piatto destro ci sono 2 borse e 13 cubetti. La bilancia è in equilibrio. Togli 2 borse da ogni lato: 3 borse e 1 cubetto bilanciano 13 cubetti. Togli 1 cubetto da ogni lato: 3 borse bilanciano 12 cubetti. Quindi ogni borsa contiene 4 cubetti. Controlla: $5 \times 4 + 1 = 21$ e $2 \times 4 + 13 = 21$. Far funzionare una macchina al contrario qui non basta, perché l'incognita è da entrambi i lati.
:::

::: pitfall pit:mbx-one-side (Cambiare un lato solo)
Ben toglie 2 cubetti dal piatto sinistro, ma non da quello destro. Ora il piatto destro è più pesante, e la bilancia si inclina, come nella @fig:mbx-tip. I lati non sono più uguali. Fai sempre la stessa cosa da entrambi i lati.
:::

::: figure fig:mbx-tip {fig=s8-mbx-tip width=0.56}
Ben toglie i 2 cubetti solo dal piatto sinistro. Il piatto destro ora è più pesante, e la bilancia si inclina.
:::

::: check chk:mbx-balance
1. 4 borse e 3 cubetti bilanciano 23 cubetti. Scrivi l'equazione e trova il numero di cubetti in una borsa.
2. 3 borse e 7 cubetti bilanciano 1 borsa e 15 cubetti. Quanti cubetti ci sono in una borsa?
3. Kim dice: «Metti 3 cubetti in più su ogni piatto di una bilancia in equilibrio. Resta in equilibrio.» Ha ragione? Spiega.
:::
