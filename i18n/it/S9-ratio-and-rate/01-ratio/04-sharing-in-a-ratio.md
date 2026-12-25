---
title: Dividere in un dato rapporto
source: content/S9-ratio-and-rate/01-ratio/04-sharing-in-a-ratio.md
source_hash: "78cbe310"
translator: agent
reviewed_by: ""
---

Mai e Leo collezionano adesivi insieme. Per un pacco di 35 adesivi Mai ha pagato 3 monete e Leo ne ha pagate 4. Decidono di dividersi gli adesivi in base a quanto ha pagato ciascuno, nel rapporto $3 : 4$. Quanti adesivi riceve ciascuno? Dividere a metà non è giusto, perché Leo ha pagato di più. Se prendono 3 e 4 adesivi, ne usano solo 7 su 35. Servono parti che usino tutti i 35 adesivi e che rispettino il rapporto $3 : 4$.

## Il metodo delle caselle uguali

Disegna la parte di Mai come 3 caselle e quella di Leo come 4 caselle grandi uguali, come nella @fig:rat-share. Insieme le barre formano 7 caselle uguali, che contengono tutti i 35 adesivi. Quindi ogni casella contiene $35 \div 7 = 5$ adesivi. Mai riceve 3 caselle, cioè $3 \times 5 = 15$ adesivi, e Leo riceve 4 caselle, cioè $4 \times 5 = 20$ adesivi.

::: figure fig:rat-share {fig=s9-rat-share width=0.85}
Dividere 35 adesivi nel rapporto $3 : 4$. Le due barre hanno in tutto 7 caselle uguali, quindi ogni casella vale $35 \div 7 = 5$. Le 3 caselle di Mai fanno 15 e le 4 caselle di Leo fanno 20.
:::

Controlla la risposta in due modi. Le parti usano tutti gli adesivi: $15 + 20 = 35$. Le parti sono nel rapporto $3 : 4$: 15 è fatto di 5 gruppi da 3 e 20 è fatto di 5 gruppi da 4, quindi ci sono 3 adesivi per Mai per ogni 4 di Leo.

::: definition def:rat-share (Dividere in un dato rapporto) {lean="none: the name of a method; the proposition below states what the method gives"}
**Dividere in un dato rapporto** $a : b$ significa dividere una quantità in due parti tali che le parti siano nel rapporto $a : b$ e che insieme formino la quantità totale.
:::

Le stesse parole valgono per tre o più parti. Dividere nel rapporto $a : b : c$ significa dividere la quantità in tre parti in quel rapporto.

::: proposition prop:rat-share (Dividere in un dato rapporto)
Una quantità $T$ viene divisa nel rapporto $a : b$. Sia $u = T \div (a + b)$. Allora le parti sono $a \times u$ e $b \times u$. Queste due parti sono nel rapporto $a : b$ e la loro somma è $T$.
:::

::: proof
Disegniamo la prima parte come $a$ caselle e la seconda come $b$ caselle, e mettiamo $u$ in ogni casella. Allora la prima parte è $a \times u$ e la seconda parte è $b \times u$. Tutte le caselle contengono la stessa quantità, e ci sono $a$ caselle nella prima parte per ogni $b$ caselle nella seconda. Quindi le parti sono nel rapporto $a : b$. La loro somma è $a$ caselle di $u$ più $b$ caselle di $u$, cioè $a + b$ caselle di $u$. Ogni casella è $T \div (a + b)$, quindi $a + b$ caselle formano la quantità totale $T$.
:::

Il numero $u$ è quanto vale una casella. Negli adesivi, $u = 35 \div 7 = 5$. La dimostrazione spiega anche perché il metodo funziona per qualsiasi quantità: le caselle formano sempre il totale, perché ce ne sono $a + b$ e ciascuna è $\tfrac{1}{a + b}$ del totale. È di nuovo la @prop:rat-part-to-whole.

::: example ex:rat-share-money (Dividere un premio)
Tre amici vincono un premio di 120 monete in un quiz. Lo dividono nel rapporto $1 : 2 : 3$, in base al numero di risposte giuste di ciascuno. Quanto riceve ogni amico?

Passo 1. Conta le caselle. Il rapporto ha in tutto $1 + 2 + 3 = 6$ caselle.

Passo 2. Trova quanto vale una casella. $120 \div 6 = 20$, quindi una casella vale 20 monete.

Passo 3. Moltiplica ogni termine per il valore di una casella. Le parti sono $1 \times 20 = 20$, $2 \times 20 = 40$ e $3 \times 20 = 60$ monete.

Passo 4. Controlla. $20 + 40 + 60 = 120$, e $20 : 40 : 60$ sono 20 gruppi di $1 : 2 : 3$.
:::

Il problema del calcestruzzo della @fig:rat-concrete è dello stesso tipo: 12 secchi divisi nel rapporto $1 : 2 : 3$. Una casella vale $12 \div 6 = 2$ secchi.

::: pitfall pit:rat-divide-by-terms (Non dividere per ogni termine)
Per dividere 35 nel rapporto $3 : 4$, Leo divide 35 per 3 e 35 per 4. Ottiene circa 11.7 e 8.75. La somma di questi due numeri non è 35. E poi la parte di Leo viene più piccola di quella di Mai, ma Leo ha pagato di più, quindi la sua parte deve essere più grande. Dividi la quantità per il numero totale di caselle, $3 + 4 = 7$, e poi moltiplica per ogni termine.
:::

## Quando conosci una differenza

A volte il problema dà la differenza tra le parti e non il totale. Mai e Leo raccolgono conchiglie nel rapporto $5 : 3$, e Mai ha 12 conchiglie in più di Leo. Quante conchiglie ha ciascuno? Disegna le barre della @fig:rat-share-known (a). La barra di Mai ha 2 caselle in più della barra di Leo, e queste 2 caselle sono le 12 conchiglie in più.

::: figure fig:rat-share-known {fig=s9-rat-share-known width=1}
Problemi senza totale. (a) Conchiglie nel rapporto $5 : 3$, dove Mai ne ha 12 in più: le 2 caselle in più valgono 12, quindi una casella vale 6. (b) Denaro nel rapporto $2 : 5$, dove Leo ha 14: le 2 caselle di Leo valgono 14, quindi una casella vale 7.
:::

::: example ex:rat-share-difference (Conchiglie)
Passo 1. Trova le caselle che corrispondono alla quantità nota. Mai ha 5 caselle e Leo ne ha 3, quindi Mai ha $5 - 3 = 2$ caselle in più. Queste 2 caselle valgono 12 conchiglie.

Passo 2. Trova quanto vale una casella. $12 \div 2 = 6$ conchiglie.

Passo 3. Moltiplica ogni termine per il valore di una casella. Mai ha $5 \times 6 = 30$ conchiglie e Leo ha $3 \times 6 = 18$ conchiglie.

Passo 4. Controlla. $30 - 18 = 12$, e 30 e 18 sono rispettivamente 6 gruppi da 5 e 6 gruppi da 3.
:::

## Quando conosci una parte

A volte il problema dà una delle parti. Il rapporto tra il denaro di Leo e quello di Mai è $2 : 5$, e Leo ha 14 monete. Quante monete ha Mai, e quante hanno insieme? Nella @fig:rat-share-known (b), le 2 caselle di Leo contengono 14 monete, quindi una casella vale $14 \div 2 = 7$ monete. Mai ha 5 caselle, cioè $5 \times 7 = 35$ monete. Insieme hanno 7 caselle, cioè $7 \times 7 = 49$ monete.

I tre problemi di questa sezione usano lo stesso metodo. Trova quali caselle corrispondono al numero noto: tutte le caselle, le caselle in più, o le caselle di una parte. Dividi per trovare una casella. Poi moltiplica per trovare quello che chiede il problema.

::: example ex:rat-share-recipe (Torniamo ai pancake)
La ricetta di Mai usa 3 tazze di farina per ogni 2 uova, e Mai ha 10 uova. Disegna la farina come 3 caselle e le uova come 2 caselle, come nella @fig:rat-bars. Il numero noto riempie le caselle di una quantità: le 2 caselle delle uova contengono 10 uova. Quindi una casella vale $10 \div 2 = 5$, e la farina è $3 \times 5 = 15$ tazze. È la risposta dell'@ex:rat-scale-batches, trovata con un altro metodo.
:::

::: check chk:rat-share
1. Dividi 45 monete nel rapporto $4 : 5$.
2. Dividi 60 m di corda nel rapporto $1 : 2 : 3$.
3. In un giardino, le rose rosse e quelle bianche sono nel rapporto $3 : 1$. Ci sono 24 rose rosse in più di quelle bianche. Quante rose ci sono di ogni colore?
4. L'età di Mai e quella di sua nonna sono nel rapporto $1 : 6$. Mai ha 11 anni. Quanti anni ha la nonna?
:::
