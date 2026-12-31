---
title: "Il teorema di Gauss-Bonnet locale"
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/index.md
source_hash: "4e3c9410"
translator: agent
reviewed_by: ""
---

Un triangolo disegnato su una sfera con tre archi di circonferenza massima ha angoli con somma maggiore di $\pi$. Gauss trovò l'eccesso esatto: è l'integrale della curvatura gaussiana sul triangolo. Bonnet estese il risultato a regioni con per bordo curve qualsiasi, con la curvatura geodetica del bordo come terzo termine. La @fig:lgb-opening mostra un triangolo geodetico sulla sfera unitaria, con i suoi tre angoli.

::: figure fig:lgb-opening {fig=g3-lgb-opening width=0.6}
Un triangolo geodetico sulla sfera unitaria, formato da tre circonferenze massime. I suoi angoli in $A$, $B$ e $C$ sono circa $92^\circ$, $66^\circ$ e $72^\circ$. La loro somma supera $180^\circ$ di circa $50^\circ$, cioè $0.87$ radianti, e $0.87$ è l'area del triangolo ombreggiato.
:::

Questo capitolo dimostra il teorema di Gauss-Bonnet locale: per una regione semplice $R$ di una superficie, con per bordo una curva con punti angolosi,
$$ \oint \kappa_g\,ds + \iint_R K\,dA + \sum \theta_i = 2\pi , $$
dove i $\theta_i$ sono gli angoli esterni nei vertici. La dimostrazione prende un campo di riferimenti su una carta, misura la rotazione del bordo rispetto a questi riferimenti e usa il teorema di Green per trasformare la rotazione dei riferimenti nell'integrale di $K$. Poi il teorema dà la somma degli angoli dei triangoli geodetici, la formula di Girard per l'area di un triangolo sferico e la rotazione di un vettore trasportato lungo un laccio. Dà anche la lenta rotazione del pendolo di Foucault e i limiti alle geodetiche dove $K \le 0$.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il campo di riferimenti di una carta, le sue funzioni di connessione $a$ e $b$, e la curvatura geodetica di una curva dall'angolo tra la sua tangente e il riferimento;
- riconoscere regioni semplici e poligoni curvilinei, e trovare i loro angoli esterni;
- enunciare e dimostrare il teorema di Gauss-Bonnet locale, e verificarlo su calotte sferiche e dischi del piano;
- trovare la somma degli angoli di un poligono geodetico dalla curvatura al suo interno, e l'area di un triangolo sferico dai suoi angoli;
- calcolare l'angolo di olonomia di un laccio come curvatura totale al suo interno, e spiegare la velocità di rotazione del pendolo di Foucault;
- usare il teorema per escludere digoni geodetici e geodetiche chiuse che sono il bordo di una regione semplice dove $K \le 0$, e trovare $K$ in un punto dall'olonomia di lacci piccoli.

## Che cosa ti serve

Dal Capitolo 2 ti servono le funzioni angolo (@def:gpc-angle-function, @thm:gpc-lifting) e il teorema della rotazione delle tangenti con angoli (@thm:gpc-hopf-piecewise). Dai Capitoli da 3 a 6 ti servono le carte positive con la normale della carta (@eq:rsf-chart-normal), la carta stereografica (@prop:rsf-stereographic), la prima forma fondamentale con l'area di una regione (@def:ffm-area) e la curvatura gaussiana (@def:gcv-gauss-curvature). Dal Capitolo 8 ti servono la derivata covariante, i campi paralleli con il trasporto parallelo, la curvatura geodetica e le geodetiche (@def:geo-covariant-derivative, @def:geo-parallel-transport, @def:geo-geodesic-curvature, @def:geo-geodesic). Da N2 ti servono il teorema di Green (@thm:green-general) e il teorema della curva di Jordan (@thm:jordan-curve).
