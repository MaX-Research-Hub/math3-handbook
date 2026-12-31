---
title: Note
source: content/G4-manifolds/10-de-rham/notes.md
source_hash: "e3cf85bd"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré definì i numeri di Betti di una varietà nella memoria *Analysis Situs* del 1895 [@poincare1895]. Li nominò così in onore di Betti, che aveva contato i tagli che si possono fare in una superficie. Nella stessa memoria enunciò la dualità $b_k = b_{n-k}$ per una varietà chiusa orientabile. La sua prima dimostrazione aveva delle lacune, e nei complementi che seguirono ne diede una seconda, con complessi di celle duali.

Cartan studiò gli integrali delle forme invarianti sugli spazi omogenei compatti, tra cui i gruppi di Lie compatti, nel 1929 [@cartan1929]. Congetturò che le forme chiuse modulo le forme esatte danno i numeri di Betti, e che una forma chiusa i cui periodi sono $0$ è esatta. De Rham dimostrò questi enunciati nella sua tesi del 1931 [@derham1931], con le triangolazioni e i periodi delle forme (@exr:drc-derham1931). Il nome «coomologia di de Rham» arrivò più tardi, quando le teorie di coomologia degli anni trenta e quaranta furono confrontate.

Brouwer definì il grado di un'applicazione tra varietà della stessa dimensione nel 1911, e dimostrò che non cambia per omotopia [@brouwer1911]. Con esso estese il teorema della palla pelosa da $S^2$ a tutte le sfere di dimensione pari. Hopf dimostrò nel 1927 che la somma degli indici di un campo vettoriale è la caratteristica di Eulero [@hopf1927]. Un anno prima, aveva mostrato che il grado dell'applicazione di Gauss di un'ipersuperficie di dimensione pari è la metà della caratteristica di Eulero, il numero intero della @sec:drc-link-g3 [@hopf1926].

Weil diede la dimostrazione del teorema di de Rham con un ricoprimento buono nel 1952 [@weil1952], attraverso il doppio complesso delle forme sulle intersezioni degli insiemi aperti. Bott e Tu fecero di questo metodo la base del loro libro [@bott1982], che dimostra la finitezza, Künneth, la dualità di Poincaré e il teorema di de Rham con un'unica induzione su un ricoprimento buono (@exr:drc-bott1982).

## Dove porta

Il Capitolo 11 tratta distribuzioni e foliazioni, dove le forme chiuse riappaiono: un campo di piani $\ker\theta$ è integrabile quando $\theta \wedge d\theta = 0$. Il Capitolo 12 enuncia che i gruppi di de Rham di un gruppo di Lie compatto connesso provengono dalle sue forme invarianti, come trovò Cartan, e li calcola per $T^n$ e $S^3$. Il teorema di Hodge dice che ogni classe di una varietà riemanniana compatta ha esattamente una forma armonica. G8, sulla geometria riemanniana, lo enuncia e dimostra che ogni classe ha al più una. G15, un volume in programma, dimostra il resto. G11 usa le classi di de Rham delle forme di curvatura, le classi caratteristiche, e la generalizzazione dell'@eq:drc-gauss-bonnet-class a tutte le dimensioni pari.

## Altri libri

[@lee2013, Capitoli 17 e 18] è la fonte più vicina. Il Capitolo 17 dimostra l'invarianza per omotopia, Mayer-Vietoris, la coomologia in grado massimo e la teoria del grado. Il Capitolo 18 dimostra il teorema di de Rham con catene singolari. [@bott1982] va oltre, con supporti compatti, l'isomorfismo di Thom e successioni spettrali. [@tu2011, Capitoli 24-26] è un percorso più breve verso Mayer-Vietoris. [@guillemin1974, Capitolo 3] tratta il grado attraverso la teoria dell'intersezione, e [@milnor1965] dimostra il teorema della palla pelosa e la formula del grado in poche pagine. [@hatcher2002] tratta l'omologia singolare e simpliciale dell'@alg:drc-betti.

Mathlib enuncia la costanza di una funzione con derivata $0$ come `IsOpen.is_const_of_deriv_eq_zero` (@exr:drc-lean) e `isLocallyConstant_of_fderiv_eq_zero`, con `IsLocallyConstant.apply_eq_of_isPreconnected` per gli insiemi connessi [@mathlib2026]. Ha le omotopie di applicazioni continue come `ContinuousMap.Homotopy`, e l'omologia singolare come `AlgebraicTopology.singularHomologyFunctor`. Mathlib non ha ancora i gruppi di de Rham di una varietà.
