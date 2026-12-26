---
title: Note
source: content/A9-lie-algebras/12-weyl-character-formula/notes.md
source_hash: "285ada5a"
translator: agent
reviewed_by: ""
---

## Storia

Hermann Weyl dimostrò la formula dei caratteri nei suoi articoli del 1925 e 1926 sulle rappresentazioni dei gruppi semisemplici [@weyl1925]. La sua dimostrazione usava l'analisi sui gruppi compatti: la formula di integrazione della @sec:wchf-link-a8 e l'ortogonalità dei caratteri. Harish-Chandra determinò il centro dell'algebra inviluppante nel 1951 [@harishchandra1951]. Freudenthal pubblicò la sua formula per le molteplicità nel 1954 [@freudenthal1954]. La dimostrazione in questo libro è il calcolo della traccia della @sec:wchf-freudenthal. Kostant espresse le molteplicità mediante la funzione di partizione nel 1959 [@kostant1959].

La dimostrazione algebrica della @sec:wchf-character-formula richiede solo l'elemento di Casimir. Una dimostrazione con gli stessi passi, che costruisce i moduli in modo diverso, si trova in [@etingof2022, Sezione 26.4].

## Dove porta questo capitolo

Questo capitolo chiude il volume. Il percorso è andato dalle matrici chiuse rispetto alla parentesi di Lie ai sistemi di radici, poi all'elenco delle algebre semplici. Si è concluso con i loro moduli di dimensione finita e con i loro caratteri.

La formula dei caratteri è valida anche per le algebre di Kac-Moody, in una forma opportuna e per una classe opportuna di moduli di peso massimo [@kac1990]. Lì l'identità del denominatore diventa un'identità tra un prodotto infinito e una somma infinita. Nel caso infinito più semplice si tratta dell'identità del prodotto triplo di Jacobi. Di queste algebre si occupa il volume *Algebre di Kac-Moody*. I gruppi di Lie compatti, dove nacque la formula di Weyl, sono l'argomento di *Gruppi di Lie*.

In Mathlib [@mathlib2026] l'istanza `LieModule.Weight.instFinite` afferma che un modulo noetheriano senza torsione ha un numero finito di pesi. Il nome `LieCharacter` indica un omomorfismo da un'algebra di Lie al suo anello degli scalari. Questa è una nozione diversa da un carattere formale. Nella versione che questo libro usa non abbiamo trovato alcun carattere formale, alcun vettore di Weyl e nessuna delle formule di Freudenthal, Weyl e Harish-Chandra.

## Altri libri

Humphreys [@humphreys1972] dimostra le formule di Freudenthal, Weyl e Kostant. Carter [@carter2005] tratta la formula dei caratteri per le algebre semplici e successivamente per quelle affini. Kac [@kac1990] tratta il caso generale fin dall'inizio.
