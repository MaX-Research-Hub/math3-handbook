---
title: "Scale, piastrelle e ritmi"
source: content/S20-sequences-and-series/07-recursion-fibonacci/03-rcs-counting.md
source_hash: "7a0212be"
translator: agent
reviewed_by: ""
---

I numeri di Fibonacci non servono solo a contare conigli. Contano anche i modi di costruire un oggetto con parti di dimensione 1 e di dimensione 2. Il metodo è ogni volta lo stesso: guarda la prima parte e usa i conteggi per gli oggetti più piccoli.

## Salire una scala

Una scala ha $n$ gradini. Puoi salire un gradino o due gradini alla volta. In quanti modi puoi salirla? Sia $c_n$ il numero di modi. Per $n = 4$, la @fig:rcs-stairs mostra tutti e cinque i modi.

::: figure fig:rcs-stairs {fig=s20-rcs-stairs width=0.95}
I cinque modi di salire quattro gradini con passetti da 1 e da 2: 1+1+1+1, 1+1+2, 1+2+1, 2+1+1 e 2+2. Gli archi mostrano i passetti.
:::

::: proposition prop:rcs-stairs (Passetti di uno e due)
Il numero di modi di salire $n$ gradini con passetti da 1 e da 2 è $c_n = F_{n+1}$.
:::

::: proof
Con un gradino c'è un solo modo, quindi $c_1 = 1$. Con due gradini ci sono due modi, 1+1 e 2, quindi $c_2 = 2$. Ora prendiamo $n + 2$ gradini e guardiamo il primo passetto. Se è 1, restano $n + 1$ gradini e ci sono $c_{n+1}$ modi di salirli. Se è 2, restano $n$ gradini, con $c_n$ modi. Ogni modo ha un primo passetto, quindi $c_{n+2} = c_{n+1} + c_n$. La successione $(F_{n+1})$ inizia con $F_2 = 1$ e $F_3 = 2$ e segue la stessa regola. Per la @prop:rcs-two-start, $c_n = F_{n+1}$ per ogni $n$.
:::

Quindi una scala di 10 gradini si può salire in $F_{11} = 89$ modi, e una di 20 gradini in $F_{21} = 10\,946$ modi.

::: pitfall pit:rcs-order (L'ordine conta)
Le salite 1+2 e 2+1 sono due modi diversi, perché i passetti seguono un ordine diverso. Se conti solo quanti passetti di ciascuna dimensione ci sono, ottieni una risposta diversa. Per quattro gradini le scelte di questo tipo sono tre (quattro 1, due 1 e un 2, due 2), non cinque.
:::

## Quadrati e domino

Lo stesso conteggio compare in un problema di piastrelle. Una striscia è alta 1 unità e lunga $n$ unità. La ricopri con quadrati $1 \times 1$ e domino $1 \times 2$, senza spazi vuoti e senza sovrapposizioni. Ogni rivestimento si legge da sinistra a destra come una salita di $n$ gradini: un quadrato è un passetto di 1 e un domino è un passetto di 2. Quindi ci sono $F_{n+1}$ rivestimenti della striscia. La @fig:rcs-tilings mostra gli otto rivestimenti di una striscia lunga 5.

::: figure fig:rcs-tilings {fig=s20-rcs-tilings width=0.65}
Gli $F_6 = 8$ rivestimenti di una striscia $1 \times 5$ con quadrati e domino. I cinque a sinistra iniziano con un quadrato, e i tre a destra iniziano con un domino.
:::

I rivestimenti rendono facili da vedere alcune identità. Taglia una striscia di lunghezza $m + n$ nel punto $m$. O il taglio cade tra due tessere, oppure passa in mezzo a un domino, come nella @fig:rcs-split.

::: figure fig:rcs-split {fig=s20-rcs-split width=0.9}
Una striscia di lunghezza $m + n$, qui con $m = 4$ e $n = 3$. A sinistra: il taglio in $m$ cade tra due tessere. A destra: un domino copre le celle $m$ e $m + 1$.
:::

Nel primo caso c'è un rivestimento di lunghezza $m$ seguito da un rivestimento di lunghezza $n$. Ce ne sono $F_{m+1} F_{n+1}$. Nel secondo caso, un domino copre le celle $m$ e $m + 1$, con un rivestimento di lunghezza $m - 1$ prima e un rivestimento di lunghezza $n - 1$ dopo. Ce ne sono $F_m F_n$. In tutto i rivestimenti di lunghezza $m + n$ sono $F_{m+n+1}$, quindi
$$ F_{m+n+1} = F_{m+1} F_{n+1} + F_m F_n. $$

::: example ex:rcs-split (Verificare il taglio)
Prendi $m = 4$ e $n = 3$. Il primo membro è $F_8 = 21$. Il secondo membro è $F_5 F_4 + F_4 F_3 = 5 \cdot 3 + 3 \cdot 2 = 15 + 6 = 21$. Prendi $m = n = 5$: allora $F_{11} = 89$ e $F_6^2 + F_5^2 = 64 + 25 = 89$.
:::

Con $m = n$ l'identità dice $F_{2n+1} = F_{n+1}^2 + F_n^2$. Quindi la somma dei quadrati di due numeri di Fibonacci vicini è ancora un numero di Fibonacci.

## Sillabe lunghe e brevi

I poeti in India contavano questi schemi molto prima di Leonardo. Nella poesia sanscrita una sillaba breve dura un tempo e una sillaba lunga ne dura due. Quanti ritmi riempiono un verso di $n$ tempi? È di nuovo il conteggio della scala, quindi la risposta è $F_{n+1}$. I dotti Virahanka (tra il 600 e l'800), Gopala (prima del 1135) e Hemacandra (intorno al 1150) diedero la regola secondo cui ogni conteggio è la somma dei due precedenti [@singh1985]. I numeri che chiamiamo numeri di Fibonacci sono molto anteriori al libro di Leonardo.

::: check chk:rcs-counting
1. Quanti modi ci sono per salire 6 gradini con passetti da 1 e da 2?
2. Elenca i tre rivestimenti di una striscia $1 \times 3$ con quadrati e domino.
3. Usa l'identità del taglio con $m = 6$ e $n = 4$ per calcolare $F_{11}$ a partire da numeri di Fibonacci più piccoli.
4. In una scala di 7 gradini, quante salite usano esattamente due passetti da 2?
:::
