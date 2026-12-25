---
title: Multipli
source: content/S4-big-numbers/08-factors-and-multiples/01-fmul-multiples.md
source_hash: "11b51fce"
translator: agent
reviewed_by: ""
---

Conta di 6 in 6 partendo da 6: 6, 12, 18, 24, 30, e così via. In questa sezione dai un nome a questi numeri e impari a riconoscere se un numero è uno di loro.

## Salti di 6

Ben parte da 0 sulla linea dei numeri e fa salti di 6. La @fig:s4-fmul-hops mostra dove arriva.

::: figure fig:s4-fmul-hops {fig=s4-fmul-hops width=0.9}
Salti di 6 da 0. Si arriva a 6, 12, 18, 24, 30 e 36.
:::

Ben arriva a $1 \times 6 = 6$, $2 \times 6 = 12$, $3 \times 6 = 18$, $4 \times 6 = 24$ e $5 \times 6 = 30$. Questi numeri sono i **multipli** di 6. Un multiplo di 6 è 6 volte un numero naturale. I primi cinque multipli di 6 sono 6, 12, 18, 24 e 30. L'elenco non finisce: Ben può sempre fare un altro salto.

I multipli di 2 sono 2, 4, 6, 8, 10, e così via. Li conosci già: sono i numeri pari. I multipli di 10 sono 10, 20, 30, 40, e così via.

## È un multiplo?

La @fig:s4-fmul-rows mostra 3 righe di 6 gettoni. Ci sono 18 gettoni, quindi 18 è 3 volte 6. Questo ti dice che 18 è un multiplo di 6. Ti dice anche che 18 è un multiplo di 3, perché 18 è 6 volte 3.

::: figure fig:s4-fmul-rows {fig=s4-fmul-rows width=0.6}
3 righe di 6 gettoni formano 18. Quindi 18 è un multiplo di 6 e un multiplo di 3.
:::

20 è un multiplo di 6? Dividi: $20 \div 6 = 3$ resto 2. Tre salti di 6 portano a 18, e il salto successivo supera 20 e arriva a 24. Quindi 20 non è un multiplo di 6. Un numero è un multiplo di 6 quando lo dividi per 6 e il resto è 0.

::: example ex:fmul-is-multiple (Multiplo o non multiplo?)
42 è un multiplo di 7? 50 è un multiplo di 8?

*Risposta.* $6 \times 7 = 42$, quindi 42 è un multiplo di 7. Per 50, $6 \times 8 = 48$ e $7 \times 8 = 56$. Il numero 50 sta in mezzo, e $50 \div 8 = 6$ resto 2. Quindi 50 non è un multiplo di 8.
:::

## Due multipli insieme

Kim ha 12 adesivi e Lan ne ha 18. Tutti e due i numeri sono multipli di 6. Insieme hanno 30 adesivi, e anche 30 è un multiplo di 6. Succede sempre così.

::: proposition prop:fmul-add-multiples (Somma di due multipli)
Se sommi due multipli di un numero, la somma è un multiplo di quel numero.
:::

::: proof (Perché funziona)
Guarda la @fig:s4-fmul-sum. 12 è 2 righe di 6 e 18 è 3 righe di 6. Metti insieme le righe. Ottieni $2 + 3 = 5$ righe di 6, e questo è $5 \times 6 = 30$. Allo stesso modo, se metti insieme delle righe di 6 con altre righe di 6, quante che siano, ottieni sempre righe di 6.
:::

::: figure fig:s4-fmul-sum {fig=s4-fmul-sum width=0.6}
2 righe di 6 (12 gettoni pieni) e 3 righe di 6 (18 gettoni vuoti) insieme formano 5 righe di 6, che è 30.
:::

::: pitfall pit:fmul-smaller (I multipli non sono più piccoli)
Ben dice che 2 e 3 sono multipli di 6, perché $6 \div 3 = 2$. Ma i multipli di 6 sono i numeri a cui si arriva con salti di 6: 6, 12, 18, e così via. Nessun multiplo di 6 è minore di 6. Il multiplo più piccolo di 6 è 6 stesso, perché $1 \times 6 = 6$.
:::

::: check chk:fmul-multiples
1. Scrivi i primi cinque multipli di 7.
2. 45 è un multiplo di 5? È un multiplo di 6?
3. Kim ha 24 carte e Lan ne ha 16. Tutti e due i numeri sono multipli di 8. Senza sommare, di' se il totale è un multiplo di 8.
:::
