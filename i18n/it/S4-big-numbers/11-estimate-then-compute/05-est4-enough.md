---
title: Basta o non basta?
source: content/S4-big-numbers/11-estimate-then-compute/05-est4-enough.md
source_hash: "ced6a67a"
translator: agent
reviewed_by: ""
---

A volte non serve la risposta esatta. Serve sapere se i soldi, i sedili o il tempo bastano. Allora puoi arrotondare apposta tutto per eccesso o tutto per difetto.

## Troppo e troppo poco

Una stima più grande della risposta esatta è una **stima per eccesso**. Una stima più piccola della risposta esatta è una **stima per difetto**.

Guarda la @fig:est4-round-up. Per stimare $46 \times 25$, puoi arrotondare tutti e due i numeri per eccesso, a 50 e 30. Il rettangolo 46 per 25 sta dentro il rettangolo 50 per 30. Quindi $50 \times 30 = 1500$ è un eccesso di stima. Puoi anche arrotondare tutti e due i numeri per difetto, a 40 e 20. Il rettangolo 40 per 20 sta dentro il rettangolo 46 per 25. Quindi $40 \times 20 = 800$ è un difetto di stima.

::: figure fig:est4-round-up {fig=s4-est4-round-up width=0.9}
Due modi di arrotondare $46 \times 25$. (a) Tutti e due i numeri per eccesso: il rettangolo 46 per 25 sta dentro il rettangolo 50 per 30, quindi 1500 è troppo. (b) Tutti e due i numeri per difetto: il rettangolo 40 per 20 sta dentro il rettangolo 46 per 25, quindi 800 è troppo poco.
:::

::: proposition prop:est4-up-down (Stimare apposta troppo o troppo poco)
Arrotonda per eccesso ogni numero di una somma o di un prodotto. Allora la stima è per eccesso, oppure è esatta. Arrotonda per difetto ogni numero. Allora la stima è per difetto, oppure è esatta.
:::

::: proof (Perché funziona)
Per una somma, ogni numero arrotondato è grande almeno quanto il numero di partenza. Quindi la somma dei numeri arrotondati è grande almeno quanto la somma esatta. Per un prodotto, usa la @prop:est4-between: se tutti e due i numeri diventano più grandi, il prodotto diventa più grande. Per difetto è la stessa cosa, con numeri più piccoli.
:::

Quando arrotondi un numero per eccesso e l'altro per difetto, come in $50 \times 20$, non puoi sapere subito se la stima è troppo grande o troppo piccola.

## I soldi bastano? E i sedili?

Guarda la @fig:est4-enough. Ci sono due domande.

::: figure fig:est4-enough {fig=s4-est4-enough width=0.95}
(a) 19 biglietti da 48 costano meno di $20 \times 50 = 1000$, quindi 1000 bastano. (b) 7 classi di 62 bambini sono più di $7 \times 60 = 420$, quindi 400 sedili non bastano.
:::

::: example ex:est4-enough (Basta o non basta)
(a) Una classe vuole 19 biglietti per uno spettacolo. Un biglietto costa 48. La classe ha 1000. Bastano? (b) A teatro arrivano 7 classi di 62 bambini. Il teatro ha 400 sedili. I sedili bastano?

*Risposta.* (a) Arrotonda tutti e due i numeri per eccesso: $20 \times 50 = 1000$. È una stima per eccesso, quindi i biglietti costano al massimo 1000. I soldi bastano. Il costo esatto è $19 \times 48 = 912$. (b) Arrotonda 62 per difetto: $7 \times 60 = 420$. È una stima per difetto, quindi ci sono almeno 420 bambini. Sono più di 400, quindi i sedili non bastano. Il numero esatto è $7 \times 62 = 434$.
:::

Per dimostrare che basta, stima per eccesso quello che serve. Per dimostrare che non basta, stima per difetto quello che serve.

## Due passaggi, una stima

Molte domande hanno più di un passaggio, come nel Capitolo 11 di S3. Puoi stimare ogni passaggio e poi mettere insieme le stime. Per dimostrare che basta, arrotonda per eccesso ogni numero.

Una classe organizza una gita. Il pullman costa 1850. Ci sono 28 bambini e un biglietto per il museo costa 45. La classe ha 3500. Bastano? La @fig:est4-trip mostra il costo.

::: figure fig:est4-trip {fig=s4-est4-trip width=0.85}
Il costo della gita. Arrotondando per eccesso, il pullman è 1900 e i biglietti sono $30 \times 50 = 1500$, quindi la gita costa al massimo 3400. Il costo esatto è $1850 + 1260 = 3110$. Tutte e due le barre finiscono prima di 3500.
:::

Arrotonda il pullman per eccesso a 1900. Arrotonda 28 per eccesso a 30 e 45 per eccesso a 50, quindi i biglietti costano al massimo $30 \times 50 = 1500$. La gita costa al massimo $1900 + 1500 = 3400$, e 3400 è meno di 3500. Quindi i soldi bastano, e il costo esatto non serve. Il costo esatto è $1850 + 28 \times 45 = 1850 + 1260 = 3110$.

Se la classe avesse solo 3300, la stima per eccesso 3400 non basterebbe per decidere. Allora ti serve una stima più vicina o il costo esatto. Qui il costo esatto 3110 mostra che anche 3300 bastano.

::: pitfall pit:est4-wrong-round (Arrotondare nel modo sbagliato)
Ben chiede se 500 bastano per 12 libri a 43 ciascuno. Arrotonda 43 per difetto a 40: $12 \times 40 = 480$, e 480 è meno di 500. Quindi dice «bastano». Ma 480 è una stima per difetto, quindi il costo può superare 500. Infatti $12 \times 43 = 516$, e 500 non bastano.
:::

::: check chk:est4-enough
1. $30 \times 70 = 2100$ è una stima per eccesso o per difetto di $27 \times 68$?
2. Le confezioni di succo costano 39 ciascuna. 400 bastano per 9 confezioni?
3. Un pullman ha 52 sedili. 6 pullman bastano per 290 bambini?
:::
