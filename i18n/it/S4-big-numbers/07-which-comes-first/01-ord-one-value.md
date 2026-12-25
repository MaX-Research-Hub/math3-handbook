---
title: Un'espressione, un valore
source: content/S4-big-numbers/07-which-comes-first/01-ord-one-value.md
source_hash: "817fdca8"
translator: agent
reviewed_by: ""
---

Una riga di numeri e segni, come $5 + 3 \times 4$, è un'*espressione*. Il numero che ottieni quando la calcoli è il suo *valore*. In questa sezione vedi perché un'espressione deve avere un solo valore e quale segno viene prima.

## Due strade, due risposte

Lan e Kim hanno calcolato $5 + 3 \times 4$ in due modi. La @fig:s4-ord-two-paths mostra i due modi come macchine di numeri.

::: figure fig:s4-ord-two-paths {fig=s4-ord-two-paths width=1}
Due modi per calcolare $5 + 3 \times 4$. (a) Lan somma prima: $5 + 3 = 8$, poi $8 \times 4 = 32$. (b) Kim moltiplica prima: $3 \times 4 = 12$, poi $12 + 5 = 17$.
:::

Le due strade usano le stesse macchine in un ordine diverso, e i risultati sono diversi. Un calcolo scritto deve significare la stessa cosa per chiunque lo legga. Se Ben scrive $5 + 3 \times 4$ in una lettera, il suo amico deve ottenere il numero che Ben ha in mente. Per questo ci si è messi d'accordo su un solo ordine. L'accordo dice che la strada di Kim è quella giusta.

## Un prodotto è una quantità

Perché l'accordo sceglie la strada di Kim? Guarda di nuovo la @fig:s4-ord-opening. Il segno $\times$ in $3 \times 4$ unisce il 3 e il 4. Dice «3 bustine da 4». Le 3 bustine sono una quantità di adesivi, 12 adesivi. Poi Ben aggiunge i suoi 5 adesivi sciolti a questa quantità. Quindi calcoliamo prima il prodotto e poi sommiamo:
$$5 + 3 \times 4 = 5 + 12 = 17.$$

La strada di Lan somma prima 3 a 5. Ma il 3 non è un numero di adesivi. È un numero di bustine. Lan aggiunge 3 bustine a 5 adesivi sciolti, e questo non ha senso.

Lo stesso vale per la divisione. In $20 - 12 \div 3$, la parte $12 \div 3$ è una quantità: 12 diviso 3 è 4. Quindi $20 - 12 \div 3 = 20 - 4 = 16$.

::: proposition prop:ord-times-first (Prima moltiplicazioni e divisioni)
In un'espressione senza parentesi, calcola prima ogni moltiplicazione e ogni divisione. Poi fai le addizioni e le sottrazioni.
:::

::: proof (Perché funziona)
Questa regola è un accordo, quindi non si dimostra. Ma ha una buona ragione. Un prodotto come $3 \times 4$ rappresenta gruppi uguali, 3 gruppi da 4. In una storia, i gruppi formano una quantità, come le 3 bustine di adesivi nella @fig:s4-ord-opening formano 12 adesivi. Quindi troviamo prima quella quantità e poi la sommiamo agli altri numeri o la sottraiamo. Un quoziente come $12 \div 3$ è una quantità anche lui: quanto vale una parte.
:::

## Più di un prodotto

Un'espressione può avere due prodotti. Allora calcola ogni prodotto e fai la somma per ultima.

::: example ex:ord-eggs (Uova in una scatola e su un vassoio)
Una scatola ha 2 righe di 6 uova. Un vassoio ha 3 righe di 4 uova. Scrivi un'espressione per il numero di uova e trova il suo valore.

*Risposta.* La scatola ha $2 \times 6$ uova e il vassoio ha $3 \times 4$ uova. Quindi il numero di uova è $2 \times 6 + 3 \times 4$. Calcola prima tutti e due i prodotti: $2 \times 6 + 3 \times 4 = 12 + 12 = 24$.
:::

::: example ex:ord-mixed (Prodotti e quozienti)
Trova il valore di ogni espressione.

1. $40 - 8 \times 3$
2. $9 + 18 \div 2$
3. $6 \times 3 - 20 \div 4$

*Risposta.*

1. Moltiplica prima: $40 - 8 \times 3 = 40 - 24 = 16$.
2. Dividi prima: $9 + 18 \div 2 = 9 + 9 = 18$.
3. Calcola prima tutti e due: $6 \times 3 - 20 \div 4 = 18 - 5 = 13$.
:::

::: pitfall pit:ord-left-to-right (Non sempre da sinistra a destra)
Ben trova $7 + 6 \times 5$ così: $7 + 6 = 13$, e $13 \times 5 = 65$. Legge i segni da sinistra a destra, come legge le parole. Ma il $\times$ unisce 6 e 5 in una quantità sola, quindi viene prima. Il valore è $7 + 30 = 37$. Prima di cominciare, guarda tutta l'espressione. Trova prima ogni $\times$ e ogni $\div$.
:::

Per non perderti, scrivi ogni passaggio dopo un nuovo segno $=$, come in $40 - 8 \times 3 = 40 - 24 = 16$. L'ultimo numero è il valore.

::: check chk:ord-one-value
1. Trova il valore di $4 + 5 \times 2$ e di $30 - 4 \times 5$.
2. Trova il valore di $3 \times 3 + 4 \times 4$.
3. Lan dice $10 + 10 \div 2 = 10$. Ha ragione? Spiega perché.
:::
