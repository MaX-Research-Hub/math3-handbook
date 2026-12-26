---
title: Note
source: content/A9-lie-algebras/05-semisimple-weyl/notes.md
source_hash: "319d5811"
translator: agent
reviewed_by: ""
---

## Storia

Weyl dimostrò la completa riducibilità nel 1925 per tutti i gruppi semisemplici, mediante integrazione su un gruppo compatto e il trucco unitario [@weyl1925]. Il teorema è un enunciato algebrico, ma la sua prima dimostrazione usò l'analisi. Nel 1931 Casimir, uno studente di fisica, introdusse il suo operatore come operatore differenziale su un gruppo [@casimir1931]. Nel 1935 Casimir e van der Waerden lo usarono per la prima dimostrazione algebrica [@casimirwaerden1935]. La dimostrazione della Sezione 5.5 è una versione più breve di quella di libri successivi, che tratta prima un sottomodulo di codimensione $1$. Il primo lemma della Sezione 5.6 e il secondo della Sezione 5.7 portano il nome di J. H. C. Whitehead.

## Dove porta questo capitolo

Il Capitolo 6 ha bisogno di tre risultati di questo capitolo. La decomposizione di Jordan astratta fornisce sottoalgebre di elementi semisemplici. Per il @thm:ssla-preserve-jordan questi agiscono con operatori diagonalizzabili su ogni modulo. Per il @cor:ssla-integer-eigenvalues, le terne in $L$ danno interi, che diventano gli elementi della matrice di Cartan. I Capitoli 11 e 12 usano il teorema di Weyl per ridurre lo studio di tutti i moduli a quelli irriducibili, e l'elemento di Casimir per la formula dei caratteri.

In Mathlib [@mathlib2026] la decomposizione di Jordan-Chevalley è `Module.End.exists_isNilpotent_isSemisimple`. Per un'algebra di Lie su un campo perfetto con forma di Killing non degenere, `LieAlgebra.IsKilling.isSemisimple_ad_of_mem_isCartanSubalgebra` afferma che gli elementi di una sottoalgebra di Cartan sono elementi semisemplici. L'elemento di Casimir, il @thm:ssla-weyl e la @prop:ssla-whitehead non sono ancora in Mathlib.

## Altri libri

[@humphreys1972, Capitolo II] dimostra il teorema di Weyl nella sua Sezione 6 seguendo la stessa strada, e vi dà anche la @prop:ssla-parts-in-l. [@erdmannwildon2006, Capitolo 9] introduce la decomposizione di Jordan astratta, e dimostra il teorema di Weyl in un'appendice. [@jacobson1962, Capitolo III] dimostra i lemmi di Whitehead e il teorema di Levi su qualsiasi campo di caratteristica $0$.
