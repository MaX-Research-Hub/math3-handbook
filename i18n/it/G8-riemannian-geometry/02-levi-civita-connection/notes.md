---
title: Note
source: content/G8-riemannian-geometry/02-levi-civita-connection/notes.md
source_hash: "d45f3923"
translator: agent
reviewed_by: ""
---

## Storia

Christoffel si chiese nel 1869 quando un cambio di variabili trasforma una forma quadratica in differenziali in un'altra [@christoffel1869]. I simboli che portano il suo nome compaiono lì. Ricci costruì un calcolo tensoriale su questi simboli e, con il suo studente Levi-Civita, ne scrisse un'esposizione nel 1900 [@riccilevicivita1900].

Il significato geometrico arrivò nel 1917. Levi-Civita considerò una varietà dentro uno spazio euclideo e trasportò un vettore lungo una curva in modo che la sua derivata restasse normale alla varietà [@levicivita1917]. Questa è la situazione della @fig:lcc-opening. Dimostrò che il risultato dipende solo dalla metrica e lesse la curvatura dal trasporto attorno a un piccolo parallelogramma. Un anno dopo Weyl prese il trasporto come oggetto primitivo e si chiese quali trasporti siano compatibili con una metrica a meno di un fattore [@weyl1918] (@exr:lcc-weyl). Cartan usò sistemi di riferimenti mobili e forme, come nel @thm:lcc-cartan-first, e connessioni con torsione. Koszul diede la definizione con le due regole della @def:lcc-connection intorno al 1950. Ambrose e Singer dimostrarono il loro teorema sull'olonomia nel 1953 [@ambrosesinger1953].

## Dove porta

Il Capitolo 3 studia le curve con $D_t c' = 0$ e il Capitolo 4 il tensore $R$ della connessione di Levi-Civita. Il Capitolo 5 deriva lungo famiglie di curve con l'@eq:lcc-symmetry. Il Capitolo 11 trova la connessione di uno spazio simmetrico dalla sua algebra di Lie, come nella @prop:lcc-biinvariant. G11 costruisce le classi caratteristiche dalla curvatura. C15 usa il @thm:lcc-levi-civita per metriche non positive, con l'@rem:lcc-nondegenerate.

## Altri libri

[@lee2018, Capitoli 4 e 5] tratta le connessioni sui fibrati vettoriali, il trasporto e la connessione di Levi-Civita. [@docarmo1992, Capitolo 2] è una breve esposizione sul fibrato tangente. [@kobayashinomizu1963, Capitoli 2 e 3] parte dai fibrati principali e dimostra integralmente il teorema di Ambrose e Singer. Fai attenzione ai segni e agli indici quando confronti i libri: alcuni prendono il primo indice in basso di $\Gamma$ come indice del campo, e altri definiscono $R$ con il segno opposto.

Mathlib ha le connessioni sui fibrati vettoriali come `CovariantDerivative`, con la condizione locale `IsCovariantDerivativeOn` [@mathlib2026]. La differenza di due connessioni è il tensore `CovariantDerivative.difference`, come nella @prop:lcc-affine. Esiste `CovariantDerivative.torsion`, e la connessione di Levi-Civita come `CovariantDerivative.leviCivitaConnection`. La sua unicità è `CovariantDerivative.IsLeviCivitaConnection.uniqueness`. Mathlib non ha ancora il trasporto parallelo né la curvatura di una connessione.
