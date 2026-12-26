---
title: Note
source: content/G1-topology/08-filters-nets/notes.md
source_hash: "8c323171"
translator: agent
reviewed_by: ""
---

## Storia

E. H. Moore e H. L. Smith diedero la prima teoria generale dei limiti nel 1922 [@moore1922]. I loro limiti sono definiti lungo un insieme di indici in cui due indici hanno sempre un indice comune che viene dopo. I loro esempi comprendono il limite di una successione, il limite di una funzione in un punto e l'integrale di Riemann. Queste successioni di Moore e Smith sono le reti di questo capitolo. Il nome «rete» e la definizione di sottorete che usiamo arrivarono dopo, con J. L. Kelley nel 1950 [@kelley1950conv]. Kelley introdusse le reti universali, dimostrò che ogni rete ha una sottorete universale e diede così alle reti la forza degli ultrafiltri.

Henri Cartan introdusse i filtri e gli ultrafiltri in due brevi note del 1937 [@cartan1937]. Cartan era un membro del gruppo Bourbaki, e Bourbaki fece dei filtri il linguaggio dei limiti nella sua *Topologia generale*, i cui primi capitoli uscirono nel 1940. Richard Arens diede lo spazio dell'@exr:fil-arens nel 1950 [@arens1950], in una nota sui limiti di successioni.

## Dove porta questo capitolo

Il Capitolo 9 dimostra il teorema di Tychonoff con gli ultrafiltri: un ultrafiltro su un prodotto di spazi compatti ha immagini sui fattori che convergono (@prop:fil-image-ultrafilter, @exr:fil-product-convergence), e quindi converge. Lo stesso capitolo costruisce $\beta \mathbb{N}$ come spazio degli ultrafiltri su $\mathbb{N}$. Il Capitolo 11 definisce i filtri di Cauchy e gli spazi uniformi completi, dove i filtri prendono il posto delle successioni di Cauchy. In F9, il forcing costruisce nuovi modelli della teoria degli insiemi a partire da filtri generici su un ordine parziale.

## Altri libri

[@engelking1989, Sezione 1.6] tratta reti e filtri fianco a fianco e dà la storia. [@munkres2000, Capitolo 3] sviluppa le reti in una serie di esercizi supplementari. In Mathlib ogni limite è un enunciato sui filtri [@mathlib2026]. Il tipo dei filtri è `Filter`, con `Filter.NeBot` per i filtri senza $\emptyset$, e `Filter.Tendsto`, `nhds`, `Filter.map`, `Filter.atTop` e `nhdsWithin` sono i nomi della @sec:fil-filters. Un punto di accumulazione di un filtro è `ClusterPt`, e un punto di accumulazione di una funzione lungo un filtro, come una rete, è `MapClusterPt`. Gli ultrafiltri sono `Ultrafilter`, con l'immagine `Ultrafilter.map` e l'estensione `Ultrafilter.of` di un filtro a un ultrafiltro. Gli spazi sequenziali sono `SequentialSpace`, con `IsSeqClosed` per gli insiemi sequenzialmente chiusi, e ogni `FirstCountableTopology` ne è un'istanza. Il @thm:fil-compact-ultrafilters è `isCompact_iff_ultrafilter_le_nhds`, e la parte 3 del @thm:fil-closure-filters per le successioni è `tendsto_nhds_unique`.
