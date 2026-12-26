---
title: Spazi metrici completi e teorema di Baire
source: content/G1-topology/11-complete-baire/index.md
source_hash: "afc0deef"
translator: agent
reviewed_by: ""
---

In N3 abbiamo dimostrato il teorema di Baire per gli spazi metrici completi. La completezza è una proprietà della metrica, e uno spazio topologico può avere molte metriche compatibili. In questo capitolo ci chiediamo quali spazi hanno una metrica compatibile completa e per quali spazi topologici vale la conclusione del teorema di Baire. Le risposte portano agli spazi polacchi, gli spazi della teoria descrittiva degli insiemi. Il loro modello è lo spazio di tutte le successioni di numeri naturali, un albero in cui ogni punto è un ramo infinito (@fig:cplt-opening).

::: figure fig:cplt-opening {fig=g1-cplt-opening width=0.9}
L'albero delle successioni finite di numeri naturali. Ogni nodo $s$ ha come figli $s0, s1, s2, \dots$, e la figura ne mostra solo alcuni. Un cammino infinito dalla radice, come il cammino in grassetto $1, 0, 2, \dots$, è un punto $x$ di $\mathbb{N}^{\mathbb{N}}$. I punti i cui cammini passano per il nodo $s = (1, 0)$ formano un insieme aperto $N_s$.
:::

La Sezione 1 mostra che la completezza non è una proprietà topologica e introduce gli spazi completamente metrizzabili. La Sezione 2 li riconosce tra i sottospazi di uno spazio completo: sono gli insiemi $G_\delta$. La Sezione 3 introduce gli spazi polacchi e mostra che ognuno è immagine continua di $\mathbb{N}^{\mathbb{N}}$. La Sezione 4 dimostra il teorema di Baire per gli spazi di Hausdorff localmente compatti, che possono non essere metrizzabili. La Sezione 5 presenta gli spazi uniformi, dove le successioni di Cauchy hanno senso anche senza una metrica.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che due spazi metrici omeomorfi possono differire per la completezza, e stabilire se uno spazio è completamente metrizzabile;
- dimostrare che i sottospazi completamente metrizzabili di uno spazio metrico completo sono i suoi insiemi $G_\delta$;
- lavorare con lo spazio $\mathbb{N}^{\mathbb{N}}$, i suoi cilindri e il suo albero, e mandarlo con un'applicazione continua su ogni spazio polacco;
- dimostrare il teorema di Baire per gli spazi di Hausdorff localmente compatti e usarlo fuori dagli spazi metrici;
- definire spazi uniformi, intorni uniformi e filtri di Cauchy, e trovare la struttura uniforme di uno spazio metrico e di un gruppo topologico.

## Prerequisiti

Da N3 ti servono gli spazi metrici completi, il teorema dell'intersezione di Cantor e il teorema di Baire (@def:cmpl-complete, @thm:cmpl-cantor-intersection, @thm:baire-category, @def:baire-space, @def:baire-g-delta, @prop:baire-rationals). Dai Capitoli 5, 6 e 10 ti servono la compattezza locale, la compattificazione a un punto, la regolarità e la metrizzabilità (@def:tcpt-locally-compact, @thm:tcpt-one-point, @thm:sax-compact-normal, @def:metz-metrizable, @thm:metz-countable-product). La Sezione 5 usa i filtri del Capitolo 8 e i gruppi topologici del Capitolo 3 (@def:fil-filter-limit, @def:spq-topological-group).
