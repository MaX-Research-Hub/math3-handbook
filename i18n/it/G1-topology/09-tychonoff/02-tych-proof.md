---
title: Una dimostrazione con gli ultrafiltri
source: content/G1-topology/09-tychonoff/02-tych-proof.md
source_hash: "3b74cb97"
translator: agent
reviewed_by: ""
---

La dimostrazione controlla la compattezza con gli ultrafiltri (@thm:fil-compact-ultrafilters): uno spazio è compatto se e solo se ogni suo ultrafiltro converge. Per un prodotto serve un fatto in più, cioè che la convergenza in un prodotto è la convergenza in ogni coordinata. Scrivi $p_i \colon \prod_j X_j \to X_i$ per le proiezioni, e $p_i(\mathcal{F})$ per il filtro immagine dell'@eq:fil-image-filter.

::: lemma lem:tych-projection (Convergenza in un prodotto)
Un filtro $\mathcal{F}$ su $\prod_i X_i$ converge a $x$ se e solo se $p_i(\mathcal{F}) \to x_i$ per ogni $i$.
:::

::: proof
Ogni $p_i$ è continua, quindi $\mathcal{F} \to x$ dà $p_i(\mathcal{F}) \to x_i$ per la parte 2 del @thm:fil-closure-filters. Per il viceversa, sia $N$ un intorno di $x$. Contiene un aperto della base $B = \prod_i U_i$ con $x \in B$, dove $U_i = X_i$ per $i$ fuori da un insieme finito $\{ i_1, \dots, i_n \}$. Ogni $U_{i_k}$ è un intorno di $x_{i_k}$, quindi appartiene a $p_{i_k}(\mathcal{F})$, e $p_{i_k}^{-1}(U_{i_k}) \in \mathcal{F}$. L'intersezione di questi $n$ insiemi è $B$, quindi $B \in \mathcal{F}$, e allora $N \in \mathcal{F}$. Quindi $\mathcal{F} \to x$.
:::

::: lean lem:tych-projection
:::

La finitezza degli aperti della base è il punto della dimostrazione: un filtro è chiuso per intersezioni finite, non per intersezioni infinite. Con la topologia box il lemma non vale, e nemmeno il teorema (@prop:tych-box).

## La dimostrazione

::: proof (Dimostrazione del @thm:tych-tychonoff)
Sia $X = \prod_i X_i$ con ogni $X_i$ compatto, e sia $\mathcal{U}$ un ultrafiltro su $X$. Per ogni $i$ l'immagine $p_i(\mathcal{U})$ è un ultrafiltro su $X_i$ per la @prop:fil-image-ultrafilter. Lo spazio $X_i$ è compatto, quindi $p_i(\mathcal{U})$ converge per il @thm:fil-compact-ultrafilters. Scegli un limite $x_i$ di $p_i(\mathcal{U})$ per ogni $i$, e poni $x = (x_i)_{i \in I}$. Allora $p_i(\mathcal{U}) \to x_i$ per ogni $i$, quindi $\mathcal{U} \to x$ per il @lem:tych-projection. ogni ultrafiltro su $X$ converge, quindi $X$ è compatto per il @thm:fil-compact-ultrafilters.
:::

La @fig:tych-projections mostra la dimostrazione per tre fattori. L'ultrafiltro sul prodotto è rappresentato da alcuni dei suoi insiemi, che si restringono verso il punto $x$. Ogni proiezione manda questi insiemi in insiemi dell'ultrafiltro immagine, che si restringono verso $x_i$.

::: figure fig:tych-projections {fig=g1-tych-projections width=0.9}
Un ultrafiltro $\mathcal{U}$ su un prodotto di tre intervalli, disegnato con alcuni suoi parallelepipedi uno dentro l'altro. Le proiezioni li mandano in intervalli uno dentro l'altro sui fattori, che si stringono sui limiti $x_1$, $x_2$ e $x_3$. Il punto $x = (x_1, x_2, x_3)$ è il limite di $\mathcal{U}$.
:::

## Dove entra la scelta

La dimostrazione usa l'assioma di scelta in due punti, come indica la @fig:tych-proof-map.

1. Il criterio del @thm:fil-compact-ultrafilters: uno spazio in cui ogni ultrafiltro converge è compatto. La sua dimostrazione estende un filtro a un ultrafiltro con il lemma sugli ultrafiltri (@thm:club-ultrafilter-exists), che F3 dimostra con il lemma di Zorn.
2. La scelta dei limiti $x_i$. Uno spazio compatto può non essere di Hausdorff, quindi $p_i(\mathcal{U})$ può avere molti limiti, e la dimostrazione ne sceglie uno in tutti i fattori insieme. Questa è una funzione di scelta per una famiglia di insiemi non vuoti.

::: figure fig:tych-proof-map {fig=g1-tych-proof-map width=0.95}
I passi della dimostrazione del teorema di Tychonoff. I due passi in colore usano l'assioma di scelta: il lemma sugli ultrafiltri nel criterio di compattezza, e la scelta di un limite in ogni fattore. Quando i fattori sono di Hausdorff, i limiti sono unici, e il secondo passo non richiede scelte.
:::

Quando ogni $X_i$ è uno spazio di Hausdorff, ogni $p_i(\mathcal{U})$ ha esattamente un limite per la parte 3 del @thm:fil-closure-filters, quindi il punto $x$ è definito senza scelte. In questo caso anche il prodotto è uno spazio di Hausdorff.

::: proposition prop:tych-hausdorff-product (Prodotti di spazi di Hausdorff)
Un prodotto di spazi di Hausdorff è uno spazio di Hausdorff.
:::

::: proof
Sia $x \ne y$ in $\prod_i X_i$. Allora $x_i \ne y_i$ per qualche $i$. Prendi gli aperti disgiunti $U \ni x_i$ e $V \ni y_i$ in $X_i$. Gli insiemi $p_i^{-1}(U)$ e $p_i^{-1}(V)$ sono aperti, disgiunti, e contengono $x$ e $y$.
:::

::: lean prop:tych-hausdorff-product
:::

Quindi per gli spazi compatti di Hausdorff la dimostrazione usa solo il lemma sugli ultrafiltri. Questo è un principio più debole dell'assioma di scelta, e come vedrai nella Sezione 3 questo caso del teorema gli è equivalente.

::: check chk:tych-proof
1. Dove la dimostrazione del @lem:tych-projection usa che un aperto della base vincola solo un numero finito di coordinate?
2. Supponi che ogni $X_i$ abbia la topologia indiscreta. Quali sono i limiti di $p_i(\mathcal{U})$, e quanti punti $x$ la dimostrazione può scegliere?
3. Perché il punto limite $x$ della dimostrazione è unico quando ogni $X_i$ è uno spazio di Hausdorff?
:::
