---
title: Come affrontare un problema
source: content/D11-olympiad-combinatorics/01-attack/index.md
source_hash: "626e76f3"
translator: agent
reviewed_by: ""
---

Metti sei punti su una circonferenza e unisci ogni coppia di essi con una corda. In quante regioni le corde dividono il disco? La @fig:atk-opening mostra i primi sei casi. Con un punto c'è una regione, poi 2, 4, 8 e 16. Chiunque guardi questi cinque numeri si aspetta 32 come successivo. Il sesto cerchio ha 31 regioni.

::: figure fig:atk-opening {fig=d11-atk-opening}
Le corde tra $n$ punti su una circonferenza, per $n = 1, 2, \dots, 6$, senza che tre corde passino per uno stesso punto interno. I conteggi raddoppiano quattro volte, poi il raddoppio finisce: sei punti danno 31 regioni, non 32.
:::

Questo capitolo riguarda che cosa fare con un problema che non si riesce a risolvere subito, che è la situazione normale a un'olimpiade. Non esiste una ricetta, ma esistono abitudini che aiutano, e il capitolo le mostra all'opera su problemi reali. La Sezione 1 legge un problema lentamente. La Sezione 2 costruisce tabelle e fa congetture, e mostra con il cerchio che uno schema può fallire. La Sezione 3 trasforma le congetture in dimostrazioni, tra cui il problema della bilancia delle Olimpiadi Internazionali di Matematica del 2011. Le Sezioni 4 e 5 cambiano il problema: si lavora a ritroso, si conta il complementare, si traduce, oppure ci si fa una domanda più generale. La Sezione 6 riguarda la soluzione scritta.

## Obiettivi

Dopo questo capitolo potrai:

- leggere un problema e dire che cosa è dato, che cosa è richiesto e che forma ha la risposta;
- calcolare i casi piccoli, metterli in una tabella e fare una congettura dalla tabella;
- verificare una congettura prima di fidarsene, e sapere che pochi casi non dimostrano mai uno schema;
- trasformare una congettura in una dimostrazione per induzione o per una ricorrenza trovata nella struttura del problema;
- cambiare un problema: lavorare a ritroso, contare il complementare, tradurlo, aggiungere o togliere una condizione;
- dimostrare un enunciato più forte quando quello più debole resiste all'induzione;
- scrivere una soluzione completa che dà la risposta, mostra che funziona e mostra che nessun'altra funziona.

## Prerequisiti

Ti servono la [[proof-by-induction|dimostrazione per induzione]] e la [[strong-induction|dimostrazione per induzione forte]] del Capitolo 7 di F1, con il [[base-case|caso base]] e l'[[induction-hypothesis|ipotesi induttiva]], e la [[proof-by-contradiction|dimostrazione per assurdo]] del Capitolo 3 di F1. Ti servono i [[binomial-coefficient|coefficienti binomiali]] e i [[fibonacci-number|numeri di Fibonacci]] del Capitolo 7 di F1, insieme al conteggio del Capitolo 2 di D1 e alle ricorrenze del Capitolo 6 di D1. Dal Capitolo 9 di D1 ti serve il linguaggio dei grafi: vertici, archi e il [[vertex-degree|grado]] di un vertice. La Sezione 2 usa la forma binaria di un numero, la [[base-representation|rappresentazione in base 2]] del Capitolo 8 di F1. Un esercizio conta le regioni con la formula di Eulero, il @thm:euler-formula del Capitolo 13 di D1.
