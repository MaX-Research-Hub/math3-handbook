---
title: Note
source: content/A9-lie-algebras/10-enveloping-pbw/notes.md
source_hash: "1c13a961"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré lavorò nel 1900 con le trasformazioni infinitesime di un gruppo continuo. Affermò che le relazioni riducono ogni polinomio in esse a una sola forma normale [@poincare1900a]. Le sue forme normali sono i tensori simmetrici dell'@exr:pbw-poincare. Nel 1937 Birkhoff e Witt dimostrarono il teorema per le algebre di Lie su un campo, senza menzionare il lavoro precedente [@tonthattran1999]. Birkhoff riscrisse le parole come nell'@alg:pbw-rewrite, e dimostrò che due modi di riscrittura alla fine si ricongiungono sempre [@birkhoff1937]. Witt usò le relazioni tra le trasposizioni nel gruppo simmetrico. Nello stesso articolo immerse l'algebra di Lie libera nell'algebra associativa libera e trovò la formula della Sezione 10.6 [@witt1937a]. Cartan ed Eilenberg lo chiamarono teorema di Poincaré-Witt nel 1956, e il nome con tutti e tre sembra venire da Bourbaki nel 1960 [@tonthattran1999]. Grivel racconta questa storia in dettaglio [@grivel2004].

## Dove porta questo capitolo

Il Capitolo 11 usa la base PBW per costruire i moduli di Verma, che sono quozienti di $U(L)$ per ideali sinistri. Il volume *Algebra omologica* usa il teorema per la coomologia delle algebre di Lie.

In Mathlib [@mathlib2026] l'algebra è `UniversalEnvelopingAlgebra`, con l'applicazione `UniversalEnvelopingAlgebra.ι`. Il @thm:pbw-universal è `UniversalEnvelopingAlgebra.lift`, con `UniversalEnvelopingAlgebra.ι_comp_lift` e `UniversalEnvelopingAlgebra.lift_unique`. L'algebra di Lie libera è `FreeLieAlgebra`, con la proprietà universale `FreeLieAlgebra.lift`. La prima parte del @thm:pbw-free-envelope è `FreeLieAlgebra.universalEnvelopingEquivFreeAlgebra`. Il @thm:pbw-theorem, la @prop:pbw-witt e la @prop:pbw-center-sl2 non sono ancora in Mathlib.

## Altri libri

[@humphreys1972, Capitolo V] dimostra il teorema PBW nella Sezione 17 con la stessa azione sui polinomi. Usa il teorema nella Sezione 18 per le relazioni di Serre. [@jacobson1962, Capitolo V] tratta l'algebra inviluppante e le algebre di Lie libere su un campo qualsiasi, di caratteristica $p$.
