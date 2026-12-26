---
title: Note
source: content/N8-fourier-analysis/10-pontryagin-duality/notes.md
source_hash: "1743470a"
translator: agent
reviewed_by: ""
---

## Storia

Haar costruì la misura invariante su un gruppo con base numerabile nel 1933 [@haar1933]. L'anno successivo Pontryagin dimostrò la dualità tra gruppi compatti e gruppi discreti con base numerabile [@pontryagin1934]. Van Kampen estese il risultato ai gruppi abeliani localmente compatti [@vankampen1935]. Il libro di Weil del 1940 contiene la misura di Haar su ogni gruppo localmente compatto, e su questa misura costruisce la trasformata di Fourier e la dualità [@weil1940]. Il teorema di Bochner sulla retta si trova nel suo libro sugli integrali di Fourier [@bochner1932]. Gelfand e Raikov dimostrarono con le funzioni definite positive che ogni gruppo localmente compatto ha abbastanza rappresentazioni unitarie irriducibili [@gelfandraikov1943]. Per un gruppo abeliano queste sono i caratteri.

## Dove porta

Il volume N26 sostituisce i caratteri con le rappresentazioni unitarie quando il gruppo non è abeliano. In teoria dei numeri la formula di Poisson sui gruppi LCA dà equazioni funzionali per le funzioni zeta. Le funzioni definite positive ricompaiono in probabilità come covarianze di processi stazionari.

## Altri libri

[@folland1999, Capitolo 8] tratta la trasformata su $\mathbb{R}^n$ e e sul toro, una accanto all'altra. Il libro di Weil [@weil1940] contiene la teoria generale.

Mathlib ha il gruppo `PontryaginDual G` degli omomorfismi continui in `Circle`, con la topologia compatto-aperta, e l'applicazione `PontryaginDual.map` di un omomorfismo [@mathlib2026]. L'identificazione delle due circonferenze è `AddCircle.toCircle`, e la misura di Haar è `MeasureTheory.Measure.haar`. Il caso finito del @thm:pont-duality è `AddChar.doubleDualEquiv`.
