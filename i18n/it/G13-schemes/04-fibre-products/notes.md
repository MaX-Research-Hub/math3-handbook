---
title: Note
source: content/G13-schemes/04-fibre-products/notes.md
source_hash: "ed66b260"
translator: agent
reviewed_by: ""
---

## Storia

Weil trattò i prodotti di varietà astratte e l'estensione del campo con un dominio universale, un grande campo algebricamente chiuso che contiene tutte le coordinate [@weil1946]. Grothendieck lo sostituì con il cambio di base. Nel primo volume degli *Éléments* il prodotto fibrato ha un posto centrale, e uno schema su una base è l'oggetto principale [@grothendieck1960]. Ciò rese la riduzione modulo $p$ e l'estensione del campo due casi di un'unica costruzione. La formula per la dimensione dell'@exr:fpr-field-dimension era già negli *Éléments* di Grothendieck. Sharp ne diede un trattamento autonomo [@sharp1977].

## Dove porta

Il cambio di base di questo capitolo è il fondamento della Parte II. Il Capitolo 5 richiede la finitezza di un morfismo, e il Capitolo 6 usa la diagonale e le immersioni chiuse. Il Capitolo 8 descrive i sottoschemi chiusi mediante fasci di ideali quasicoerenti. I Capitoli 10 e 11 studiano famiglie le cui fibre sono lisce o variano senza salti. La nozione generale di pullback è nel Capitolo 5 di F6, e il prodotto tensoriale è nel Capitolo 5 di A6.

In Mathlib [@mathlib2026] il prodotto fibrato è `CategoryTheory.Limits.pullback`, e il @lem:fpr-affine è `AlgebraicGeometry.pullbackSpecIso`. Le immersioni chiuse sono `AlgebraicGeometry.IsClosedImmersion`. Gli ideali della struttura ridotta indotta su un chiuso sono `AlgebraicGeometry.Scheme.IdealSheafData.vanishingIdeal`, e uno schema su un campo con cambi di base ridotti è `AlgebraicGeometry.GeometricallyReduced`.

## Altri libri

Hartshorne tratta prodotti fibrati, fibre e immersioni nel Capitolo II, Sezione 3 [@hartshorne1977]. Görtz e Wedhorn trattano i prodotti fibrati nel Capitolo 4, e le proprietà geometriche degli schemi su un campo nel Capitolo 5 [@gortzwedhorn2010]. Vakil presenta una lunga serie di esempi di prodotti fibrati, e una trattazione accurata dell'immagine di un morfismo [@vakil2025]. Eisenbud e Harris calcolano molte fibre e intersezioni con molteplicità [@eisenbudharris2000].
