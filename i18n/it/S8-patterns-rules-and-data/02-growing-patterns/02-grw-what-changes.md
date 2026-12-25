---
title: Che cosa resta e che cosa cresce
source: content/S8-patterns-rules-and-data/02-growing-patterns/02-grw-what-changes.md
source_hash: "1f582576"
translator: agent
reviewed_by: ""
---

Lan vuole sapere quante tessere servono per la croce numero 10. Potrebbe costruire le croci 4, 5, 6 e così via fino alla 10. Ma c'è un modo più veloce: guarda com'è fatta ogni croce. Nella @fig:grw-stays la tessera centrale è scura e i bracci sono chiari.

::: figure fig:grw-stays {fig=s8-grw-stays width=1}
Le stesse croci, con la tessera centrale scura e i bracci chiari. Ogni croce ha 1 tessera centrale e 4 bracci.
:::

La tessera centrale è in ogni croce. Resta sempre uguale. I bracci crescono: nel passo 1 ogni braccio ha 1 tessera, nel passo 2 ogni braccio ha 2 tessere e nel passo 3 ogni braccio ha 3 tessere. Quindi in ogni passo un braccio ha tante tessere quanto è il numero del passo.

::: example ex:grw-cross-ten (La croce numero 10)
La croce numero 10 ha 1 tessera centrale e 4 bracci di 10 tessere. Quindi sono $1 + 4 \times 10 = 1 + 40 = 41$ tessere. Lan ha solo 30 tessere, quindi non può costruirla.
:::

Questo modo di vedere funziona per molte regolarità che crescono. Trova la parte che resta uguale. Poi trova le parti che crescono e di' quanti elementi ha ogni parte in ogni passo.

::: proposition prop:grw-parts (Che cosa resta e che cosa cresce)
Una regolarità che cresce ha una parte di $s$ elementi che resta uguale e $g$ parti che crescono. Nel passo 1 ogni parte che cresce ha 1 elemento, nel passo 2 ne ha 2 e così via. Allora il passo 10 ha $s + g \times 10$ elementi, e ogni passo ha $g$ elementi in più del passo precedente.
:::

::: proof (Perché funziona)
Nel passo 10 ciascuna delle $g$ parti che crescono ha 10 elementi. Quindi sono $g \times 10$ elementi, che con gli $s$ elementi che restano fanno $s + g \times 10$. Da un passo al successivo, ogni parte che cresce riceve un elemento in più. Le parti che crescono sono $g$, quindi il passo ha $g$ elementi in più.
:::

::: example ex:grw-corner-ten (L'angolo numero 10 di Kim)
Negli angoli di Kim della @fig:grw-dots, il punto nel vertice resta. I 2 bracci crescono e nel passo $n$ ogni braccio ha $n$ punti. Quindi il passo 10 ha $1 + 2 \times 10 = 21$ punti.
:::

::: example ex:grw-which-cross (Quale croce ha 61 tessere?)
Una croce ha 1 tessera centrale e 4 bracci. Se ha 61 tessere, i bracci hanno $61 - 1 = 60$ tessere. Ciascuno dei 4 bracci ha $60 \div 4 = 15$ tessere. Quindi è la croce numero 15.
:::

::: pitfall pit:grw-forget-middle (Dimenticare la tessera centrale)
Ben dice: «La croce numero 10 ha 4 bracci di 10 tessere. Quindi ha 40 tessere.» Ha dimenticato la tessera centrale. La parte che resta è in ogni passo, quindi aggiungila sempre: $1 + 40 = 41$.
:::

::: check chk:grw-what-changes
1. Quante tessere ha la croce numero 20?
2. Quanti punti ha l'angolo numero 50 di Kim?
3. Qual è la croce più grande che Lan può costruire con le sue 30 tessere? Quante tessere avanzano?
:::
