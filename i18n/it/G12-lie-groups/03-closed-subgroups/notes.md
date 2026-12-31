---
title: Note
source: content/G12-lie-groups/03-closed-subgroups/notes.md
source_hash: "16fbd363"
translator: agent
reviewed_by: ""
---

## Storia

Von Neumann dimostrò nel 1929 che un gruppo chiuso di matrici invertibili è una varietà analitica [@vonneumann1929]. La trattazione di Cartan del 1930 contiene il teorema per i sottogruppi chiusi di un gruppo di Lie [@cartan1930]. Il libro di Chevalley del 1946 tratta i gruppi di Lie globalmente, come varietà [@chevalley1946].

Stiefel studiò i sistemi di campi di direzioni sulle varietà nel 1935 [@stiefel1935], e le varietà dei riferimenti portano il suo nome. Hurewicz studiò i gruppi di omotopia di tutte le dimensioni nello stesso anno [@hurewicz1935]. La successione del @thm:gsub-exact-sequence è la parte finale di una successione più lunga per questi gruppi. Steenrod scrisse il primo libro sui fibrati [@steenrod1951].

Montgomery e Samelson studiarono i gruppi che agiscono transitivamente sulle sfere [@montgomerysamelson1943]. Il problema dell'@exr:gsub-sphere-groups nasce da lì. Higham rese veloce l'iterazione di Newton per il fattore polare, con un riscalamento delle matrici, e ne studiò la stabilità [@higham1986].

## Un teorema che non dimostriamo

Un sottogruppo di un gruppo di Lie è un sottogruppo di Lie se è connesso per archi, anche se gli archi sono solo continui. Yamabe lo dimostrò in una nota di due pagine [@yamabe1950]. L'@exr:gsub-arcwise è il caso degli archi lisci.

## Altri libri

[@lee2013, Capitoli 7, 20 e 21] tratta i sottogruppi chiusi, i quozienti e le orbite. [@broeckertomdieck1985, Capitolo I] contiene gli spazi omogenei dei gruppi compatti. [@hall2015] dimostra il teorema del sottogruppo chiuso per i gruppi di matrici, e [@knapp2023] va molto oltre questo capitolo.

Mathlib ha `Subgroup.isOpen_of_mem_nhds` per i sottogruppi aperti, e `QuotientGroup.instIsTopologicalGroup` per il gruppo topologico $G/N$ [@mathlib2026].
