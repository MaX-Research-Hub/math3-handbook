---
title: Note
source: content/G7-algebraic-varieties/10-grassmannians/notes.md
source_hash: "f5111d17"
translator: agent
reviewed_by: ""
---

## Storia

Hermann Grassmann calcolò con prodotti di vettori in spazi di qualsiasi dimensione nel suo libro del 1844 [@grassmann1844]. Julius Plücker descrisse una retta nello spazio con sei coordinate con un'equazione quadratica e costruì una geometria i cui elementi sono rette [@plucker1865]. Felix Klein, suo studente, studiò nel 1870 le famiglie di rette date da equazioni di primo e secondo grado in queste coordinate [@klein1870]. Il libro di Hermann Schubert del 1879 calcola con condizioni geometriche usando somme e prodotti [@schubert1879].

Il teorema di Steven Kleiman nella parte 1 del @thm:grsm-schubert è del 1974 [@kleiman1974]. Richiede caratteristica $0$. Ravi Vakil ha dimostrato un sostituto per le varietà di Schubert in caratteristica positiva [@vakil2006].

## Dove porta

Il Capitolo 11 parte dal @thm:grsm-lines-surfaces: prende una retta di una superficie cubica liscia e trova le altre. Sul campo dei numeri reali la grassmanniana è una varietà liscia, e G4 la costruisce con le stesse carte (@def:smf-grassmannian). A11 usa le grassmanniane e le varietà di bandiere per studiare i gruppi algebrici. A30 contiene un capitolo sulla positività totale e le grassmanniane, e G38 inizia con il calcolo di Schubert su tutte le grassmanniane.

In Mathlib [@mathlib2026] il prodotto esterno $w_1 \wedge \dots \wedge w_r$ è `exteriorPower.ιMulti`. La struttura `Module.Grassmannian` ha un'altra convenzione. Per un campo $K$, i suoi elementi per un numero $m$ e uno spazio vettoriale $V$ sono i sottospazi $W \subseteq V$ per i quali il *quoziente* $V/W$ ha dimensione $m$. Quindi il nostro insieme $\mathrm{Gr}(r, n)$ è la sua grassmanniana per $V = K^n$ e $m = n - r$. Il file non contiene ancora carte né l'embedding di Plücker. Non abbiamo trovato una versione del @thm:grsm-four-lines in Mathlib.

## Altri libri

Harris tratta le grassmanniane nella Lezione 6 e la dimensione delle varietà di sottospazi lineari nella Lezione 12 [@harris1992]. Shafarevich presenta la grassmanniana nel Capitolo I, Sezione 4, e le rette sulle superfici nella Sezione 6 [@shafarevich2013]. L'articolo di Kleiman e Laksov è una breve introduzione al calcolo di Schubert su tutte le grassmanniane [@kleimanlaksov1972]. Eisenbud e Harris iniziano con le rette di $\mathbb{P}^3$ nel Capitolo 3 e dimostrano le regole del calcolo con la teoria dell'intersezione [@eisenbudharris2016].
