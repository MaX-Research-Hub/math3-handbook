---
title: Note
source: content/A6-modules/14-morita-equivalence/notes.md
source_hash: "4711cf77"
translator: agent
reviewed_by: ""
---

## Storia

Morita dimostrò il @thm:mrt-morita, il suo viceversa e il @thm:mrt-center nel 1958 [@morita1958], in un articolo sulle dualità tra categorie di moduli. La dimostrazione del @thm:mrt-matrix è più antica. Bass diede la forma con i progeneratori in appunti di lezione del 1962 [@bass1962], e la coppia di bimoduli dell'@exr:mrt-bass1968 nel suo libro sulla K-teoria algebrica [@bass1968, Capitolo II]. Gabriel [@gabriel1962] e Mitchell [@mitchell1964] descrissero le categorie abeliane equivalenti a categorie di moduli.

## Dove porta questo capitolo

A8 studia i moduli sulle algebre di gruppo e su altre algebre a dimensione finita, e ogni algebra si può sostituire con la sua algebra basica. Gabriel introdusse i quiver nella teoria delle algebre [@gabriel1972] e, per un teorema di Gabriel, ogni algebra basica su un campo algebricamente chiuso è un quoziente di un'algebra dei cammini $kQ$. A10 usa le equivalenze nell'algebra omologica: un'equivalenza conserva i moduli proiettivi e iniettivi e le successioni esatte, quindi anelli equivalenti secondo Morita hanno la stessa dimensione globale.

In Mathlib [@mathlib2026], `MoritaEquivalence R A B` è un'equivalenza `R`-lineare `ModuleCat A ≌ ModuleCat B`, e `ModuleCat.matrixEquivalence` è l'equivalenza del @thm:mrt-matrix. I progeneratori, gli idempotenti pieni e la @prop:mrt-brauer mancano ancora, e non c'è un enunciato sugli anelli basici.

## Altri libri

[@andersonfuller1992] tratta la teoria di Morita nel Capitolo 6, con i progeneratori, i teoremi di Morita e gli anelli basici. [@lam1999] la tratta nel Capitolo 7, con molti esempi di proprietà invarianti di Morita.
