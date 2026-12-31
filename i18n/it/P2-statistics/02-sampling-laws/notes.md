---
title: Note
source: content/P2-statistics/02-sampling-laws/notes.md
source_hash: "c199a6e3"
translator: agent
reviewed_by: ""
---

## Storia

La legge chi-quadrato della varianza campionaria è più antica del suo nome. Nel 1876 il geodeta Friedrich Robert Helmert trovò la legge della somma degli scarti quadratici di errori normali con il cambio di variabili ortogonale della @def:sdist-helmert-matrix [@helmert1876]. Karl Pearson incontrò la stessa legge nel 1900 nel suo test di bontà di adattamento, dove scrisse la statistica come $\chi^2$, e la legge prese il nome dal suo simbolo [@pearson1900].

William Sealy Gosset lavorava per la Guinness e pubblicò con lo pseudonimo «Student» [@hanley2008]. Il suo articolo del 1908 ricavò la legge della media studentizzata senza una dimostrazione completa, e la verificò con una simulazione di 750 campioni di 4 numeri estratti da un mazzo di carte [@student1908]. Fisher gli inviò una dimostrazione completa nel 1912, con la geometria di questo capitolo, e la pubblicò nel 1915 [@fisher1915]; l'@exr:sdist-fisher-geometry la segue. La lettera $t$ arrivò all'inizio degli anni 1920, e il libro di Fisher del 1925 diffuse le sue tavole [@miller2026s; @fisher1925]. Fisher lavorò con $z = \frac12 \ln F$ per il rapporto di due varianze. George Snedecor tabulò il rapporto stesso nel 1934 e lo chiamò $F$ in onore di Fisher, che non gradiva la lettera [@snedecor1934; @miller2026f]. Il viceversa del @thm:sdist-normal-sample è dovuta a Eugene Lukacs nel 1942 [@lukacs1942].

Evgeny Slutsky dimostrò il suo teorema nel 1925, in un lungo articolo sui limiti delle successioni casuali [@slutsky1925]. Jay Ver Hoef fece risalire il metodo delta a una nota di Robert Dorfman del 1938 [@verhoef2012].

## Dove porta questo capitolo

Il resto di P2 si fonda su questo capitolo. Il Capitolo 5 trasforma la media studentizzata e $\frac{(n - 1)S^2}{\sigma^2}$ in intervalli di confidenza, e il Capitolo 6 in test. I Capitoli 10-12 applicano il @thm:sdist-projection-chi-squared ai residui di un modello lineare, la cui somma dei quadrati è $\sigma^2$ per una variabile $\chi^2(n - p)$. La statistica $F$ dell'analisi della varianza è un rapporto di due variabili chi-quadrato indipendenti. Il teorema di Cochran nel Capitolo 12 scompone $\lVert \mathbf{Z} \rVert^2$ in molte parti indipendenti contemporaneamente.

P7, *Statistica matematica* estende il metodo delta a più dimensioni e dimostra la legge asintotica dei quantili. P18, *Inferenza non parametrica* sostituisce le leggi di questo capitolo con ragionamenti sulle permutazioni e sui ranghi.

## Letture consigliate

Joseph Blitzstein e Jessica Hwang (2019) trattano la legge normale multivariata e le leggi chi-quadrato, $t$ e $F$ con molti esempi [@blitzstein2019]. Aad van der Vaart (1998) dà il lemma di Slutsky, il metodo delta e la legge asintotica dei quantili in piena generalità [@vandervaart1998]. Il Capitolo 8 del DLMF elenca le proprietà delle funzioni gamma e beta incomplete [@olver2026], e *Numerical Recipes* spiega le serie e le frazioni continue della @sec:sdist-chi-squared e della @sec:sdist-f [@press2007].

## Lean

La legge normale su $\mathbb{R}^p$ è `ProbabilityTheory.multivariateGaussian` in Mathlib, definita come nella @def:sdist-mvn: l'immagine della gaussiana standard `ProbabilityTheory.stdGaussian` con $\mathbf{x} \mapsto \boldsymbol\mu + \Sigma^{1/2}\mathbf{x}$. `ProbabilityTheory.stdGaussian_eq_map_pi_orthonormalBasis` afferma che la gaussiana standard ha coordinate standard indipendenti in qualsiasi base ortonormale, il che è la @prop:sdist-orthogonal-invariance. Il teorema di Slutsky è `MeasureTheory.TendstoInDistribution.prodMk_of_tendstoInMeasure_const`, per la coppia $(X_n, Y_n)$, con `MeasureTheory.TendstoInDistribution.continuous_comp_prodMk_of_tendstoInMeasure_const` per una funzione continua della coppia. Mathlib ha la legge gamma `ProbabilityTheory.gammaMeasure`, ma nessuna legge chi-quadrato, $t$ o $F$, quindi la @def:sdist-t, la @def:sdist-f, il @thm:sdist-projection-chi-squared e il @thm:sdist-normal-sample sono nuovi.
