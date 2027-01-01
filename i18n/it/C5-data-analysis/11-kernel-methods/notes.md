---
title: Note
source: content/C5-data-analysis/11-kernel-methods/notes.md
source_hash: "b68344dc"
translator: agent
reviewed_by: ""
---

## Storia

J. Mercer studiò i kernel delle equazioni integrali nel 1909 e dimostrò lo sviluppo del @thm:krn-mercer [@mercer1909]. I. Schur dimostrò il teorema del prodotto nel 1911 [@schur1911], e S. Bochner descrisse i kernel invarianti per traslazioni come trasformate di Fourier di misure nel 1932 [@bochner1932]. E. H. Moore sviluppò i kernel definiti positivi su insiemi generali negli anni 1910, come riporta Aronszajn [@aronszajn1950]. N. Aronszajn raccolse la teoria dei kernel riproducenti nel 1950, con la costruzione del @thm:krn-moore-aronszajn e regole quali l'@exr:krn-aronszajn [@aronszajn1950].

G. Kimeldorf e G. Wahba dimostrarono nel 1971 che le spline di lisciamento e altri adattamenti penalizzati in un RKHS sono somme finite di funzioni kernel [@kimeldorf1971]. B. Schölkopf, R. Herbrich e A. Smola dimostrarono il teorema del rappresentante generale del @thm:krn-representer nel 2001 [@scholkopf2001].

B. Boser, I. Guyon e V. Vapnik combinarono il classificatore a margine massimale con i kernel nel 1992 [@boser1992], e C. Cortes e V. Vapnik aggiunsero il margine morbido nel 1995 [@cortes1995]. J. Platt introdusse l'ottimizzazione sequenziale minima nel 1998 [@platt1998]. Nello stesso anno B. Schölkopf, A. Smola e K.-R. Müller proposero le componenti principali kernel [@scholkopf1998]. A. Rahimi e B. Recht introdussero le caratteristiche casuali di Fourier nel 2007 [@rahimi2007].

## Dove porta

Il volume C12 Matematica dell'apprendimento automatico stima l'errore di prova delle macchine con kernel con la norma nell'RKHS. Legge inoltre un kernel come covarianza di un processo gaussiano. Allora la regressione ridge kernel dà la media a posteriori, e la penalità $\lambda$ la varianza del rumore.

## Altri libri

B. Schölkopf e A. Smola [@scholkopf2002] trattano in profondità i kernel, le macchine a vettori di supporto e le componenti principali kernel, con molti kernel per stringhe e grafi. A. Berlinet e C. Thomas-Agnan [@berlinet2004] espongono la teoria degli spazi di Hilbert a nucleo riproducente e il loro impiego in probabilità e statistica. T. Hastie, R. Tibshirani e J. Friedman [@hastie2009] collocano i metodi kernel tra gli altri metodi dell'apprendimento statistico, con le spline di lisciamento come esempio principale.
