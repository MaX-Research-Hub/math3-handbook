---
title: Note
source: content/N6-measure/06-convergence-theorems/notes.md
source_hash: "03a363f2"
translator: agent
reviewed_by: ""
---

## Storia

Le lezioni di Lebesgue del 1904 [@lebesgue1904] passano già al limite sotto il segno di integrale per una successione di funzioni con una maggiorazione comune. Questo fu uno dei primi vantaggi del nuovo integrale rispetto a quello di Riemann. Beppo Levi dimostrò nel 1906 che una serie di funzioni non negative può essere integrata termine a termine [@levi1906]: è la @prop:mct-series e quindi il teorema della convergenza monotona. Nello stesso anno Pierre Fatou, nella sua tesi sulle serie trigonometriche e le serie di potenze, dimostrò la disuguaglianza del @thm:mct-fatou [@fatou1906].

Giuseppe Vitali chiese nel 1907 quando una serie può essere integrata termine a termine senza una maggiorazione dei termini [@vitali1907]. La sua risposta fu una condizione di continuità assoluta uniforme degli integrali. L'@exr:mct-ui-equivalent mostra che, insieme a una maggiorazione di $\int |f|$, questa condizione è l'integrabilità uniforme su uno spazio di misura finita, e il risultato è quello del @thm:mct-vitali.

Émile Borel dimostrò il primo lemma che ora porta il suo nome nel 1909, per eventi indipendenti [@borel1909], e Francesco Paolo Cantelli lo dimostrò nel 1917 senza condizione di indipendenza [@cantelli1917].

## Dove porta

Il Capitolo 7 usa il teorema della convergenza monotona per dimostrare il teorema di Tonelli, che integra una funzione $f \ge 0$ su un prodotto in qualsiasi ordine. Il Capitolo 8 usa i tre teoremi per studiare gli spazi $L^p$. Il Capitolo 9 dimostra che, con ipotesi deboli, ogni misura che non assegna massa agli insiemi di misura nulla di $\mu$ è una misura con densità $g \cdot \mu$, come nella @prop:mct-density-measure.

## Altri libri

[@folland1999, Capitolo 2] dimostra i tre teoremi nello stesso ordine di questo capitolo. [@steinshakarchi2005, Capitolo 2] li dimostra per la misura di Lebesgue su $\mathbb{R}^d$. [@tao2011, Sezioni 1.4 e 1.5] li dimostra per spazi di misura astratti e tratta l'integrabilità uniforme. [@billingsley1995] li tratta in vista della probabilità.

In Mathlib, l'integrale di una funzione $f \ge 0$ è `MeasureTheory.lintegral`, e il teorema della convergenza monotona è `MeasureTheory.lintegral_iSup`. Il lemma di Fatou è `MeasureTheory.lintegral_liminf_le`, e il teorema della convergenza dominata è `MeasureTheory.tendsto_integral_of_dominated_convergence`. L'integrazione termine a termine è `MeasureTheory.lintegral_tsum`. L'integrabilità uniforme nel senso della @def:mct-uniformly-integrable è `MeasureTheory.UniformIntegrable` con $p = 1$. Il teorema di Vitali è `MeasureTheory.tendsto_Lp_finite_of_tendsto_ae`, che suppone che il limite sia integrabile, e una misura con densità è `MeasureTheory.Measure.withDensity` [@mathlib2026].
