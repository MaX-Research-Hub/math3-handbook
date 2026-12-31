---
title: Note
source: content/D1-discrete-mathematics/12-matchings/notes.md
source_hash: "2e8bceb8"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius nel 1912 e nel 1917, e Kőnig nel 1915 e nel 1916, studiarono quando qualche prodotto nello sviluppo di un determinante non è nullo. Per una tabella di zeri e uni, la domanda è se un grafo bipartito ammetta un accoppiamento perfetto [@schrijver2005]. Kőnig dimostrò nel 1916 che un grafo bipartito regolare ammette un accoppiamento perfetto e che i suoi archi si decompongono in accoppiamenti perfetti [@konig1916]. Nel 1931 dimostrò il teorema sugli accoppiamenti e le coperture [@konig1931], ed Egerváry nello stesso anno ne diede una versione con pesi [@egervary1931]. Hall dimostrò nel 1935 il suo teorema sui rappresentanti distinti [@hall1935]. La breve dimostrazione per induzione della @sec:hall-theorem è quella che Halmos e Vaughan pubblicarono nel 1950, in un articolo che esponeva il teorema come un problema di matrimoni [@halmos1950].

Petersen dimostrò nel 1891 che un grafo 3-regolare privo di ponti ammette un accoppiamento perfetto [@petersen1891], in un lungo articolo sui fattori dei grafi. Tutte trovò la condizione per grafi arbitrari nel 1947 [@tutte1947], e Berge descrisse gli accoppiamenti massimi mediante cammini aumentanti nel 1957 [@berge1957]. Edmonds diede il primo algoritmo polinomiale per gli accoppiamenti massimi nei grafi qualsiasi nel 1965 [@edmonds1965]. Il suo articolo sosteneva inoltre che un algoritmo è buono quando il suo tempo cresce come un polinomio nella dimensione dei dati in ingresso. Hopcroft e Karp resero più veloce la ricerca bipartita nel 1973 [@hopcroft1973].

Gale e Shapley descrissero gli accoppiamenti stabili per i matrimoni e per le ammissioni universitarie nel 1962 [@gale1962]. Birkhoff dimostrò nel 1946 il suo teorema sulle matrici bistocastiche [@birkhoff1946], con un passo che è il teorema di Hall.

## Dove porta

Il teorema di Kőnig è un caso particolare del teorema del flusso massimo e del taglio minimo nelle reti, ed entrambi sono casi della dualità della programmazione lineare. Un volume successivo sugli algoritmi tratta i flussi, gli accoppiamenti pesati e il metodo ungherese, che trova un accoppiamento perfetto di peso totale minimo. Il Capitolo 13 colora gli archi di un grafo, e ogni classe di colore è un accoppiamento. Gli accoppiamenti nei grafi casuali, e il numero di accoppiamenti perfetti, che è il permanente di una matrice, sono oggetti della combinatoria probabilistica e algebrica.

## Altri libri

[@west2001, Capitolo 3] dimostra i teoremi di Hall, Kőnig, Tutte e Petersen, tratta gli algoritmi di questo capitolo e contiene molti esercizi. [@bondy2008, Capitolo 16] tratta gli accoppiamenti con cura, incluso l'algoritmo di Edmonds. [@diestel2017, Capitolo 2] è breve e dà la dimostrazione del teorema di Tutte che questo capitolo omette. [@lovasz2003, Capitolo 10] è un'introduzione elementare. Gusfield e Irving hanno scritto un libro sugli accoppiamenti stabili [@gusfield1989].
