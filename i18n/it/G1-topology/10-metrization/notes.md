---
title: Note
source: content/G1-topology/10-metrization/notes.md
source_hash: "0d00613d"
translator: agent
reviewed_by: ""
---

## Storia

Pavel Urysohn dimostrò nel 1924 che uno spazio normale con una base numerabile si immerge nel cubo di Hilbert, e l'articolo apparve nel 1925, dopo la sua morte [@urysohn1925a]. Andrej Tychonoff osservò nel 1926 che uno spazio regolare con una base numerabile è normale, quindi la regolarità basta [@tychonoff1926]. Jean Dieudonné definì gli spazi paracompatti nel 1944 e dimostrò che gli spazi di Hausdorff paracompatti sono normali [@dieudonne1944]. A. H. Stone dimostrò nel 1948 che ogni spazio metrico è paracompatto [@stone1948para]. La sua dimostrazione era lunga, e Mary Ellen Rudin diede la breve dimostrazione della Sezione 4 in una nota di una pagina nel 1969 [@rudin1969].

Tre matematici risolsero il problema generale della metrizzazione in poco tempo. Jun-iti Nagata nel 1950 [@nagata1950] e Jurij Smirnov nel 1951 [@smirnov1951dokl] dimostrarono ognuno il teorema con basi σ-localmente finite, e R. H. Bing dimostrò il suo teorema con basi σ-discrete nel 1951 [@bing1951]. L'articolo di Bing definì anche gli spazi collettivamente normali dell'@exr:metz-bing-paper. Smirnov dimostrò il teorema locale in una rassegna sul problema della metrizzazione nel 1951 [@smirnov1951].

## Dove porta questo capitolo

La metrica del @thm:metz-countable-product rende $\mathbb{N}^{\mathbb{N}}$ uno spazio metrico completo, lo spazio di Baire della teoria descrittiva degli insiemi, e il Capitolo 11 studia le metriche complete. In G4, *Varietà*, una varietà è metrizzabile per l'@exr:metz-manifold, e le partizioni dell'unità sugli spazi paracompatti incollano costruzioni locali su una varietà in costruzioni globali, come una metrica riemanniana. La retta lunga mostra che la seconda numerabilità nella definizione di varietà non è una formalità. Nell'analisi funzionale, la topologia debole di uno spazio di Banach di dimensione infinita non è metrizzabile. Sulla palla unitaria del duale di uno spazio separabile la topologia debole\* è metrizzabile, per un'immersione come quella della Sezione 2.

## Altri libri

[@munkres2000, Capitoli 4 e 6] dimostra il teorema di metrizzazione di Urysohn, il teorema di Nagata e Smirnov, il teorema di Stone e il teorema di Smirnov, con le stesse definizioni di spazio regolare e di spazio paracompatto usate qui. [@engelking1989, Sezioni 4.4 e 5.1] contiene i teoremi di metrizzazione di questo capitolo, con dimostrazioni complete, e la teoria degli spazi paracompatti; lì uno spazio paracompatto è di Hausdorff per definizione. In Mathlib uno spazio metrizzabile è `TopologicalSpace.MetrizableSpace`, il teorema di metrizzazione di Urysohn è `TopologicalSpace.metrizableSpace_of_t3_secondCountable`, che immerge lo spazio in uno spazio di successioni limitate, e la paracompattezza è `ParacompactSpace` [@mathlib2026]. Il teorema di Stone è l'istanza `Metric.instParacompactSpace`, la finitezza locale è `LocallyFinite`, e il @lem:metz-closure-union è `LocallyFinite.closure_iUnion`.
