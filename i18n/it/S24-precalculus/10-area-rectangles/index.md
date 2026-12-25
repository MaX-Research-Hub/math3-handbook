---
title: "Quanta area c'è sotto una curva? Sommando rettangoli"
source: content/S24-precalculus/10-area-rectangles/index.md
source_hash: "8a797aab"
translator: agent
reviewed_by: ""
---

Disegna il quadrato unitario, con vertici $(0, 0)$ e $(1, 1)$, e la parabola $y = x^2$ al suo interno. La parabola divide il quadrato in due parti. Quanta parte del quadrato sta sotto la parabola? La diagonale $y = x$ sta sopra la parabola, quindi la regione sotto la parabola è più piccola del triangolo sotto la diagonale, la cui area è $\frac12$. Ma di quanto è più piccola? Nessuna formula scolastica dà l'area di una regione con un lato curvo, a parte quella del cerchio, e anche lì serviva un limite. Archimede rispose a questa domanda più di duemila anni fa. La risposta è esattamente $\frac13$, e questo capitolo mostra perché.

::: figure fig:are-opening {fig=s24-are-opening width=0.42}
La parabola $y = x^2$ nel quadrato unitario. La regione sotto la parabola è colorata, e la diagonale tratteggiata divide il quadrato a metà. Quanto misura l'area colorata?
:::

La @fig:are-opening mostra la domanda. L'idea della risposta è antica e semplice: tagliare la regione in strisce sottili, sostituire ogni striscia con un rettangolo e sommare le aree dei rettangoli. La somma non è l'area, ma ci si avvicina, e più le strisce sono sottili più ci si avvicina. Con le formule per le somme di quadrati e di cubi di S20 e i limiti del Capitolo 8, trasformiamo «ci si avvicina» in un valore esatto. Le stesse somme calcolano una distanza da un tachimetro e il numero $\ln 2$.

::: note {for=teachers}
La @sec:are-rectangles definisce le somme sinistra e destra, mostra che racchiudono l'area di una funzione crescente e dimostra che il loro scarto è $\frac{(f(b) - f(a))(b - a)}{n}$. La @sec:are-sums usa le somme di quadrati e di cubi di S20 e il teorema del confronto del Capitolo 8 per trovare esattamente le aree sotto $x^2$ e $x^3$. Dimostra il teorema di Archimede sul segmento parabolico e trova l'area sotto $\frac1x$ da 1 a 2 come $\ln 2$. La @sec:are-midpoint-trapezoid confronta le somme dei punti medi e dei trapezi, i cui errori diminuiscono come $\frac{1}{n^2}$. La @sec:are-distance legge l'area sotto un grafico della velocità come una distanza e introduce l'area con segno. La @sec:are-area-function fa muovere l'estremo destro e mostra che la pendenza della funzione area è l'altezza della curva. Il capitolo non usa mai le parole «integrale» o «primitiva»: sono il compito di N1. Diamo per scontato che una regione limitata da una curva abbia un'area, con le due proprietà di S3. Gli errori tipici sono credere che la somma sinistra sia minore dell'area per ogni funzione e contare per intero gli estremi nella somma dei trapezi. Gli studenti confondono anche l'area con segno con la distanza totale.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare le somme sinistra e destra di una funzione su un intervallo con $n$ strisce, e stimare l'errore di ciascuna per una funzione crescente o decrescente;
2. trovare le aree esatte sotto $x$, $x^2$ e $x^3$ come limiti di somme, e dimostrare il teorema di Archimede sull'area di un segmento parabolico;
3. calcolare le somme dei punti medi e dei trapezi, e spiegare perché i loro errori diminuiscono molto più rapidamente di quelli delle somme sinistra e destra;
4. trovare una distanza da un grafico della velocità o da una tabella, e distinguere l'area con segno dall'area totale;
5. descrivere la funzione area di una curva, e spiegare perché la sua pendenza in $x$ è l'altezza della curva in $x$.

## Che cosa ti serve

Da S3 serve l'[[area|area]], con la regola che una regione contenuta in un'altra ha area non maggiore e che le aree delle parti si sommano. Da S9 servono la [[speed|velocità]] e i [[distance-time-graph|grafici spazio-tempo]]. Da S7 serve il [[trapezoid|trapezio]] e la sua area, la media dei due lati paralleli per l'altezza. Da S18 serve il [[natural-log|logaritmo naturale]] e la proprietà del prodotto (@thm:logl-product). Da S20 serve la [[sigma-notation|notazione sigma]] (@def:sig-sigma), la [[telescoping-sum|somma telescopica]] (@thm:sig-telescope), la somma $1 + 2 + \dots + n$ nella @prop:gau-first-n, la [[square-pyramidal-number|somma dei quadrati]] (@thm:sqc-squares) e la somma dei cubi (@thm:sqc-cubes). Dal Capitolo 8 servono il [[limit-of-sequence-school|limite di una successione]] (@def:sql-limit), le regole (@thm:sql-rules) e il teorema del confronto (@thm:sql-squeeze).
