---
title: Una storia in un'espressione
source: content/S4-big-numbers/07-which-comes-first/04-ord-stories.md
source_hash: "8d438e08"
translator: agent
reviewed_by: ""
---

In S3, Capitolo 11, hai risolto storie in due passaggi. Scrivevi un calcolo per ogni passaggio. Ora puoi scrivere i due passaggi in un'unica espressione. L'ordine delle operazioni dice a chi legge quale passaggio viene prima.

## Quando non servono le parentesi

Lan ha una banconota da 50. Compra 3 quaderni a 8 ciascuno. Quanto riceve come resto? La @fig:s4-ord-change-bar mostra la storia come uno schema a barre.

::: figure fig:s4-ord-change-bar {fig=s4-ord-change-bar width=0.85}
La banconota da 50 di Lan come schema a barre. Tre parti da 8 sono i quaderni. La parte con il punto interrogativo è il resto.
:::

Il primo passaggio è il costo dei quaderni, $3 \times 8$. Il secondo passaggio toglie questo costo da 50. In un'unica espressione:
$$50 - 3 \times 8 = 50 - 24 = 26.$$
Lan riceve 26 di resto. Qui non servono le parentesi. Il prodotto viene prima per l'ordine delle operazioni, ed è il primo passaggio della storia.

## Quando servono le parentesi

Kim ha 15 perline rosse e 9 perline blu. Le divide tutte in parti uguali tra 4 amici. Quante perline riceve ogni amico? La @fig:s4-ord-share-bar mostra la storia.

::: figure fig:s4-ord-share-bar {fig=s4-ord-share-bar width=0.85}
Le perline di Kim come due barre della stessa lunghezza. La barra in alto ha una parte da 15 e una parte da 9. La barra sotto ha 4 parti uguali, una per ogni amico.
:::

Il primo passaggio è la somma, $15 + 9 = 24$. Il secondo passaggio divide la somma: $24 \div 4 = 6$. Qui il primo passaggio è una somma, e una somma, da sola, non viene per prima. Quindi la mettiamo tra parentesi:
$$(15 + 9) \div 4 = 24 \div 4 = 6.$$
Ogni amico riceve 6 perline.

::: pitfall pit:ord-forgot-brackets (Le parentesi dimenticate)
Ben scrive la storia di Kim come $15 + 9 \div 4$. Per l'ordine delle operazioni, questa espressione prima divide 9 per 4, e poi aggiunge 15. Ma Kim divide tutte le 24 perline, non solo quelle blu. Chiediti quale passaggio viene prima nella storia.
:::

## Come scrivere una storia come un'unica espressione

1. Trova il primo passaggio della storia e scrivilo.
2. Scrivici attorno il secondo passaggio.
3. Se il primo passaggio è $+$ o $-$, e il secondo è $\times$ o $\div$, metti il primo passaggio tra parentesi.
4. Trova il valore e controlla che vada bene per la storia.

::: example ex:ord-shop (Due tipi di oggetti)
Ben compra 2 penne a 5 ciascuna e 3 righelli a 10 ciascuno. Paga con una banconota da 50. Scrivi un'unica espressione per il suo resto.

*Risposta.* Le penne costano $2 \times 5$, e i righelli costano $3 \times 10$. Per togliere tutto il costo da 50, il costo va tra parentesi:
$$50 - (2 \times 5 + 3 \times 10) = 50 - (10 + 30) = 50 - 40 = 10.$$
Ben riceve 10 di resto. Per la @prop:ord-take-two, puoi anche scrivere $50 - 2 \times 5 - 3 \times 10 = 50 - 10 - 30 = 10$.
:::

## Da un'espressione a una storia

Puoi anche fare il contrario. Per $(6 + 4) \times 3$, una storia può essere: «3 scaffali contengono ciascuno 6 tazze rosse e 4 tazze blu. Quante tazze ci sono in tutto?». Il valore è 30.

::: example ex:ord-which-story (Quale storia?)
Quale storia corrisponde a $4 \times 5 + 2$, e quale corrisponde a $4 \times (5 + 2)$?

- Storia A: 4 bambini hanno ciascuno 5 caramelle e 2 mele. Quante cose hanno in tutto?
- Storia B: 4 bambini hanno ciascuno 5 caramelle. La maestra ne ha altre 2. Quante caramelle ci sono in tutto?

*Risposta.* Nella storia B, le 2 caramelle della maestra si aggiungono una volta sola, alla fine. Quindi la storia B è $4 \times 5 + 2 = 22$. Nella storia A, ogni bambino ha $5 + 2 = 7$ cose, quindi la storia A è $4 \times (5 + 2) = 28$.
:::

::: check chk:ord-stories
1. Una scatola contiene 6 righe di 5 uova. Ben rompe 4 uova. Scrivi un'unica espressione per le uova non rotte e trova il suo valore.
2. Lan legge 12 pagine il lunedì e 8 pagine il martedì. Fa così per 3 settimane. Scrivi un'unica espressione per il numero di pagine e trova il suo valore.
3. Racconta una storia per $(20 - 2) \div 3$.
:::
