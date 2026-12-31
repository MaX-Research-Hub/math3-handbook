---
title: Note
source: content/G12-lie-groups/01-lie-groups-and-algebras/notes.md
source_hash: "342c99d7"
translator: agent
reviewed_by: ""
---

## Storia

Lie studiò i gruppi di trasformazioni vicino all'identità, attraverso le loro trasformazioni infinitesime [@lie1888]. Killing iniziò la classificazione delle algebre di Lie semplici su $\mathbb{C}$ nello stesso anno [@killing1888]. I gruppi $GL(n)$, $SL(n)$, $O(n)$ e $Sp(2n)$ portano il nome di gruppi classici dal titolo del libro di Weyl [@weyl1939]. Il libro di Chevalley [@chevalley1946] tratta un gruppo di Lie come una varietà nel suo insieme, e quindi le domande sulle componenti e sui centri trovano lì il loro posto. Hawkins descrive i primi anni [@hawkins2000].

Schur trovò le più grandi algebre commutative di matrici nel 1905 [@schur1905b]. La breve dimostrazione dell'@exr:gliea-schur-commuting è dovuta a Mirzakhani [@mirzakhani1998]. Bianchi elencò le algebre di Lie di dimensione 3 in nove tipi, perché cercava gli spazi di dimensione 3 con un gruppo di moti [@bianchi1898].

## Dove porta

Il Capitolo 2 trova il prodotto vicino a $e$ dalla parentesi di Lie. Il Capitolo 3 tratta i sottogruppi e le sott algebrae, e il Capitolo 4 i gruppi con una data algebra di Lie. La circonferenza $S^1$ e la sfera $S^3$ sono gruppi di Lie, e lo è anche l'insieme $S^0$ di due punti. Queste sono le uniche sfere con questa proprietà. Un esercizio del Capitolo 5 lo dimostra. Il Capitolo 10 usa le forme reali compatte.

## Altri libri

[@hall2015, Capitoli 1 e 3] tratta i gruppi classici e le loro algebre di Lie per i gruppi di matrici. [@lee2013, Capitoli 7 e 8] tratta i gruppi di Lie generali. [@knapp2023, Capitolo I] tratta i prodotti semidiretti e le forme reali. [@broeckertomdieck1985, Sezioni I.1–I.3] è un breve inizio che mira ai gruppi compatti.

Mathlib contiene la parentesi di Lie dei campi left-invariant come `GroupLieAlgebra.bracket_def` [@mathlib2026]. Per i gruppi topologici contiene `Subgroup.isOpen_of_mem_nhds`: un sottogruppo che è un intorno di uno dei suoi punti è aperto. Le somme semidirette di algebre di Lie si trovano nel file `Algebra/Lie/SemiDirect.lean`.
