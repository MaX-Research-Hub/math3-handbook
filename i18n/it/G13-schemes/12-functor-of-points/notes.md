---
title: Note
source: content/G13-schemes/12-functor-of-points/notes.md
source_hash: "24d33251"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Yoneda del 1954 riguarda i gruppi di Ext di moduli [@yoneda1954]. Mac Lane diede al lemma il suo nome. La prima parte degli Éléments definisce i punti di uno schema con valori in un altro schema [@grothendieck1960, Section 3.4], e la terza parte contiene una sezione sui funtori rappresentabili [@grothendieck1961, Chapter 0, Section 8]. Nel maggio 1961 Grothendieck tenne una conferenza sugli schemi di Hilbert al Séminaire Bourbaki [@grothendieck1961b]. Vi costruisce schemi a partire dai loro funtori: lo schema dei quozienti di un fascio coerente e, come caso particolare, lo schema di Hilbert. Il suo Corollario 5.3 determina gli spazi tangenti.

In una conferenza del 1962 Cartier definì un gruppo algebrico come un funtore rappresentabile dalle algebre commutative ai gruppi [@cartier1962]. Questo è il punto di vista della @sec:fop-groups.

## Dove porta

Il lemma di Yoneda e gli elementi universali si trovano in F6, Capitolo 4. G7, Capitolo 10, tratta la grassmanniana su un campo con le sue equazioni. In questo volume la circonferenza è nata come insieme di soluzioni. Il capitolo ha usato i punti del Capitolo 3, i prodotti fibrati del Capitolo 4, il criterio valutativo del Capitolo 6 e la proprietà di sollevamento del Capitolo 10. Questa proprietà è un enunciato sui funtori: per uno schema liscio i punti si sollevano localmente lungo ispessimenti nilpotenti (@thm:smo-sollevamenti).

A10 contiene la coomologia dei fasci, e G14 la applica agli schemi. Con essa si può calcolare lo spazio tangente dello schema di Picard. A11 studia gli schemi in gruppi affini, G19 prende le applicazioni étale come ricoprimenti, G23 tratta gli stack e X6 tratta gli insiemi condensati.

In Mathlib [@mathlib2026] non abbiamo trovato un teorema che corrisponda al @thm:fop-grassmannian, alla @prop:fop-tangent-grassmannian o alla @prop:fop-points-on-line. Il file `Mathlib/AlgebraicGeometry/Sites/Representability.lean` contiene il teorema generale sui funtori rappresentabili, e `AlgebraicGeometry/Group/Affine.lean` confronta gli schemi in gruppi affini con le algebre di Hopf.

## Altri libri

Il Capitolo VI di Eisenbud e Harris è un'introduzione amichevole ai funtori dei punti, con spazi tangenti e schemi di Hilbert [@eisenbudharris2000]. Görtz e Wedhorn usano i funtori fin dall'inizio, e il loro Capitolo 8 dimostra il teorema sui funtori rappresentabili e costruisce la grassmanniana [@gortzwedhorn2010]. Mumford introduce i punti con valori in uno schema nel Capitolo II del *Red Book* [@mumford1999]. Vakil ha molti esercizi sulle proprietà universali e sulle grassmanniane [@vakil2025].
