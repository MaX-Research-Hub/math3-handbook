---
title: Note
source: content/N7-functional-analysis/02-hilbert-spaces/notes.md
source_hash: "83a2b193"
translator: agent
reviewed_by: ""
---

## Storia

David Hilbert studiò le equazioni integrali con nucleo simmetrico come limiti di sistemi lineari in sei articoli, a partire dal 1904 [@hilbert1904]. Il quarto articolo del 1906 studiò le forme lineari e quadratiche in infinite variabili che restano limitate sulle successioni con somma finita dei quadrati [@hilbert1906]. Oggi questo spazio si chiama $\ell^2$.

Jørgen Gram rese ortogonali le funzioni una dopo l'altra nel 1883, per sviluppare altre funzioni in serie con i minimi quadrati [@gram1883]. Erhard Schmidt diede al processo la forma attuale nella sua tesi, pubblicata nel 1907 [@schmidt1907]. Nel 1908 descrisse le successioni a quadrato sommabile nel linguaggio della geometria, con distanze, ortogonalità e proiezioni [@schmidt1908].

Nel 1907 quattro brevi note nei Comptes rendus resero $L^2$ uno spazio geometrico. Ernst Fischer dimostrò che $L^2$ è completo [@fischer1907]. Frigyes Riesz dimostrò che ogni successione a quadrato sommabile di coefficienti per un sistema ortonormale viene da una funzione [@riesz1907a]. Riesz e Maurice Fréchet scoprirono anche, nello stesso momento, che ogni funzionale lineare limitato su $L^2$ è un prodotto scalare con una funzione fissata [@riesz1907; @frechet1907]. Alfréd Haar costruì il suo sistema di funzioni a gradini nella sua tesi del 1910 [@haar1910].

John von Neumann diede gli assiomi di uno spazio di Hilbert astratto nel 1930 [@vonneumann1930], e lo utilizzò per la meccanica quantistica nel suo libro del 1932 [@vonneumann1932]. Pascual Jordan e von Neumann caratterizzarono le norme che vengono da un prodotto scalare con la legge del parallelogramma nel 1935 [@jordanvonneumann1935]. Nel 1954 Peter Lax e Arthur Milgram dimostrarono il loro lemma sulle forme bilineari coercive, per risolvere equazioni paraboliche [@laxmilgram1954].

## Dove porta

Per il @cor:hilb-dual, uno spazio di Hilbert è il duale di se stesso nel senso del Capitolo 3, a meno di coniugio. Il Capitolo 4 estende i funzionali con il teorema di Hahn-Banach, e la @prop:hilb-extension è il caso degli spazi di Hilbert, dove l'estensione è unica. Il Capitolo 8 definisce l'aggiunto di un operatore limitato attraverso il @thm:hilb-riesz-frechet.

I Capitoli 9 e 10 studiano gli operatori compatti e dimostrano che un operatore compatto autoaggiunto ha un sistema ortonormale completo di autovettori. L'operatore $K$ con nucleo $\min(x, t) - xt$ della @sec:hilb-riesz è il primo esempio, con autovettori $\sqrt{2} \sin(n \pi x)$. Un volume successivo sulle equazioni alle derivate parziali usa spazi di Sobolev come $H_0^1$ e il @thm:hilb-lax-milgram per equazioni ellittiche in più variabili.

## Altri libri

[@folland1999, Capitolo 5] dimostra il teorema di proiezione, la rappresentazione di Riesz e l'identità di Parseval. [@brezis2011, Capitolo 5] dimostra il teorema di proiezione per insiemi chiusi e convessi, i teoremi di Stampacchia e Lax-Milgram, e l'esistenza di una base di Hilbert. [@evans2010, Sezione 6.2] usa il teorema di Lax-Milgram per trovare soluzioni deboli di equazioni ellittiche del secondo ordine.

In Mathlib [@mathlib2026], `parallelogram_law_with_norm` è la @def:hilb-parallelogram-law, `Submodule.orthogonalProjectionOnto` è la proiezione ortogonale, e `Submodule.orthogonal_orthogonal_eq_closure` è la @prop:hilb-perp-perp. L'applicazione $y \mapsto \langle y, \cdot \rangle$ è `InnerProductSpace.toDual`. Un sistema ortonormale completo è un `HilbertBasis`, con `HilbertBasis.tsum_inner_mul_inner` per Parseval e `exists_hilbertBasis` per la @prop:hilb-zorn. Il sistema trigonometrico è `fourierBasis`, e `hasSum_zeta_two` è la @prop:hilb-basel. Una forma coerciva è `IsCoercive`, e `IsCoercive.continuousLinearEquivOfBilin` dà il @thm:hilb-lax-milgram.
