---
title: Note
source: content/G13-schemes/10-smooth-morphisms/notes.md
source_hash: "47c5635f"
translator: agent
reviewed_by: ""
---

## Storia

Kähler definì il modulo delle differenziali di un'algebra in un lungo articolo del 1953 [@kahler1953]. Secondo Illusie non attirò grande attenzione finché Grothendieck non lo utilizzò estensivamente [@illusie2025].

L'articolo di Zariski del 1947 riguarda il concetto di punto semplice di una varietà algebrica astratta [@zariski1947]. Il seminario SGA 1 lo nomina per il criterio jacobiano su un campo e enuncia il criterio su una base qualsiasi (Exposé II, Remark 4.14) [@grothendieck1971]. Questo seminario fu tenuto nel 1960 e nel 1961. definisce un morfismo étale come piatto e non ramificato. La sua definizione di morfismo liscio è la parte 2 del @thm:smo-etale-local e il Teorema 3.1 del suo Exposé III è il criterio di sollevamento. Nelle prime note del seminario i morfismi lisci erano chiamati «semplici». La parola fu abbandonata perché portava a confusioni, per esempio con i gruppi semplici.

Gli Éléments prendono la proprietà di sollevamento come definizione (17.3.1) [@grothendieck1967]. Il Corollario 17.5.2 là dà la forma con morfismi piatti e fibre geometricamente regolari. Il teorema di teoria dei numeri nell'@exr:smo-minkowski è dovuto a Minkowski [@minkowski1891].

## Dove porta

Il Capitolo 11 dimostra che i morfismi lisci sono piatti. I morfismi étale della @sec:smo-etale sono gli aperti della coomologia étale (G19). Le potenze di $\Omega_{X/S}$ e le applicazioni $d$ tra loro danno la coomologia de Rham di uno schema. La coomologia del fascio canonico è l'oggetto della dualità di Serre.

In Mathlib [@mathlib2026] il modulo $\Omega_{B/A}$ è `KaehlerDifferential` e `KaehlerDifferential.exact_mapBaseChange_map` e `KaehlerDifferential.exact_kerCotangentToTensor_mapBaseChange` sono le successioni del @thm:smo-sequences. `Algebra.IsStandardSmooth` è la forma standard. I morfismi di schemi sono `AlgebraicGeometry.Smooth`, `AlgebraicGeometry.SmoothOfRelativeDimension` e `AlgebraicGeometry.Etale`. Non abbiamo trovato lì il fascio $\Omega_{X/S}$ di un morfismo di schemi, la successione di Eulero né la formula di attinenza.

## Altri libri

Hartshorne tratta le differenziali nel Capitolo II, Sezione 8, e i morfismi lisci nel Capitolo III, Sezione 10, dove liscio include piatto [@hartshorne1977]. Görtz e Wedhorn definiscono i morfismi lisci con la matrice jacobiana, come facciamo noi, nel Capitolo 6 [@gortzwedhorn2010]. Il Capitolo 9 di Matsumura riguarda le derivazioni [@matsumura1986]. Vakil ha un capitolo sulle differenziali con molti esempi [@vakil2025]. Il Stacks project contiene gli enunciati più generali [@stacksproject2026].
