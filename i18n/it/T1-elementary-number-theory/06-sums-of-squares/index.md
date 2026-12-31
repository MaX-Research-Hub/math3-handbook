---
title: Somme di due e di quattro quadrati
source: content/T1-elementary-number-theory/06-sums-of-squares/index.md
source_hash: "13a62d4b"
translator: agent
reviewed_by: ""
---

Quali numeri sono somme di due quadrati? Il numero 5 è $2^2 + 1^2$, e 25 è sia $5^2 + 0^2$ sia $4^2 + 3^2$. Il numero 3 non è una somma di due quadrati, e nemmeno 21 lo è. Ogni modo di scrivere $n = x^2 + y^2$ è un punto a coordinate intere sulla circonferenza di raggio $\sqrt n$, come nella @fig:sqs-opening.

::: figure fig:sqs-opening {fig=t1-sqs-opening width=0.95}
I punti a coordinate intere sulle circonferenze $x^2 + y^2 = n$ per $n = 5$, $25$ e $65$. I segni e l'ordine contano, quindi $5 = (\pm 2)^2 + (\pm 1)^2 = (\pm 1)^2 + (\pm 2)^2$ dà 8 punti.
:::

Fermat trovò la risposta per i primi nel 1640: un primo dispari è una somma di due quadrati esattamente quando dà resto 1 nella divisione per 4. In questo capitolo dimostriamo la sua affermazione due volte, una volta con il principio dei cassetti e una volta con una singola involuzione. Poi troviamo tutte le somme di due quadrati, contiamo i punti su ogni circonferenza con i numeri gaussiani $a + bi$, e dimostriamo il teorema di Lagrange: ogni intero positivo è una somma di quattro quadrati. Concludiamo con tre quadrati e con il problema di Waring per cubi e potenze superiori.

## Obiettivi

Dopo questo capitolo potrai:

- decidere se $n$ è una somma di due quadrati dalla sua scomposizione, e contare i modi;
- scrivere un primo $p \equiv 1 \pmod 4$ come $x^2 + y^2$ rapidamente, a partire da una radice quadrata di $-1$ modulo $p$;
- dividere con resto in $\mathbb{Z}[i]$, applicarvi l'algoritmo di Euclide ed elencare i primi gaussiani;
- dimostrare che ogni intero positivo è una somma di quattro quadrati, e che $4^a(8b + 7)$ non è una somma di tre;
- enunciare il problema di Waring e i valori $g(2) = 4$, $g(3) = 9$ e $g(4) = 19$.

## Prerequisiti

Da F1 ti servono [[prime|primi]], [[congruence|congruenze]], il [[euclid-lemma|lemma di Euclide]] e la sua dimostrazione con l'[[bezout-identity|identità di Bézout]], il [[fundamental-theorem-of-arithmetic|teorema fondamentale dell'aritmetica]], e il [[pigeonhole-principle|principio dei cassetti]] (@cor:card-pigeonhole). Dal Capitolo 3 ti serve il fatto che $-1$ è un quadrato modulo un primo dispari $p$ esattamente quando $p \equiv 1 \pmod 4$ (@sec:qres-minus-one-two), e il criterio di Eulero (@thm:qres-euler-criterion). La @sec:sqs-gaussian usa i numeri complessi $a + bi$ e il loro valore assoluto dalla scuola.
