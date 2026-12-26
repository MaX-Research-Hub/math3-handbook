---
title: Note
source: content/N5-complex-analysis/12-gamma-zeta/notes.md
source_hash: "e714400d"
translator: agent
reviewed_by: ""
---

## Storia

Eulero trovò la funzione gamma nel 1729 come interpolazione dei fattoriali, e successivamente la scrisse come integrale, l'@eq:gz-euler-integral. Nella sua Introductio del 1748 diede il prodotto sui numeri primi del @thm:gz-euler-product, insieme al prodotto per il seno [@euler1748]. Gauss studiò la funzione nella sua memoria sulle serie ipergeometriche [@gauss1813b], con il limite dell'@eq:gz-gauss come definizione. Weierstrass scrisse poi $\frac{1}{\Gamma}$ come nell'@eq:gz-weierstrass, un modello per la sua fattorizzazione delle funzioni intere.

Riemann scrisse una breve memoria sul conteggio dei primi minori di un numero dato, nel 1859 [@riemann1859]. Vi prolunga $\zeta$ al piano, dimostra due volte l'equazione funzionale, stima il numero di zeri nella striscia ed enuncia l'ipotesi. Hadamard [@hadamard1896] e de la Vallée Poussin [@vallee1896] dimostrarono il teorema dei numeri primi nel 1896 per la via della @sec:gz-primes. La tesi di Hadamard [@hadamard1892] contiene il teorema delle lacune, il @thm:gz-gap. La caratterizzazione di $\Gamma$ per convessità nell'@exr:gz-bohr-mollerup è dovuta a Bohr e Mollerup, e Artin ne fece la base del suo breve libro [@artin1931]. Edwards [@edwards1974] legge la memoria di Riemann riga per riga e completa le dimostrazioni.

## Dove porta

N1, Capitolo 12, studia $\Gamma$ sulla retta reale, con la formula di Stirling e la costante di Eulero. Questo capitolo estende quel lavoro al piano complesso. Il capitolo sulle funzioni intere dimostra il prodotto per il seno che l'@exr:gz-reflection-product utilizza, e la fattorizzazione di Hadamard, che scrive $\xi(s) = \frac12 s(s - 1) \Lambda(s)$ come prodotto sugli zeri di $\zeta$. Il capitolo sulle funzioni ellittiche usa funzioni theta di due variabili. Nei volumi di teoria dei numeri, T1 dà le stime di Chebyshev per $\pi(x)$ con metodi elementari, e T3 dimostra il teorema dei numeri primi dal @thm:gz-no-zeros-line. N8 dimostra la formula di sommazione di Poisson su cui si basa la @prop:gz-theta. G6 costruisce la superficie di Riemann di un elemento di funzione, l'idea descritta nella @sec:gz-monodromy.

## Altri libri

[@ahlfors1979, Capitolo 8] tratta il prolungamento analitico, il teorema di monodromia e le superfici di Riemann, e [@ahlfors1979, Capitolo 5] tratta la funzione gamma e la funzione zeta. [@steinshakarchi2003, Capitoli 6 e 7] danno la funzione gamma, l'equazione funzionale tramite theta, e una dimostrazione del teorema dei numeri primi. [@needham2023] disegna il prolungamento di $\log$ e $\sqrt z$ lungo cammini. L'approssimazione di Lanczos viene da [@lanczos1964], e il metodo dell'@alg:gz-zeta viene da [@borwein2000]. In Mathlib [@mathlib2026], la funzione gamma è `Complex.Gamma`, con `Complex.GammaIntegral`, `Complex.Gamma_eq_integral`, `Complex.Gamma_add_one`, `Complex.Gamma_one`, `Complex.Gamma_conj` e `Real.Gamma_one_half_eq`. Il @thm:gz-gamma-continuation è `Complex.differentiableAt_Gamma`, il @cor:gz-gamma-no-zeros è `Complex.Gamma_ne_zero`, e il @thm:gz-gamma-product è `Complex.GammaSeq_tendsto_Gamma`. Le formule di riflessione e di duplicazione sono `Complex.Gamma_mul_Gamma_one_sub` e `Complex.Gamma_mul_Gamma_add_half`, e la funzione beta è `Complex.betaIntegral`, con `Complex.Gamma_mul_Gamma_eq_betaIntegral`. La funzione zeta è `riemannZeta`, con `zeta_eq_tsum_one_div_nat_cpow`, `riemannZeta_eulerProduct_tprod`, `differentiableAt_riemannZeta` e `riemannZeta_residue_one`. L'equazione funzionale è `riemannZeta_one_sub` e `completedRiemannZeta_one_sub`, la funzione theta è `jacobiTheta` con `jacobiTheta_S_smul`, e la @prop:gz-zeta-bernoulli è `riemannZeta_neg_nat_eq_bernoulli`. Il @thm:gz-no-zeros-line è `riemannZeta_ne_zero_of_one_le_re`. Il @thm:gz-uniqueness segue da `AnalyticOnNhd.eqOn_of_preconnected_of_eventuallyEq`. Il teorema di monodromia, la @prop:gz-lacunary e il @thm:gz-gap non sono in Mathlib in queste forme.
