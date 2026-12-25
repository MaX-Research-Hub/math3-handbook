---
title: Un modo breve per scrivere una regola
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/03-ltr-short.md
source_hash: "8c37128a"
translator: agent
reviewed_by: ""
---

I matematici scrivono $3 \times n$ in modo più breve: $3n$. Un numero scritto accanto a una lettera vuol dire che li moltiplichi. Quindi la regola degli stecchini è $3n + 1$ e la regola delle croci è $4n + 1$.

Il numero viene prima: scriviamo $3n$, non $n3$. Poiché $n \times 3 = 3 \times n$, la forma breve $3n$ va bene in entrambi i casi.

::: example ex:ltr-short-forms (Forme brevi)
$5 \times n$ è $5n$. $n \times 7$ è $7n$. $2 \times n + 9$ è $2n + 9$. $1 \times n$ si scrive $n$.
:::

La @fig:ltr-cups mostra che cosa significa $3n + 1$ con i gettoni. Ogni bicchiere ha $n$ gettoni, e ci sono 3 bicchieri e 1 gettone in più. Non puoi vedere dentro i bicchieri, quindi $n$ può essere qualsiasi numero. Quando ogni bicchiere ha 2 gettoni, ci sono $3 \times 2 + 1 = 7$ gettoni. Quando ogni bicchiere ha 5 gettoni, ci sono $3 \times 5 + 1 = 16$.

::: figure fig:ltr-cups {fig=s8-ltr-cups width=1}
$3n + 1$ con i bicchieri. (a) 3 bicchieri di $n$ gettoni e 1 gettone in più. (b) Con $n = 2$: 7 gettoni. (c) Con $n = 5$: 16 gettoni.
:::

::: example ex:ltr-three-times (Tre volte lo stesso numero)
$n + n + n$ è tre bicchieri di $n$, quindi $n + n + n = 3n$. Allo stesso modo, $n + n = 2n$.
:::

::: pitfall pit:ltr-digits (3n non è un numero di due cifre)
Con $n = 5$, Ben legge $3n$ come 35. Ma $3n$ significa $3 \times n$, quindi $3n$ è $3 \times 5 = 15$. Le due cifre di 35 stanno per 3 decine e 5 unità. In $3n$, il 3 e la $n$ si moltiplicano.
:::

L'ordine delle parti di una somma non cambia il risultato. Quindi $3n + 1$ e $1 + 3n$ sono la stessa regola. Il modo in cui Ben vede gli stecchini, «uno stecchino e 3 per ogni quadrato», è $1 + 3n$, e anche questa regola dà 301 al passo 100.

::: check chk:ltr-short
1. Scrivi in forma breve: $8 \times n + 1$, $n \times 4$, $n + n + n + n$.
2. Calcola $7n$ e $7n + 3$ con $n = 6$.
3. Kim dice che $2n$ con $n = 4$ è 24. Ha ragione?
:::
