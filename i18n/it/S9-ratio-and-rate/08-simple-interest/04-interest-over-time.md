---
title: L'interesse nel tempo
source: content/S9-ratio-and-rate/08-simple-interest/04-interest-over-time.md
source_hash: "c0bf9535"
translator: agent
reviewed_by: ""
---

Non tutti i prestiti durano un numero intero di anni. Un negozio può prestare per 6 mesi e una banca può pagare interessi per 3 mesi. Il tasso è comunque un tasso per un anno. Quindi il tempo si scrive come frazione di anno.

## Mesi

Un anno ha 12 mesi. Quindi 6 mesi sono $\tfrac{6}{12} = \tfrac{1}{2}$ di anno e 3 mesi sono $\tfrac{3}{12} = \tfrac{1}{4}$ di anno. La @fig:sint-months mostra l'interesse su 1200 al 10% annuo, mese per mese.

::: figure fig:sint-months {fig=s9-sint-months width=1}
L'interesse su 1200 al 10% all'anno. 12 mesi producono 120, quindi 1 mese produce 10 e 6 mesi producono 60.
:::

L'interesse per 12 mesi è il 10% di 1200, cioè 120. L'interesse è proporzionale al tempo (@prop:sint-proportional). Quindi in 1 mese si guadagnano $120 \div 12 = 10$ e in 6 mesi si guadagnano $6 \times 10 = 60$.

::: proposition prop:sint-months (Interesse per mesi)
L'interesse semplice su un capitale $P$ al tasso dell'$r$ % annuo per $m$ mesi è $P \times \tfrac{r}{100} \times \tfrac{m}{12}$.
:::

::: proof
$m$ mesi sono $\tfrac{m}{12}$ di anno. Sostituiamo $t = \tfrac{m}{12}$ nella @prop:sint-formula.
:::

::: example ex:sint-three-months (Un prestito breve)
Un negozio presta 3000 al 4% annuo per 3 mesi. Quant'è l'interesse?

$I = 3000 \times \tfrac{4}{100} \times \tfrac{3}{12} = 120 \times \tfrac{1}{4} = 30$.
:::

::: pitfall pit:sint-months-as-years (I mesi non sono anni)
Leo calcola l'interesse su 3000 al 4% per 3 mesi come $3000 \times \tfrac{4}{100} \times 3 = 360$. Ha usato 3 come tempo, ma il tempo è 3 mesi, non 3 anni. L'interesse giusto è 30. Un controllo dell'ordine di grandezza aiuta: per meno di un anno si paga meno dell'interesse di un anno, che è 120.
:::

## Il grafico dell'interesse semplice

La @fig:sint-graph mostra con due grafici i 2000 di Mai, al 5% annuo per 5 anni. Il primo mostra l'interesse, il secondo il montante, cioè il totale in banca.

::: figure fig:sint-graph {fig=s9-sint-graph width=1}
2000 al 5% all'anno. (a) L'interesse rispetto al tempo: i punti stanno su una retta che passa per 0, e ogni anno si aggiungono 100. (b) Il montante rispetto al tempo: i punti stanno su una retta che parte da 2000, non da 0.
:::

L'interesse è $100 \times t$, quindi è proporzionale al tempo. I suoi punti stanno su una retta che passa per 0. Il montante è $2000 + 100 \times t$. Anche i suoi punti stanno su una retta, perché ogni anno si aggiungono sempre 100. Ma la retta parte da 2000. Il montante non è proporzionale al tempo: dopo 2 anni è 2200, non il doppio di quello dopo 1 anno.

::: example ex:sint-two-savers (Due risparmiatori su un grafico)
Mai risparmia 2000 al 5% annuo. Leo risparmia 1500 al 10% annuo. Dopo quanti anni hanno lo stesso montante?

Il montante di Mai cresce di 100 all'anno e quello di Leo di 150. Leo parte con 500 in meno e recupera $150 - 100 = 50$ ogni anno. Quindi i due montanti sono uguali dopo $500 \div 50 = 10$ anni. Allora ciascuno ha $2000 + 10 \times 100 = 3000$.
:::

::: check chk:sint-time
1. Calcola l'interesse semplice su 2400 al 5% annuo per 6 mesi.
2. Calcola l'interesse semplice su 6000 al 3% annuo per 8 mesi.
3. Una somma di 1000 al 6% annuo produce interesse semplice. Scrivi il montante dopo 1, 2, 3 e 4 anni. Il montante è proporzionale al tempo?
:::
