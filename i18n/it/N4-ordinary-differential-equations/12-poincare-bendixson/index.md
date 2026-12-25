---
title: "Orbite periodiche e teorema di Poincaré-Bendixson"
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/index.md
source_hash: "d0aab266"
translator: agent
reviewed_by: ""
---

Nel 1926 l'ingegnere Balthasar van der Pol studiò un circuito elettrico con un triodo che mantiene da solo le oscillazioni. La sua corrente obbedisce a $x'' - \mu (1 - x^2) x' + x = 0$ con una costante $\mu > 0$. Il termine $-\mu (1 - x^2) x'$ è un attrito che spinge quando $|x| < 1$ e frena quando $|x| > 1$. La @fig:pbt-opening mostra ciò che segue: le oscillazioni piccole crescono, quelle grandi si riducono, e tutte convergono verso un'unica orbita chiusa, qualunque sia lo stato iniziale. Un'orbita chiusa isolata come questa è un ciclo limite. Per le soluzioni non c'è una formula: come possiamo dimostrare che l'orbita chiusa esiste?

::: figure fig:pbt-opening {fig=n4-pbt-opening width=0.75}
Orbite del sistema di van der Pol $x' = y$, $y' = -x + (1 - x^2) y$, nel caso $\mu = 1$. Un'orbita che parte vicino all'equilibrio instabile $(0, 0)$ va a spirale verso l'esterno, e un'orbita che parte da lontano va a spirale verso l'interno. Entrambe tendono al ciclo limite (in colore), che raggiunge $|x| = 2.009$ e ha periodo $6.663$.
:::

La risposta di questo capitolo è un teorema che vale solo nel piano. Una soluzione che resta in una regione limitata e non tende a equilibri deve tendere a un'orbita periodica. Questo è il teorema di Poincaré e Bendixson. La sua dimostrazione si fonda sul teorema di Jordan sulle curve: una curva chiusa divide il piano in due pezzi, e un'orbita che ha attraversato un segmento non può attraversarlo di nuovo. Per usare il teorema costruiamo una regione intrappolante, un insieme limitato in cui le orbite entrano e da cui non escono mai, e mostriamo che non contiene equilibri, oppure ne contiene solo uno repulsivo. La derivata dell'applicazione di ritorno a un segmento decide allora se l'orbita periodica attrae, e risulta essere l'esponenziale dell'integrale della divergenza su un periodo.

## Obiettivi

Dopo questo capitolo saprai:

- distinguere le orbite periodiche dai cicli limite e trovare i cicli limite di un sistema in forma polare;
- definire l'insieme $\omega$-limite di una soluzione e dimostrare che per una soluzione limitata è non vuoto, compatto, connesso e invariante;
- dimostrare che un'orbita incontra un segmento trasversale in una successione monotona, e che un insieme $\omega$-limite lo incontra al massimo una volta;
- enunciare e dimostrare il teorema di Poincaré-Bendixson e descrivere gli insiemi limite che contengono equilibri;
- costruire regioni intrappolanti e usarle per dimostrare che l'equazione di van der Pol e il modello di Sel'kov della glicolisi hanno orbite periodiche;
- calcolare l'applicazione di Poincaré di un'orbita periodica, mettere in relazione la sua derivata con i moltiplicatori di Floquet e con la divergenza, e decidere la stabilità di un ciclo limite;
- spiegare perché niente di simile al teorema vale in dimensione tre.

## Prerequisiti

Dal Capitolo 3 servono i flussi, le orbite e gli insiemi invarianti (@def:exu-flow, @def:exu-orbit, @def:exu-invariant), e dal Capitolo 4 la continuità e la differenziabilità del flusso (@prop:dep-flow-continuous, @thm:dep-differentiable) con la formula di Liouville (@thm:dep-liouville). Il Capitolo 5 fornisce i moltiplicatori di Floquet (@def:lvar-floquet-multiplier), il Capitolo 9 gli equilibri repulsivi (@prop:lzn-repelling) e il Capitolo 10 le prime proprietà dei punti limite (@lem:lyap-limit-set). Dal Capitolo 11 usiamo le orbite chiuse attorno agli equilibri (@thm:phpl-orbit-encloses) e il criterio di Dulac (@thm:phpl-dulac). Da N2 servono il teorema di Jordan sulle curve (@thm:jordan-curve) e il teorema delle funzioni implicite (@thm:implicit-function).
