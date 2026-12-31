---
title: Note
source: content/G4-manifolds/01-smooth-manifolds/notes.md
source_hash: "c7beefe2"
translator: agent
reviewed_by: ""
---

## Storia

La lezione di Riemann del 1854, pubblicata nel 1868, diede alla parola varietà il suo significato in geometria [@riemann1868]. Riemann costruisce una varietà «$n$ volte estesa» passo dopo passo a partire da varietà di dimensione inferiore, e riduce una posizione a $n$ numeri. Non ha una topologia e non pone condizioni sui cambi di coordinate (@exr:smf-riemann). L'*Analysis situs* di Poincaré del 1895 descrive le varietà in uno spazio euclideo in due modi: per equazioni e disuguaglianze, e per pezzi dati da parametri che si incollano dove si sovrappongono [@poincare1895]. Il secondo modo è vicino a un atlante, ma i pezzi vivono in uno spazio ambiente.

Restavano da risolvere due questioni prima che le carte potessero definire una dimensione. Brouwer dimostrò nel 1911 che un insieme aperto di $\mathbb{R}^n$ e uno di $\mathbb{R}^m$ non sono omeomorfi quando $m \ne n$ [@brouwer1911b], quindi la dimensione di una varietà è ben definita. Il libro di Weyl del 1913 sulle superfici di Riemann diede la prima definizione di una varietà per intorni mandati in modo biunivoco su dischi, senza uno spazio ambiente [@weyl1913]. L'articolo di Whitney del 1936 diede la definizione di questo capitolo per ogni classe $C^r$ e ogni dimensione, con la condizione di separazione $(\gamma)$. Dimostrò che ogni varietà di questo tipo è una sottovarietà di uno spazio euclideo [@whitney1936] (@exr:smf-whitney). La grassmanniana appare nelle sue note come esempio.

## Dove porta

Il Capitolo 2 definisce le applicazioni lisce tra varietà e lo spazio tangente in un punto. Il Capitolo 3 trova le varietà come insiemi di livello di applicazioni lisce, e ottiene così $S^n$ e il gruppo ortogonale $O(n)$. Il Capitolo 4 dimostra il teorema di embedding di Whitney per le varietà compatte, e il teorema di Sard. Il Capitolo 9 stabilisce quali tra le varietà di questo capitolo sono orientabili, dai segni dei determinanti jacobiani delle applicazioni di transizione, e dimostra il teorema di Stokes sulle varietà con bordo. Il Capitolo 12 fa di $SO(3)$ un gruppo di Lie.

## Altri libri

[@lee2013, Capitolo 1] è la fonte più vicina a questo capitolo. Contiene il lemma delle carte per le varietà lisce, le grassmanniane e le varietà con bordo. [@tu2011, Capitolo 2] è più lento, con molti calcoli in carte e con lo spazio proiettivo reale come quoziente.

Mathlib costruisce le varietà in due livelli [@mathlib2026]. Un `ChartedSpace H M` è uno spazio $M$ con un atlante `atlas H M` di carte in uno spazio modello $H$, e `chartAt H p` è una carta scelta in $p$, con `mem_chart_source` e `chart_mem_atlas`. Un `ModelWithCorners` mette $H$ in uno spazio vettoriale, e `IsManifold I n M` afferma che le applicazioni di transizione sono di classe $C^n$, attraverso il gruppoide `contDiffGroupoid`. L'atlante massimale è `StructureGroupoid.maximalAtlas`, e `ChartedSpaceCore.toChartedSpace` svolge il ruolo del lemma delle carte. La sfera ha l'istanza `EuclideanSpace.instIsManifoldSphere`, con le carte stereografiche `stereographic'`. I prodotti hanno `prodChartedSpace` e `IsManifold.prod`. I bordi usano `EuclideanHalfSpace`, `modelWithCornersEuclideanHalfSpace`, `ModelWithCorners.boundary` e `ModelWithCorners.IsInteriorPoint`. Mathlib ammette gli angoli fin dall'inizio, quindi il quadrato dell'Attenzione della @sec:smf-boundary è lì una varietà con angoli. Gli spazi proiettivi sono `Projectivization` e le grassmanniane sono `Module.Grassmannian`, come tipi di sottospazi.
