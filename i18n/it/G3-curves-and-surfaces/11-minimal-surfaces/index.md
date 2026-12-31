---
title: "Le superfici minime"
source: content/G3-curves-and-surfaces/11-minimal-surfaces/index.md
source_hash: "d36fa4fc"
translator: agent
reviewed_by: ""
---

Immergi un telaio di filo nell'acqua saponata e tiralo fuori. La lamina che resta sul telaio si contrae finché nessuna piccola variazione può ridurne l'area. Questo capitolo studia le superfici che sono critiche per l'area in questo senso, le superfici minime. La prima sezione mostra che sono esattamente le superfici con curvatura media $H = 0$. Una lamina su un telaio non piano è nella @fig:msf-opening, accanto alle sezioni della stessa superficie calcolate da un programma.

::: figure fig:msf-opening {fig=g3-msf-opening width=1.0}
A sinistra: un telaio di filo sul bordo di un quadrato, con le altezze $x^2 - y^2$, e la superficie minima che forma una lamina di sapone. A destra: a colori, le sezioni della stessa superficie sulle rette $y = 0$ e $x = 0$, calcolate per rilassamento su una griglia di $32 \times 32$ quadrati. In nero, le sezioni $z = x^2$ e $z = -y^2$ della sella $z = x^2 - y^2$. La lamina è più piatta della sella: sta sotto la sella su $y = 0$ e sopra su $x = 0$.
:::

I primi esempi sono classici. Il catenoide è l'unica superficie minima di rotazione, l'elicoide è l'unica rigata oltre al piano, e Scherk ed Enneper ne trovarono altre due nell'Ottocento. In coordinate isoterme una superficie è minima esattamente quando le sue funzioni coordinate sono armoniche. Così lo studio delle superfici minime diventa analisi complessa. Le formule di Weierstrass-Enneper costruiscono una superficie minima a partire da due funzioni $f$ e $g$, e noi le usiamo con i polinomi. Mostrano che il catenoide si piega nell'elicoide passando per una famiglia di superfici minime con la stessa metrica, e che l'applicazione di Gauss di una superficie minima è conforme. L'ultima sezione enuncia i teoremi di Douglas e Radó e di Bernstein, e calcola grafici minimi per rilassamento.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la prima variazione dell'area, e dimostrare che una superficie è critica per l'area esattamente quando $H = 0$;
- ricavare l'equazione delle superfici minime per i grafici, e verificare che il catenoide, l'elicoide, la superficie di Scherk e la superficie di Enneper sono minime;
- dimostrare che il catenoide è l'unica superficie minima di rotazione, e trovare i catenoidi che passano per due anelli;
- dimostrare che una superficie in coordinate isoterme è minima esattamente quando le sue funzioni coordinate sono armoniche, che le superfici minime hanno coordinate isoterme, e che non esiste una superficie minima compatta;
- costruire superfici minime dai dati di Weierstrass con le formule di Weierstrass-Enneper, e calcolare la loro metrica, normale e curvatura;
- dimostrare che $K \le 0$ su una superficie minima e che la sua applicazione di Gauss è conforme dove $K \ne 0$, e calcolare le curvature totali;
- risolvere l'equazione delle superfici minime su una griglia per rilassamento, e stimare l'errore del metodo.

## Che cosa ti serve

Ti servono le superfici regolari e i grafici locali (@def:rsf-regular-surface, @prop:rsf-local-graph), la proiezione stereografica (@eq:rsf-stereo) e la superficie di Enneper come carta (@eq:rsf-enneper). Dal Capitolo 4 ti servono la prima forma fondamentale e l'area (@def:ffm-area), le coordinate isoterme (@def:ffm-isothermal, @thm:ffm-isothermal-existence) e le isometrie locali (@thm:ffm-isometry-criterion). Dal Capitolo 5 ti servono l'applicazione di Gauss, la seconda forma fondamentale (@lem:gmap-second-form-coefficients) e la curvatura media, e dal Capitolo 6 le formule per $H$ e $K$ in una carta (@thm:gcv-formulas). Da N2 ti servono le [[harmonic-function|funzioni armoniche]] e il loro principio del massimo (@prop:hder-no-interior-max), il [[laplacian|laplaciano]], il lemma di Poincaré (@thm:poincare-lemma) e i moltiplicatori di Lagrange. I numeri complessi e i polinomi a coefficienti complessi bastano per la @sec:msf-weierstrass. Le funzioni olomorfe compaiono solo nelle osservazioni.
