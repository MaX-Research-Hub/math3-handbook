---
title: Riportare le decine nuove
source: content/S3-multiplying-and-dividing/08-big-times-small/04-carry-new-tens.md
source_hash: "fb0fe3c7"
translator: agent
reviewed_by: ""
---

Puoi anche scrivere i passaggi in colonna. Per calcolare $4 \times 26$, scrivi 26 e scrivi 4 sotto la sua cifra delle unità, come nella @fig:bts-carry. Inizia dalle unità: $4 \times 6 = 24$, che è 2 decine e 4 unità. Scrivi 4 nella colonna delle unità, e riporta le 2 decine in cima alla colonna delle decine. Poi le decine: 4 per 2 decine fa 8 decine, e con le 2 decine del riporto sono 10 decine. Scrivi 10. Il prodotto è 104.

::: figure fig:bts-carry {fig=s3-bts-carry width=0.45}
$4 \times 26$ in colonna, con il riporto di 2 decine: il prodotto è 104.
:::

::: proposition prop:bts-carry (Prima le unità, poi le decine)
Per moltiplicare in colonna, moltiplica prima le unità. Scrivi la cifra delle unità di quel prodotto e riporta le decine. Poi moltiplica le decine e aggiungi il riporto.
:::

::: proof (Perché funziona)
I passaggi in colonna sono gli stessi della griglia. $4 \times 6 = 24$ è la parte stretta, e $4 \times 20 = 80$ è la parte larga. Il 2 del riporto sono le 2 decine di 24, quindi si somma alle 8 decine di 80: $80 + 24 = 104$.
:::

::: example ex:bts-three-times-45 (Tre sacchetti da 45)
Calcola $3 \times 45$. Unità: $3 \times 5 = 15$. Scrivi 5 e riporta 1. Decine: $3 \times 4 = 12$, e $12 + 1 = 13$. Scrivi 13. Il prodotto è 135.
:::

::: pitfall pit:bts-carry-last (Aggiungi il riporto dopo aver moltiplicato)
Lan aggiunge subito il 2 del riporto alla cifra delle decine: $2 + 2 = 4$, poi $4 \times 4 = 16$. Ottiene 164. Ma le decine del riporto si aggiungono dopo la moltiplicazione. Moltiplica prima, $4 \times 2 = 8$, poi aggiungi il riporto: $8 + 2 = 10$.
:::

## Gioco: Il più vicino a 100

Un gioco per due o più giocatori, con delle carte con le cifre da 1 a 9. Ogni giocatore prende 3 carte. Con due carte formate un numero con decine e unità, e moltiplicatelo per la terza. Vince il turno chi ha il prodotto più vicino a 100. La @fig:bts-game mostra due tentativi con le carte 2, 3 e 6.

::: figure fig:bts-game {fig=s3-bts-game width=0.8}
Il più vicino a 100 con le carte 2, 3 e 6: (a) $3 \times 26 = 78$ dista 22; (b) $2 \times 63 = 126$ dista 26.
:::

::: check chk:bts-carry
1. Calcola $2 \times 37$ in colonna.
2. Calcola $5 \times 24$ e $6 \times 18$ in colonna.
3. Nel gioco, Ben ha le carte 1, 4 e 7. Calcola i suoi prodotti $7 \times 14$ e $4 \times 17$. Qual è più vicino a 100?
:::
