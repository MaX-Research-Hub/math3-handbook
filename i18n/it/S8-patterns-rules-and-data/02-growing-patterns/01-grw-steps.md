---
title: Regolarità che crescono
source: content/S8-patterns-rules-and-data/02-growing-patterns/01-grw-steps.md
source_hash: "955f3d59"
translator: agent
reviewed_by: ""
---

Guarda di nuovo le croci della @fig:grw-opening. Il passo 1 ha 5 tessere. Il passo 2 ha 9 tessere, e il passo 3 ne ha 13. Per fare il passo successivo, Lan mette una tessera in più alla fine di ogni braccio. Una regolarità in cui ogni passo si ottiene dal passo precedente aggiungendo altri elementi è una **regolarità che cresce**. Il numero 1, 2, 3 e così via di un passo è il numero del passo.

::: example ex:grw-next-cross (La croce successiva)
Il passo 4 ha bracci di 4 tessere. Ha $13 + 4 = 17$ tessere, perché ognuno dei 4 bracci riceve una tessera in più.
:::

Anche le regolarità di punti crescono. La @fig:grw-dots mostra gli angoli di Kim. Ogni angolo ha un punto nel vertice e due bracci di punti.

::: figure fig:grw-dots {fig=s8-grw-dots width=1}
Gli angoli di punti di Kim, passi da 1 a 4. Ogni passo ha un punto in più su ogni braccio.
:::

::: example ex:grw-corners (Gli angoli di Kim)
Il passo 1 ha 3 punti, il passo 2 ne ha 5, il passo 3 ne ha 7 e il passo 4 ne ha 9. Ogni passo aggiunge un punto a ciascuno dei 2 bracci, quindi il numero dei punti aumenta di 2. Il passo 5 ha 11 punti.
:::

I numeri di una regolarità che cresce formano un elenco. Le croci di Lan danno 5, 9, 13, 17 e l'elenco salta di 4. Gli angoli di Kim danno 3, 5, 7, 9 e l'elenco salta di 2. Ogni passo aggiunge un elemento a ogni braccio, quindi il salto è il numero dei bracci.

::: example ex:grw-not-growing (Non è una regolarità che cresce)
Ben dispone tessere: scura, chiara, scura, chiara, scura, chiara. Questa regolarità si ripete. Non cresce, perché nessun passo è più grande del passo precedente.
:::

::: pitfall pit:grw-one-more (Una in più su ogni braccio)
Ben costruisce il passo 4 delle croci con 14 tessere. Ha messo una tessera in più su un solo braccio. Ogni braccio deve crescere, quindi il passo 4 ha 4 tessere in più del passo 3, non 1.
:::

::: check chk:grw-steps
1. Disegna il passo 5 delle croci di Lan. Quante tessere ha?
2. Quanti punti ha il passo 6 degli angoli di Kim?
3. Una regolarità ha 3 bracci che crescono di un punto a ogni passo, e nessun punto al centro. Il passo 1 ha 3 punti. Quanti punti ha il passo 4?
:::
