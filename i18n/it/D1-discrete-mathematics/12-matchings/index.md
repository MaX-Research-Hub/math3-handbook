---
title: Accoppiamenti
source: content/D1-discrete-mathematics/12-matchings/index.md
source_hash: "310bf996"
translator: agent
reviewed_by: ""
---

Un'azienda ha cinque lavoratori e cinque incarichi, e ogni lavoratore può svolgere solo alcuni degli incarichi. Ogni lavoratore può ottenere un incarico, senza assegnare due volte lo stesso incarico? Un programma ospedaliero pone una domanda simile ogni anno: migliaia di giovani medici ordinano gli ospedali, gli ospedali ordinano i medici, e ogni medico deve andare a un solo ospedale. Queste sono domande sugli accoppiamenti: insiemi di archi di un grafo senza vertici in comune. La @fig:matching mostra un grafo di lavoratori e incarichi e un insieme massimo di coppie.

::: figure fig:matching {fig=d1-matching width=0.45}
Un grafo bipartito con i lati $X = \{x_1, \dots, x_5\}$ e $Y = \{y_1, \dots, y_5\}$. I quattro archi colorati formano un accoppiamento massimo. I vertici vuoti $x_5$ e $y_5$ non sono coperti, e nessun accoppiamento copre tutti e dieci i vertici.
:::

In questo capitolo chiediamo prima quando un grafo bipartito ha un accoppiamento che copre uno dei due lati. Il teorema di Hall dà la risposta: nessun insieme di vertici può avere meno vicini di elementi. Il teorema di Kőnig dice poi che l'accoppiamento massimo ha la cardinalità del più piccolo insieme di vertici che tocca tutti gli archi. I cammini che alternano archi dentro e fuori da un accoppiamento danno un algoritmo veloce e una dimostrazione che un accoppiamento è massimo. Quando entrambi i lati hanno preferenze, l'algoritmo di Gale e Shapley trova coppie che nessuna persona vuole sciogliere. L'ultima sezione espone il teorema di Tutte, che dice quando un grafo qualsiasi ha un accoppiamento che copre tutti i vertici.

## Obiettivi

Dopo questo capitolo potrai:

- trovare un accoppiamento massimo e una copertura di vertici minima di un grafo piccolo, e usare l'uno per dimostrare che l'altra è ottima;
- enunciare e dimostrare il teorema di Hall, e usarlo per grafi bipartiti regolari e quadrati latini;
- dimostrare il teorema di Kőnig;
- trovare cammini aumentanti, dimostrare il teorema di Berge ed eseguire l'algoritmo dei cammini aumentanti;
- eseguire l'algoritmo di Gale e Shapley e dimostrare che produce un accoppiamento stabile;
- usare la condizione di Tutte per dimostrare che un grafo non ha un accoppiamento perfetto.

## Prerequisiti

Ti serve il Capitolo 9: grafi, grafi bipartiti (@def:bipartite-graph) e grafi regolari (@def:graph-regular). Dal Capitolo 10 ti servono cammini, cicli e componenti, e il fatto che un grafo è bipartito esattamente quando non ha cicli dispari (@thm:bipartite-odd-cycle). Le dimostrazioni usano l'[[strong-induction|induzione forte]] da F1 e il conteggio in due modi.
