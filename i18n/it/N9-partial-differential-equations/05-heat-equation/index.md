---
title: "L'equazione del calore e il nucleo del calore"
source: content/N9-partial-differential-equations/05-heat-equation/index.md
source_hash: "6a20ae2f"
translator: agent
reviewed_by: ""
---

Una piccola goccia d'inchiostro cade in un tubo lungo e sottile d'acqua ferma, e l'inchiostro si diffonde da entrambe le parti. A che distanza si trova dopo un tempo $t$? Se per il primo centimetro serve un'ora, quanto tempo serve per il secondo? La @fig:pht-opening mostra la risposta di questo capitolo: la larghezza della nube cresce come $\sqrt t$. Quindi il doppio della distanza richiede quattro volte il tempo.

::: figure fig:pht-opening {fig=n9-pht-opening width=0.8}
Il nucleo del calore $K_t(x) = (4\pi t)^{-1/2} e^{-x^2/(4t)}$ in dimensione $1$ agli istanti $t = \frac{1}{16}, \frac14, 1, 4$. L'area sotto ogni curva è $1$. Da una curva alla successiva il tempo cresce del fattore $4$, la larghezza raddoppia e l'altezza si dimezza.
:::

La densità dell'inchiostro e la temperatura di un corpo obbediscono alla stessa equazione, l'equazione del calore. Una sua soluzione, il nucleo del calore, descrive la goccia, e somme di gocce descrivono qualsiasi altro dato iniziale. Ci sono altre soluzioni? Un principio del massimo dice che su un insieme limitato non ce ne sono. Su tutto lo spazio la risposta dipende da quanto rapidamente la soluzione può crescere. In un esempio di Tychonoff una barra si scalda senza alcuna causa.

## Obiettivi

Dopo questo capitolo potrai:

- trovare il nucleo del calore dalla proprietà di scala dell'equazione;
- risolvere l'equazione del calore su $\mathbb{R}^n$ con dati limitati e con dati che crescono come $e^{a|x|^2}$;
- risolverla con una sorgente, e su una semiretta per riflessione;
- dimostrare il principio del massimo su un insieme limitato e usarlo per confrontare soluzioni;
- dire in quale classe la soluzione su $\mathbb{R}^n$ è unica, e dare un esempio fuori da questa classe;
- dimostrare che le soluzioni sono regolari, e spiegare perché il tempo non può scorrere all'indietro;
- calcolare soluzioni con uno schema esplicito e uno implicito, e stimarne gli errori.

## Prerequisiti

Dal Capitolo 1 ti servono l'equazione del calore come legge di bilancio e il significato di un problema ben posto (@eq:pcl-heat, @def:pcl-well-posed), e dal Capitolo 3 il laplaciano di una funzione radiale (@eq:plp-radial-laplacian). Da N6 servono la convergenza dominata, gli integrali con un parametro, il teorema di Fubini e l'integrale gaussiano (@thm:mct-dominated, @thm:mct-parameter-derivative, @thm:fub-fubini, @prop:cvar-gaussian). Da N5 servono le stime di Cauchy (@thm:cif-estimates), e da N8 la trasformata di Fourier di una gaussiana (@thm:ftr-gaussian).

$x$ è un punto di $\mathbb{R}^n$ con $n \ge 1$, $t$ è il tempo e $\Delta$ è il laplaciano solo in $x$. Scegliamo le unità in modo che il coefficiente di diffusione sia $1$. Con un coefficiente di diffusione $k > 0$, sostituisci $t$ con $kt$ in ogni formula: se $u(x, t)$ risolve $u_t = \Delta u$, allora $v(x, t) = u(x, kt)$ risolve $v_t = k \Delta v$. Le funzioni sono reali salvo diversa indicazione nel testo.
