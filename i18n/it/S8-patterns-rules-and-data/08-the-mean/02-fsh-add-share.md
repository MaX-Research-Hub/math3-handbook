---
title: Somma e poi dividi
source: content/S8-patterns-rules-and-data/08-the-mean/02-fsh-add-share.md
source_hash: "df5e2f7a"
translator: agent
reviewed_by: ""
---

Pareggiare le torri è lento quando sono alte. C'è un modo più veloce. Quando Ben sposta un cubetto, il numero totale di cubetti non cambia. Quindi metti tutti i cubetti insieme e dividili in parti uguali. Per le mele: $7 + 3 + 6 + 4 = 20$, e $20 \div 4 = 5$.

::: proposition prop:fsh-mean (Somma e poi dividi)
Per trovare la media di un elenco di numeri, sommali e dividi la somma per quanti sono i numeri:
$$\text{media} = \text{somma} \div \text{quanti sono i numeri}.$$
Quindi la somma è la media moltiplicata per quanti sono i numeri.
:::

::: proof (Perché funziona)
Quando pareggi le torri, ogni spostamento prende un cubetto da una torre e lo mette su un'altra. Il numero totale di cubetti resta uguale. Alla fine, tutte le torri hanno la stessa altezza e insieme contengono il totale. Quindi ognuna contiene il totale diviso per il numero di torri. Quell'altezza è la media.
:::

::: example ex:fsh-spelling (Verdi di ortografia)
I punteggi di Ben in cinque verifiche di ortografia sono 8, 6, 9, 7 e 10. La somma è $8 + 6 + 9 + 7 + 10 = 40$. Ci sono 5 punteggi, quindi la media è $40 \div 5 = 8$.
:::

::: example ex:fsh-decimal (Una media che non è un numero intero)
Cinque famiglie hanno 1, 2, 2, 0 e 3 figli. La somma è 8, e ci sono 5 famiglie, quindi la media è $8 \div 5 = 1.6$ figli. Nessuna famiglia ha 1.6 figli, ma la media è comunque una parte giusta: 8 figli divisi tra 5 famiglie.
:::

Guarda i gol della squadra di Ben in cinque partite, nella @fig:fsh-goals. Nella partita 2 la squadra non ha fatto gol, quindi la sua torre non ha cubetti.

::: figure fig:fsh-goals {fig=s8-fsh-goals width=0.66}
I gol in cinque partite: 2, 0, 3, 1 e 4. La media è 2, indicata dalla linea tratteggiata. La partita 2 non ha torre, ma conta comunque.
:::

::: pitfall pit:fsh-zero (Dimenticare uno zero)
Kim somma i gol: $2 + 0 + 3 + 1 + 4 = 10$. Poi conta solo le 4 torri che vede e ottiene $10 \div 4 = 2.5$. Ma le partite erano 5. Una partita con 0 gol è comunque una partita. La media è $10 \div 5 = 2$ gol.
:::

::: check chk:fsh-add-share
1. Trova la media di 12, 15, 9 e 16.
2. Kim legge per 20, 35, 0, 25 e 30 minuti in cinque giorni. Quanto legge in media al giorno?
3. Trova la media di 3, 4 e 4. È un numero intero?
:::
