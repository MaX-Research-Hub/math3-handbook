---
title: Numeri quadrati e numeri triangolari
source: content/S8-patterns-rules-and-data/02-growing-patterns/04-grw-square-triangle.md
source_hash: "2a0261fa"
translator: agent
reviewed_by: ""
---

Kim mette dei punti in figure quadrate: 1 riga di 1 punto, 2 righe di 2 punti, 3 righe di 3 punti, e così via. La @fig:grw-squares mostra i primi quattro quadrati. Quando i punti formano un quadrato in questo modo, il loro numero è un **numero quadrato**. I numeri quadrati sono $1 \times 1 = 1$, $2 \times 2 = 4$, $3 \times 3 = 9$, $4 \times 4 = 16$, e così via.

::: figure fig:grw-squares {fig=s8-grw-squares width=1}
I numeri quadrati 1, 4, 9 e 16. I punti bianchi sono i punti che ogni passo aggiunge al passo precedente.
:::

Le differenze tra i numeri quadrati sono 3, 5, 7. Non sono uguali, quindi i numeri quadrati non seguono una regola del passo. Ma anche le differenze hanno una regolarità: sono i numeri dispari. I punti bianchi nella @fig:grw-squares mostrano perché.

::: proposition prop:grw-square-gaps (Le differenze tra i numeri quadrati)
Per passare dal quadrato di $n$ righe al quadrato di $n + 1$ righe, aggiungi $n + n + 1$ punti. Questo è sempre un numero dispari: 3, 5, 7, 9 e così via.
:::

::: proof (Perché funziona)
Prendi il quadrato di $n$ righe di $n$ punti. Metti una nuova riga di $n$ punti in alto e una nuova colonna di $n$ punti a destra. Un angolo resta vuoto, quindi aggiungi 1 punto in più. Hai aggiunto $n + n + 1$ punti. La parte $n + n$ è un numero pari, quindi uno in più dà un numero dispari.
:::

::: example ex:grw-odd-sums (Somma di numeri dispari)
Parti da 1 punto e aggiungi le differenze: $1 + 3 = 4$, $1 + 3 + 5 = 9$, $1 + 3 + 5 + 7 = 16$. La somma dei primi 10 numeri dispari è il 10º numero quadrato, $10 \times 10 = 100$.
:::

Ben mette dei punti a scala: una riga di 1 punto, poi 2 punti, poi 3 punti, e così via. Quando i punti formano una scala in questo modo, il loro numero è un **numero triangolare**. La @fig:grw-triangles (a) mostra 1, 3, 6 e 10. Ogni passo aggiunge una nuova riga con un punto in più della riga precedente.

::: figure fig:grw-triangles {fig=s8-grw-triangles width=1}
(a) I numeri triangolari 1, 3, 6 e 10; i punti bianchi sono la nuova riga. (b) Due scale di 4 righe riempiono un rettangolo di 5 punti per 4 punti.
:::

Per trovare il 10º numero triangolare, puoi sommare $1 + 2 + 3 + \dots + 10$. C'è un modo più veloce. La @fig:grw-triangles (b) mette insieme due scale di 4 righe. Riempiono un rettangolo di 4 righe di 5 punti: $4 \times 5 = 20$ punti. Una scala è la metà: $20 \div 2 = 10$.

::: proposition prop:grw-triangle (I numeri triangolari)
Il numero triangolare con $n$ righe è $n \times (n + 1) \div 2$.
:::

::: proof (Perché funziona)
Prendi due scale di $n$ righe. Gira la seconda e mettila accanto alla prima. Ora ogni riga ha $n + 1$ punti e ci sono $n$ righe. Quindi le due scale hanno $n \times (n + 1)$ punti, e una scala ne ha la metà.
:::

::: example ex:grw-tenth-triangle (Il 10º numero triangolare)
Il numero triangolare con 10 righe è $10 \times 11 \div 2 = 110 \div 2 = 55$. Quindi $1 + 2 + 3 + \dots + 10 = 55$.
:::

::: example ex:grw-cans (Una pila di barattoli)
Un negozio impila i barattoli a scala, con 1 barattolo in cima e uno in più in ogni riga più in basso. Una pila di 12 righe ha $12 \times 13 \div 2 = 78$ barattoli.
:::

::: pitfall pit:grw-square-step (I quadrati non salgono a salti uguali)
Ben dice: «I numeri quadrati cominciano con 1, 4, quindi salgono di 3. Il prossimo è 7.» Le differenze dei numeri quadrati crescono: 3, poi 5, poi 7. Controlla sempre più di una differenza prima di usare una regola del passo.
:::

::: check chk:grw-square-triangle
1. Scrivi i numeri quadrati da 1 a 100.
2. Qual è il 20º numero triangolare?
3. 50 è un numero triangolare? 36 è un numero triangolare? 36 è un numero quadrato?
:::
