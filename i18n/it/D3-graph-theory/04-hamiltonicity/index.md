---
title: Cicli hamiltoniani oltre Dirac
source: content/D3-graph-theory/04-hamiltonicity/index.md
source_hash: "a1493b12"
translator: agent
reviewed_by: ""
---

Nel 1857 Hamilton vendette un rompicapo, il gioco icosiano: trovare un giro chiuso lungo gli spigoli di un dodecaedro che visiti ogni vertice una sola volta. Il primo grafo della @fig:ham-opening mostra una soluzione. Anche il secondo grafo proviene da un solido, con nove facce, ma non esiste alcun giro chiuso. Ogni arco di questo grafo unisce un punto pieno a un punto vuoto, quindi un giro chiuso deve alternare i due tipi. Ci sono cinque punti pieni e sei punti vuoti, quindi il giro non può chiudersi.

::: figure fig:ham-opening {fig=d3-ham-opening width=0.8}
(a) Il dodecaedro con un ciclo hamiltoniano. (b) Il grafo di Herschel, con 11 vertici e 18 archi. Ogni arco unisce uno dei 5 vertici pieni a uno dei 6 vertici vuoti, quindi il grafo non ha alcun ciclo hamiltoniano.
:::

In D1 abbiamo dimostrato il teorema di Dirac: un grafo con $n \ge 3$ vertici e tutti i gradi almeno $n/2$ è hamiltoniano. In questo capitolo andiamo oltre in due direzioni. Innanzitutto troviamo condizioni più deboli che garantiscono comunque l'esistenza di un ciclo hamiltoniano. Sono la condizione di Ore sulle coppie di vertici, la chiusura di Bondy e Chvátal, la condizione di Chvátal sulla successione dei gradi e il teorema di Chvátal ed Erdős. In secondo luogo troviamo modi per dimostrare che un grafo non ha alcun ciclo hamiltoniano: conteggi di componenti, tenacità, un'analisi completa dei casi per il grafo di Petersen e la formula di Grinberg per i grafi piani. Alla fine calcoliamo cicli hamiltoniani, esattamente con un programma dinamico e rapidamente con un'euristica.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che un grafo è hamiltoniano con le condizioni di Ore, Chvátal e Chvátal-Erdős, e con la sua chiusura;
- trasformare un enunciato sui cicli hamiltoniani in uno sui cammini hamiltoniani, e viceversa;
- dimostrare che un grafo non ha alcun ciclo hamiltoniano con la tenacità, un conteggio bipartito, un'analisi dei casi o la formula di Grinberg;
- trovare un ciclo hamiltoniano di un grafo con 20 vertici esattamente in tempo $2^n n^2$, e di un grande grafo casuale mediante rotazioni.

## Prerequisiti

Da D1 ti servono i [[hamiltonian-cycle|cicli hamiltoniani]], il teorema di Dirac (@thm:dirac) con la sua @fig:dirac-rotation, la @prop:conn-hamilton-components, gli [[independent-set|insiemi indipendenti]], i [[plane-graph|grafi piani]] con le loro facce e la formula di Eulero. Dal Capitolo 1 ti servono la [[k-connected-graph|connettività]] $\kappa(G)$, il lemma del ventaglio (@lem:kcon-fan) e il teorema di Dirac sui cicli (@prop:kcon-dirac-cycle).
