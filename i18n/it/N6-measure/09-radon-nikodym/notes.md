---
title: Note
source: content/N6-measure/09-radon-nikodym/notes.md
source_hash: "890c4562"
translator: agent
reviewed_by: ""
---

## Storia

Camille Jordan nel 1881 scrisse una funzione a variazione limitata come differenza di due funzioni crescenti [@jordan1881]. La @prop:radn-distribution-jordan mostra che si tratta della decomposizione di Jordan di una misura con segno. Johann Radon nel 1913 costruì l'integrale rispetto a una funzione d'insieme numerabilmente additiva sugli insiemi di Borel di $\mathbb{R}^n$ [@radon1913]. Dimostrò che una funzione d'insieme che è nulla sugli insiemi di misura nulla di un'altra ha una densità rispetto a quest'altra. Hans Hahn nel suo libro del 1921 suddivise lo spazio in una parte positiva e una negativa [@hahn1921].

Otton Nikodym nel 1930 estese il teorema di Radon a una σ-algebra astratta [@nikodym1930], e oggi il teorema porta entrambi i nomi. Andrey Kolmogorov nel 1933 lo utilizzò per definire la probabilità e il valore atteso condizionati rispetto a una variabile casuale [@kolmogorov1933]. Joseph Doob lo mise nella forma della σ-algebra della @sec:radn-conditional [@doob1953]. La breve dimostrazione con $L^2$ nella @sec:radn-theorem è dovuta a John von Neumann [@vonneumann1940].

## Dove porta

Il Capitolo 10 dimostra il teorema di differenziazione di Lebesgue, quindi i rapporti della @fig:radn-ratios tendono alla densità quasi ovunque. P3 costruisce le martingale con il valore atteso condizionato della @sec:radn-conditional.

## Altri libri

[@folland1999, Capitolo 3] tratta le misure con segno, il teorema di Radon-Nikodym e la differenziazione su $\mathbb{R}^n$. [@steinshakarchi2005, Capitolo 6] dà gli stessi risultati in uno spazio di misura astratto. [@tao2011, Sezione 1.6] dimostra i teoremi di differenziazione sulla retta, che il Capitolo 10 riprende. [@billingsley1995, Sezioni 32 e 34] dimostra il teorema e costruisce il valore atteso condizionato per la probabilità.

In Mathlib [@mathlib2026], una misura con segno è `MeasureTheory.SignedMeasure`, la decomposizione di Hahn è `MeasureTheory.SignedMeasure.exists_compl_positive_negative`, la decomposizione di Jordan è `MeasureTheory.SignedMeasure.toJordanDecomposition` e $|\nu|$ è `MeasureTheory.SignedMeasure.totalVariation`. Le relazioni $\perp$ e $\ll$ sono `MeasureTheory.Measure.MutuallySingular` e `MeasureTheory.Measure.AbsolutelyContinuous`. La derivata $\frac{d\nu}{d\mu}$ è `MeasureTheory.Measure.rnDeriv`, e `MeasureTheory.Measure.withDensity_rnDeriv_eq` è il teorema di Radon-Nikodym. La decomposizione di Lebesgue è la classe `MeasureTheory.Measure.HaveLebesgueDecomposition`, con `MeasureTheory.Measure.singularPart`, e $\mathbb{E}[f \mid \mathcal{G}]$ è `MeasureTheory.condExp`.
