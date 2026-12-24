---
title: "Somme di quadrati e di cubi"
source: content/S20-sequences-and-series/09-squares-and-cubes/index.md
source_hash: "5ce72d48"
translator: agent
reviewed_by: ""
---

Al mercato Kenji vede una piramide di arance. Lo strato più alto ha un'arancia. Lo strato sotto è un quadrato di 2 per 2 arance, quello successivo un quadrato di 3 per 3, e lo strato più basso è un quadrato di 10 per 10. Quante arance ci sono nella piramide? Kenji può sommare $1 + 4 + 9 + \dots + 100$ strato per strato. Ma un venditore con una piramide di 30 strati vuole un metodo più rapido, e così anche noi.

::: figure fig:sqc-opening {fig=s20-sqc-opening width=0.7}
Una piramide di arance con 10 strati, vista di lato. Lo strato numero $k$ a partire dall'alto è un quadrato di $k$ per $k$ arance, quindi contiene $k^2$ arance. I numeri dei strati sono 1, 4, 9 e così via fino a 100.
:::

Nel Capitolo 3 abbiamo trovato la somma $1 + 2 + \dots + n$, e nel Capitolo 6 abbiamo scritto queste somme con il simbolo $\sum$. In questo capitolo troviamo la somma dei primi $n$ quadrati, $\sum_{k=1}^{n} k^2$, e la somma dei primi $n$ cubi, $\sum_{k=1}^{n} k^3$. Indoviniamo le formule da tabelle e figure, poi le dimostriamo in diversi modi: per induzione, con una somma telescopica e con figure che contano due volte la stessa cosa. Alla fine contiamo le palline di pile a base triangolare.

::: note {for=teachers}
La @sec:sqc-squares-guess trova la formula per $\sum k^2$ da una tabella di rapporti e dalla tabella delle differenze, e ricorda ancora una volta che una tabella non è una dimostrazione. La @sec:sqc-squares-proof definisce i numeri piramidali quadrati e dimostra la formula due volte, per induzione e con tre triangoli di numeri ruotati. La @sec:sqc-telescoping ricava la formula dalla somma telescopica di $(k + 1)^3 - k^3$, e confronta la somma con il volume di una piramide. La @sec:sqc-cubes dimostra che la somma dei primi $n$ cubi è il quadrato del numero triangolare $T_n$, con righe di numeri dispari, per induzione e con un quadrato tagliato in strisce a L. La @sec:sqc-mixed combina le formule con le regole del Capitolo 6 e conta i numeri tetraedrici. Gli errori tipici sono prendere poche righe di una tabella come dimostrazione e usare la regola dei cubi per altri numeri. Fai verificare agli studenti ogni formula per $n = 1, 2, 3$ prima di usarla.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare $\sum_{k=1}^{n} k^2$ e $\sum_{k=1}^{n} k^3$ con le rispettive formule, su un intervallo completo e su una parte di un intervallo;
2. dimostrare queste formule per induzione, con una somma telescopica e con figure;
3. combinarle con le regole per le somme per calcolare somme di termini di secondo e terzo grado;
4. contare le palline in pile a base quadrata e a base triangolare.

## Che cosa ti serve

Da S8 servono i [[square-number|numeri quadrati]] e i [[triangle-number|numeri triangolari]]. Da S15 serve il [[square-of-sum|quadrato di un binomio]] e il [[cube-of-sum|cubo di un binomio]], $(k + 1)^3 = k^3 + 3k^2 + 3k + 1$. Dal Capitolo 1 servono la [[difference-sequence|successione delle differenze]] e le [[second-differences|seconde differenze]]. Dal Capitolo 3 servono $T_n = \frac{n(n + 1)}{2}$ dalla @prop:gau-first-n e la somma dei numeri dispari dalla @prop:gau-odd. Dal Capitolo 6 servono la [[sigma-notation|notazione di sommatoria]], le regole di somma della @sec:sig-rules e le [[telescoping-sum|somme telescopiche]] del @thm:sig-telescope. Dal Capitolo 8 serve la [[mathematical-induction|dimostrazione per induzione]].
