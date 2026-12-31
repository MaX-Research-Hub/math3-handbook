---
title: Note
source: content/G4-manifolds/06-vector-bundles/notes.md
source_hash: "d71b9f60"
translator: agent
reviewed_by: ""
---

## Storia

I fibrati vettoriali nacquero dallo studio dei campi vettoriali e dei riferimenti su varietà. Nel 1935 Stiefel, nella sua tesi, si chiese quando una varietà ammette $k$ campi vettoriali linearmente indipendenti in ogni punto, e nello stesso anno Whitney iniziò lo studio dei fibrati sfera. Il fibrato tangente, il fibrato normale di una sottovarietà e il fibrato di un rivestimento furono i primi esempi. Nel 1936 Whitney diede la definizione di varietà differenziabile che questo volume usa, e dimostrò che ognuna ha un embedding in uno spazio euclideo [@whitney1936]. L'applicazione di Hopf del 1931 [@hopf1931], il fibrato in circonferenze $S^3 \to S^2$ alla base del riferimento della @prop:vbd-ts3-trivial, fu un altro dei primi fibrati che non sono prodotti.

Il libro di Steenrod del 1951 [@steenrod1951] espose la teoria generale. Contiene i fibrati con coordinate, le trasformazioni di coordinate con la condizione di cociclo @eq:vbd-cocycle, e la costruzione di un fibrato a partire dalle sue trasformazioni. Classifica inoltre i fibrati sulle sfere mediante applicazioni caratteristiche, le funzioni di incollamento della @sec:vbd-clutching (@exr:vbd-steenrod). Milnor tenne un corso sulle classi caratteristiche a Princeton nel 1957. Con Stasheff trasformò le note nel libro del 1974 [@milnorstasheff1974], le cui prime sezioni trattano il fibrato in rette canonico su $\mathbb{R}P^n$ e la somma di Whitney (@exr:vbd-milnorstasheff).

## Dove porta

Il Capitolo 7 costruisce i fibrati tensoriali di $M$ a partire da $TM$ e $T^*M$ con le costruzioni della @sec:vbd-constructions, e una metrica riemanniana è una metrica di fibrato @eq:vbd-bundle-metric su $TM$. Il Capitolo 8 definisce le forme differenziali come sezioni delle potenze esteriori di $T^*M$. Il Capitolo 9 si chiede quando le funzioni di transizione di $TM$ possono tutte avere determinante positivo, cioè quando $M$ è orientabile, e il prodotto dei segni del @thm:vbd-line-bundles-circle ne è il primo caso. Il Capitolo 10 dimostra che ogni campo su una sfera di dimensione pari ha uno zero per via del grado. Il Capitolo 11 studia le distribuzioni, che sono sottofibrati di $TM$. Il Capitolo 12 dimostra che ogni gruppo di Lie è parallelizzabile. G8 introduce le connessioni sui fibrati vettoriali, un modo di derivare le loro sezioni. G11 studia le classi caratteristiche, che misurano quanto un fibrato è lontano dall'essere banale, attraverso le applicazioni nelle grassmanniane della @sec:vbd-tautological.

## Altri libri

[@lee2013, Capitolo 10] tratta i fibrati vettoriali, i riferimenti locali e globali, gli omomorfismi di fibrati, i sottofibrati e la costruzione a partire da un cociclo nello stesso ordine di questo capitolo, e [@lee2013, Capitolo 6] dimostra il teorema dell'intorno tubolare. [@tu2011, Capitolo 12] introduce i fibrati vettoriali attraverso il fibrato tangente e le sue sezioni e i suoi riferimenti, con meno prerequisiti. [@milnorstasheff1974, Sezioni 2 e 3] è l'esposizione classica e breve degli esempi e delle costruzioni, inclusi i fibrati tautologici. [@steenrod1951, Parti I e II] è l'esposizione classica dei fibrati con coordinate e dei fibrati sulle sfere.

Mathlib definisce i fibrati vettoriali topologici con `VectorBundle 𝕜 F E` e le banalizzazioni locali con `Bundle.Trivialization` [@mathlib2026]. La struttura `VectorBundleCore` costruisce un fibrato a partire da un cociclo: i suoi campi `coordChange`, `coordChange_self` e `coordChange_comp` sono le funzioni di transizione e l'@eq:vbd-cocycle. Il fibrato tangente è costruito in questo modo, con `tangentBundleCore`. I fibrati lisci sono `ContMDiffVectorBundle`, e le sezioni lisce sono `ContMDiffSection`. I riferimenti locali sono `IsLocalFrameOn`. Il fibrato prodotto è `Bundle.Trivial B F`, con l'istanza `Bundle.Trivial.vectorBundle` (@exr:vbd-lean). La somma di Whitney è il prodotto fibra per fibra `E₁ ×ᵇ E₂` con l'istanza `VectorBundle.prod`, e il pullback è `Bundle.Pullback` con `VectorBundle.pullback`. Il fibrato delle applicazioni lineari continue è `fun x ↦ E₁ x →L[ℝ] E₂ x`, con l'istanza `Bundle.ContinuousLinearMap.vectorBundle`. Le metriche di fibrato sono `RiemannianBundle`. Mathlib non ha ancora il fibrato normale, il fibrato tautologico e la costruzione di incollamento.
