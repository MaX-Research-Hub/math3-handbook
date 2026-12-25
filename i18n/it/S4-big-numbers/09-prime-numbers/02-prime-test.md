---
title: È primo?
source: content/S4-big-numbers/09-prime-numbers/02-prime-test.md
source_hash: "f0249a0c"
translator: agent
reviewed_by: ""
---

Per controllare un numero non ti servono le tessere. Le tessere formano 2 righe uguali proprio quando il numero si divide per 2 senza resto. Lo stesso vale per 3 righe, 4 righe e così via. Quindi per verificare se un numero è primo, prova a dividerlo per 2, per 3, per 4 e così via. Se una divisione non ha resto, il numero è composto. Se ogni divisione lascia un resto, il numero è primo.

## Prova il 29

Il 29 è primo? La @fig:prime-try-29 mostra tre prove con 29 gettoni.

::: figure fig:prime-try-29 {fig=s4-prime-try-29 width=1}
Ventinove gettoni in 2 righe, in 3 righe e in 5 righe. I cerchi vuoti sono i gettoni che avanzano: 1, 2 e 4.
:::

::: example ex:prime-29 (Il 29 è primo?)
Prova il 29 con le divisioni.

*Risposta.* $29 \div 2 = 14$ resto 1. $29 \div 3 = 9$ resto 2. $29 \div 4 = 7$ resto 1. $29 \div 5 = 5$ resto 4. Ora possiamo fermarci. In una coppia di divisori di 29, se uno è 6 o più, l'altro deve essere minore di 5, perché $6 \times 5 = 30$ è già più di 29. Abbiamo provato tutti quei numeri piccoli e nessuno va bene. Quindi gli unici divisori di 29 sono 1 e 29, e 29 è primo.
:::

Quando puoi fermarti? In una coppia di divisori, uno è piccolo e uno è grande, oppure sono uguali. Ti basta provare quello piccolo. Fermati quando il numero che provi, moltiplicato per sé stesso, è più grande del tuo numero. Per il 29, $5 \times 5 = 25$ è meno di 29, ma $6 \times 6 = 36$ è di più, quindi ti fermi dopo il 5.

::: example ex:prime-17-21 (17 e 21)
Il 17 è primo? Il 21 è primo?

*Risposta.* Per il 17: $17 \div 2 = 8$ resto 1, $17 \div 3 = 5$ resto 2, e $17 \div 4 = 4$ resto 1. Poi, $5 \times 5 = 25$ è più di 17, quindi fermati. Il numero 17 è primo. Per il 21: $21 \div 2 = 10$ resto 1, ma $21 \div 3 = 7$ senza resto. Quindi $21 = 3 \times 7$, e il 21 ha i divisori 1, 3, 7 e 21. È composto.
:::

## Numeri pari

Un numero pari è un numero che forma 2 righe uguali. La @fig:prime-even mostra i numeri pari da 4 a 12 in 2 righe.

::: figure fig:prime-even {fig=s4-prime-even width=1}
I numeri pari 4, 6, 8, 10 e 12, ciascuno in 2 righe. Ognuno è 2 volte un numero più grande di 1.
:::

::: proposition prop:prime-even (L'unico primo pari)
Il numero 2 è primo. Ogni numero pari più grande di 2 è composto. Quindi 2 è l'unico primo pari.
:::

::: proof (Perché funziona)
I divisori di 2 sono 1 e 2, quindi 2 è primo. Ora prendi un numero pari più grande di 2, per esempio 10. Forma 2 righe uguali, come nella @fig:prime-even. Ogni riga ha più di 1 tessera, perché il numero è più grande di 2. Quindi le tessere formano un rettangolo di 2 righe, e il numero ha anche il divisore 2. I suoi divisori sono almeno 1, 2 e il numero stesso, cioè più di due. Quindi è composto.
:::

Lo stesso ragionamento vale per il 5. Un numero più grande di 5 che finisce per 0 o per 5 è un multiplo di 5, quindi è composto. Per esempio, $35 = 5 \times 7$.

::: pitfall pit:prime-odd (Dispari non significa primo)
Ben dice che 9 è primo, perché è dispari. Ma $9 = 3 \times 3$: 9 tessere formano un quadrato di 3 righe da 3. Molti numeri dispari sono composti: 9, 15, 21, 25, 27 e altri. Per sapere se un numero dispari è primo, devi provare a dividerlo.
:::

::: check chk:prime-test
1. Il 23 è primo? Mostra come lo hai controllato.
2. Il 51 è primo? Suggerimento: prova con 3.
3. Senza fare divisioni, di' perché 74 non è primo.
:::
