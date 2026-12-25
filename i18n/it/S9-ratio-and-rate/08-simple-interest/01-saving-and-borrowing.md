---
title: Risparmiare e prendere in prestito
source: content/S9-ratio-and-rate/08-simple-interest/01-saving-and-borrowing.md
source_hash: "ba378ce3"
translator: agent
reviewed_by: ""
---

Leo vuole una bicicletta che costa 500, ma non ha soldi. Una banca gli presta i 500. Leo dovrà restituirli, e dovrà anche pagare la banca per averli usati. Mai ha 2000 che adesso non le servono, e li mette in banca. La banca usa quel denaro e paga Mai per usarlo. Risparmiare e prendere in prestito sono la stessa cosa, vista da due lati.

## Tre parole

::: definition def:sint-principal (Capitale) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
Il **capitale** è la somma di denaro che una persona prende in prestito o mette in banca per risparmiare.
:::

::: definition def:sint-interest (Interesse) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
L'**interesse** su un capitale è il denaro che si paga per l'uso del capitale. La banca paga un interesse a chi risparmia, e chi prende in prestito paga un interesse alla banca.
:::

::: definition def:sint-rate (Tasso d'interesse) {lean="none: the name of a percent in a problem; the propositions of this chapter state the facts"}
Il **tasso d'interesse**, o tasso, è l'interesse per un anno, scritto come percentuale del capitale. Un tasso del 5% all'anno significa che l'interesse per un anno è il 5% del capitale.
:::

Quindi il capitale è l'intero, e l'interesse per un anno è una sua parte. Il tasso è la percentuale di quella parte. In questo capitolo ogni tasso è un tasso per un anno, a meno che il problema non dica altro.

## L'interesse per un anno

L'interesse per un anno si calcola applicando il tasso al capitale. È una percentuale di una quantità, come nella @prop:pct-of. Per Mai, il capitale è 2000 e il tasso è il 5% all'anno. La @fig:sint-rate trova il 5% di 2000 con una [[ratio-table|tabella dei rapporti]].

::: figure fig:sint-rate {fig=s9-sint-rate width=1}
L'interesse per un anno su 2000 al 5%. Il 100% del capitale è 2000. Dividi entrambi per 100: l'1% è 20. Moltiplica entrambi per 5: il 5% è 100.
:::

In un passo, l'interesse per un anno è $\tfrac{5}{100} \times 2000 = 100$. La banca paga a Mai 100 ogni anno.

::: example ex:sint-loan (Un prestito per una bicicletta)
Leo prende in prestito 500 a un tasso dell'8% all'anno. Quant'è l'interesse per un anno?

L'1% di 500 è 5, quindi l'8% è $8 \times 5 = 40$. Leo paga alla banca 40 per ogni anno di prestito.
:::

::: example ex:sint-compare-banks (Due banche)
La banca A paga il 3% all'anno. La banca B paga il 4% all'anno. Mai ha 2500 da risparmiare. Quanto interesse in più riceve in un anno alla banca B?

Alla banca A riceve $0.03 \times 2500 = 75$. Alla banca B riceve $0.04 \times 2500 = 100$. La banca B paga 25 in più. La differenza tra i tassi è dell'1%, e l'1% di 2500 è 25.
:::

Il tasso ti permette di confrontare prestiti e risparmi di qualsiasi importo, così come una percentuale confronta parti di qualsiasi intero. Un tasso del 4% all'anno significa 4 per ogni 100 di capitale, per ogni anno.

::: pitfall pit:sint-rate-not-money (Il tasso non è una somma di denaro)
Leo prende in prestito 500 all'8% all'anno. Pensa di pagare 8 per un anno. Ma l'8% è una parte del capitale, non una somma di denaro. L'interesse è l'8% di 500, cioè 40.
:::

::: check chk:sint-words
1. Mai risparmia 3000 a un tasso del 2% all'anno. Indica il capitale e il tasso, e trova l'interesse per un anno.
2. Un negozio presta 1200 al 15% all'anno. Quant'è l'interesse per un anno?
3. La banca A paga il 4% all'anno su 1500. La banca B paga il 5% all'anno su 1200. Quale banca paga più interesse in un anno?
:::
