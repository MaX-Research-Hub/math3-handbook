---
title: Note
source: content/G5-algebraic-topology/06-singular-homology/notes.md
source_hash: "9902c0fd"
translator: agent
reviewed_by: ""
---

## Storia

Eulero enunciò $V - E + F = 2$ per i poliedri convessi nel 1758 [@euler1758]. Riemann contò i tagli che rendono una superficie semplicemente connessa nel 1857 [@riemann1857], e questo ordine di connettività fu il primo invariante omologico. Betti estese il conteggio a spazi di qualsiasi dimensione nel 1871 [@betti1871]. Definì l'ordine di connettività in ogni dimensione come il numero di sottovarietà chiuse che insieme non delimitano niente.

Poincaré fondò la disciplina nella sua memoria Analysis situs del 1895 [@poincare1895]. Definì le omologie tra sottovarietà chiuse, con coefficienti interi, e i numeri di Betti come i loro ranghi. Heegaard segnalò un difetto nella dimostrazione della dualità, e Poincaré rispose nel primo complemento del 1899 [@poincare1899b]. Lì tagliò una varietà in celle e calcolò i numeri di Betti dalle matrici di incidenza con elementi $0$ e $\pm 1$, come nella @sec:shom-simplicial. Nel secondo complemento del 1900 [@poincare1900] trovò i coefficienti di torsione come invarianti elementari di queste matrici maggiori di $1$, come nel @thm:shom-snf-homology. Il piano proiettivo e la bottiglia di Klein facevano parte dei suoi esempi.

Per Poincaré i numeri venivano da una suddivisione scelta in celle. Restò aperto se dipendessero dalla suddivisione. Alexander dimostrò nel 1915 che i numeri di Betti e i coefficienti di torsione di un complesso simpliciale dipendono solo dal suo spazio [@alexander1915]. La sua dimostrazione usava l'approssimazione e la suddivisione simpliciali. Noether osservò nel 1925 che questi numeri sono gli invarianti dei gruppi, i gruppi di omologia [@noether1925]. Il suo punto di vista si diffuse con i suoi allievi e con Hopf e Aleksandrov. In pochi anni i numeri di Betti erano diventati ranghi di gruppi, e i coefficienti di torsione gli ordini dei loro addendi ciclici.

L'omologia singolare elimina la suddivisione dalla definizione. Lefschetz lavorò con catene singolari negli anni trenta, ed Eilenberg diede la definizione della @def:shom-singular, con simplessi ordinati e bordo alternato, nel 1944 [@eilenberg1944]. Poincaré aveva già visto nel 1895 che le omologie tra lacci vengono dal gruppo fondamentale reso abeliano. Hurewicz definì l'applicazione della @def:shom-hurewicz in tutte le dimensioni nel 1935, come parte del suo lavoro sui gruppi di omotopia superiori. Dieudonné racconta la storia di queste idee dal 1900 al 1960 nel suo libro [@dieudonne1989].

## Dove porta

Il teorema di confronto (@thm:shom-simplicial-singular) è enunciato qui e dimostrato nella Sezione 7.3, con escissione e la successione esatta lunga di una coppia. Il Capitolo 7 calcola anche l'omologia delle sfere, che questo capitolo può trovare solo nelle dimensioni $0$ e $1$. Il Capitolo 8 costruisce l'omologia cellulare, con un generatore per ogni cella di un complesso CW. Lì gli spazi proiettivi, gli spazi lenticolari e le superfici chiuse ottengono la loro omologia completa con poche celle, e la caratteristica di Eulero diventa un invariante di ogni complesso CW finito. Il Capitolo 9 dualizza il complesso di catene in cocatene, con le stesse matrici di bordo trasposte, e i numeri di Betti modulo $2$ dell'@exr:shom-poincare1900 riappaiono lì.

In Mathlib [@mathlib2026], un complesso di catene è un `HomologicalComplex`, e `HomologicalComplex.homology` è la sua omologia. Un'omotopia di catene è un `Homotopy`, e `Homotopy.homologyMap_eq` è la @prop:shom-chain-homotopy. Gli insiemi simpliciali di `SSet` generalizzano i complessi Delta, e `AlgebraicTopology.alternatingFaceMapComplex` costruisce il complesso di catene con il bordo alternato dell'@eq:shom-boundary. I complessi simpliciali in uno spazio vettoriale sono `Geometry.SimplicialComplex`. L'omologia singolare è `AlgebraicTopology.singularChainComplexFunctor` seguito dall'omologia, racchiuso in `AlgebraicTopology.singularHomologyFunctor`. Usa `TopCat.toSSet`, l'insieme simpliciale singolare della @sec:shom-singular, con `SSet.toTop` e `SimplexCategory.toTop` nella direzione opposta. I risultati del @thm:shom-h0, del @thm:shom-point e del @thm:shom-homotopy-invariance sono `TopCat.singularHomology₀Iso`, `AlgebraicTopology.isZero_singularHomologyFunctor_of_totallyDisconnectedSpace` e `TopCat.Homotopy.congr_homologyMap_singularChainComplexFunctor`. L'algebra del @thm:shom-snf-homology è `Submodule.smithNormalForm` e `Module.equiv_free_prod_directSum`. Il teorema di Hurewicz non è ancora in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezione 2.1] costruisce l'omologia simpliciale e singolare a partire dai complessi Delta, come fa questo capitolo, e dimostra l'invarianza per omotopia con lo stesso prisma. La sua Sezione 2.A dimostra il teorema di Hurewicz per $H_1$. Eilenberg e Steenrod [@eilenbergsteenrod1952] caratterizzano l'omologia per assiomi, e il loro libro contiene un trattamento accurato dei complessi simpliciali e del passaggio dall'omologia simpliciale a quella singolare. Dieudonné [@dieudonne1989] espone la storia in dettaglio, con le fonti originali.
