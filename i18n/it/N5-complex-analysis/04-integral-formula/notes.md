---
title: Note
source: content/N5-complex-analysis/04-integral-formula/notes.md
source_hash: "0f12b380"
translator: agent
reviewed_by: ""
---

## Storia

Cauchy trovò la formula integrale mentre viveva a Torino. In una memoria presentata all'Accademia di Torino nel 1831, scrisse il valore di una funzione all'interno di una circonferenza come integrale lungo la circonferenza [@cauchy1831]. Sviluppò il nucleo $1/(\zeta - z)$ in una serie geometrica come nel @thm:cif-analytic, e ottenne così la serie di potenze della funzione. Usò la stima dell'integrale per limitare i coefficienti, come nel @thm:cif-estimates. Chiamò il metodo calcolo dei limiti, e lo applicò alle serie della meccanica celeste, dove la questione era se una serie di perturbazioni convergesse.

Il teorema che le funzioni intere limitate sono costanti porta il nome di Liouville, che lo usò nel 1847 nelle sue lezioni sulle funzioni doppiamente periodiche. Le note di queste lezioni furono pubblicate da Borchardt solo nel 1880 [@borchardt1880]. Cauchy aveva già pubblicato l'enunciato generale nel 1844, quindi il nome è una questione di abitudine. La maggior parte dei libri di analisi complessa dimostra il teorema fondamentale dell'algebra con il @thm:cif-liouville, come nella @sec:cif-liouville.

Giacinto Morera dimostrò il viceversa del teorema di Cauchy nel 1886, in una breve nota su un teorema fondamentale della teoria delle funzioni [@morera1886]. Weierstrass mostrò nel 1880 che il limite di una serie di funzioni analitiche che converge uniformemente su ogni insieme compatto è analitico, con la serie delle derivate convergente alla derivata [@weierstrass1880]. Nello stesso articolo diede una serie la cui somma è una funzione analitica su una regione e un'altra funzione su un'altra regione: una sola formula, quindi, non definisce per forza una sola funzione analitica.

La dimostrazione del @thm:cif-general-formula nella @sec:cif-general è dovuta a John Dixon [@dixon1971]. Le dimostrazioni precedenti del teorema di Cauchy per cicli usavano griglie di quadrati o la topologia della regione, e la dimostrazione di Dixon usa solo la formula su un disco e il teorema di Liouville. L'uso del metodo dei trapezi su una circonferenza per calcolare derivate risale almeno a Lyness e Moler [@lynessmoler1967], che studiarono l'errore di aliasing. Trefethen e Weideman descrivono la convergenza rapida del metodo dei trapezi per funzioni integrande periodiche e analitici, con gli integrali di Cauchy come esempio principale [@trefethen2014].

## Dove porta

Il Capitolo 5 sviluppa i due integrali dell'@eq:cif-annulus in una serie di Laurent e classifica i punti singolari isolati. Il Capitolo 6 trasforma la formula generale nel teorema dei residui. Il Capitolo 7 conta gli zeri con il principio dell'argomento e usa il @thm:cif-weierstrass per dimostrare il teorema di Hurwitz. Il Capitolo 8 parte dalla @prop:cif-mean-value e dalla formula di Poisson dell'@exr:cif-poisson. Il Capitolo 9 dimostra il lemma di Schwarz con il principio del modulo massimo. Il Capitolo 10 usa le stime di Cauchy per dimostrare il teorema di Montel sulle famiglie normali, il passo principale verso il teorema di rappresentazione conforme di Riemann. Il Capitolo 11 sviluppa le stime nella teoria delle funzioni intere di ordine finito, e il Capitolo 12 usa il @thm:cif-weierstrass e il @thm:cif-identity per definire le funzioni gamma e zeta e per prolungarle analiticamente. La formula discreta della @sec:cif-computing è alla base di molti programmi che calcolano derivate, zeri e integrali lungo curve di funzioni analitiche.

## Altri libri

[@ahlfors1979, Capitolo 4] dimostra il teorema di Cauchy per cicli con la condizione sull'indice, e deriva la formula integrale, la serie di Taylor e le proprietà locali delle funzioni analitiche. [@steinshakarchi2003, Capitolo 2] raggiunge la formula integrale, il teorema di Liouville, il teorema di Morera e il teorema d'identità in poche pagine, con il teorema sui dischi e sui curve semplici. [@trefethen2014] dà molti esempi numerici del metodo dei trapezi su circonferenze.

In Mathlib [@mathlib2026], la formula di Cauchy su un disco è `DiffContOnCl.two_pi_i_inv_smul_circleIntegral_sub_inv_smul`, e la serie di potenze su una palla è `DifferentiableOn.hasFPowerSeriesOnBall`, con la serie di potenze di Cauchy di `hasSum_two_pi_I_cauchyPowerSeries_integral`. La stima per la derivata è `Complex.norm_deriv_le_of_forall_mem_sphere_norm_le`. Il teorema di Liouville è `Differentiable.apply_eq_apply_of_bounded`, la sua forma polinomiale è `Differentiable.exists_eq_polynomial_eval_of_isBigO_pow`, e il teorema fondamentale dell'algebra è `Complex.exists_root`. Il teorema di Morera è in `Complex.isConservativeOn_and_continuousOn_iff_isDifferentiableOn`, e il teorema di Weierstrass è `TendstoLocallyUniformlyOn.differentiableOn` con `TendstoLocallyUniformlyOn.deriv`. L'ordine di uno zero è `analyticOrderAt`, e il teorema d'identità è `AnalyticOnNhd.eqOn_of_preconnected_of_frequently_eq`. Il principio del modulo massimo è `Complex.eqOn_of_isPreconnected_of_isMaxOn_norm` e `Complex.norm_le_of_forall_mem_frontier_norm_le`.
