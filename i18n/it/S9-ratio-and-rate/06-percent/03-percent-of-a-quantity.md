---
title: Una percentuale di una quantità
source: content/S9-ratio-and-rate/06-percent/03-percent-of-a-quantity.md
source_hash: "b0fd8e5f"
translator: agent
reviewed_by: ""
---

In un sacchetto ci sono 240 g di riso e Mai ne cuoce il 30%. Quanti grammi sono? La risposta è una parte di un intero che si conosce. La barra delle percentuali mostra la parte, l'intero e le percentuali in un'unica immagine.

## La barra delle percentuali

::: definition def:pct-percent-bar (Barra delle percentuali) {lean="none: the name of a picture; the propositions of this chapter state the facts about the numbers"}
Una **barra delle percentuali** è una barra che rappresenta un intero, con una doppia retta dei numeri: sopra la barra ci sono le percentuali, da 0% a 100%, e sotto le quantità, da 0 all'intero. La parte è colorata da 0 fino alla sua percentuale.
:::

Una barra delle percentuali è una doppia retta dei numeri, quindi valgono le regole della @sec:two-scales. Lo 0% sta sopra 0, il 100% sta sopra l'intero, e a passi uguali di percentuale corrispondono passi uguali di quantità. La @fig:pct-bar mostra il sacchetto di riso.

::: figure fig:pct-bar {fig=s9-pct-bar width=1}
La barra delle percentuali per un sacchetto di 240 g di riso. Il 100% sta sopra 240 g. Il 10% è un decimo della barra, sopra 24 g. La parte colorata è il 30%, tre passi da 10%, sopra 72 g.
:::

Il 10% è un decimo dell'intero, quindi il 10% di 240 g è $240 \div 10 = 24$ g. Il 30% sono 3 passi da 10%, quindi è $3 \times 24 = 72$ g. Mai cuoce 72 g di riso.

## A passi

Con passi da 10%, 5% e 1% si arriva a qualsiasi percentuale. Il 10% è l'intero diviso 10, il 5% è la metà del 10%, e l'1% è l'intero diviso 100. La @fig:pct-steps trova così il 35% di 60.

::: figure fig:pct-steps {fig=s9-pct-steps width=1}
Il 35% di 60 a passi. Il 10% di 60 è 6, quindi il 30% è 18. Il 5% è la metà del 10%, cioè 3. Quindi il 35% è $18 + 3 = 21$.
:::

I passi usano la @prop:dnl-add: un passo da 30% e un passo da 5%, uno di seguito all'altro, stanno sopra 18 e 3, quindi il 35% sta sopra $18 + 3 = 21$. I passi aiutano anche a controllare l'ordine di grandezza: il 35% è un po' più di un terzo, e 21 è un po' più di un terzo di 60.

::: example ex:pct-steps-tip (Una parte di un prezzo)
Un cappotto costa 80. Il negozio restituisce il 15% del prezzo con un buono regalo. Quanto vale il buono?

Il 10% di 80 è 8. Il 5% è la metà, cioè 4. Quindi il 15% è $8 + 4 = 12$. Il buono vale 12.
:::

::: example ex:pct-steps-one (Passi da 1%)
Trova il 23% di 300 kg.

L'1% di 300 kg è $300 \div 100 = 3$ kg. Il 10% è 30 kg, quindi il 20% è 60 kg. Il 3% è $3 \times 3 = 9$ kg. Quindi il 23% è $60 + 9 = 69$ kg.
:::

## Con una moltiplicazione

I passi funzionano, ma una regola è più veloce quando i numeri sono scomodi.

::: proposition prop:pct-of (Una percentuale di una quantità)
Il $p\,\%$ di una quantità $x$ è $\tfrac{p}{100} \times x$.
:::

::: proof
Disegniamo la barra delle percentuali di $x$. È una doppia retta dei numeri con la coppia nota 100 sopra $x$. Per la @prop:dnl-same-ratio, la quantità sotto la percentuale $p$ è $\tfrac{x}{100} \times p$. È lo stesso numero di $\tfrac{p}{100} \times x$, perché entrambi sono $p \times x \div 100$.
:::

Quindi il 30% di 240 g è $\tfrac{30}{100} \times 240 = 0.3 \times 240 = 72$ g, come con i passi. Con un decimale: il 17% di 450 g è $0.17 \times 450 = 76.5$ g.

::: example ex:pct-over-100 (Più dell'intero)
Una pianta era alta 40 cm. Ora la sua altezza è il 125% di quella di prima. Quanto è alta ora?

Il 125% di 40 cm è $1.25 \times 40 = 50$ cm. La percentuale è più di 100, quindi la risposta è più di 40 cm, come deve essere.
:::

## Uno scambio di percentuali

Ecco un fatto che rende facili alcuni problemi. Quant'è l'8% di 50? Prova a girare la domanda: quant'è il 50% di 8? La metà di 8 è 4. La @fig:pct-swap mostra che le due risposte sono uguali.

::: figure fig:pct-swap {fig=s9-pct-swap width=1}
Due barre delle percentuali con la stessa parte. In alto: l'intero è 50, e l'8% è 4. In basso: l'intero è 8, e il 50% è 4.
:::

::: proposition prop:pct-swap (Scambiare la percentuale e la quantità)
Per tutti i numeri $p$ e $x$, il $p\,\%$ di $x$ è uguale all'$x\,\%$ di $p$.
:::

::: proof
Per la @prop:pct-of, il $p\,\%$ di $x$ è $\tfrac{p}{100} \times x = \tfrac{p \times x}{100}$, e l'$x\,\%$ di $p$ è $\tfrac{x}{100} \times p = \tfrac{x \times p}{100}$. I prodotti $p \times x$ e $x \times p$ sono uguali, quindi i due numeri sono uguali.
:::

Quindi il 4% di 75 è il 75% di 4, cioè 3. E il 12% di 25 è il 25% di 12, un quarto di 12, cioè 3.

::: pitfall pit:pct-not-subtract (Una percentuale non è un numero da sottrarre)
Leo vuole il 20% di 60 e scrive $60 - 20 = 40$. È sbagliato. Una percentuale è un rapporto con 100, non una quantità da togliere. Il 20% di 60 è $\tfrac{20}{100} \times 60 = 12$. Se Leo vuole quello che resta dopo aver tolto il 20%, è $60 - 12 = 48$, cioè l'80% di 60.
:::

::: check chk:pct-of
1. Trova il 10%, il 5% e il 15% di 140.
2. Trova il 36% di 250 m.
3. Usa lo scambio per trovare il 16% di 50.
4. Una scatola di piastrelle ha una massa di 12 kg. Quant'è il 150% di quella massa?
:::
