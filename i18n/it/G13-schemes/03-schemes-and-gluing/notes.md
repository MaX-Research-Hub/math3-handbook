---
title: Note
source: content/G13-schemes/03-schemes-and-gluing/notes.md
source_hash: "8e29e7d2"
translator: agent
reviewed_by: ""
---

## Storia

Weil aveva bisogno di varietà che non stessero in uno spazio proiettivo fisso. Nel 1946 costruì le varietà astratte incollando pezzi affini con regole per il cambio di coordinate [@weil1946]. Serre dotò i pezzi di un fascio di funzioni nel 1955, e la coomologia divenne uno strumento per le varietà su campi algebricamente chiusi di ogni caratteristica [@serre1955]. Nello stesso anno Chevalley usò la parola *schéma* per una famiglia di anelli locali in un campo delle funzioni [@chevalley1955b].

Grothendieck prese tutti gli anelli commutativi come pezzi [@grothendieck1960]. Nella sua prima edizione un *préschéma* è ciò che noi chiamiamo schema, e uno *schéma* è uno separato. In seguito vinse la parola più breve. Uno schema non vuoto e quasicompatto ha sempre un punto chiuso. Schwede costruisce uno schema senza punti chiusi incollando [@schwede2005], e l'@exr:schm-no-closed-point ne trova uno nello spettro di un anello di valutazione.

## Dove porta

Il Capitolo 4 lavora con schemi su una base e costruisce prodotti. Il Capitolo 6 esclude la retta con due origini. Il Capitolo 7 costruisce $\mathbb{P}^n_A$ da un anello graduato e dimostra che è proprio. Il Capitolo 9 descrive i morfismi verso $\mathbb{P}^n$ mediante fibrati in rette, il che ripara l'insuccesso del @thm:schm-local-points su anelli generali. Il Capitolo 12 descrive uno schema attraverso i suoi punti in tutti gli anelli. Le varietà del @thm:schm-varieties sono nel Capitolo 12 di G7, e la loro topologia è nel Capitolo 1 di A7.

In Mathlib [@mathlib2026] i dati di incollamento sono `AlgebraicGeometry.Scheme.GlueData`. Le proprietà della @sec:schm-local-properties sono le classi `AlgebraicGeometry.IsReduced`, `AlgebraicGeometry.IsIntegral` e `AlgebraicGeometry.IsLocallyNoetherian`, e il campo delle funzioni è `AlgebraicGeometry.Scheme.functionField`. L'ultimo enunciato del @lem:schm-qcqs è `AlgebraicGeometry.isLocalization_basicOpen_of_qcqs`.

## Altri libri

Hartshorne tratta gli schemi e le loro prime proprietà nel Capitolo II, Sezioni 2 e 3 [@hartshorne1977]. Vakil ha il lemma di comunicazione affine con questo nome, con molti esercizi [@vakil2025]. Görtz e Wedhorn studiano il funtore dei punti fin da subito, e trattano le varietà come schemi nel loro Capitolo 3 [@gortzwedhorn2010]. Eisenbud e Harris disegnano gli schemi su $\mathbb{Z}$ [@eisenbudharris2000].
