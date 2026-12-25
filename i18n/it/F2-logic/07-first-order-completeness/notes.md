---
title: Note
source: content/F2-logic/07-first-order-completeness/notes.md
source_hash: "fa7d2b8a"
translator: agent
reviewed_by: ""
---

## Storia

K. Gödel dimostrò il teorema di completezza nel 1930, per gli assiomi e le regole della logica del primo ordine del suo tempo [@godel1930]. La sua dimostrazione porta una formula in forma prenessa e riduce la questione a una sequenza di formule proposizionali (@exr:henk-godel). L. Henkin pubblicò la dimostrazione di questo capitolo nel 1949 [@henkin1949]. Le sue nuove costanti come testimoni e il suo modello costruito a partire dai termini del linguaggio sono il metodo che segue oggi la maggior parte dei libri. Lo stesso metodo dimostra la completezza per altre logiche, come mostrano le note dei volumi successivi. A. Church dimostrò nel 1936 che nessun metodo effettivo decide la validità nella logica del primo ordine [@church1936], e A. Turing lo dimostrò indipendentemente con le sue macchine [@turing1937].

## Dove porta questo capitolo

Il Capitolo 8 trae le prime conseguenze del teorema. La compattezza ne segue come nell'@exr:henk-compactness, e il @cor:henk-countable-model è il primo teorema di Löwenheim e Skolem. Il Capitolo 8 dà anche una seconda dimostrazione della compattezza con ultraprodotti, che non usa derivazioni. Il Capitolo 9 studia teorie complete, che decidono ogni enunciato come fa la teoria $T^{*}$ del @thm:henk-lindenbaum. I Capitoli 10 e 11 lavorano nell'aritmetica di Peano, e il confronto della @sec:henk-consequences vi ritorna. F5, *Calcolabilità*, dimostra il teorema di Church, e F8, *Teoria dei modelli*, costruisce modelli con il metodo di questo capitolo e con i modelli dei termini di altre teorie.

## Altri libri

D. van Dalen, *Logic and Structure* [@vandalen2013], dimostra la completezza per la deduzione naturale con il metodo di Henkin, con testimoni e un modello dei termini come in questo capitolo. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], dà la stessa dimostrazione per un sistema di Hilbert. H.-D. Ebbinghaus, J. Flum e W. Thomas, *Mathematical Logic* [@ebbinghaus2021], la dimostrano per un calcolo dei sequenti, e usano il modello dei termini per teorie con e senza testimoni. R. M. Smullyan, *First-Order Logic* [@smullyan1968], dimostra la completezza con i tableau analitici e gli insiemi di Hintikka (@exr:henk-hintikka). Lì la ricerca fallita di una derivazione dà direttamente il contromodello.
