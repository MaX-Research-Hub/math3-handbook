---
title: Note
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/notes.md
source_hash: "40ef4528"
translator: agent
reviewed_by: ""
---

## Storia

Riemann contò i tagli che rendono una superficie semplicemente connessa nel 1857 [@riemann1857]. Per una superficie chiusa orientabile questo ordine di connettività è il doppio del genere. Möbius dimostrò nel 1863 che ogni superficie chiusa orientabile nello spazio è deformabile in una sfera con manici [@mobius1863]. Listing e Möbius scoprirono la striscia a una faccia circa nello stesso periodo, e Listing generalizzò la formula di Eulero $V - E + F = 2$ ai complessi nello spazio [@listing1862].

Dehn e Heegaard scrissero l'articolo sull'analysis situs per l'enciclopedia di Klein nel 1907 [@dehn1907]. Costruirono complessi a partire da celle, incollarono il poligono di una superficie e ridussero la sua parola a una forma normale con tagli e incollaggi, come nella @sec:cw-classification. Brahana diede la prima dimostrazione completa della riduzione nel 1921 [@brahana1921], con i numeri di Betti e i coefficienti di torsione come invarianti. Questi invarianti sono il rango e la torsione dell'abelianizzazione nella @prop:cw-surface-groups. Il libro di Kerékjártó del 1923 [@kerekjarto1923] fu il primo libro di topologia e classificò anche le superfici aperte. Radó dimostrò nel 1925 che ogni superficie ammette una triangolazione [@rado1925], colmando così l'ultima lacuna nella classificazione di tutte le superfici chiuse.

Whitehead definì i complessi CW nel 1949 [@whitehead1949]. La C sta per chiusura finita: ogni cella chiusa incontra solo un numero finito di celle. La W sta per la topologia debole della condizione 3 della @def:cw-complex. Dimostrò che un'applicazione tra complessi CW che induce isomorfismi su tutti i gruppi di omotopia è un'equivalenza omotopica. I complessi CW divennero gli spazi standard della teoria dell'omotopia.

## Dove porta

Il Capitolo 6 costruisce l'omologia a partire da simplessi, e i suoi primi esempi sono il toro, $\mathbb{R}P^2$ e la bottiglia di Klein della @sec:cw-surfaces, tagliati in triangoli. Il Capitolo 6 dimostra inoltre che $H_1$ è l'abelianizzazione di $\pi_1$, quindi la @prop:cw-surface-groups calcola $H_1$ di ogni superficie chiusa. Il Capitolo 8 calcola l'omologia a partire dalle celle di un complesso CW, con un generatore libero per ogni cella. Lì il numero delle celle diventa la caratteristica di Eulero di qualsiasi complesso CW finito, e $\mathbb{R}P^n$, $\mathbb{C}P^n$ e le superfici chiuse sono gli esempi principali. Il Capitolo 11 dimostra la dualità di Poincaré per le varietà chiuse, e le superfici del @thm:cw-classification sono il primo banco di prova.

In Mathlib [@mathlib2026], un complesso CW in uno spazio topologico è `Topology.CWComplex`, un caso particolare della nozione relativa `Topology.RelCWComplex`. Gli scheletri sono `RelCWComplex.skeleton` e `skeletonLT`, e i sottocomplessi sono `RelCWComplex.Subcomplex`. Un complesso finito è `RelCWComplex.Finite`, con `finite_iff_finite_cells`, e `isCompact_closedCell` è il fatto dell'@exr:cw-lean-closed-cell. La categoria degli spazi ha la sua versione astratta, `TopCat.CWComplex`. La proprietà di estensione dell'omotopia del @thm:cw-hep e la classificazione delle superfici non sono ancora in Mathlib.

## Altri libri

Massey [@massey1991, Capitolo 1] dimostra la classificazione con tagli e incollaggi, come fa questo capitolo, e tratta anche le superfici con bordo. Hatcher [@hatcher2002, Capitolo 0] introduce i complessi CW con molte figure, e la sua Appendice dimostra le loro proprietà topologiche, tra cui la proprietà di Hausdorff e la contraibilità locale. Stillwell [@stillwell1993] racconta la storia dell'argomento con le parole dei poligoni e i gruppi delle superfici.
