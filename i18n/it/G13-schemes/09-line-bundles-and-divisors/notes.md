---
title: Note
source: content/G13-schemes/09-line-bundles-and-divisors/notes.md
source_hash: "3c06cd2d"
translator: agent
reviewed_by: ""
---

## Storia

Dedekind e Weber costruirono la teoria delle funzioni algebriche di una variabile con gli ideali, nello stesso modo della teoria dei numeri algebrici [@dedekindweber1882]. I loro divisori sono i primi di questo capitolo: prodotti di punti di una curva. Weil scrisse le fondamenta della geometria algebrica su un campo arbitrario, con varietà astratte e una teoria di intersezione [@weil1946]. Serre introdusse i fasci $\mathcal{O}(n)$ per le varietà e dimostrò che un fascio coerente ha abbastanza sezioni dopo un twistante sufficientemente grande [@serre1955]. Questo teorema è il modello per la @def:lbd-ample. Auslander e Buchsbaum dimostrarono che ogni anello locale regolare ha fattorizzazione unica [@auslanderbuchsbaum1959]. Quindi su uno schema regolare ogni divisore di Weil è un divisore di Cartier.

Grothendieck diede le forme generali nella seconda parte degli Éléments [@grothendieck1961a]. La Proposition 4.2.3 descrive le applicazioni a un fibrato proiettivo con quozienti invertibili, e il @thm:lbd-maps è il caso di un modulo libero. Le Definizioni 4.4.2 e 4.5.3 introducono i fasci molto ampi e ampi, e il @thm:lbd-ample è contenuta nella Proposition 4.5.10. Claborn dimostrò che ogni gruppo abeliano è il gruppo delle classi di un dominio di Dedekind [@claborn1966]. Kleiman corresse una descrizione comune del fascio $\mathcal{K}$ sugli schemi che non sono integri [@kleiman1979].

## Dove porta

Il Capitolo 10 definisce il fascio canonico di uno schema liscio, e il suo divisore su una curva è il divisore canonico di G7 (Capitolo 9). Il Capitolo 12 usa il grado dei fibrati in rette sulle fibre di una famiglia. A10 contiene la coomologia dei fasci. Lì $\operatorname{Pic}(X)$ diventa un gruppo di coomologia, l'@eq:lbd-cocycle è la sua condizione di cociclo, e il criterio di Serre decide l'ampiezza con l'annullamento della coomologia.

In Mathlib [@mathlib2026] `CommRing.Pic` è il gruppo di Picard di un anello, e `ClassGroup.equivPic` è la @prop:lbd-dedekind per un dominio. L'ordine lungo un punto di codimensione uno è `AlgebraicGeometry.Scheme.ord`. I divisori di Weil sono `AlgebraicGeometry.AlgebraicCycle.weilDivisors`, una parte dei cicli algebrici. Non abbiamo trovato lì il @thm:lbd-intersection, il @thm:lbd-maps, il @thm:lbd-ample né il gruppo delle classi del cono.

## Altri libri

Hartshorne tratta i divisori nel Capitolo II, Sezione 6, e i fasci ampi nella Sezione 7 [@hartshorne1977]. I suoi divisori di Weil vivono su uno schema separato noetheriano integro che è regolare in codimensione uno. Non è necessariamente normale. Görtz e Wedhorn trattano i divisori nel Capitolo 11 e i fasci ampi nel Capitolo 13 [@gortzwedhorn2010]. Vakil ha molti esempi di gruppi delle classi e di applicazioni allo spazio proiettivo [@vakil2025]. Eisenbud ha l'algebra dei moduli invertibili e i divisori nel Capitolo 11 [@eisenbud1995]. Il Stacks project tratta i fasci ampi su schemi che non sono necessariamente noetheriani [@stacksproject2026].
