---
title: Coppie che si annullano
source: content/S10-integers-and-rational-numbers/03-adding-integers/02-zero-pairs.md
source_hash: "46d667e7"
translator: agent
reviewed_by: ""
---

Leo gioca con un sacchetto di gettoni. Un gettone pieno con un più vale 1 punto, e un gettone bianco con un meno vale $-1$ punto. Prende 3 gettoni più e 3 gettoni meno. Qual è il suo punteggio? Ogni gettone più annulla un gettone meno, così il suo punteggio è 0. Gettoni come questi danno un secondo modo di sommare, senza retta dei numeri.

## Gettoni con segno

La @fig:iad-zero-pair mostra i due tipi di gettoni. Un gettone positivo vale 1, e un gettone negativo vale $-1$. Un gruppo di gettoni vale la somma dei valori dei suoi gettoni. Un gettone positivo e un gettone negativo insieme valgono $1 + (-1)$. Sulla retta dei numeri è lo spostamento di 1 verso sinistra a partire da 1, che finisce a 0.

::: figure fig:iad-zero-pair {fig=s10-iad-zero-pair width=0.95}
(a) Un gettone positivo vale 1, e un gettone negativo vale $-1$. (b) Un gettone di ogni tipo forma una coppia che si annulla, che vale 0. (c) Anche tre coppie che si annullano valgono 0.
:::

::: definition def:iad-zero-pair (Coppia che si annulla) {lean="none: a school model for the sum of a number and its opposite; the proposition below states the rule"}
Una **coppia che si annulla** è un gettone positivo e un gettone negativo insieme. Una coppia che si annulla vale 0.
:::

Ogni coppia che si annulla vale 0, quindi vale 0 anche un gruppo con un numero qualsiasi di coppie che si annullano. Lo stesso vale per i numeri, non solo per i gettoni. Un numero e il suo opposto si annullano.

::: proposition prop:iad-opposites-cancel (Un numero più il suo opposto)
Per ogni numero $a$,
$$a + (-a) = 0.$$
:::

::: proof
Se $a$ è positivo, parti da $a$ e spostati di $\lvert -a \rvert = a$ unità verso sinistra. È proprio la distanza da $a$ a 0, quindi lo spostamento finisce a 0. Se $a$ è negativo, $-a$ è positivo. Parti da $a$, che sta $\lvert a \rvert$ unità a sinistra di 0, e spostati di $\lvert a \rvert$ unità verso destra. Lo spostamento finisce a 0. Se $a = 0$, allora $0 + 0 = 0$.
:::

Quindi $5 + (-5) = 0$, $-2.5 + 2.5 = 0$ e $-\tfrac{1}{3} + \tfrac{1}{3} = 0$. Con i gettoni, 5 gettoni positivi e 5 gettoni negativi formano 5 coppie che si annullano, che valgono 0.

::: example ex:iad-zero-pair-non (Un controesempio)
Due gettoni negativi non sono una coppia che si annulla. Valgono $-1 + (-1) = -2$. Una coppia che si annulla richiede un gettone di ogni tipo. Allo stesso modo, $-5 + (-5)$ non è 0: è $-10$.
:::

## Lo stesso valore in molti modi

Un gruppo di gettoni può mostrare lo stesso numero in molti modi. La @fig:iad-same-value mostra tre gruppi che valgono tutti 2. Il primo ha 2 gettoni positivi. Il secondo ha 3 positivi e 1 negativo: una coppia che si annulla, e avanzano 2 gettoni positivi. Il terzo ha 5 positivi e 3 negativi: tre coppie che si annullano, e avanzano 2 gettoni positivi.

::: figure fig:iad-same-value {fig=s10-iad-same-value width=1}
Tre gruppi di gettoni, e ognuno vale 2. (a) 2 gettoni positivi. (b) 3 gettoni positivi e 1 gettone negativo. (c) 5 gettoni positivi e 3 gettoni negativi. Gli archi tratteggiati mostrano le coppie che si annullano.
:::

::: proposition prop:iad-add-zero-pairs (Le coppie che si annullano non cambiano il valore)
Se metti coppie che si annullano in un gruppo di gettoni, o togli coppie che si annullano, il valore del gruppo resta lo stesso.
:::

::: proof
Il valore di un gruppo è la somma di tutti i suoi gettoni. Una coppia che si annulla vale 0. Mettere una di queste coppie aggiunge 0 al valore, e toglierne una toglie 0. Aggiungere 0 non cambia un numero, per la @prop:iad-direction. Quindi il valore resta lo stesso.
:::

Per trovare il valore di un gruppo, togli tutte le coppie che si annullano. I gettoni che restano sono tutti di uno stesso tipo, e puoi contarli.

## Sommare con i gettoni

Per sommare due numeri con i gettoni, mostra ogni numero come un gruppo, unisci i due gruppi e togli le coppie che si annullano. La @fig:iad-counters-sum mostra la somma $-7 + 4$ della domanda iniziale.

::: figure fig:iad-counters-sum {fig=s10-iad-counters-sum width=0.75}
La somma $-7 + 4$ con i gettoni: 7 gettoni negativi e 4 gettoni positivi. Quattro coppie che si annullano valgono 0, e restano 3 gettoni negativi. Quindi $-7 + 4 = -3$.
:::

::: example ex:iad-counters (Sommare con i gettoni)
Calcola $-7 + 4$ con i gettoni.

Passo 1. Mostra il primo numero. Metti 7 gettoni negativi per $-7$.

Passo 2. Mostra il secondo numero. Metti 4 gettoni positivi per $4$.

Passo 3. Forma coppie che si annullano. Ogni gettone positivo si accoppia con un gettone negativo. Questo dà 4 coppie che si annullano.

Passo 4. Togli le coppie che si annullano e conta che cosa resta. Restano 3 gettoni negativi, che valgono $-3$. Quindi $-7 + 4 = -3$, come ha trovato Mai con il termometro.
:::

::: pitfall pit:iad-left-over (Mantieni il segno dei gettoni che restano)
Dopo aver tolto le coppie che si annullano, guarda di che tipo sono i gettoni che restano. Nella @fig:iad-counters-sum restano 3 gettoni, e sono negativi. Quindi la somma è $-3$, non 3. Il tipo dei gettoni che restano dà il segno della somma.
:::

::: check chk:iad-zero-pairs
1. Calcola $9 + (-9)$, $-0.4 + 0.4$ e $-12 + 12$.
2. Disegna un gruppo di gettoni che valga $-2$ e che contenga 6 gettoni.
3. Usa i gettoni per calcolare $5 + (-8)$ e $-6 + 2$.
4. Un gruppo ha 7 gettoni positivi e 4 gettoni negativi. Aggiungi altre 3 coppie che si annullano. Quanto vale adesso il gruppo?
:::
