---
title: Scegli l'operazione
source: content/S3-multiplying-and-dividing/11-stories-in-two-steps/04-choose-the-operation.md
source_hash: "27fb39f2"
translator: agent
reviewed_by: ""
---

Ogni passaggio di una storia è una piccola storia con una sola operazione. Per scegliere l'operazione, disegna il passaggio come una barra e chiediti che cosa manca. La @fig:tws-choose mostra le quattro barre che incontri più spesso.

::: figure fig:tws-choose {fig=s3-tws-choose width=1}
Quattro barre per un passaggio. In (a) e (c) manca il tutto. In (b) manca una delle due parti. In (d) non si sa quanto vale una delle 3 parti uguali.
:::

::: proposition prop:tws-choose (Quattro barre, quattro operazioni)
Per trovare il tutto da due parti, somma. Per trovare una parte mancante dal tutto e dall'altra parte, sottrai. Per trovare il tutto da parti uguali, moltiplica. Per trovare una parte uguale, oppure il numero di parti uguali, dal tutto, dividi.
:::

::: proof (Perché funziona)
Nella barra (a) le due parti riempiono il tutto, quindi il tutto è la loro somma (@prop:bar-whole). Nella barra (b) la parte mancante è il tutto senza la parte nota (@prop:bar-part). Le barre (c) e (d) sono barre di parti uguali, quindi moltiplichi o dividi (@prop:tws-equal-parts).
:::

::: example ex:tws-minibus (Due passaggi, e un resto)
Una classe di 27 bambini va al museo con 3 insegnanti. Ogni pulmino porta 8 persone. Quanti pulmini servono? Passaggio 1, una barra di due parti: $27 + 3 = 30$ persone. Passaggio 2, una barra di parti uguali di 8: $30 \div 8 = 3 \text{ r } 6$. Tre pulmini sono pieni, e 6 persone hanno ancora bisogno di un posto, quindi servono 4 pulmini (@sec:what-to-do-with-the-rest).
:::

::: pitfall pit:tws-one-word (Leggi tutta la storia, non una sola parola)
Kim ha 12 conchiglie. Ha 4 conchiglie in più di Ben. Quante conchiglie ha Ben? Lan vede le parole «in più» e somma: $12 + 4 = 16$. Ma Ben ha meno conchiglie di Kim, non di più. Disegna le due barre: la barra di Kim è la barra di Ben più 4. Quindi Ben ha $12 - 4 = 8$ conchiglie. Scegli l'operazione dalla barra, non da una sola parola.
:::

## Gioco: Il negozio della classe

Un gioco per due giocatori, con due dadi, carta e una matita. Al negozio della classe una matita costa 4 e una gomma costa 3, come nella @fig:tws-game. Ogni giocatore ha 30 da spendere. A turno, lanciate i due dadi. Scegliete quale dado dà il numero di matite e quale il numero di gomme. Calcolate il costo, e scrivete tutti i passaggi. Se il costo supera 30, non comprate niente. Vince il turno chi spende la cifra più vicina a 30. Giocate 5 turni.

::: figure fig:tws-game {fig=s3-tws-game width=0.8}
Il negozio della classe: una matita costa 4 e una gomma costa 3. a Lan escono 3 e 5.
:::

::: check chk:tws-choose
1. Quale operazione usi? (a) 6 sacchetti hanno 5 mele ciascuno. Quante mele ci sono in tutto? (b) 35 bambini formano squadre di 5. Quante squadre ci sono? (c) Ci sono 40 caramelle, e i bambini ne mangiano 13. Quante caramelle restano?
2. Disegna una barra per ogni passaggio, e risolvi: Ben compra 2 libri che costano 9 ciascuno. Paga con una banconota da 20. Quanto resto riceve?
3. Nel gioco, a Lan escono 3 e 5. Calcola i due costi che può scegliere. Quale si avvicina di più a 30?
:::
