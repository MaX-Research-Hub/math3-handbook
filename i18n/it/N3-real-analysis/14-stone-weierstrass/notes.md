---
title: Note
source: content/N3-real-analysis/14-stone-weierstrass/notes.md
source_hash: "6e89d514"
translator: agent
reviewed_by: ""
---

## Storia

Karl Weierstrass pubblicò il suo teorema di approssimazione nel 1885, in due parti nei resoconti dell'Accademia di Berlino [@weierstrass1885]. Regolarizzò una funzione continua con il nucleo $e^{-t^2/s}$ dell'equazione del calore, come nell'@exr:sw-heat, e sostituì la funzione regolare con le somme parziali della sua serie di potenze. Lo stesso articolo dimostra che i polinomi trigonometrici approssimano ogni funzione continua periodica. Molte nuove dimostrazioni seguirono. Henri Lebesgue, nel suo primo articolo del 1898, ridusse il teorema alla sola funzione $|x|$ [@lebesgue1898]. Approssimò $|x| = \sqrt{1 - (1 - x^2)}$ con somme parziali della serie binomiale, e ogni funzione continua con spezzate, che sono somme di multipli delle funzioni $|x - c|$. Edmund Landau diede la dimostrazione del @thm:sw-weierstrass nel 1908, con i nuclei polinomiali $(1 - t^2)^n$ [@landau1908]. Sergei Bernstein diede la dimostrazione di N1 nel 1912, con la legge dei grandi numeri per il lancio di monete [@bernstein1912]. Allan Pinkus racconta la storia di queste dimostrazioni [@pinkus2000].

Marshall Stone trovò il teorema generale nel 1937, in un lungo articolo sugli anelli di funzioni continue su spazi compatti [@stone1937]. Nel 1948 pubblicò una dimostrazione più semplice per un pubblico più ampio [@stone1948]. Ha la struttura della @sec:sw-lattices e della @sec:sw-theorem: l'approssimazione di $|t|$, la chiusura rispetto a massimi e minimi, e il ragionamento di compattezza. Louis de Branges diede nel 1959 una breve dimostrazione di tipo diverso [@debranges1959]. Usa le misure che si annullano sull'algebra e i punti estremi di un insieme convesso di queste misure, strumenti che si trovano in N7. Herman Müntz dimostrò nel 1914 il teorema dell'@exr:sw-muntz sulle potenze $x^{\lambda_k}$, che rispose a una domanda di Bernstein [@muntz1914].

Pafnuty Chebyshev iniziò lo studio della migliore approssimazione uniforme nel 1854, in una memoria sui meccanismi articolati che guidano le aste dei pistoni dei motori a vapore [@chebyshev1854]. Cercò il polinomio di un dato grado con coefficiente direttivo $1$ che si discosta meno da zero su un intervallo, e trovò i polinomi $T_n$ della @prop:sw-chebyshev-minimal. Trovò anche l'alternanza dell'errore agli estremi. Le dimostrazioni complete del teorema nella forma del @thm:sw-equioscillation, per tutte le funzioni continue, arrivarono all'inizio del Novecento. Evgeny Remez pubblicò l'algoritmo di scambio nel 1934 [@remez1934]. Nell'epoca dei calcolatori divenne il metodo standard per calcolare le approssimazioni polinomiali e razionali che le librerie usano per le funzioni elementari.

## Dove porta

N7, *Analisi funzionale*, descrive lo spazio duale di $C(K)$ tramite misure, e lo usa per dimostrazioni di densità nello stile di de Branges. C1, *Analisi numerica*, usa i punti di Chebyshev per l'interpolazione, e la serie di Chebyshev e l'algoritmo di Remez per l'approssimazione di funzioni in aritmetica a virgola mobile.

## Altri libri

[@rudin1976, Capitolo 7] dimostra il teorema di Weierstrass con i nuclei di Landau, come nella @sec:sw-weierstrass, e poi dimostra il teorema di Stone-Weierstrass nella forma reale e nella forma complessa. [@trefethen2019] tratta i polinomi di Chebyshev, l'interpolazione di Chebyshev, la migliore approssimazione e l'algoritmo di Remez, con esperimenti numerici. [@pinkus2000] fa una rassegna delle dimostrazioni del teorema di Weierstrass dal 1885 in poi. In Mathlib, i polinomi su un insieme formano la sottoalgebra `polynomialFunctions`, e la loro densità su un intervallo è `polynomialFunctions_closure_eq_top'`, con `exists_polynomial_near_of_continuousOn` per una funzione e `bernsteinApproximation_uniform` per la dimostrazione di Bernstein. La chiusura di una sottoalgebra è `Subalgebra.topologicalClosure`, e la separazione dei punti è `Subalgebra.SeparatesPoints`. I passi reticolari sono `ContinuousMap.abs_mem_subalgebra_closure`, `ContinuousMap.sup_mem_subalgebra_closure` e `ContinuousMap.sublattice_closure_eq_top`. Il teorema è `ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints`, e la forma complessa è `ContinuousMap.starSubalgebra_topologicalClosure_eq_top_of_separatesPoints`. La densità dei polinomi trigonometrici è `span_fourier_closure_eq_top`, e i polinomi di Chebyshev sono `Polynomial.Chebyshev.T`. Mathlib non ha una forma del @thm:sw-equioscillation [@mathlib2026].
