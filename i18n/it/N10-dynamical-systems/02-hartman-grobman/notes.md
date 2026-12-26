---
title: Note
source: content/N10-dynamical-systems/02-hartman-grobman/notes.md
source_hash: "ce3bf289"
translator: agent
reviewed_by: ""
---

## Storia

Gabriel Koenigs dimostrò nel 1884 che una funzione analitica con un punto fisso attrattivo di moltiplicatore $\lambda$, $0 < |\lambda| < 1$, è coniugata vicino a quel punto a $z \mapsto \lambda z$, attraverso il limite di $f^n(z)/\lambda^n$ [@koenigs1884]. Il suo articolo studia l'iterazione di una funzione come argomento a sé ed è una delle origini della dinamica complessa. L'equazione $\varphi \circ f = \lambda \varphi$ che il suo limite risolve prende spesso il nome da Ernst Schröder, che l'aveva scritta prima.

Il teorema topologico arrivò tre quarti di secolo dopo, da due lati insieme. D. M. Grobman annunciò nel 1959 che un sistema di equazioni differenziali vicino a un equilibrio senza autovalori sull'asse immaginario è omeomorfo alla sua parte lineare [@grobman1959]. Philip Hartman dimostrò nel 1960 lo stesso enunciato per applicazioni e per flussi, con un lemma sulle piccole perturbazioni di Lipschitz di un'applicazione lineare iperbolica [@hartman1960]. Charles Pugh diede poi la breve dimostrazione della @sec:hgr-theorem, con la coniugazione come punto fisso di una contrazione sulle funzioni limitate [@pugh1969].

La questione della linearizzazione liscia risale a Poincaré, che eliminava i termini non lineari un grado alla volta quando gli autovalori non hanno risonanze. Shlomo Sternberg dimostrò che per contrazioni lisce senza risonanze il processo converge a una coniugazione liscia [@sternberg1957], ed estese il risultato a tutti i punti fissi iperbolici in un articolo successivo. Michel Hénon introdusse la sua applicazione nel 1976 come modello dell'applicazione di Poincaré delle equazioni di Lorenz che un computer potesse iterare rapidamente [@henon1976].

## Dove porta

La coniugazione del @thm:hgr-hartman-grobman manda l'insieme dei punti le cui orbite tendono a $p$ su $E^s$, ma è solo un omeomorfismo, quindi non dice niente sulla regolarità di quell'insieme. Il Capitolo 3 dimostra che è una varietà liscia tangente a $E^s$, la varietà stabile, con una seconda contrazione dello stesso tipo. Il Capitolo 4 trasforma l'unicità e la dipendenza continua della coniugazione in stabilità strutturale: un punto fisso iperbolico conserva il suo tipo dopo piccole perturbazioni dell'applicazione. Quando un autovalore tocca la circonferenza unitaria il teorema non vale, e il Capitolo 5 studia le biforcazioni che nascono allora. Le risonanze della @sec:hgr-not-smooth tornano nelle forme normali del Capitolo 5, e la funzione di Koenigs torna nella dinamica complessa del Capitolo 13.

## Altri libri

[@palis1982, Capitolo 2] dimostra il teorema di Hartman-Grobman e il teorema della varietà stabile per applicazioni e flussi, con un taglio e una contrazione come qui. [@teschl2012, Capitolo 9] dimostra il teorema per i flussi al livello di un corso magistrale di equazioni differenziali. [@devaney2003] tratta l'iperbolicità per applicazioni della retta nella sua prima parte, e la dinamica delle applicazioni del piano, inclusa l'applicazione di Hénon, nella parte successiva.

Mathlib non contiene né il teorema di Hartman-Grobman né la linearizzazione di Koenigs [@mathlib2026]. Contiene gli ingredienti della parte lineare: lo `spectrum` di un elemento di un'algebra di Banach, lo `spectralRadius` e la formula di Gelfand `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`, che dà la norma adattata del @thm:hgr-adapted-norm. Il teorema del punto fisso per contrazioni è `ContractingWith.fixedPoint` e lo spazio delle funzioni limitate continue è `BoundedContinuousFunction`, completo quando lo è lo spazio d'arrivo. L'@exr:hgr-lean usa `Matrix.det_fin_two_of` e `Matrix.trace_fin_two_of`.
