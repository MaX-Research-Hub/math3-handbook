---
title: Note
source: content/N6-measure/12-riesz-representation/notes.md
source_hash: "92a1c569"
translator: agent
reviewed_by: ""
---

## Storia

Frigyes Riesz dimostrò nel 1909 che ogni funzionale lineare limitato su $C[a, b]$ è un integrale di Stieltjes $\int f \, d\alpha$ con $\alpha$ a variazione limitata [@riesz1909]. Questo è il @thm:bv-riesz. Johann Radon costruì nel 1913 l'integrale rispetto a una funzione d'insieme sugli insiemi di Borel di $\mathbb{R}^n$. Rappresentò i funzionali sulle funzioni continue su un compatto di $\mathbb{R}^n$ con integrali di questo tipo [@radon1913]. Le misure di questo capitolo portano il suo nome.

Andrei Markov estese il teorema nel 1938 agli spazi normali, con funzioni d'insieme regolari che sono solo finitamente additive [@markov1938]. Shizuo Kakutani lo dimostrò nel 1941 per gli spazi di Hausdorff compatti, con misure regolari numerabilmente additive, nel suo studio degli spazi (M) astratti [@kakutani1941]. La forma per gli spazi localmente compatti nel @thm:rmk-riesz è quella in uso oggi.

Alfred Haar costruì nel 1933 una misura invariante su ogni gruppo localmente compatto con base numerabile, contando le traslazioni come nell'@exr:rmk-haar1933 [@haar1933]. André Weil dimostrò esistenza e unicità per tutti i gruppi localmente compatti nel 1940 [@weil1940].

## Dove porta

Il @thm:rmk-dual identifica lo spazio duale di $C_0(X)$. Un volume successivo, sull'analisi funzionale, tratta gli spazi duali, la topologia debole* e il teorema di Banach e Alaoglu. Questo teorema rende compatto per convergenza debole l'insieme delle misure di probabilità su uno spazio compatto. In probabilità, la convergenza debole delle leggi è la convergenza in distribuzione, l'argomento del Capitolo 5 di P3.

## Altri libri

[@folland1999, Capitolo 7] dimostra il teorema per i funzionali positivi e il duale di $C_0(X)$, con la stessa definizione di misura di Radon. [@folland1999, Capitolo 11] dimostra l'esistenza e l'unicità della misura di Haar. [@billingsley1995, Sezione 25] tratta la convergenza debole delle misure di probabilità su $\mathbb{R}$, con le funzioni di ripartizione come nell'@exr:rmk-weak-cdf.

In Mathlib, la misura del @thm:rmk-riesz è `RealRMK.rieszMeasure`, e `RealRMK.integral_rieszMeasure` afferma che questa misura rappresenta il funzionale [@mathlib2026]. L'istanza `RealRMK.regular_rieszMeasure` afferma che è regolare nel senso di `MeasureTheory.Measure.Regular`, e `MeasureTheory.IsFiniteMeasureOnCompacts` è la prima condizione della @def:rmk-radon. Lo spazio $C_c(X)$ è `CompactlySupportedContinuousMap` e $C_0(X)$ è `ZeroAtInftyContinuousMap`. La parte 2 del @thm:rmk-urysohn-lch è vicina a `exists_continuous_one_zero_of_isCompact`, e la @prop:rmk-partition-unity è vicina a `exists_continuous_sum_one_of_isOpen_isCompact`. Il @thm:rmk-cc-dense per $p < \infty$ è `MeasureTheory.MemLp.exists_hasCompactSupport_eLpNorm_sub_le`. Il tipo `MeasureTheory.ProbabilityMeasure` porta la topologia della convergenza debole, e `MeasureTheory.ProbabilityMeasure.tendsto_iff_forall_integral_tendsto` è la @def:rmk-weak-convergence per le misure di probabilità. La misura di Haar è `MeasureTheory.Measure.haarMeasure`, e `MeasureTheory.Measure.haarMeasure_unique` dà l'unicità a meno di un fattore, per le misure nella classe `MeasureTheory.Measure.IsHaarMeasure`.
