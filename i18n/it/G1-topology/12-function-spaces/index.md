---
title: Spazi di funzioni e la topologia della convergenza compatta
source: content/G1-topology/12-function-spaces/index.md
source_hash: "69ec9c07"
translator: agent
reviewed_by: ""
---

Le applicazioni continue da uno spazio a un altro formano un insieme, e questo capitolo ne fa uno spazio topologico. Ci sono molti modi per dire che due applicazioni sono vicine: in un numero finito di punti, dappertutto nello stesso momento, oppure su ogni insieme compatto. L'ultimo modo dà la topologia compatto-aperta, i cui insiemi della base chiedono al grafico di un'applicazione di passare per certe finestre sopra insiemi compatti (@fig:fsp-opening). Con questa topologia un'omotopia tra due applicazioni diventa un cammino in uno spazio di applicazioni.

::: figure fig:fsp-opening {fig=g1-fsp-opening width=0.8}
Un aperto della sottobase, $V(K, U)$, della topologia compatto-aperta su $C(\mathbb{R}, \mathbb{R})$. La finestra è il rettangolo $K \times U$ con $K = [a, b]$ compatto e $U$ un intervallo aperto. L'applicazione $f$ appartiene a $V(K, U)$, poiché il suo grafico sopra $K$ resta nella finestra. L'applicazione $g$ esce dalla finestra, quindi non appartiene a $V(K, U)$.
:::

La Sezione 1 dà all'insieme di tutte le applicazioni la topologia prodotto, cioè la topologia della convergenza puntuale. La Sezione 2 la confronta con la convergenza uniforme e con la convergenza compatta. La Sezione 3 definisce la topologia compatto-aperta, che non richiede una metrica. La Sezione 4 dimostra che la valutazione è continua e che le applicazioni a due variabili sono applicazioni in uno spazio di applicazioni; un'omotopia è allora un cammino. La Sezione 5 dimostra il teorema di Ascoli, che trova gli insiemi compatti di applicazioni. La Sezione 6 ripercorre tutto il volume.

## Obiettivi

Dopo questo capitolo saprai:

- descrivere gli intorni di un'applicazione nelle topologie della convergenza puntuale, della convergenza uniforme e della convergenza compatta, e confrontare queste topologie;
- definire la topologia compatto-aperta e dimostrare che coincide con la topologia della convergenza compatta quando il codominio è uno spazio metrico;
- dimostrare che la valutazione è continua su $C(X, Y) \times X$ per uno spazio di Hausdorff localmente compatto $X$, e usare la legge esponenziale;
- leggere un'omotopia come un cammino in uno spazio di applicazioni;
- dimostrare il teorema di Ascoli e trovare gli insiemi compatti di $C(X, \mathbb{R}^n)$.

## Prerequisiti

Da N3 servono la convergenza uniforme, l'equicontinuità e il teorema di Arzelà-Ascoli (@def:nsp-uniform-convergence, @thm:nsp-uniform-limit, @def:asc-equicontinuous-at, @def:asc-pointwise-bounded, @thm:asc-arzela-ascoli). Da questo volume servono la topologia prodotto, i cammini, la compattezza, la compattezza locale, le reti e il teorema di Tychonoff (@def:spq-product, @def:tcon-path-component, @thm:tcpt-tube, @def:tcpt-locally-compact, @lem:cplt-lch-closures, @def:fil-net-limit, @thm:tych-tychonoff).
