---
title: Note
source: content/A9-lie-algebras/03-nilpotent-solvable/notes.md
source_hash: "db6a09e4"
translator: agent
reviewed_by: ""
---

## Storia

Lie studiò i gruppi di trasformazioni attraverso le loro trasformazioni infinitesime, i campi vettoriali che oggi un'algebra di Lie descrive. Il primo volume del suo trattato con Engel apparve nel 1888 [@lie1888]. Lie chiamò un gruppo integrabile quando ammette una catena di sottogruppi che rende le equazioni differenziali corrispondenti risolubili per quadrature. Questi gruppi sono quelli risolubili di questo capitolo. Lie dimostrò che un tale gruppo di trasformazioni complesse può essere portato in forma triangolare, che è il contenuto del @thm:nsol-lie e del @cor:nsol-triangular. Scoprì inoltre che le algebre di Lie dei campi vettoriali sulla retta hanno dimensione al più $3$, il risultato dell'@exr:nsol-vector-fields [@hawkins2000].

Killing iniziò la sua classificazione delle algebre di Lie semplici su $\mathbb{C}$ nel 1888 [@killing1888]. Lavorò con il più grande ideale risolubile di un'algebra, l'inizio del radicale e delle algebre semisemplici della @sec:nsol-semisimple. Engel abbozzò una dimostrazione del @thm:nsol-engel in una lettera a Killing nel luglio 1890, e il suo studente Umlauf pubblicò una dimostrazione completa nella sua tesi del 1891 [@hawkins2000].

Jacobson pose il teorema di Engel nella sua forma generale, per insiemi debolmente chiusi di applicazioni nilpotenti [@jacobson1962, Capitolo II]. L'@exr:nsol-weakly-closed segue la sua dimostrazione.

## Dove porta questo capitolo

Il Capitolo 4 presenta i criteri di Cartan, che verificano risolubilità e semisemplicità tramite la forma di traccia $\operatorname{tr}(xy)$. Uno di essi afferma che, in caratteristica $0$, $L$ è semisemplice esattamente quando la sua forma di Killing è non degenere, e la dimostrazione usa la @prop:nsol-no-abelian. Il Capitolo 4 mostra inoltre che ogni algebra semisemplice è una somma diretta di ideali semplici. Il Capitolo 5 dimostra il teorema di Weyl sulla completa riducibilità e ritorna al teorema di Levi. Il Capitolo 6 costruisce le sottoalgebre di Cartan. Sono sottoalgebre nilpotenti, quindi lì entrano in gioco il teorema di Engel e gli spazi di peso del teorema di Lie.

In Mathlib [@mathlib2026] le due successioni sono `LieAlgebra.derivedSeries` e `LieModule.lowerCentralSeries`. Le algebre risolubili e nilpotenti sono `LieAlgebra.IsSolvable` e `LieRing.IsNilpotent`, e il radicale è `LieAlgebra.radical`. Il @lem:nsol-ad-of-nilpotent è `LieAlgebra.isNilpotent_ad_of_isNilpotent`, e il @thm:nsol-engel è `LieAlgebra.isNilpotent_iff_forall`. Il @thm:nsol-lie è `LieModule.exists_nontrivial_weightSpace_of_isSolvable`. Le algebre semisemplici nel senso di questo capitolo sono `LieAlgebra.HasTrivialRadical`, mentre `LieAlgebra.IsSemisimple` è la forma del Capitolo 4, una somma di ideali semplici. Inoltre la @prop:nsol-no-abelian è `LieAlgebra.hasTrivialRadical_iff_no_abelian_ideals`. La @prop:nsol-char-p e la @prop:nsol-dim-three non sono ancora in Mathlib.

## Altri libri

[@humphreys1972, Capitoli I e II] tratta algebre risolubili e nilpotenti e dimostra i teoremi di Engel e di Lie nelle Sezioni 3 e 4, con la stessa induzione di questo capitolo. [@erdmannwildon2006] classifica le algebre di piccola dimensione nel Capitolo 3, tratta algebre risolubili e nilpotenti nel Capitolo 4, e dimostra i teoremi di Engel e di Lie nel Capitolo 6. [@jacobson1962, Capitolo II] tratta gli stessi risultati su un campo qualsiasi, con il teorema di Engel per insiemi debolmente chiusi.
