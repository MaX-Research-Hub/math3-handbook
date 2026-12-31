---
title: Note
source: content/G13-schemes/02-spectrum-of-a-ring/notes.md
source_hash: "aa3042d2"
translator: agent
reviewed_by: ""
---

## Storia

Dedekind e Weber nel 1882 trattarono una curva algebrica mediante gli ideali di un anello di funzioni, come nella teoria dei numeri [@dedekindweber1882]. Per loro un punto è una regola che assegna un valore a ogni funzione del campo. Krull studiò nel 1928 le catene di ideali primi in un anello commutativo qualsiasi [@krull1928b]. Zariski mise una topologia sull'insieme di tutte le valutazioni di un campo delle funzioni e dimostrò nel 1944 che questo spazio è quasicompatto [@zariski1944].

Grothendieck prese tutti gli ideali primi di un anello commutativo qualsiasi come punti e aggiunse il fascio strutturale [@grothendieck1960]. Le note del corso di Mumford contengono la figura di $\operatorname{Spec}\mathbb{Z}[x]$ come piano sopra la retta $\operatorname{Spec}\mathbb{Z}$ [@mumford1999]. Hochster trovò nel 1969 quali spazi topologici sono spettri di anelli [@hochster1969]. Il caso finito è l'@exr:aff-finite-space.

## Dove porta

Il Capitolo 3 incolla schemi affini in schemi. Il Capitolo 4 rende la fibra della @prop:aff-fibre un prodotto fibrato e definisce in generale i sottoschemi chiusi. Il Capitolo 8 trasforma il @thm:aff-exact in un fascio per ogni modulo, e il Capitolo 10 studia i vettori tangenti che $\operatorname{Spec} k[\varepsilon]$ porta con sé. G14 spiega mediante la coomologia perché il piano privato dell'origine non è affine. Il confronto con le varietà inizia in G7 (@sec:vspc-link-g13).

In Mathlib [@mathlib2026] lo spettro come schema è `AlgebraicGeometry.Spec`, e $D(f)$ è `PrimeSpectrum.basicOpen`. L'aggiunzione del @thm:aff-adjunction è `AlgebraicGeometry.ΓSpec.locallyRingedSpaceAdjunction`, e la dualità del @cor:aff-duality è `AlgebraicGeometry.AffineScheme.equivCommRingCat`. L'isomorfismo $u_X$ di uno schema affine è `AlgebraicGeometry.Scheme.isoSpec`.

## Altri libri

Hartshorne ha questo materiale nel Capitolo II, Sezione 2 [@hartshorne1977]. Eisenbud e Harris spiegano elementi nilpotenti, intersezioni e schemi su $\mathbb{Z}$ con molte figure nei loro Capitoli I e II [@eisenbudharris2000]. Il Capitolo II di Mumford è breve e vicino alla geometria. Vakil tratta i punti e il fascio nei suoi Capitoli 3 e 4, con molti esercizi [@vakil2025].
