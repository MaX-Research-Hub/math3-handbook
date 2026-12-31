---
title: "Accoppiamenti nei grafi qualsiasi: il teorema di Tutte e la decomposizione di Gallai-Edmonds"
source: content/D3-graph-theory/02-general-matchings/index.md
source_hash: "074e622b"
translator: agent
reviewed_by: ""
---

Dodici studenti devono lavorare a coppie, e due studenti possono accoppiarsi quando si conoscono. Il grafo della @fig:gmat-opening mostra chi conosce chi. Riescono tutti e dodici a trovare un compagno? No. Se i due studenti $s$ e $t$ restano a casa, gli altri si dividono in quattro gruppi di dimensione dispari. In ogni gruppo dispari uno studente deve mettersi in coppia con $s$ o $t$, e loro sono solo due.

::: figure fig:gmat-opening {fig=d3-gmat-opening width=0.8}
Dodici studenti. Senza $s$ e $t$ restano quattro componenti dispari, in quattro colori: i triangoli $abc$, $def$ e $hij$ e il vertice singolo $g$. Quindi almeno due studenti restano senza compagno.
:::

Il teorema di Tutte afferma che un insieme di studenti come questo è l'unico ostacolo a un accoppiamento perfetto. In D1 abbiamo dimostrato la metà facile. In questo capitolo dimostriamo il teorema, lo trasformiamo in una formula per la dimensione di un accoppiamento massimo e descriviamo la struttura comune a tutti gli accoppiamenti massimi. L'algoritmo dei fiori di Edmonds trova un accoppiamento massimo e l'insieme che dimostra che è massimo.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare il teorema di Tutte e usarlo per dimostrare che un grafo ha un accoppiamento perfetto;
- calcolare il difetto di un grafo piccolo e trovare una barriera, un insieme che dimostra che un accoppiamento è massimo;
- stabilire se un grafo è fattor-critico, e costruirne una decomposizione in orecchie dispari;
- trovare gli insiemi di Gallai-Edmonds $D$, $A$ e $C$ di un grafo e descrivere ogni accoppiamento massimo con essi;
- eseguire a mano l'algoritmo dei fiori di Edmonds: far crescere alberi alternati, ridurre i fiori e riportare indietro i cammini aumentanti;
- usare le identità di Gallai per trasformare un accoppiamento massimo in una copertura di archi minima.

## Prerequisiti

Da D1 servono [[matching|gli accoppiamenti]], [[perfect-matching|gli accoppiamenti perfetti]], [[vertex-cover|le coperture di vertici]] e [[augmenting-path|i cammini aumentanti]], con i teoremi di Hall, Kőnig, Berge, Tutte e Petersen (Capitolo 12). L'algoritmo dell'@alg:bipartite-matching e il @pit:match-odd-cycles sono il punto di partenza della @sec:gmat-blossom. Dal Capitolo 1 servono [[ear-decomposition|le orecchie e le orecchie chiuse]] (@def:kcon-ear-decomposition). I programmi usano il tipo per i grafi di D1 (@alg:graph-type).
