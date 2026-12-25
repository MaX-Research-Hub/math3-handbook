---
title: La divisione in colonna
source: content/S4-big-numbers/06-long-division/02-ldiv-written.md
source_hash: "c75e2fab"
translator: agent
reviewed_by: ""
---

I blocchi mostrano perché la distribuzione funziona, ma occupano spazio e tempo. Ora scriviamo gli stessi passaggi. Ogni riga sulla carta è un passaggio con i blocchi.

## I nomi dei numeri

In $936 \div 6 = 156$, il numero che si divide, 936, è il **dividendo**. Il numero per cui si divide, 6, è il **divisore**. Il risultato, 156, è il **quoziente**. Quello che avanza alla fine è il resto, come in S3.

Scriviamo i calcoli come nella @fig:s4-ldiv-layout. Il divisore sta a sinistra di una parentesi. Il dividendo sta sotto una barra, e il quoziente va sopra la barra, una cifra per ogni posizione. Questo modo di dividere su carta si chiama **divisione in colonna**.

::: figure fig:s4-ldiv-layout {fig=s4-ldiv-layout width=0.75}
La divisione in colonna di 936 per 6. Il divisore 6 è a sinistra, il dividendo 936 è sotto la barra, e il quoziente 156 è sopra. Le righe sotto 936 sono i passaggi della distribuzione.
:::

## Quattro passaggi che si ripetono

Ecco $936 \div 6$ su carta. Confronta ogni passaggio con i blocchi nella @fig:s4-ldiv-share.

1. *Dividi.* 9 centinaia divise tra 6 danno 1 centinaio ciascuno. Scrivi 1 sopra il 9.
2. *Moltiplica.* $1 \times 6 = 6$. Scrivi 6 sotto il 9. Sono le centinaia che abbiamo distribuito.
3. *Sottrai.* $9 - 6 = 3$. Sono le 3 centinaia che restano.
4. *Abbassa.* Scrivi la cifra successiva, 3, accanto al 3 che resta. Ora abbiamo 33 decine, come con i blocchi.

Poi i quattro passaggi si ripetono. Dividi: 33 decine divise tra 6 danno 5 decine ciascuno, quindi scrivi 5 sopra il 3 di 936. Moltiplica: $5 \times 6 = 30$. Sottrai: $33 - 30 = 3$. Abbassa il 6: abbiamo 36 unità. Dividi ancora: $36 \div 6 = 6$, quindi scrivi 6 sopra il 6. Moltiplica: $6 \times 6 = 36$. Sottrai: $36 - 36 = 0$. Non ci sono più cifre da abbassare, quindi ci fermiamo. Il quoziente è 156 e il resto è 0.

La @fig:s4-ldiv-cycle mostra i quattro passaggi in cerchio.

::: figure fig:s4-ldiv-cycle {fig=s4-ldiv-cycle width=1}
I quattro passaggi di una divisione in colonna: dividi, moltiplica, sottrai e abbassa la cifra successiva. Poi dividi di nuovo. Quando non ci sono più cifre, fermati.
:::

::: proposition prop:ldiv-steps (I quattro passaggi)
Dividi, moltiplica, sottrai e abbassa la cifra successiva, e ripeti questi quattro passaggi finché non ci sono più cifre. Le cifre in alto formano il quoziente. Il numero che resta alla fine è il resto, ed è più piccolo del divisore.
:::

::: proof (Perché funziona)
Ogni giro dei quattro passaggi è una riga della @fig:s4-ldiv-share. Dividere è distribuire i blocchi di una posizione. Moltiplicare è contare i blocchi distribuiti. Sottrarre è trovare i blocchi che restano. Abbassare la cifra successiva è cambiare ciò che resta in blocchi della posizione successiva e aggiungere quelli che ci sono già. Quindi sulla carta succede quello che succede con i blocchi, e il risultato è lo stesso.
:::

## Altre due divisioni

::: example ex:ldiv-168-paper (Nessuna cifra sopra la prima)
Calcola $168 \div 7$ in colonna. Guarda la @fig:s4-ldiv-steps (a). 1 centinaio non basta per 7, quindi non scriviamo nessuna cifra sopra l'1. Cominciamo con 16 decine. Dividi: $16 \div 7 = 2$, perché $7 \times 2 = 14$ e $7 \times 3 = 21$ è troppo grande. Scrivi 2 sopra il 6. Moltiplica: 14. Sottrai: $16 - 14 = 2$. Abbassa l'8: 28. Dividi: $28 \div 7 = 4$. Moltiplica: 28. Sottrai: 0. Quindi $168 \div 7 = 24$.
:::

::: figure fig:s4-ldiv-steps {fig=s4-ldiv-steps width=0.85}
Due divisioni in colonna. (a) $168 \div 7 = 24$: nessuna cifra va sopra l'1. (b) $757 \div 4 = 189 \text{ r } 1$: l'1 in basso è il resto.
:::

::: example ex:ldiv-757-paper (Un resto alla fine)
Calcola $757 \div 4$ in colonna, come nella @fig:s4-ldiv-steps (b). Dividi: $7 \div 4 = 1$; moltiplica: 4; sottrai: 3; abbassa il 5: 35. Dividi: $35 \div 4 = 8$; moltiplica: 32; sottrai: 3; abbassa il 7: 37. Dividi: $37 \div 4 = 9$; moltiplica: 36; sottrai: 1. Non ci sono più cifre, quindi 1 è il resto: $757 \div 4 = 189 \text{ r } 1$.
:::

::: pitfall pit:ldiv-rest-too-big (Il resto deve essere più piccolo del divisore)
Lan calcola $757 \div 4$. Per le 35 decine scrive 7, perché $4 \times 7 = 28$. Allora $35 - 28 = 7$. Ma 7 decine bastano per dare un'altra decina a ciascuno dei 4 vassoi. Quando il numero dopo una sottrazione è uguale o più grande del divisore, la cifra in alto è troppo piccola. Qui la cifra deve essere 8.
:::

::: check chk:ldiv-written
1. Calcola $846 \div 6$ con la divisione in colonna. Di' quali sono il dividendo, il divisore e il quoziente.
2. Calcola $952 \div 7$.
3. Calcola $695 \div 4$. Qual è il resto?
:::
