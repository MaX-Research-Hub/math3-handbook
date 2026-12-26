---
title: Note
source: content/A6-modules/06-hom-adjunction/notes.md
source_hash: "bf96681a"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius introdusse i caratteri indotti nel 1898 e dimostrò la legge di reciprocità della @prop:hadj-frobenius-reciprocity nel linguaggio dei caratteri [@frobenius1898]. Nel 1910 trovò la dimensione dello spazio delle matrici che commutano con una data matrice, a partire dai suoi divisori elementari [@frobenius1910]. Si tratta del conteggio dell'@eq:hadj-commutant e dell'@exr:hadj-frobenius1910. Eilenberg e Mac Lane definirono i funtori e le trasformazioni naturali nel 1945, per spiegare perché l'applicazione $V \to V^{**}$ è naturale mentre $V \cong V^*$ non lo è [@eilenbergmaclane1945]. I loro esempi comprendevano i gruppi dei caratteri. Per un gruppo finito $A$, il gruppo dei caratteri è il gruppo $\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$ dell'@exr:hadj-pontryagin. Kan definì i funtori aggiunti nel 1958, con il prodotto tensoriale e l'Hom di gruppi abeliani come primo esempio [@kan1958]. Dopo il suo articolo, risultati come il @thm:hadj-scalars e la reciprocità di Frobenius divennero casi di un'unica idea.

## Dove porta questo capitolo

Il Capitolo 7 studia i moduli che rendono questi funtori esatti: $P$ è proiettivo quando $\operatorname{Hom}(P, -)$ è esatto, $E$ è iniettivo quando $\operatorname{Hom}(-, E)$ è esatto e $N$ è piatto quando $- \otimes N$ è esatto. L'aggiunzione collega gli ultimi due: $\operatorname{Hom}(N, \mathbb{Q}/\mathbb{Z})$ è iniettivo esattamente quando $N$ è piatto. A8 usa i moduli indotti e la reciprocità di Frobenius per costruire i caratteri di un gruppo finito a partire da quelli dei suoi sottogruppi. I gruppi $\operatorname{Ext}$ dell'algebra omologica misurano la mancata esattezza di $\operatorname{Hom}$.

In Mathlib [@mathlib2026], `Module.Dual R M` è il modulo duale della @def:hadj-dual-module, `Module.Dual.eval` è l'applicazione $\mathrm{ev}$ e `Module.evalEquiv` è l'isomorfismo del punto 2 della @prop:hadj-double-dual. `dualTensorHom` è l'applicazione $\theta$ del @thm:hadj-dual-tensor e `dualTensorHomEquiv` è l'isomorfismo per $M$ proiettivo finitamente generato. Per $R$ commutativo, `TensorProduct.lift.equiv`, `TensorProduct.curry` e `TensorProduct.uncurry` danno il @thm:hadj-adjunction. `ModuleCat.extendRestrictScalarsAdj` è il @thm:hadj-scalars per anelli commutativi e `Rep.indResAdjunction` è la @prop:hadj-frobenius-reciprocity. `LinearMap.exact_lcomp_of_exact_of_surjective` è parte del @thm:hadj-left-exact. Il @thm:hadj-commuting-dimension non è in Mathlib.

## Altri libri

[@dummitfoote2004, Sezione 10.5] tratta Hom, l'esattezza a sinistra e i moduli proiettivi con molti esempi su $\mathbb{Z}$. [@lang2002, Capitolo XVI] dà l'aggiunzione tensore-Hom su un anello commutativo, e [@lang2002, Capitolo III] il modulo duale. [@lam1999, Sezioni 2 e 3] studia i moduli proiettivi e iniettivi, con l'esattezza di Hom come strumento principale.
