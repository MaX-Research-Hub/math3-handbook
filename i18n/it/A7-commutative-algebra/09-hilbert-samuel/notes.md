---
title: Note
source: content/A7-commutative-algebra/09-hilbert-samuel/notes.md
source_hash: "6ef38f0c"
translator: agent
reviewed_by: ""
---

## Storia

Il lavoro di Hilbert del 1890 contiene il teorema della base e la sua teoria delle sizigie [@hilbert1890]. Come applicazione Hilbert ottiene il teorema su cui si basa questo capitolo. Per un ideale omogeneo $I$, si contano le condizioni lineari indipendenti che impongono a una forma di grado $n$ di stare in $I$. Per $n$ grande il loro numero è un polinomio in $n$. Questo numero è la funzione di Hilbert del quoziente per $I$. La sua dimostrazione costruisce una risoluzione dell'ideale con moduli liberi, una strada che A10 percorre. L'induzione sui generatori usata qui è più breve e funziona su un anello artiniano. Krull costruì la teoria della dimensione degli anelli locali a partire dalle catene di primi nel 1938 [@krull1938]. Il lavoro di Chevalley del 1943 studiò la topologia e il completamento di un anello locale [@chevalley1943]. Samuel definì la molteplicità di un ideale di definizione tramite le lunghezze dei quozienti per le sue potenze, e la usò per le intersezioni di varietà [@samuel1951]. Le lezioni di Serre scrissero lo stesso numero come somma alternata di lunghezze di moduli di omologia, e definirono le molteplicità di intersezione tramite Tor [@serre1965].

## Dove porta questo capitolo

A6 concludeva il capitolo sulla lunghezza con l'osservazione che la lunghezza misura le molteplicità. La @prop:hsam-plane-curve ne dà un esempio. Il Capitolo 11 studia gli anelli locali per cui nell'@eq:hsam-embedding vale l'uguaglianza, quelli regolari, che hanno molteplicità $1$. Il Capitolo 13 calcola le funzioni di Hilbert a partire dagli ideali iniziali. A16 studia gli anelli di Cohen-Macaulay, in cui $e(\mathfrak{q}, A) = \ell(A/\mathfrak{q})$ per gli ideali $\mathfrak{q}$ generati da sistemi di parametri. Il grado di una varietà proiettiva e il teorema di Bézout, in G7, derivano dal polinomio di Hilbert.

In Mathlib [@mathlib2026] un anello graduato è `GradedRing`, e `GradedAlgebra` è l'algebra graduata su un anello di base. Un ideale omogeneo è `Ideal.IsHomogeneous`, oppure un termine di `HomogeneousIdeal`, e una forma è `MvPolynomial.IsHomogeneous`. Il polinomio di una serie $p(t)/(1 - t)^d$ è `Polynomial.hilbertPoly`, con `Polynomial.existsUnique_hilbertPoly`. Il file fornisce anche il suo grado, `Polynomial.natDegree_hilbertPoly_of_ne_zero_of_rootMultiplicity_lt`, come nel punto 3 del @thm:hsam-hilbert. La lunghezza è `Module.length`, con valori in `ℕ∞`, ed è additiva per `Module.length_eq_add_of_exact`. L'ideale massimale e il campo residuo sono `IsLocalRing.maximalIdeal` e `IsLocalRing.ResidueField`. La disuguaglianza dell'@eq:hsam-embedding è `ringKrullDim_le_spanFinrank_maximalIdeal`, dove il secondo membro è il numero minimo di generatori di $\mathfrak{m}$. L'uguaglianza $\dim A = \delta(A)$ si trova lì nel linguaggio delle altezze. Si applicano `Ideal.exists_finset_card_eq_height_of_isNoetherianRing` e `Ideal.height_le_iff_exists_minimalPrimes` a $\mathfrak{m}$, con `IsLocalRing.maximalIdeal_height_eq_ringKrullDim`. Il punto 3 della @prop:hsam-hypersurface è `ringKrullDim_quotient_span_singleton_succ_eq_ringKrullDim`. Nella libreria non abbiamo trovato un teorema di Hilbert per i moduli, la funzione di Hilbert-Samuel, i sistemi di parametri o la molteplicità di un anello locale.

## Altri libri

[@atiyahmacdonald1969, Capitolo 11] segue la stessa strada in poche pagine. Il capitolo «Dimension and Hilbert-Samuel Polynomials» di [@eisenbud1995] dà molti esempi geometrici. [@matsumura1986, Sezione 14] va oltre con i sistemi di parametri e la molteplicità, e confronta un ideale con gli ideali di parametri contenuti in esso.
