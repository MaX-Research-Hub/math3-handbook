---
title: Passeggiate, cammini e connettività
source: content/D1-discrete-mathematics/10-connectivity/index.md
source_hash: "16503226"
translator: agent
reviewed_by: ""
---

Un labirinto è un grafo. I vertici sono i luoghi dove un corridoio si divide o termina, e gli archi sono i corridoi tra essi. Per uscire dal labirinto serve un cammino da dove ti trovi fino all'uscita, e il cammino più breve di questo tipo ti dice quanti corridoi devi percorrere. Un computer trova questo cammino con una ricerca che si propaga dal punto di partenza un passo alla volta, a strati, come un'onda sull'acqua.

Questo capitolo studia come un grafo tiene insieme. Si comincia con le passeggiate, le liste di vertici che un viaggiatore attraversa, e con i loro tipi particolari: i percorsi, i cammini e i cicli. Un grafo è connesso quando si può arrivare da ogni vertice a ogni altro vertice, e ogni grafo si spezza in pezzi connessi, le sue componenti connesse. Due ricerche individuano queste componenti: la visita in ampiezza, che trova anche i cammini minimi, e la visita in profondità, che trova anche gli archi la cui perdita sconnette il grafo. La @fig:walk-trail-path mostra una passeggiata, un percorso e un cammino in un piccolo grafo.

::: figure fig:walk-trail-path {fig=d1-walk-trail-path width=0.95}
Una passeggiata, un percorso e un cammino in un grafo. I numeri sugli archi colorati sono i passi che li usano. La passeggiata $(1, 2, 5, 2, 3)$ percorre due volte l'arco $25$. Il percorso $(6, 1, 2, 3, 4, 5, 2)$ non usa nessun arco due volte, ma passa due volte per il vertice 2. Il cammino $(6, 5, 4, 3)$ non ripete nulla.
:::

Poi il capitolo torna ai ponti di Königsberg. Il teorema di Eulero dice esattamente quando un grafo connesso ha una passeggiata che usa ogni arco una volta, e l'algoritmo di Hierholzer trova una passeggiata così. La stessa domanda per i vertici invece che per gli archi, un ciclo che passa per ogni vertice una volta, sembra simile ma è molto più difficile: non si conosce alcun test veloce, e il teorema di Dirac dà solo una condizione sufficiente. Il capitolo finisce con un test per i grafi bipartiti: un grafo è bipartito esattamente quando non ha cicli di lunghezza dispari.

## Obiettivi

Dopo questo capitolo potrai:

- distinguere passeggiate, percorsi, cammini e cicli, e ridurre una passeggiata a un cammino;
- dimostrare che la raggiungibilità è una relazione di equivalenza, e trovare le componenti connesse di un grafo;
- eseguire la visita in ampiezza a mano e con un programma, e dimostrare che trova le distanze;
- eseguire la visita in profondità, e trovare i ponti di un grafo;
- stabilire con il teorema di Eulero se un grafo ha un percorso euleriano o un circuito euleriano, e trovarne uno con l'algoritmo di Hierholzer;
- dimostrare il teorema di Dirac, e mostrare che un grafo non ha un ciclo hamiltoniano in casi semplici;
- dimostrare che un grafo è bipartito esattamente quando non ha un ciclo dispari, e trovare una colorazione a due colori o un ciclo dispari con un programma.

## Prerequisiti

Ti serve il Capitolo 9: grafi, gradi e lemma delle strette di mano (@thm:handshake), sottografi, grafi bipartiti (@def:bipartite-graph) e il tipo di grafo dell'@alg:graph-type. Da F1 ti servono [[equivalence-relation|relazioni di equivalenza]] e le loro [[equivalence-class|classi]] (F1, Capitolo 6), le dimostrazioni per [[proof-by-contradiction|contraddizione]] e l'[[strong-induction|induzione forte]] (F1, Capitolo 7).
