---
title: Note
source: content/G3-curves-and-surfaces/06-gauss-curvature/notes.md
source_hash: "92a23335"
translator: agent
reviewed_by: ""
---

## Storia

Gauss presentò le sue *Disquisitiones generales circa superficie curvas* alla Società di Göttingen nell'ottobre 1827 [@gauss1827]. Nell'Articolo 6 definisce la curvatura integrale di una regione come l'area della figura corrispondente sulla sfera di raggio unitario. La misura di curvatura in un punto è il rapporto tra le aree di elementi piccoli corrispondenti. Dà il segno $+$ quando la figura sulla sfera ha una posizione simile e $-$ quando ne ha una inversa. Se una regione ha punti di tutti e due i tipi, la divide in parti e somma i contributi. Questo è il @thm:gcv-area-ratio con la regola dei segni del @lem:gcv-normal-cross. Nell'Articolo 7 calcola la misura di curvatura di una superficie $z = z(x, y)$ come $(TV - U^2)/(1 + t^2 + u^2)^2$, che è la @prop:gcv-graph. Nell'Articolo 8 ruota gli assi e mostra che è il prodotto delle due curvature principali (@exr:gcv-gauss1827). L'Articolo 9 contiene la formula simmetrica per una superficie $W(x, y, z) = 0$ dell'@exr:gcv-level-set. Il termine di Gauss per il rapporto, misura di curvatura, è ora la curvatura gaussiana.

Jakob Steiner lesse «Über parallele Flächen» all'Accademia di Berlino il 14 maggio 1840 [@steiner1840]. Fa rotolare una sfera su un poliedro convesso. L'area della superficie tracciata dal suo centro è l'area del poliedro, più un termine che viene dai suoi spigoli, più un termine che viene dai suoi vertici. Chiama la somma degli spigoli curvatura degli spigoli e la somma dei vertici curvatura dei vertici. Per una superficie convessa liscia lo stesso ragionamento porta all'@eq:gcv-steiner-area, con gli integrali di $1/r + 1/r_1$ e $1/(rr_1)$. Steiner osserva che Gauss diede il nome di curvatura totale solo al secondo integrale. Trova anche che una superficie minima ha la massima area tra le sue superfici parallele (@exr:gcv-steiner1840). La forma di volume dell'@exr:gcv-steiner-polyhedron è l'inizio della teoria dei volumi misti dei corpi convessi.

Il difetto angolare è più antico di Gauss: Cartesio sapeva che i difetti di un poliedro convesso hanno somma $4\pi$, nelle sue parole otto angoli retti. Meyer, Desbrun, Schröder e Barr [@meyer2003] raccolgono gli operatori discreti della @sec:gcv-discrete in un unico quadro per la grafica al computer. Ricavano la formula della cotangente come gradiente dell'area dei triangoli in un vertice, una formula che Pinkall e Polthier avevano usato nel 1993 per calcolare superfici minime. Usano il difetto angolare per $K$ e introducono l'area di Voronoi mista perché le formule restino corrette sui triangoli ottusangoli (@exr:gcv-meyer2003).

## Dove porta

Il Capitolo 7 dimostra il teorema di Gauss secondo cui $K$ si può calcolare da $E$, $F$, $G$ e dalle loro derivate, come suggerisce la @prop:gcv-revolution, e mostra che $H$ non si può. Il Capitolo 10 dimostra il teorema di Gauss-Bonnet: la curvatura totale di una superficie compatta è $2\pi$ volte la sua caratteristica di Eulero, e questo spiega i valori totali $4\pi$ e $0$ della @prop:gcv-torus-total e delle maglie. Il Capitolo 11 parte dalla derivata $-2\iint H\,dA$ dell'@eq:gcv-steiner-area e studia le superfici con $H = 0$. Il Capitolo 12 dimostra che una superficie compatta con $K$ costante o con $K > 0$ e $H$ costante è una sfera, e usa il @thm:gcv-compact-elliptic e la @prop:gcv-principal-from-kh. Nella geometria al computer gli operatori dell'@alg:gcv-discrete servono per levigare le maglie, per trovare le loro linee di curvatura e per calcolare superfici minime.

## Altri libri

[@docarmo2016, Sezione 3-3] definisce la curvatura gaussiana e la curvatura media come il determinante e meno la metà della traccia di $d\mathbf{N}$, e le calcola in coordinate locali. Dimostra il rapporto tra aree e la forma locale vicino ai punti ellittici e iperbolici. I suoi esercizi comprendono le superfici parallele. [@pressley2010, Capitolo 8] contiene la curvatura gaussiana e la curvatura media, le superfici a curvatura gaussiana costante, le superfici piatte e la superficie compatta con un punto di curvatura positiva. Mathlib contiene il determinante, la traccia e l'aggiunta di matrici quadrate come `Matrix.det`, `Matrix.trace` e `Matrix.adjugate` [@mathlib2026]. Non contiene la curvatura gaussiana né la curvatura media di una superficie in $\mathbb{R}^3$.
