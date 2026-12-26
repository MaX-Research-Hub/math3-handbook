---
title: Note
source: content/A6-modules/11-artin-wedderburn/notes.md
source_hash: "69193d6f"
translator: agent
reviewed_by: ""
---

## Storia

Molien studiò nel 1893 i sistemi di numeri ipercomplessi di dimensione finita su $\mathbb{C}$ [@molien1893]. Dimostrò che un sistema semplice, cioè uno senza immagini omomorfe proprie, è un'algebra di matrici complete. Cartan giunse agli stessi risultati nel 1898 con metodi diversi, e trattò anche il caso reale [@cartan1898]. Su $\mathbb{C}$ questo è il @cor:artw-closed.

Wedderburn dimostrò nel 1908 che un'algebra di dimensione finita su un campo qualsiasi ha un più grande ideale nilpotente, come nell'@exr:artw-wedderburn1908. Il quoziente è un prodotto di algebre semplici, e ogni algebra semplice è un'algebra di matrici su un'algebra a divisione [@wedderburn1908]. Artin sostituì nel 1927 la condizione di dimensione finita con entrambe le condizioni sulle catene di ideali sinistri [@artin1927]. Quel passo diede il @thm:artw-wedderburn e il @thm:artw-artin-wedderburn per gli anelli. Hopkins dimostrò nel 1939 che la condizione della catena discendente implica quella ascendente [@hopkins1939], quindi la condizione minima è sufficiente. La dimostrazione con gli idempotenti nel @lem:artw-brauer segue Brauer. Rieffel diede la breve dimostrazione della @prop:artw-rieffel nel 1965 [@rieffel1965].

## Dove porta questo capitolo

Il Capitolo 12 introduce il radicale di Jacobson $J(R)$. Per un anello artiniano a sinistra è il più grande ideale nilpotente, e $R/J(R)$ è semisemplice, e questo generalizza l'@exr:artw-wedderburn1908. A8 dimostra il teorema di Maschke per ogni gruppo finito e studia i fattori $M_{n_i}(\mathbb{C})$ di $\mathbb{C}[G]$ con i caratteri. Lì il @thm:artw-sum-of-squares diventa $|G| = \sum \chi_i(1)^2$.

In Mathlib [@mathlib2026], `IsSimpleRing` è la @def:artw-simple-ring, e l'istanza `IsSimpleRing.matrix` con `DivisionRing.isSimpleRing` dà la prima parte del @thm:artw-matrix-simple. `TwoSidedIdeal.orderIsoMatrix` è la @prop:artw-matrix-ideals. `IsSimpleRing.tfae` e `IsSimpleRing.isSemisimpleRing_iff_isArtinianRing` mostrano che un anello semplice è semisemplice esattamente quando è artiniano. `IsSimpleRing.exists_ringEquiv_matrix_divisionRing` e `IsSimpleRing.exists_ringEquiv_matrix_end_mulOpposite` sono il @thm:artw-wedderburn. `IsSemisimpleRing.exists_ringEquiv_pi_matrix_divisionRing`, `IsSemisimpleRing.exists_algEquiv_pi_matrix_divisionRing` e `isSemisimpleRing_iff_pi_matrix_divisionRing` sono il @thm:artw-artin-wedderburn, e `IsSemisimpleRing.exists_algEquiv_pi_matrix_of_isAlgClosed` è il @cor:artw-closed. `IsArtinianRing.isSemisimpleRing_of_isReduced` dà il punto 2 del @thm:artw-commutative, e `IsArtinianRing.equivPi` scrive un anello commutativo artiniano ridotto come prodotto dei suoi campi residui $R/\mathfrak{m}$. `IsArtinianRing.isSemisimpleRing_iff_jacobson` è una forma del @thm:artw-no-nilpotent con il radicale. Il teorema di Rieffel, il lemma di Brauer, l'algebra di Weyl, il @thm:artw-sum-of-squares e il @thm:artw-no-nilpotent nella forma degli ideali sinistri nilpotenti non sono in Mathlib.

## Altri libri

[@lam2001] dimostra i teoremi di Wedderburn e Artin-Wedderburn nella Sezione 3, con il lemma di Brauer e molti esempi. [@andersonfuller1992] tratta il teorema con i metodi dei moduli, con il soccolo e gli anelli di endomorfismi dei moduli semisemplici.
