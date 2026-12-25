---
title: Il migliaio più vicino
source: content/S4-big-numbers/03-rounding-big-numbers/02-rnd4-thousand.md
source_hash: "4a56c99e"
translator: agent
reviewed_by: ""
---

Il tabellone dello stadio mostrava $24\,873$. Il giornale ha scritto $25\,000$. Ha arrotondato al migliaio più vicino.

## Sulla linea dei numeri

$24\,873$ sta tra due migliaia: $24\,000$ e $25\,000$. La @fig:s4-rnd4-thousand mostra questo pezzo di linea dei numeri, con una tacca per ogni centinaio.

::: figure fig:s4-rnd4-thousand {fig=s4-rnd4-thousand width=1}
La linea dei numeri da $24\,000$ a $25\,000$. Il punto medio, $24\,500$, è tratteggiato. $24\,873$ dista 873 da $24\,000$ e 127 da $25\,000$.
:::

$24\,873$ dista 873 da $24\,000$ e solo 127 da $25\,000$. Quindi $25\,000$ è il migliaio più vicino. Il punto medio è $24\,500$, e $24\,873$ lo supera. Quindi $24\,873$ arrotondato al migliaio più vicino dà $25\,000$.

## Guarda la cifra successiva

Non serve disegnare ogni volta una linea dei numeri. Le cifre ti dicono se un numero è prima o dopo il punto medio. Per arrotondare al migliaio più vicino, guarda la cifra delle centinaia. In $24\,873$ è 8. Il numero è $24\,000 + 873$, e 873 è più di 500. Quindi il numero è dopo il punto medio.

::: proposition prop:rnd4-next-digit (Guarda la cifra successiva)
Per arrotondare un numero a una posizione, guarda la cifra alla sua destra. Se è 0, 1, 2, 3 o 4, arrotonda per difetto: la cifra della posizione di arrotondamento resta com'è. Se è 5, 6, 7, 8 o 9, arrotonda per eccesso: aggiungi uno alla cifra della posizione di arrotondamento. In entrambi i casi, tutte le cifre a destra della posizione di arrotondamento diventano 0.
:::

::: proof (Perché funziona)
Prendiamo il migliaio più vicino. Le cifre a destra del posto delle migliaia formano la parte del numero che supera il migliaio inferiore. In $24\,873$ questa parte è 873. Il punto medio supera di 500 il migliaio inferiore. Se la cifra delle centinaia è 4 o meno, la parte è al massimo 499, quindi è prima del punto medio e il migliaio inferiore è più vicino. Se la cifra delle centinaia è 5 o più, la parte è 500 o più, quindi il numero è al punto medio o oltre, e si arrotonda per eccesso. Per qualsiasi altra posizione, il ragionamento è lo stesso con quella posizione al posto delle migliaia.
:::

La @fig:s4-rnd4-steps mostra i passaggi per $24\,873$. *Trova la posizione*: la cifra delle migliaia è 4. *Guarda a destra*: la cifra successiva è 8, che è 5 o più. *Arrotonda per eccesso*: il 4 diventa 5, e le cifre alla sua destra diventano 0. La risposta è $25\,000$.

::: figure fig:s4-rnd4-steps {fig=s4-rnd4-steps width=1}
Tre passaggi per arrotondare $24\,873$ al migliaio più vicino. Trova la cifra delle migliaia, 4. Guarda la cifra alla sua destra, 8. Arrotonda per eccesso: $25\,000$.
:::

::: example ex:rnd4-thousands (Arrotonda al migliaio più vicino)
Arrotonda 6499, 6500 e $38\,207$ al migliaio più vicino.

*Risposta.* In 6499 la cifra delle centinaia è 4, quindi arrotonda per difetto: 6000. In 6500 la cifra delle centinaia è 5, quindi arrotonda per eccesso: 7000. I due numeri sono vicini tra loro, ma 6500 è il punto medio, e il punto medio si arrotonda per eccesso. In $38\,207$ la cifra delle centinaia è 2, quindi arrotonda per difetto: $38\,000$.
:::

::: pitfall pit:rnd4-keep-zeros (Mantieni gli zeri)
Lan arrotonda $24\,873$ al migliaio più vicino e scrive 25. Ma 25 è venticinque, non venticinquemila. Le cifre a destra della posizione di arrotondamento diventano 0, e restano nel numero: $25\,000$.
:::

::: check chk:rnd4-thousand
1. Arrotonda 3608, 3499 e $12\,750$ al migliaio più vicino.
2. Per arrotondare al migliaio più vicino, quale cifra guardi?
3. Ben dice che 8501 arrotondato al migliaio più vicino dà 8000. Ha ragione?
:::
