---
title: Dividere un numero decimale in parti uguali
source: content/S6-decimals-and-percent/06-dividing-decimals/01-ddiv-sharing.md
source_hash: "fab019b6"
translator: agent
reviewed_by: ""
---

Tre bambini si dividono in parti uguali 0.6 kg di ciliegie. Quanto riceve ogni bambino? È una divisione in parti uguali: $0.6 \div 3$.

## Dividi i decimi

Leggi 0.6 come 6 decimi. Sei decimi divisi tra 3 danno 2 decimi ciascuno, come 6 mele divise tra 3 danno 2 mele ciascuno. Guarda la @fig:ddiv-share-tenths.

::: figure fig:ddiv-share-tenths {fig=s6-ddiv-share-tenths width=0.8}
Una striscia di un intero divisa in 10 decimi. Sei decimi sono colorati. Formano 3 gruppi uguali di 2 decimi.
:::

Quindi $0.6 \div 3 = 0.2$, e ogni bambino riceve 0.2 kg. Controlla con una moltiplicazione: $3 \times 0.2 = 0.6$.

 Allo stesso modo, $0.08 \div 4$ è 8 centesimi divisi tra 4, cioè 2 centesimi. Quindi $0.08 \div 4 = 0.02$.

::: proposition prop:ddiv-share-tenths (Dividere i decimi)
Se un numero naturale $a$ diviso per il numero naturale $n$ dà resto 0, allora $a$ decimi divisi per $n$ danno $a \div n$ decimi:
$$\frac{a}{10} \div n = \frac{a \div n}{10}.$$
Lo stesso vale per i centesimi e per i millesimi.
:::

::: proof (Perché funziona)
I decimi sono parti uguali di un intero, come nella @fig:ddiv-share-tenths. Per dividere $a$ decimi in $n$ gruppi uguali, dividiamo $a$ oggetti in $n$ gruppi. Ogni gruppo riceve $a \div n$ oggetti, e gli oggetti sono decimi. Controlla con una moltiplicazione: $n$ gruppi di $a \div n$ decimi formano $a$ decimi.
:::

## Quando le unità non si dividono in parti uguali

Ben divide 5.2 m di corda in 4 pezzi uguali. Quanto è lungo ogni pezzo? Qui 5 unità non si dividono esattamente per 4. Guarda la @fig:ddiv-exchange.

::: figure fig:ddiv-exchange {fig=s6-ddiv-exchange width=1}
Blocchi in base dieci per $5.2 \div 4$. Un quadrato grande è un'unità, una barra sottile è un decimo. In alto: 5.2 è 5 unità e 2 decimi. Al centro: una delle unità è divisa in 10 decimi, quindi abbiamo 4 unità e 12 decimi. In basso: 4 parti uguali di 1 unità e 3 decimi.
:::

1. Dividi prima le unità. Ogni parte riceve 1 unità, e avanza 1 unità.
2. Dividi l'unità che avanza in 10 decimi. Con i 2 decimi, ora ci sono 12 decimi.
3. Dividi i 12 decimi. Ogni parte riceve 3 decimi.

Quindi $5.2 \div 4 = 1.3$, e ogni pezzo di corda è lungo 1.3 m. È il cambio che conosci da S2: 1 decina è 10 unità. Ora 1 unità è 10 decimi, e 1 decimo è 10 centesimi.

## Divisione in colonna con la virgola

La divisione in colonna fa questi passaggi in modo più breve. Guarda la @fig:ddiv-long-735. Mostra $7.35 \div 3$.

::: figure fig:ddiv-long-735 {fig=s6-ddiv-long-735 width=0.4}
La divisione in colonna $7.35 \div 3 = 2.45$. La virgola nel quoziente sta sopra la virgola di 7.35.
:::

- 7 unità diviso 3 dà 2 unità, resto 1 unità.
- 1 unità e 3 decimi formano 13 decimi. 13 decimi diviso 3 dà 4 decimi, resto 1 decimo.
- 1 decimo e 5 centesimi formano 15 centesimi. 15 centesimi diviso 3 dà 5 centesimi.

Il quoziente è 2 unità, 4 decimi e 5 centesimi: $7.35 \div 3 = 2.45$. Ogni cifra del quoziente sta sopra la cifra della stessa posizione, quindi la virgola del quoziente sta sopra la virgola di 7.35.

::: example ex:ddiv-long-zero (Uno zero nel quoziente)
Calcola $8.12 \div 4$. 8 unità diviso 4 dà 2 unità. 1 decimo diviso 4 dà 0 decimi, resto 1 decimo. Scrivi lo 0 nel quoziente. 1 decimo e 2 centesimi formano 12 centesimi, e $12 \div 4 = 3$. Quindi $8.12 \div 4 = 2.03$. Controlla: $4 \times 2.03 = 8.12$.
:::

::: pitfall pit:ddiv-lost-zero (Non perdere lo zero)
Nell'@ex:ddiv-long-zero, alcuni scrivono $8.12 \div 4 = 2.3$. Dimenticano gli 0 decimi. Ma $4 \times 2.3 = 9.2$, non 8.12. Una cifra 0 tiene il posto, come in $816 \div 8 = 102$ in S4. Anche una stima veloce fa trovare l'errore: 8.12 è circa 8, e $8 \div 4 = 2$, quindi la risposta è un po' più di 2.
:::

::: check chk:ddiv-sharing
1. Calcola $0.9 \div 3$ e $0.12 \div 4$.
2. Calcola $6.4 \div 4$. Di' che cambio fai.
3. Calcola $9.45 \div 5$ con la divisione in colonna. Controlla con una moltiplicazione.
:::
