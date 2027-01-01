---
title: Note
source: content/C1-numerical-analysis/04-best-approximation/notes.md
source_hash: "6d43af7a"
translator: agent
reviewed_by: ""
---

## Cenni storici

P. L. Chebyshev pose il problema della migliore approssimazione uniforme nel 1854, in uno studio sui meccanismi articolati delle macchine a vapore [@chebyshev1854]. Trovò i polinomi che oggi portano il suo nome come polinomi monici di norma minima, ed enunciò la proprietà di alternanza. Dimostrazioni complete del teorema di equioscillazione arrivarono dopo, da P. Kirchberger nel 1902 e da É. Borel nel 1905. C.-J. de la Vallée Poussin trovò il limite inferiore della @prop:bap-de-la-vallee-poussin. A. Haar trovò nel 1918 la condizione su un sottospazio che rende unica la migliore approssimazione uniforme [@haar1918].

A.-M. Legendre introdusse i suoi polinomi nel 1785, in uno studio sull'attrazione degli sferoidi. D. Hilbert studiò la matrice della @def:bap-hilbert nel 1894 [@hilbert1894], in un articolo sui polinomi di Legendre. E. Remez pubblicò il suo algoritmo di scambio nel 1934 [@remez1934]. S. Bernstein dimostrò nel 1914 che $n E_n(\lvert x \rvert)$ tende a una costante vicina a $0.2802$, e le sue ellissi descrivono le velocità del @thm:bap-analytic-decay. C. Clenshaw diede il suo metodo di somma nel 1955 [@clenshaw1955], in un periodo in cui le tavole dei coefficienti di Chebyshev erano il principale strumento del National Physical Laboratory.

## Dove porta

Il Capitolo 5 calcola i coefficienti di Chebyshev dell'@eq:bap-coeff-sum con la trasformata rapida di Fourier. Il Capitolo 6 usa gli zeri dei polinomi di Legendre come nodi della quadratura di Gauss, e la serie di Chebyshev come base della quadratura di Clenshaw-Curtis. Il Capitolo 8 usa la proprietà di minimalità del @thm:bap-chebyshev-minimal per stimare la velocità del metodo del gradiente coniugato. Il Capitolo 9 trova gli zeri di una serie di Chebyshev come autovalori della matrice colleague.

## Altri libri

Trefethen [@trefethen2019] tratta le serie di Chebyshev, il decadimento dei coefficienti, la migliore approssimazione e l'algoritmo di Remez in brevi capitoli con programmi; la @sec:bap-series e la @sec:bap-near-best seguono la sua esposizione. Süli e Mayers [@suli2003] danno la teoria classica della migliore approssimazione nella norma del massimo e nella norma 2, con polinomi ortogonali e dimostrazioni complete.
