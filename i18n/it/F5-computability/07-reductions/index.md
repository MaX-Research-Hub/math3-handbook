---
title: "Riduzioni e teorema di Rice"
source: content/F5-computability/07-reductions/index.md
source_hash: "93ac757e"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha dimostrato che un problema, l'insieme dell'arresto $K$, è indecidibile. Questo capitolo estende quel risultato ad altri problemi con un unico metodo. Per mostrare che un problema $B$ è indecidibile, si calcola da ogni domanda su $K$ una domanda su $B$ con la stessa risposta. Una procedura di decisione per $B$ allora deciderebbe $K$. Una tale funzione è una riduzione, e la @fig:rice-opening disegna le riduzioni del capitolo. La casella degli insiemi di indici rappresenta ciascuno di tali insiemi o il suo complementare. Le frecce portano a domande su programmi, un rompicapo con tessere del domino, a equazioni tra parole e alla logica di F2.

::: figure fig:rice-opening {fig=f5-rice-opening width=1.0}
Le riduzioni del capitolo. Ogni freccia da un problema a un altro è una funzione calcolabile che trasforma le domande del primo in domande del secondo con la stessa risposta, così l'indecidibilità scorre lungo le frecce. Tutto parte dall'insieme dell'arresto $K$ del Capitolo 6. I risultati nelle caselle tratteggiate sono enunciati senza dimostrazione.
:::

Il pacchetto Go `examples/F5/reduce` costruisce e verifica le riduzioni delle Sezioni 4 e 5.

## Obiettivi

Dopo questo capitolo saprai:

- definire le riduzioni molti-uno e uno-uno e usarle per trasferire decidibilità e indecidibilità;
- dimostrare che la totalità e l'equivalenza di programmi sono indecidibili;
- enunciare e dimostrare il teorema di Rice, e distinguere gli insiemi di indici dalle proprietà dei programmi;
- risolvere piccole istanze del problema di corrispondenza di Post, e costruire l'istanza di una macchina di Turing;
- dimostrare che il problema della parola per i semigruppi è indecidibile;
- scrivere l'esecuzione di una macchina di Turing come un enunciato del primo ordine e dimostrare il teorema di Church.

## Prerequisiti

Dal Capitolo 6 servono l'insieme dell'arresto $K$ (@def:halt-halting-set, @thm:halt-halting), il teorema s-m-n (@thm:halt-smn) e la funzione universale $\Phi$ (@thm:halt-universal). Dal Capitolo 2 servono le macchine di Turing, le loro configurazioni $u\,q\,v$ (@def:turm-configuration) e le macchine a senso unico (@thm:turm-one-way). Qui la testina legge la prima lettera di $v$, i simboli vuoti agli estremi sono omessi, e $v$ può essere vuota. Da F2 servono gli enunciati del primo ordine e la validità, e l'enunciato del teorema di Church (@thm:henk-church).
