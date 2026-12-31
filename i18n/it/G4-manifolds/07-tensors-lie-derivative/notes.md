---
title: Note
source: content/G4-manifolds/07-tensors-lie-derivative/notes.md
source_hash: "c1ac074e"
translator: agent
reviewed_by: ""
---

## Storia

Gauss misurò una superficie dall'interno con la forma $E \, du^2 + 2F \, du \, dv + G \, dv^2$. Riemann portò l'idea a un numero qualsiasi di dimensioni nella sua lezione del 1854 a Göttingen, pubblicata dopo la sua morte [@riemann1868] (@exr:tlie-riemann). Una varietà di $n$ dimensioni riceve un elemento di linea $ds$, la radice quadrata di una forma quadratica positiva nei differenziali, e la metrica decide la geometria. Riemann contò inoltre gli $n(n - 1)/2$ numeri di curvatura in ogni punto.

Christoffel e Lipschitz si chiesero nel 1869 quando due forme di questo tipo differiscono soltanto per un cambio di coordinate. Le loro risposte portarono al calcolo tensoriale di Ricci e Levi-Civita, intorno al 1900, che trasforma le componenti secondo regole come l'@eq:tlie-change-of-components. Einstein usò questo calcolo per la sua teoria della gravità nel 1915. I fibrati e le sezioni di questo capitolo arrivarono dopo, con il lavoro di Whitney e altri negli anni Trenta, e diedero ai campi tensoriali un significato senza coordinate.

Killing studiò i moti di uno spazio con un elemento di linea nel 1892 [@killing1892] (@exr:tlie-killing). Scrisse le condizioni su un moto infinitesimale come un sistema di equazioni alle derivate parziali lineari, l'equazione di Killing @eq:tlie-killing-equation. La derivata di Lie di un campo tensoriale fu introdotta da Ślebodziński nel 1931, e van Dantzig le diede il nome.

## Dove porta

Il Capitolo 8 studia i tensori covarianti alternati, le forme differenziali, con la derivata esterna che estende $f \mapsto df$. La derivata di Lie ritorna lì, nella formula di Cartan $\mathcal{L}_X = d \, i_X + i_X \, d$. Il Capitolo 9 integra forme, e il volume di una varietà riemanniana è un integrale di questo tipo. Il Capitolo 10 trasforma la forma angolare della @prop:tlie-angle-form nella prima coomologia di de Rham della circonferenza. Il Capitolo 12 dà a ogni gruppo di Lie una metrica invariante per le sue traslazioni a sinistra, e ritrova l'algebra di Lie di $\mathrm{SO}(3)$ del @thm:tlie-killing-sphere. G8 è il libro di geometria riemanniana. Costruisce la connessione di Levi-Civita e il tensore di curvatura dalla metrica, con le geodetiche come curve di lunghezza minima.

## Altri libri

[@lee2013, Capitoli 11-13] è la fonte più vicina per questo capitolo: campi di covettori e integrali di linea, tensori e derivata di Lie, e metriche riemanniane con distanza e gradiente. [@docarmo2016, Sezioni 2-5 e 4-2] è la fonte di G3 per la prima forma fondamentale e le isometrie delle superfici, che questo capitolo estende.

Mathlib definisce una metrica riemanniana su un fibrato vettoriale come struttura `Bundle.RiemannianMetric`, con un prodotto scalare simmetrico definito positivo `inner b` su ogni fibra [@mathlib2026]. La classe `Bundle.RiemannianBundle` registra una metrica di questo tipo, `Bundle.ContMDiffRiemannianMetric` richiede che sia liscia, e `IsRiemannianManifold` afferma che la distanza di una varietà viene da una metrica sul suo fibrato tangente. La lunghezza di un cammino e la distanza della @def:tlie-riemannian-distance sono `Manifold.pathELength` e `Manifold.riemannianEDist`, con valori in $[0, \infty]$. Il teorema `Manifold.metrizableSpace` afferma che ogni varietà di Hausdorff $\sigma$-compatta modellata su uno spazio di dimensione finita è metrizzabile, ma la sua dimostrazione non usa una metrica riemanniana. I tensori covarianti in un punto sono `ContinuousMultilinearMap`, e quelli alternati del Capitolo 8 sono `AlternatingMap`. Mathlib non ha ancora un teorema di esistenza per le metriche riemanniane, né la derivata di Lie di campi tensoriali, né i campi di Killing.
