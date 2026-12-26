---
title: Note
source: content/A6-modules/01-modules-over-rings/notes.md
source_hash: "b57b518f"
translator: agent
reviewed_by: ""
---

## Storia

I moduli su anelli non commutativi nascono da due fonti. Una era la teoria degli ideali, dove Dedekind e poi Noether (A4, Capitolo 8) usarono i moduli su anelli commutativi. L'altra era la teoria delle algebre, come i quaternioni di Hamilton [@hamilton1844] e le algebre di gruppo di Frobenius e Molien. Noether le unì nel 1929 [@noether1929]. Trattò una rappresentazione di un'algebra come un modulo su di essa, così che le domande sulle matrici divennero domande sui moduli. I teoremi di isomorfismo fecero poi il lavoro che prima veniva fatto con i calcoli sulle matrici.

I quiver sono più recenti. Kronecker classificò le coppie di matrici nel 1890, il che è la classificazione delle rappresentazioni del quiver di Kronecker. Gabriel battezzò i quiver nel 1972 e dimostrò che un quiver connesso ha solo un numero finito di rappresentazioni indecomponibili esattamente quando il suo grafo è un diagramma di Dynkin di tipo A, D o E [@gabriel1972]. Gli stessi diagrammi classificano le algebre di Lie semplici, che A9 tratta.

## Dove porta questo capitolo

Il Capitolo 2 costruisce successioni esatte di moduli su un anello qualsiasi, e il Capitolo 3 usa il @thm:lmod-summands-idempotents per descrivere i moduli proiettivi come addendi di moduli liberi. Il Capitolo 9 dimostra che un modulo di lunghezza finita è una somma di moduli indecomponibili in un solo modo, e la @prop:lmod-two-vertex è il suo primo caso. I Capitoli 10 e 11 mostrano che $k[G]$, per $G$ finito e con caratteristica di $k$ che non divide $|G|$, è un prodotto di anelli di matrici su anelli a divisione. A8 costruisce la teoria delle rappresentazioni su questa base. Il Capitolo 13 ritorna ai quaternioni e ai doppi commutanti.

In Mathlib [@mathlib2026], un modulo su un anello qualsiasi è `Module R M`, l'anello opposto è `MulOpposite R`, scritto `Rᵐᵒᵖ`, l'algebra di gruppo è `MonoidAlgebra k G`, e l'anello degli endomorfismi è `Module.End R M`. Il @thm:lmod-end-of-r è `RingEquiv.moduleEndSelf`, e il numero di base invariante è la classe `InvariantBasisNumber`, con un'istanza per ogni anello commutativo non banale. Mathlib ha i quiver (`Quiver`) e i loro cammini, ma non ancora le rappresentazioni di quiver come moduli sull'algebra dei cammini.

## Altri libri

[@lam1999, Capitolo 1] tratta i moduli liberi e il numero di base invariante, con l'anello della @prop:lmod-no-ibn e molti altri esempi. [@andersonfuller1992, Capitoli 1 e 2] tratta i moduli sinistri e destri, bimoduli e anelli di endomorfismi, con il lato di ciascuna azione fissato con cura.
