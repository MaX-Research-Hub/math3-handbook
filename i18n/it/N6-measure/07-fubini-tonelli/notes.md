---
title: Note
source: content/N6-measure/07-fubini-tonelli/notes.md
source_hash: "89b51a85"
translator: agent
reviewed_by: ""
---

## Storia

La tesi di Lebesgue del 1902 [@lebesgue1902] dimostrò, per una funzione misurabile limitata su un rettangolo, che l'integrale doppio è uguale ai due integrali iterati.

Guido Fubini estese questo risultato nel 1907 a ogni funzione integrabile, in una breve nota di sette pagine [@fubini1907]. Leonida Tonelli mostrò nel 1909 che per una funzione $f \ge 0$ non serve alcuna verifica di integrabilità [@tonelli1909]. Il suo articolo riguarda l'integrazione per parti, che è l'@exr:fub-parts nella forma per due misure.

Wacław Sierpiński costruì nel 1920 il suo insieme, citato tra i controesempi della @sec:fub-counterexamples [@sierpinski1920]. Sotto l'ipotesi del continuo, mostra che sezioni misurabili e integrali iterati finiti non bastano a rendere misurabile un insieme del piano. Senza l'ipotesi del continuo, gli assiomi abituali della teoria degli insiemi non decidono se un insieme di questo tipo esista.

Émile Borel dimostrò nel 1909 che quasi ogni numero è normale [@borel1909], avviando così lo studio di successioni infinite di prove indipendenti. Le cifre del @thm:fub-binary-digits danno un modello di prove di questo tipo su $[0, 1)$ con la misura di Lebesgue. Il libro di Kolmogorov del 1933 [@kolmogorov1933] costruì le probabilità su spazi di successioni infinite a partire dalle loro leggi a dimensione finita. Nasrollah Etemadi diede la breve dimostrazione del @thm:fub-strong-law nel 1981 [@etemadi1981]. Richiede solo l'indipendenza a due a due, e Mathlib la segue.

## Dove porta

Il Capitolo 8 estende la @prop:fub-convolution-l1 alla disuguaglianza di Young $\|f * g\|_p \le \|f\|_1 \|g\|_p$, e regolarizza le funzioni con la convoluzione. Il Capitolo 11 cambia variabili in $\mathbb{R}^n$, dà la dimostrazione in coordinate polari di $\int e^{-x^2} \, dx = \sqrt\pi$, e trova la densità di una somma di variabili indipendenti come convoluzione. In probabilità, P3 tratta l'indipendenza e la legge forte in generale.

## Altri libri

[@folland1999, Capitolo 2] dimostra i teoremi di Fubini e Tonelli con le classi monotone. [@steinshakarchi2005, Capitolo 2] lavora su $\mathbb{R}^n$ con la sola misura di Lebesgue. [@tao2011, Sezione 1.7] costruisce misure prodotto da premisure sull'algebra dell'@exr:fub-rectangle-algebra. [@billingsley1995, Sezioni 18 e 20] dimostra i teoremi per l'uso in probabilità e costruisce successioni indipendenti come nella @prop:fub-independent-sequences.

In Mathlib, la misura prodotto è `MeasureTheory.Measure.prod`, e `MeasureTheory.Measure.prod_apply` e `MeasureTheory.Measure.prod_apply_symm` sono i due membri dell'@eq:fub-cavalieri [@mathlib2026]. Il teorema di Tonelli è `MeasureTheory.lintegral_prod` e `MeasureTheory.lintegral_lintegral_swap`, e il teorema di Fubini è `MeasureTheory.integral_prod` e `MeasureTheory.integral_integral_swap`. Mathlib richiede misure s-finite, una classe che contiene le σ-finite. La formula a strati è `MeasureTheory.lintegral_eq_lintegral_meas_lt`, la convoluzione è `MeasureTheory.convolution`, la legge forte è `ProbabilityTheory.strong_law_ae`, e i prodotti infiniti di misure di probabilità sono `MeasureTheory.Measure.infinitePi`.
