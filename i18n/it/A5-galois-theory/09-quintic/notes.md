---
title: Note
source: content/A5-galois-theory/09-quintic/notes.md
source_hash: "10014c92"
translator: agent
reviewed_by: ""
---

## Storia

Lagrange nel 1771 mostrò perché le formule per i gradi 3 e 4 funzionano, e dubitò che ne esistesse una per il grado 5. Ruffini [@ruffini1799] diede la prima dimostrazione d'impossibilità nel 1799, in due volumi di oltre 500 pagine, e vi tornò più volte. Il suo ragionamento conta i valori che una funzione delle cinque radici assume sotto le permutazioni. Pochi lettori lo accettarono, e conteneva una lacuna: supponeva che ogni radicale in una formula fosse una funzione razionale delle radici (@exr:quin-ruffini1799). Cauchy dimostrò nel 1815 che una funzione di cinque variabili che assume meno di cinque valori ne assume uno o due, un fatto che era parte del ragionamento di Ruffini.

Abel dimostrò il teorema in un opuscolo del 1824 e, in forma completa, nel primo volume del giornale di Crelle [@abel1826b], colmando la lacuna (@exr:quin-abel1826b). Morì nel 1829. Galois [@galois1846] associò un gruppo a ogni equazione, dimostrò il criterio del Capitolo 8 e diede il criterio del @thm:quin-galois-prime per il grado primo. La sua memoria fu pubblicata da Liouville nel 1846. Sturm [@sturm1835] trovò le sue successioni nel 1829, come metodo per separare le radici reali di un'equazione numerica.

Bring ridusse l'equazione di quinto grado alla forma $x^5 + x + a$ nel 1786. Il suo lavoro fu dimenticato, e Jerrard riscoprì la riduzione nel 1834. Hermite [@hermite1858], Kronecker e Brioschi risolsero la forma di Bring con funzioni modulari ellittiche nel 1858. Klein [@klein1884] riunì queste soluzioni in un unico quadro, con il gruppo di rotazioni dell'icosaedro al centro. Tignol [@tignol2016] racconta la storia da Lagrange a Galois con i ragionamenti originali.

## Dove porta questo capitolo

Il Capitolo 10 calcola i gruppi di Galois. Il discriminante decide se il gruppo appartiene ad $A_n$, le risolventi trovano il gruppo di un polinomio di quarto grado, e la riduzione modulo primi produce tipi di ciclo. Con questi strumenti i gruppi di $x^5 - x - 1$ e $x^5 - 5x + 12$ risultano essere $S_5$ e $D_5$. Il problema inverso chiede quali gruppi si realizzano su $\mathbb{Q}$. I gruppi simmetrici si realizzano tutti, per il teorema di irriducibilità di Hilbert applicato al polinomio generale della @sec:quin-general.

Il pacchetto `quintic` conta esattamente le radici reali con le successioni di Sturm su $\mathbb{Q}$, verifica il criterio di Eisenstein e cerca i trinomi $x^5 + ax + b$ (@exr:quin-compute-search). Calcola l'ordine di un gruppo a partire da generatori con l'algoritmo di Schreier-Sims di A3. Verifica gli ordini e la risolubilità dei cinque sottogruppi transitivi di $S_5$ con la serie derivata del pacchetto `radicals`.

In Mathlib [@mathlib2026], `Equiv.Perm.not_isSolvable` afferma che $S_X$ non è risolubile quando $X$ ha almeno cinque elementi, e `solvableByRad` e `isSolvable_gal_of_irreducible` danno un verso del criterio di Galois. Insieme mostrano che nessuna radice di un polinomio irriducibile con gruppo $S_n$, $n \ge 5$, è risolubile per radicali. Il lemma `Equiv.Perm.closure_prime_cycle_swap` è la @prop:quin-cycle-transposition, e `Equiv.Perm.closure_cycle_adjacent_swap` è il suo caso adiacente per ogni $n$. Il lemma `Equiv.Perm.subgroup_eq_top_of_swap_mem` suppone che $p$ divida $\lvert H\rvert$ al posto della transitività, e implica l'@exr:quin-transitive-transposition. Il lemma `Polynomial.Gal.card_complex_roots_eq_card_real_add_card_not_gal_inv` conta le radici che il coniugio complesso sposta, come nella @prop:quin-conjugation. `Polynomial.Gal.galActionHom_bijective_of_prime_degree` è il @thm:quin-prime-two-nonreal: per $f$ irriducibile su $\mathbb{Q}$ di grado primo con esattamente due radici non reali, l'azione del gruppo sulle radici è tutta $S_p$. La sua forma con apice suppone tra una e tre radici non reali, il che per parità significa due. Il gruppo del polinomio generale e i sottogruppi transitivi di $S_5$ non sono ancora in Mathlib.

## Altri libri

[@dummitfoote2004, Sezioni 14.6 e 14.7] calcolano il gruppo di Galois del polinomio generale e dimostrano che l'equazione di quinto grado generale non è risolubile per radicali. Trattano $x^5 - 6x + 3$ come trattiamo $x^5 - 4x + 2$. Tignol [@tignol2016] segue Lagrange, Ruffini, Abel e Galois con le loro parole. Le lezioni di Klein [@klein1884] restano l'esposizione classica dell'equazione di quinto grado e dell'icosaedro.
