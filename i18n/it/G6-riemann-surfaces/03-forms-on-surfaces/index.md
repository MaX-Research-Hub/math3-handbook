---
title: Forme differenziali su una superficie
source: content/G6-riemann-surfaces/03-forms-on-surfaces/index.md
source_hash: "3785902c"
translator: agent
reviewed_by: ""
---

Una funzione si può calcolare nei punti di una superficie, e un differenziale $f(z) \, dz$ si può integrare lungo i suoi cammini. Su una superficie di Riemann compatta le funzioni olomorfe sono le costanti, ma possono esistere differenziali olomorfi non nulli. La @fig:sdf-opening mostra il primo, $dz$ su un toro. I suoi integrali lungo i lacci del toro restituiscono il reticolo. Questo capitolo studia i differenziali attraverso i loro zeri, poli, residui e integrali. Il teorema di Riemann-Roch e il teorema di Abel-Jacobi si fondano su di loro.

::: figure fig:sdf-opening {fig=g6-sdf-opening width=0.9}
Il differenziale $dz$ su un toro. Ogni freccia è il vettore tangente $v$ con $dz(v) = 1$, a meno di una scala comune. (a) In un parallelogramma del reticolo le frecce sono tutte uguali, quindi coincidono lungo i lati incollati. (b) Sul toro formano un campo di vettori tangenti privo di zeri. Il toro nello spazio cambia le lunghezze, per cui le frecce lì sembrano diverse.
:::

La Sezione 3.1 calcola quattro differenziali nelle carte, e le Sezioni 3.2 e 3.3 danno le definizioni generali e altri esempi. Le Sezioni 3.4-3.6 contano zeri e poli, integrano lungo lacci e dimostrano il teorema dei residui. La Sezione 3.7 definisce l'operatore stella e il prodotto scalare delle $1$-forme, che servono nel Capitolo 4.

## Obiettivi

Dopo questo capitolo potrai:

- scomporre una $1$-forma nei suoi due tipi e calcolare $\partial$ e $\bar{\partial}$ in una carta;
- cambiare carta a un differenziale e trovare i suoi zeri, poli e residui, anche nei punti sopra $\infty$;
- scrivere $g$ differenziali olomorfi linearmente indipendenti su $y^2 = h(x)$ e su una curva piana liscia di genere $g$;
- spiegare perché un periodo dipende solo da una classe di omologia, e calcolare periodi con la media aritmetico-geometrica e con il pacchetto Go `periods`;
- usare il teorema dei residui per escludere funzioni con poli assegnati;
- calcolare $\star \omega$ e $\| \omega \|^2$ e dimostrare $\dim \Omega(X) \leq g$ su una superficie compatta.

## Prerequisiti

Dal Capitolo 1 servono le carte e gli ordini (@def:rsurf-complex-chart, @eq:rsurf-order), il teorema d'identità (@prop:rsurf-identity), il @thm:rsurf-compact-constant, le curve piane (@thm:rsurf-affine-curve, @thm:rsurf-projective-curve) e la superficie $y^2 = x^5 - 1$ con l'@eq:rsurf-second-chart. Dal Capitolo 2 servono le molteplicità e il grado di un'applicazione olomorfa (@def:brc-multiplicity, @thm:brc-degree), la formula di Riemann-Hurwitz (@thm:brc-riemann-hurwitz) e il genere di $y^2 = h(x)$ e di una curva piana liscia (@prop:brc-hyperelliptic-genus, @prop:brc-plane-curve-genus). Da G4 servono le forme differenziali, la derivata esterna (@def:dfm-k-form, @def:dfm-exterior-derivative), il teorema di Stokes (@thm:stk-stokes) e il teorema di de Rham (@thm:drc-de-rham). Da G5 servono $H_1$ e il teorema di Hurewicz (@thm:shom-hurewicz). Da N5 servono le derivate di Wirtinger (@def:hol-wirtinger), i residui (@def:res-residue, @thm:res-residue-theorem) e la media aritmetico-geometrica (@def:ell-agm, @thm:ell-agm-period). Da A2 serve la stella di Hodge (@def:wedge-hodge-star).
