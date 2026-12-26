---
title: Note
source: content/A7-commutative-algebra/11-regular-local-rings/notes.md
source_hash: "d39e4174"
translator: agent
reviewed_by: ""
---

## Storia

Il lavoro di Krull del 1938 riguarda la teoria della dimensione degli anelli locali [@krull1938], e la nozione di anello locale regolare risale a lui. Il lavoro di Zariski del 1947 riguarda il concetto di punto semplice di una varietà algebrica astratta [@zariski1947]. Su un campo che non è perfetto, un punto regolare può non superare il criterio delle derivate (@exr:rlr-zariski). Nel 1959 Auslander e Buchsbaum dimostrarono che ogni anello locale regolare è un dominio a fattorizzazione unica [@auslanderbuchsbaum1959]. Il libro di Nagata del 1962 è dedicato agli anelli locali [@nagata1962]. Una varietà con punti singolari può essere sostituita da una regolare che coincide con essa fuori da quei punti? Hironaka dimostrò nel 1964 che è possibile, su ogni campo di caratteristica $0$ [@hironaka1964].

## Dove porta questo capitolo

Il Capitolo 12 confronta la dimensione di un anello con le dimensioni delle fibre di un'applicazione piatta. A16 dimostra i due teoremi enunciati nella @sec:rlr-regular-rings. Lì un anello locale noetheriano è regolare esattamente quando ogni modulo finitamente generato ammette una risoluzione libera finita. G7 definisce lo spazio tangente di una varietà come il duale di $\mathfrak{m}/\mathfrak{m}^2$, e chiama liscio un punto quando la matrice del @thm:rlr-jacobian ha rango $n - d$ in quel punto. Lì il @thm:rlr-domain serve a mostrare che un punto liscio appartiene a una sola componente. Gli anelli locali regolari di dimensione $1$ sono gli anelli locali delle curve lisce e degli anelli degli interi.

In Mathlib [@mathlib2026] lo spazio cotangente è `IsLocalRing.CotangentSpace`, un caso di `Ideal.Cotangent`. Il punto 1 della @prop:rlr-dim-edim è `IsLocalRing.spanFinrank_maximalIdeal_eq_finrank_cotangentSpace`, e il punto 2 è `ringKrullDim_le_spanFinrank_maximalIdeal`. Un anello locale regolare è `IsRegularLocalRing`. La libreria confronta la dimensione con il numero minimo di generatori di $\mathfrak{m}$, come in `isRegularLocalRing_iff`, e `IsRegularLocalRing.iff_finrank_cotangentSpace` dà la nostra definizione. Il criterio dopo la @def:rlr-regular-local è `IsRegularLocalRing.of_spanFinrank_maximalIdeal_le`. I casi di dimensione di immersione $0$ e al più $1$ sono `IsLocalRing.finrank_cotangentSpace_eq_zero_iff` e `IsLocalRing.finrank_cotangentSpace_le_one_iff`. Un anello regolare è `IsRegularRing`, definito tramite tutti gli ideali primi come qui. Un anello locale che è regolare come anello è un anello locale regolare per `IsRegularLocalRing.of_isRegularRing_of_isLocalRing`. Il viceversa è il teorema di Serre. La @prop:rlr-polynomial è `Polynomial.isRegularRing_of_isRegularRing`, e `MvPolynomial.isRegularRing_of_isRegularRing` per un numero finito di variabili. La libreria ha anche un'istanza che rende ogni dominio di Dedekind un anello regolare. Il suo `Ideal.subset_union_prime` ammette due ideali non primi nella famiglia, quindi il @lem:rlr-avoid ne segue direttamente. Nella versione che abbiamo controllato gli anelli locali regolari occupano due file, con le definizioni e gli anelli di polinomi. Il @thm:rlr-domain, il @thm:rlr-graded, la @prop:rlr-quotient e il @thm:rlr-jacobian non compaiono tra gli enunciati.

## Altri libri

L'ultimo capitolo di [@atiyahmacdonald1969], sulla teoria della dimensione, tratta gli anelli locali regolari tramite l'anello graduato. [@matsumura1986] dimostra il teorema di Serre e il teorema di Auslander e Buchsbaum con metodi omologici. [@eisenbud1995] contiene molti esempi geometrici.
