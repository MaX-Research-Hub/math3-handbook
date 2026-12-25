---
title: Tabelle e grafici
source: content/S11-expressions-and-equations/07-both-sides/04-tables-and-graphs.md
source_hash: "26f03659"
translator: agent
reviewed_by: ""
---

Ana ha 4 euro nel salvadanaio e mette da parte 3 euro ogni settimana. Ben ha 10 euro e mette da parte 1 euro ogni settimana. Dopo $x$ settimane Ana ha $3x + 4$ euro e Ben ha $x + 10$ euro. Quando hanno la stessa somma? Questa è di nuovo la domanda $3x + 4 = x + 10$, l'equazione delle biglie di Mia. La @fig:bot-table risponde con una [[table-of-values|tabella dei valori]].

::: figure fig:bot-table {fig=s11-bot-table width=0.85}
I risparmi di Ana e di Ben settimana per settimana. Alla settimana 3 entrambi hanno 13 euro. L'ultima riga mostra la somma di Ana meno quella di Ben: cresce di 2 ogni settimana, quindi è 0 solo alla settimana 3.
:::

Leggi la tabella da sinistra a destra. All'inizio Ben ha 6 euro in più. Ogni settimana Ana mette da parte 2 euro in più di Ben, quindi il divario si riduce di 2. Dopo 3 settimane il divario è 0 ed entrambi hanno 13 euro. Dopo, Ana ha di più. Quindi $x = 3$ è la soluzione, e l'ultima riga mostra che non ce n'è un'altra.

## Il metodo della tabella

Una tabella dei valori dei due membri trova una soluzione nella colonna in cui i due membri coincidono. È un buon primo tentativo quando la soluzione è un numero intero piccolo.

::: example ex:bot-table (Risoluzione con una tabella)
Risolvi $5x - 3 = 2x + 9$ con una tabella.

Passo 1. Fai una riga per ogni membro e riempila per $x = 1, 2, 3, 4, 5$.

Passo 2. Cerca la colonna in cui le righe coincidono. Nella @fig:bot-sign-table coincidono per $x = 4$, dove entrambi i membri valgono 17.

Passo 3. Guarda il divario tra le righe. Cambia di 3 da una colonna all'altra, quindi le righe coincidono in una sola colonna. La soluzione è $x = 4$.
:::

## Il metodo del grafico

Possiamo anche disegnare ogni membro di $3x + 4 = x + 10$ come una retta. Prendi i punti $(x, 3x + 4)$ per Ana e i punti $(x, x + 10)$ per Ben. Ogni insieme di punti sta su una retta, come nella @fig:bot-graph. Le due rette si incrociano in un punto.

::: figure fig:bot-graph {fig=s11-bot-graph width=0.7}
Le rette $y = 3x + 4$ e $y = x + 10$ si incrociano nel punto $(3, 13)$. Scendi dal punto d'intersezione all'asse $x$ per leggere la soluzione $x = 3$.
:::

Nel punto d'intersezione entrambe le rette hanno la stessa altezza. Quindi la prima coordinata del punto d'intersezione è una soluzione dell'equazione, e la seconda coordinata è il valore comune dei due membri.

::: remark rem:bot-graph (Le soluzioni sono punti d'intersezione)
Un numero $s$ è una soluzione dell'equazione $A = B$ esattamente quando i grafici di $y = A$ e $y = B$ si incontrano in un punto con prima coordinata $s$. Per un'equazione di primo grado i grafici sono rette. Due rette con pendenze diverse si incrociano in esattamente un punto, come nella @prop:bot-one-solution.
:::

La pendenza di una retta è il coefficiente di $x$. La retta di Ana sale di 3 a ogni passo di 1 verso destra, e quella di Ben sale di 1. Della pendenza si parla ancora nel Capitolo 12 e nei volumi successivi.

## Quando la tabella non trova la risposta

Una tabella con numeri interi può non trovare una soluzione. L'equazione $6x + 5 = 2x + 7$ ha soluzione $\frac{1}{2}$, che sta tra le colonne $x = 0$ e $x = 1$. Per $x = 0$ il primo membro è più piccolo, per $x = 1$ è più grande, quindi il sorpasso avviene tra 0 e 1. La @fig:bot-between aggiunge le colonne tra 0 e 1.

::: figure fig:bot-between {fig=s11-bot-between width=0.7}
I due membri di $6x + 5 = 2x + 7$ per $x$ da 0 a 1 con passi di $\frac{1}{4}$. I membri coincidono per $x = \frac{1}{2}$, dove entrambi valgono 8.
:::

Un grafico mostra la stessa cosa: le rette si incrociano tra le linee della griglia. Puoi vedere più o meno dove si incrociano, ma non il valore esatto. Quindi una tabella o un grafico ti danno una stima, e le mosse della @sec:moving-terms trovano la risposta esatta.

## Rette che non si incontrano mai

Ecco un controesempio: un'equazione in cui né la tabella né il grafico trovano una soluzione. Prendi $x + 2 = x + 5$. Il secondo membro è sempre 3 in più del primo. La @fig:bot-parallel mostra le rette $y = x + 5$ e $y = x + 2$.

::: figure fig:bot-parallel {fig=s11-bot-parallel width=0.7}
Le rette $y = x + 5$ e $y = x + 2$ hanno la stessa pendenza. Il divario tra loro è 3 per ogni $x$, quindi non si incontrano mai.
:::

Le rette non si incrociano, quindi l'equazione non ha soluzione. Con le mosse vedi la stessa cosa: togli $x$ da entrambi i membri e ottieni $2 = 5$, che è falso. Questo succede quando $a = c$ in $ax + b = cx + d$, e il Capitolo 12 lo studia.

::: pitfall pit:bot-read-graph (Un grafico dà solo una stima)
Le rette di $6x + 5 = 2x + 7$ si incrociano vicino a $x = 0.5$. Puoi leggere male il valore come $x = 0.4$ oppure $x = 0.6$. Tratta un valore letto da un grafico come una stima e controllalo per sostituzione: $6 \cdot 0.4 + 5 = 7.4$ e $2 \cdot 0.4 + 7 = 7.8$, quindi $0.4$ non è una soluzione.
:::

::: check chk:bot-tables
1. Costruisci una tabella dei valori di $2x + 1$ e $x + 4$ da $x = 0$ a $5$. In quale colonna le righe coincidono?
2. Senza disegnare: dove si incontrano le rette $y = 4x - 1$ e $y = 2x + 5$?
3. Le rette $y = 2x + 1$ e $y = 2x - 3$ si incontrano? Spiega con l'equazione $2x + 1 = 2x - 3$.
:::
