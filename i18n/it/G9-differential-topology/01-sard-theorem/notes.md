---
title: Note
source: content/G9-differential-topology/01-sard-theorem/notes.md
source_hash: "b1c718a0"
translator: agent
reviewed_by: ""
---

## Storia

A. P. Morse dimostrò il teorema per le funzioni nel 1939 [@morse1939], e Sard per le applicazioni in $\mathbb{R}^n$ nel 1942 [@sard1942]. La nostra dimostrazione del @lem:msrd-flat segue Norton, che la usò per confrontare la dimensione di Hausdorff di un insieme critico con la regolarità della funzione [@norton1986]. Bates e Moreira hanno dato versioni per applicazioni le cui ultime derivate soddisfano una condizione di Lipschitz o di Hölder [@bates1993; @moreira2001].

Nel 1936 Whitney trovò un embedding delle varietà astratte in $\mathbb{R}^{2n+1}$ come insiemi chiusi [@whitney1936], e in $\mathbb{R}^{2n}$ nel 1944 [@whitney1944].

## Dove porta

Il Capitolo 2 usa i valori regolari per famiglie di applicazioni. I Capitoli 3 e 4 usano il @thm:msrd-preimage-boundary per le omotopie e per il grado. La teoria di Morse parte dalla @prop:msrd-sublevel. In dimensione infinita non esiste la misura di Lebesgue. Smale dimostrò una forma del teorema di Sard per applicazioni di Fredholm tra varietà di Banach, in cui i valori critici formano un insieme di prima categoria [@smale1965b].

Mathlib [@mathlib2026] contiene il caso $m = n$ del teorema come `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`, e un embedding di una varietà compatta in un certo $\mathbb{R}^N$ come `exists_embedding_euclidean_of_compact`. La classe `ContDiffPointwiseHolderAt` è pensata per funzioni come nell'@exr:msrd-hoelder. Lì non abbiamo trovato né il @lem:msrd-flat né il @thm:msrd-morse-sard.

## Altri libri

Il breve libro di Milnor dimostra il teorema di Sard per applicazioni lisce, e tratta le varietà con bordo come controimmagini, nelle Sezioni 2 e 3 [@milnor1965]. Hirsch ha un capitolo sulla trasversalità con il teorema di questo capitolo [@hirsch1976, Capitolo 3]. Guillemin e Pollack lavorano con varietà nello spazio euclideo, e il Capitolo 1 del loro libro contiene il teorema di embedding [@guillemin1974, Capitolo 1].
