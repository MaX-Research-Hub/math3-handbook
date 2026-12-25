---
title: Distribuisci le centinaia, le decine e le unità
source: content/S4-big-numbers/06-long-division/01-ldiv-share.md
source_hash: "05df1910"
translator: agent
reviewed_by: ""
---

In S3 hai distribuito dei gettoni tra alcuni bambini, uno alla volta. Hai anche imparato le divisioni delle tabelline, come $36 \div 6 = 6$. Ma distribuire 936 gettoni uno alla volta richiede molto tempo. I blocchi in base dieci sono più veloci: distribuiamo un centinaio alla volta, poi una decina alla volta, poi un'unità alla volta.

## Comincia dai blocchi più grandi

Kim distribuisce 936 tra 6 vassoi. Comincia dai blocchi più grandi, le centinaia. La @fig:s4-ldiv-share mostra i tre passaggi.

- *Centinaia.* Ci sono 9 centinaia. Ognuno dei 6 vassoi riceve 1 centinaio, e restano 3 centinaia. In numeri: $9 \div 6 = 1 \text{ r } 3$.
- *Cambia e distribuisci le decine.* Le 3 centinaia che restano sono 30 decine. Con le 3 decine di 936 si hanno 33 decine. Ogni vassoio riceve 5 decine, e restano 3 decine: $33 \div 6 = 5 \text{ r } 3$.
- *Cambia e distribuisci le unità.* Le 3 decine che restano sono 30 unità. Con le 6 unità di 936 si hanno 36 unità. Ogni vassoio riceve 6 unità, e non resta nulla: $36 \div 6 = 6$.

Ogni vassoio contiene 1 centinaio, 5 decine e 6 unità. Quindi $936 \div 6 = 156$.

::: figure fig:s4-ldiv-share {fig=s4-ldiv-share width=1}
936 distribuito tra 6 vassoi, una posizione alla volta. Le 3 centinaia che restano diventano 30 decine, e le 3 decine che restano diventano 30 unità.
:::

Ogni passaggio usa una moltiplicazione delle tabelline: $6 \times 1 = 6$, $6 \times 5 = 30$ e $6 \times 6 = 36$. Non serve una tabellina del 6 che arrivi fino a 936.

::: proposition prop:ldiv-share (Comincia dai blocchi più grandi)
Per dividere un numero grande per un numero di una cifra, distribuisci prima i blocchi più grandi. Quello che avanza in una posizione cambialo in blocchi della posizione successiva, dieci per ognuno, e distribuiscili insieme a quelli che ci sono già. Quello che riceve ogni vassoio è il risultato della divisione, e quello che avanza dopo le unità è il resto.
:::

::: proof (Perché funziona)
Ogni cambio mantiene la stessa quantità: 1 centinaio è 10 decine, e 1 decina è 10 unità. Quindi non si perde nessun blocco e non se ne aggiunge nessuno, come vedi nella @fig:s4-ldiv-share. A ogni passaggio ogni vassoio riceve lo stesso numero di blocchi. Alla fine tutti i vassoi contengono la stessa quantità, e ciò che resta è troppo poco per dare ancora un blocco a ogni vassoio.
:::

::: example ex:ldiv-168 (Troppo poche centinaia)
Distribuisci 168 tra 7 vassoi. C'è 1 centinaio, ma non basta per 7 vassoi. Quindi cambialo in 10 decine. Con le 6 decine si hanno 16 decine, come nella @fig:s4-ldiv-168 (a). Ogni vassoio riceve 2 decine, perché $7 \times 2 = 14$, e restano 2 decine. Sono 20 unità, e con le 8 unità si hanno 28 unità. Ogni vassoio riceve 4 unità, perché $7 \times 4 = 28$. Quindi $168 \div 7 = 24$.
:::

::: figure fig:s4-ldiv-168 {fig=s4-ldiv-168 width=1}
$168 \div 7$ con i blocchi. (a) Kim cambia 1 centinaio in 10 decine, quindi ci sono 16 decine. (b) Ognuno dei 7 vassoi riceve 2 decine e 4 unità.
:::

::: example ex:ldiv-757 (Alla fine resta qualcosa)
Distribuisci 757 tra 4 vassoi. Le 7 centinaia danno 1 centinaio a ogni vassoio, e restano 3 centinaia. Sono 30 decine, e con le 5 decine si hanno 35 decine. Ogni vassoio riceve 8 decine, perché $4 \times 8 = 32$, e restano 3 decine. Sono 30 unità, e con le 7 unità si hanno 37 unità. Ogni vassoio riceve 9 unità, perché $4 \times 9 = 36$, e resta 1 unità. Quindi $757 \div 4 = 189 \text{ r } 1$.
:::

::: pitfall pit:ldiv-keep-the-rest (Cambia ciò che resta)
Ben distribuisce 936 tra 6. Dà 1 centinaio a ogni vassoio. Poi mette da parte le 3 centinaia che restano, e distribuisce solo le 3 decine di 936. Ma 3 decine sono troppo poche per 6 vassoi, e il suo risultato è troppo piccolo. Le 3 centinaia non spariscono: cambiale in decine e distribuiscile con le altre decine.
:::

::: check chk:ldiv-share
1. Distribuisci 484 tra 4 con i blocchi. Quanto riceve ogni vassoio?
2. Distribuisci 375 tra 3. Di' che cosa cambi a ogni passaggio.
3. Kim distribuisce 512 tra 4. Dopo le centinaia, resta 1 centinaio. Che cosa ne fa? Quanto riceve ogni vassoio?
:::
