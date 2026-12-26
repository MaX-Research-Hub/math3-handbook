---
title: Numeri complessi e funzioni olomorfe
source: content/N5-complex-analysis/01-holomorphic/index.md
source_hash: "526d694a"
translator: agent
reviewed_by: ""
---

La funzione $f(z) = z^2$ di variabile complessa $z = x + iy$ è l'applicazione $(x, y) \mapsto (x^2 - y^2, 2xy)$ del piano. La @fig:hol-opening mostra che cosa fa a una griglia quadrata. Le rette della griglia diventano parabole, e le parabole continuano a incontrarsi ad angolo retto. Ogni quadratino della griglia viene trasformato in un quadrato curvo, vicino a un quadrato ruotato e dilatato. Questo è il segno caratteristico di una funzione con derivata complessa, e tutto il libro studia tali funzioni.

::: figure fig:hol-opening {fig=n5-hol-opening width=1}
(a) La griglia di rette $x = k/4$ e $y = k/4$, $k = 0, \dots, 6$, nel piano $z$. (b) La sua immagine tramite $z \mapsto z^2$. La retta $x = a$ va nella parabola $u = a^2 - v^2/4a^2$, e la retta $y = b$ nella parabola $u = v^2/4b^2 - b^2$. Il punto $1 + i$ va in $2i$, dove le immagini di $x = 1$ e $y = 1$ si incontrano ad angolo retto.
:::

Il capitolo costruisce i numeri complessi come coppie di numeri reali, con un prodotto che ruota e dilata, e aggiunge un punto all'infinito per rendere il piano una sfera compatta. Poi definisce la derivata complessa tramite il rapporto incrementale di N1 con un incremento complesso. La sua esistenza è equivalente alle equazioni di Cauchy-Riemann, che dicono che la derivata reale è una rotazione e una dilatazione.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare con numeri complessi in forma cartesiana e polare, trovare le radici $n$-esime di un numero e usare le regole del modulo e del coniugato;
- spiegare perché $\mathbb{C}$ non è ordinato e perché l'argomento principale non può essere continuo su $\mathbb{C} \setminus \{0\}$;
- usare il piano come spazio metrico, riconoscere regioni e collegare punti di una regione con poligonali;
- calcolare la proiezione stereografica e la distanza cordale, e dimostrare che la proiezione manda circonferenze e rette in circonferenze sulla sfera;
- stabilire dove una funzione è derivabile in senso complesso con le equazioni di Cauchy-Riemann o con la derivata di Wirtinger $\partial / \partial \bar z$;
- dimostrare che una funzione olomorfa su una regione con derivata nulla, modulo costante o parte reale costante è costante;
- tracciare con un programma le immagini di griglie e le curve di livello di una funzione olomorfa, e spiegare perché le curve si incontrano ad angolo retto.

## Prerequisiti

Da N3 servono gli spazi metrici, gli insiemi aperti, la completezza, la compattezza e la connessione in $\mathbb{R}^2$ (@def:ms-ball, @def:mtop-open-set, @prop:cmpl-rm-complete, @thm:cpt-heine-borel, @thm:mcon-open-path-connected). Da N2 servono la derivata totale e la matrice jacobiana, le derivate parziali continue, il teorema di Schwarz e le funzioni armoniche (@def:total-derivative, @thm:jacobian-represents-derivative, @thm:c1-implies-differentiable, @thm:schwarz, @def:harmonic). Da N1 servono la derivata e le sue regole, il seno e il coseno con le loro formule di addizione (@def:derivative, @thm:derivative-rules, @thm:chain-rule, @prop:elem-addition, @prop:elem-circle).
