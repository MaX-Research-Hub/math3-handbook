---
title: Moltiplicare per 10
source: content/S4-big-numbers/04-multiply-by-ten/01-tens4-times-ten.md
source_hash: "b9852d76"
translator: agent
reviewed_by: ""
---

In S3 hai imparato la tabellina del 10: per moltiplicare un numero per 10, scrivi uno 0 dopo di esso. In questa sezione scopri perché funziona, per numeri di qualsiasi grandezza.

## Dieci per ogni blocco

Guarda la @fig:tens4-blocks (a). Mostra il 36 con i blocchi: 3 barre e 6 cubetti. Per averne dieci volte tanto, di ogni blocco prendine 10.

::: figure fig:tens4-blocks {fig=s4-tens4-blocks width=0.95}
(a) 36: 3 barre e 6 cubetti. (b) Dieci volte tanto: 10 cubetti formano una barra, quindi i 6 cubetti diventano 6 barre; 10 barre formano una piastra, quindi le 3 barre diventano 3 piastre. Questo fa 360.
:::

Dieci cubetti formano una barra. Quindi 10 volte 6 cubetti sono 6 barre. Dieci barre formano una piastra. Quindi 10 volte 3 barre sono 3 piastre. Nella @fig:tens4-blocks (b) vedi 3 piastre e 6 barre, e nessun cubetto. Questo fa 360. Quindi $36 \times 10 = 360$.

Ogni blocco è diventato il blocco più grande che viene subito dopo. Il 3 era 3 decine, ora è 3 centinaia. Il 6 era 6 unità, ora è 6 decine.

## Frecce sulla tabella del valore posizionale

Una tabella del valore posizionale mostra la stessa cosa senza blocchi. Guarda la @fig:tens4-chart-ten. Ogni cifra si sposta di una posizione verso sinistra. Il posto delle unità ora è vuoto, quindi lo riempie uno 0.

::: figure fig:tens4-chart-ten {fig=s4-tens4-chart-ten width=0.95}
Tabelle del valore posizionale. (a) Le cifre di 36 si spostano di una posizione verso sinistra: 360. (b) Le cifre di 245 si spostano di una posizione verso sinistra: 2450. Lo 0 che riempie il posto delle unità è colorato.
:::

::: proposition prop:tens4-times-ten (Moltiplicare per 10 sposta ogni cifra di una posizione)
Quando moltiplichi un numero naturale per 10, ogni cifra si sposta di una posizione verso sinistra. Il posto delle unità resta vuoto, quindi ci va uno 0. Per esempio, $245 \times 10 = 2450$.
:::

::: proof (Perché funziona)
Ogni posizione vale 10 volte la posizione alla sua destra. Quindi 10 volte una cifra in una posizione è la stessa cifra nella posizione successiva a sinistra. In 245, dieci volte 5 unità sono 5 decine, dieci volte 4 decine sono 4 centinaia, e dieci volte 2 centinaia sono 2 migliaia. Al posto delle unità non resta nulla, quindi c'è uno 0: $2450$.
:::

Ecco perché la regola «scrivi uno 0 dopo il numero» dà la risposta giusta. Non è lo 0, da solo, a rendere il numero più grande. Il numero diventa più grande perché ogni cifra si sposta in una posizione che vale di più.

::: example ex:tens4-ten-times (Moltiplicare per 10)
Calcola (a) $72 \times 10$, (b) $407 \times 10$ e (c) $1250 \times 10$.

*Risposta.* (a) Le 7 decine diventano 7 centinaia e le 2 unità diventano 2 decine: 720. (b) Ogni cifra si sposta di una posizione verso sinistra, anche lo 0: 4 migliaia, 0 centinaia, 7 decine e 0 unità, che fa 4070. (c) Le cifre 1, 2, 5 e 0 si spostano di una posizione verso sinistra, e un nuovo 0 riempie le unità: $12\,500$.
:::

::: pitfall pit:tens4-zero-inside (Il nuovo 0 va alla fine)
Ben scrive $407 \times 10 = 4700$. Ha messo il nuovo 0 nella posizione sbagliata, e lo 0 di 407 si è spostato. Ogni cifra si sposta di una posizione, quindi l'ordine delle cifre resta lo stesso: 4, 0, 7. Il nuovo 0 va al posto delle unità: 4070.
:::

La domanda iniziale ora è facile. 36 scatole di 10 matite sono $36 \times 10 = 360$ matite.

::: check chk:tens4-times-ten
1. Calcola $58 \times 10$ e $10 \times 703$.
2. In $64 \times 10$, quanto vale adesso il 6?
3. Una borsa contiene 10 biglie. Quante biglie ci sono in 125 borse?
:::
