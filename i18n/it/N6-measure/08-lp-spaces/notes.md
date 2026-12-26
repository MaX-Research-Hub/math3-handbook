---
title: Note
source: content/N6-measure/08-lp-spaces/notes.md
source_hash: "e1610f86"
translator: agent
reviewed_by: ""
---

## Storia

Otto Hölder dimostrò la sua disuguaglianza per somme finite nel 1889, come disuguaglianza tra medie [@holder1889a]. Hermann Minkowski dimostrò la disuguaglianza triangolare per somme di potenze $p$-esime nel suo libro sulla geometria dei numeri [@minkowski1896], dove corpi convessi come le palle unitarie della @fig:lsp-unit-balls hanno un ruolo centrale. Johan Jensen diede la sua disuguaglianza per funzioni convesse nel 1906 [@jensen1906].

Nel 1907 Ernst Fischer dimostrò che $L^2$ è completo [@fischer1907]. Nello stesso anno Frigyes Riesz dimostrò l'enunciato equivalente che le successioni di coefficienti quadrato-summabili di un sistema ortonormale provengono da funzioni di $L^2$ [@riesz1907a]. Rappresentò inoltre ogni funzionale lineare limitato su $L^2$ con un prodotto scalare [@riesz1907]. Nel 1910 Riesz introdusse gli spazi $L^p$ per $1 < p < \infty$ [@riesz1910]. Dimostrò le disuguaglianze di Hölder e Minkowski per integrali e trovò il duale di ogni $L^p$. W. H. Young dimostrò le sue disuguaglianze per le convoluzioni nel 1912 [@young1912].

Il criterio di compattezza della @sec:lsp-compact risale a Kolmogorov (1931), per funzioni su un insieme limitato [@kolmogorov1931], e a M. Riesz (1933), per tutto $\mathbb{R}^n$ [@riesz1933]. [@hancheolsen2010] ne racconta la storia e dà una breve dimostrazione.

## Dove porta

Il Capitolo 9 usa la @prop:lsp-l2-functional, in una dimostrazione di von Neumann, per trovare la densità di una misura rispetto a un'altra. Un volume successivo studia gli spazi di Hilbert e i duali degli spazi $L^p$. In probabilità, P3 dimostra che il valore atteso condizionale esiste con una proiezione in $L^2$, e aggiunge la convergenza in legge ai modi della @fig:lsp-modes.

## Altri libri

[@folland1999, Capitolo 6] tratta gli spazi $L^p$, con dualità e interpolazione. [@steinshakarchi2005, Capitoli 2 e 4] lavora con $L^1$ e $L^2$ di $\mathbb{R}^n$ e con spazi di Hilbert. [@tao2011, Sezione 1.5] confronta i modi di convergenza, come nella @fig:lsp-modes. [@billingsley1995, Sezioni 19 e 20] tratta $L^p$ e i modi di convergenza in probabilità.

In Mathlib [@mathlib2026], la norma $\lVert f \rVert_p$ è `MeasureTheory.eLpNorm`, e $L^p$ è `MeasureTheory.Lp`, con `MeasureTheory.MemLp` per le sue funzioni. La disuguaglianza di Hölder è `ENNReal.lintegral_mul_le_Lp_mul_Lq`, la disuguaglianza di Minkowski è `MeasureTheory.eLpNorm_add_le`, e la disuguaglianza di Jensen è `ConvexOn.map_integral_le`. La completezza di $L^p$ è l'istanza `MeasureTheory.Lp.instCompleteSpace`. La convergenza in misura è `MeasureTheory.TendstoInMeasure`, e il teorema della sottosuccessione di Riesz è `MeasureTheory.TendstoInMeasure.exists_seq_tendsto_ae`. La densità delle funzioni continue a supporto compatto è `MeasureTheory.MemLp.exists_hasCompactSupport_eLpNorm_sub_le`. Il teorema di proiezione è `exists_norm_eq_iInf_of_complete_convex`, e la rappresentazione di Riesz è `InnerProductSpace.toDual`.
