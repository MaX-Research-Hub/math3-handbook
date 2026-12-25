---
title: "Insiemi ricorsivamente enumerabili e il teorema di ricorsione"
source: content/F5-computability/08-computably-enumerable/index.md
source_hash: "34a80178"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha elencato l'insieme di arresto $K$ con l'esecuzione intrecciata, anche se nessun programma lo decide. La @fig:cenum-opening mostra l'elenco. Ogni elemento di $K$ compare dopo un tempo finito, ma un numero che non è ancora comparso potrebbe comunque comparire. Questo capitolo studia gli insiemi che un programma può elencare in questo modo, gli insiemi ricorsivamente enumerabili. Sono gli insiemi che F2 ha chiamato elencabili, e i teoremi di una teoria con assiomi elencabili ne formano uno.

::: figure fig:cenum-opening {fig=f5-cenum-opening width=1.0}
L'esecuzione intrecciata elenca $K$. In alto, i numeri da $0$ a $29$ nel loro ordine. In basso, i $29$ elementi di $K$ che le fasi da $0$ a $30$ elencano, nell'ordine in cui le loro esecuzioni si fermano. Una linea unisce ogni numero alla sua posizione nell'elenco. Le linee si incrociano per $9$ e $10$, a $20$ e $21$ e a $27$ e $28$, e $22$, il cui programma $\mathrm{dec}(0, 1)$ non si ferma mai, non ha linea.
:::

La seconda metà del capitolo riguarda i programmi che usano il proprio numero. Il teorema di ricorsione di Kleene afferma che ogni trasformazione calcolabile di programmi lascia invariata la funzione di qualche programma. Fornisce programmi che stampano il proprio testo, e una seconda dimostrazione del teorema di Rice.

Il pacchetto Go `examples/F5/ce` elenca insiemi, decide un insieme a partire da due elenchi, contiene un programma Go che stampa il proprio testo ed esegue il punto fisso del teorema di ricorsione.

## Obiettivi

Dopo questo capitolo saprai:

- definire gli insiemi ricorsivamente enumerabili e dimostrare che quattro forme della definizione coincidono;
- dimostrare che un insieme è decidibile esattamente quando esso e il suo complementare sono ricorsivamente enumerabili, e collocare $K$ e il suo complementare;
- dimostrare che i teoremi di una teoria con assiomi elencabili formano un insieme ricorsivamente enumerabile, e che una teoria completa di questo tipo è decidibile;
- usare il teorema di Rice-Shapiro per dimostrare che una classe di funzioni non ha un insieme elencabile di indici;
- enunciare e dimostrare il teorema di ricorsione di Kleene, e scrivere un programma che stampa il proprio testo;
- dimostrare che due insiemi ricorsivamente enumerabili disgiunti possono essere tali che nessun insieme decidibile li separi.

## Prerequisiti

Dal Capitolo 6 servono i domini $W_e$ (@def:halt-index), l'insieme di arresto $K$ (@def:halt-halting-set, @thm:halt-halting), la funzione universale $\Phi$ (@thm:halt-universal), il teorema s-m-n (@thm:halt-smn), il riempimento (@prop:halt-padding) e l'esecuzione intrecciata (@prop:halt-dovetail). Dal Capitolo 7 servono le riduzioni molti-uno (@def:rice-many-one), $K \equiv K_0$ (@prop:rice-k-k0), la completezza di $K$ (@exr:rice-k-complete), il teorema di Rice (@thm:rice-rice) e il teorema di Church (@thm:rice-church). Dal Capitolo 4 servono il predicato $T$ di Kleene (@def:murec-t-predicate), la forma normale (@thm:murec-normal-form) e i grafi delle funzioni calcolabili (@exr:murec-graph). Dal Capitolo 5 serve il combinatore di punto fisso (@thm:lcalc-fixed-point). Da F2 servono l'elenco degli enunciati validi (@prop:henk-listable), le teorie complete (@def:dfn-complete-theory) e il lemma diagonale (@thm:inc-diagonal).
