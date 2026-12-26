---
title: Note
source: content/A9-lie-algebras/07-root-systems/notes.md
source_hash: "9f0aa007"
translator: agent
reviewed_by: ""
---

## Storia

Killing classificò le algebre di Lie semplici in una serie di articoli iniziata nel 1888 [@killing1888]. I numeri interi che scriviamo come $\langle\beta, \alpha\rangle$ compaiono nel secondo articolo [@killing1888b], così come l'algebra $G_2$, la prima fuori dalla serie classica. L'@exr:rsys-killing-g2 tratta il rango $2$ con questi numeri interi. Hawkins racconta la storia in [@hawkins2000].

Le riflessioni divennero in seguito un argomento a sé. Coxeter studiò i gruppi discreti generati dalle riflessioni in tutte le dimensioni [@coxeter1934], e l'@exr:rsys-coxeter è il caso del piano. Gli assiomi di un sistema di radici nella forma della @def:rsys-root-system sono quelli di Bourbaki [@bourbaki1968]. Bourbaki non assume (R2) all'inizio e chiama ridotti i sistemi di radici che soddisfano (R2). La numerazione delle radici semplici, con $\alpha_1$ corta in $G_2$, proviene anch'essa da questo libro. Le lettere per i tipi sono più antiche. Risalgono a Killing e Cartan cambiò un po' la sua notazione [@coleman1989]. Per esempio, $G_2$ era IIC nella notazione di Killing.

## Dove porta questo capitolo

Il Capitolo 8 studia il gruppo generato dalle riflessioni $s_\alpha$. Agisce sulle camere, e questo spiega il loro numero. Il Capitolo 9 raccoglie i numeri interi $\langle\alpha_i, \alpha_j\rangle$ di una base in una matrice, classifica i sistemi di radici irriducibili e ritorna alle algebre di Lie. Nei Capitoli 11 e 12 la camera fondamentale e il reticolo delle radici descrivono i pesi di tutti i moduli.

In Mathlib [@mathlib2026] un `RootPairing` ha radici e coradici in due moduli, su un anello commutativo qualsiasi. Le condizioni `RootPairing.IsRootSystem`, `RootPairing.IsCrystallographic` e `RootPairing.IsReduced` corrispondono rispettivamente alla parte generante di (R1), per radici e coradici, a (R4) e a (R2). Le radici di un'algebra di Lie sono `LieAlgebra.IsKilling.rootSystem`, e il @thm:rsys-simple-irreducible è `LieAlgebra.IsKilling.isSimple_iff_isIrreducible`. Le basi sono `RootPairing.Base`, e `RootPairing.nonempty_base` afferma che esistono. La corrispondenza tra basi e camere e l'elenco del rango $2$ nella forma del @thm:rsys-rank-two non sono ancora in Mathlib.

## Altri libri

[@humphreys1972, Capitolo III] ha gli stessi assiomi e tratta in un unico capitolo gli argomenti dei nostri Capitoli 7, 8 e 9. [@erdmannwildon2006, Capitolo 11] tratta lo stesso materiale lentamente, con figure del piano. [@serre1966] è breve e parte dalle riflessioni senza un prodotto scalare.
