---
title: Note
source: content/G5-algebraic-topology/09-cohomology/notes.md
source_hash: "e71753f1"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1935 e 1936 Alexander e Kolmogorov trovarono, indipendentemente, gruppi di funzioni sui simplessi con un cobordo che alza il grado [@alexander1936]. Alexander li definì per uno spazio qualsiasi con funzioni su tuple di punti (@exr:coh-alexander), e tutti e due osservarono che i nuovi gruppi hanno un prodotto. Whitney definì il prodotto tensoriale di gruppi abeliani nel 1938 [@whitney1938].

Eilenberg e Mac Lane studiarono le estensioni di gruppi abeliani nel 1942, e trovarono il gruppo $\operatorname{Ext}(A, G)$ nella coomologia di uno spazio a coefficienti in $G$ [@eilenbergmaclane1942]. Cartan ed Eilenberg costruirono l'algebra omologica nel 1956, con Ext e Tor come funtori derivati su un anello qualsiasi [@cartaneilenberg1956].

## Dove porta

Il Capitolo 10 definisce il prodotto cup, che distingue $\mathbb{C}P^2$ da $S^2 \vee S^4$ (@exr:coh-sphere-wedge). Il Capitolo 11 dimostra la dualità di Poincaré per varietà chiuse, e usa il @thm:coh-uct per confrontare la torsione in gradi complementari.

In Mathlib [@mathlib2026], il prodotto tensoriale è `TensorProduct`, Ext è `CategoryTheory.Abelian.Ext`, Tor è `CategoryTheory.Tor`, e l'omologia singolare è `AlgebraicTopology.singularHomologyFunctor`. La coomologia singolare, il teorema dei coefficienti universali e la classificazione delle applicazioni verso la circonferenza non sono in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezioni 3.1 e 3.A] dimostra tutti e due i teoremi dei coefficienti universali con la stessa successione che si spezza. Massey [@massey1991] calcola molti esempi con cocatene cellulari prima della teoria singolare.
