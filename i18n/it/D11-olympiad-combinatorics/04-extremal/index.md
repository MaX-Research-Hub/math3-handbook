---
title: Il principio dell'estremo
source: content/D11-olympiad-combinatorics/04-extremal/index.md
source_hash: "08591f44"
translator: agent
reviewed_by: ""
---

Sette punti nella @fig:xtr-opening definiscono nove rette. Sei di queste rette contengono tre punti, e tre ne contengono solo due. Nel 1893 J. J. Sylvester chiese se ciò debba sempre accadere: se un numero finito di punti non sta tutto su un'unica retta, esiste sempre una retta che passa per esattamente due di essi? La risposta è sì. La dimostrazione più breve trova la retta senza cercarla. Tra tutte le coppie formate da un punto e una retta passante per altri due punti, scegli la coppia alla distanza minima. Quella retta contiene esattamente due dei punti.

::: figure fig:xtr-opening {fig=d11-xtr-opening}
I vertici di un triangolo, i punti medi dei suoi lati e il suo baricentro $P$. Le sei rette piene ne contengono ciascuna tre, e le tre tratteggiate ne contengono due. Tra tutte le coppie formate da un punto e una retta che non lo contiene, $P$ e la retta spessa $\ell$ sono la più vicina, e $\ell$ contiene esattamente due dei punti.
:::

Questo è il metodo del capitolo. Per dimostrare che un oggetto esiste, o che una configurazione è impossibile, scegli un oggetto che renda una certa quantità massima o minima e guarda che cosa comporta la scelta. La scelta è possibile quando la quantità assume un numero finito di valori, oppure valori nei numeri naturali. Allora un breve ragionamento mostra che l'oggetto estremale ha la proprietà che cerchiamo, perché altrimenti esisterebbe un oggetto migliore.

La Sezione 1 espone il metodo e lo prova sui numeri. La Sezione 2 prende un cammino di lunghezza massima in un grafo e trova cicli lunghi. La Sezione 3 prende una coppia di punti più vicina e dimostra il teorema di Sylvester e Gallai. La Sezione 4 prende un controesempio minimo e lo trasforma in una discesa infinita, con il Problema 6 delle Olimpiadi del 1988. La Sezione 5 prende la disposizione che rende minima una somma e unisce punti rossi e blu con segmenti che non si intersecano. L'ultima dimostrazione dà anche un processo, e il monovariante del Capitolo 3 ritorna.

## Obiettivi

Dopo questo capitolo potrai:

- scegliere un oggetto estremale per un problema e spiegare perché esiste;
- usare un cammino di lunghezza massima, un vertice di grado massimo e una coppia di punti più vicina nelle dimostrazioni;
- dimostrare il teorema di Sylvester-Gallai con il ragionamento di Kelly;
- dimostrare un enunciato sui numeri naturali con un controesempio minimo o con una discesa infinita, inclusa la discesa del Problema 6 dell'IMO 1988;
- migliorare una disposizione con una modifica locale e concludere che la disposizione migliore non ha difetti, come nel Problema A4 del Putnam 1979.

## Prerequisiti

Ti servono il [[well-ordering-principle|principio del buon ordinamento]] e il [[least-element|elemento minimo]] di un insieme di numeri naturali dal Capitolo 7 di F1, la [[proof-by-contradiction|dimostrazione per assurdo]] e i [[irrational-number|numeri irrazionali]], entrambi dal Capitolo 3 di F1. Da D1 ti servono i [[graph-path|cammini]], i [[graph-cycle|cicli]] e il [[vertex-degree|grado]] di un vertice, dai Capitoli 9 e 10. Dal Capitolo 3 di questo libro ti serve il [[monovariant|monovariante]], per la Sezione 5.
