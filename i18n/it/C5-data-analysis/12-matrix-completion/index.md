---
title: Completamento di matrici
source: content/C5-data-analysis/12-matrix-completion/index.md
source_hash: "895ea956"
translator: agent
reviewed_by: ""
---

Nascondi a caso metà dei pixel delle 1797 cifre del Capitolo 3. La @fig:mcp-opening mostra sei cifre prima e dopo, e le stesse sei cifre con i pixel nascosti riempiti da un metodo di questo capitolo. Il metodo non sa nulla delle cifre. Suppone soltanto che la matrice di tutte le immagini abbia, almeno in modo approssimato, rango basso.

::: figure fig:mcp-opening {fig=c5-mcp-opening width=1}
Le prime sei cifre (in alto), le stesse cifre con i pixel nascosti dalla maschera di seme 12 alla frazione $\frac12$ in colore (al centro), e le cifre completate con soft-impute (in basso). Su tutte le 1797 cifre il completamento ha errore relativo 0.406 sui pixel nascosti.
:::

Una matrice di rango $r$ ha molti meno numeri liberi dei suoi elementi, quindi una parte degli elementi può determinare i restanti. Il rango non è convesso, e cercare la matrice di rango minimo che sia coerente con i campioni è difficile. La norma nucleare, la somma dei valori singolari, ne prende il posto. Il suo operatore prossimale riduce i valori singolari, e un algoritmo che alterna questa riduzione al riempimento degli elementi nascosti completa le cifre. Una fattorizzazione $U V^{\mathsf T}$ con poche colonne dà un secondo metodo, i minimi quadrati alternati, che una formula variazionale della norma nucleare lega al primo.

I programmi sono in `examples/C5/complete/`.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la norma nucleare e il suo sottodifferenziale, e dimostrarne la forma variazionale;
- dimostrare che l'operatore prossimale della norma nucleare applica la soglia morbida ai valori singolari;
- spiegare con un esempio perché alcune matrici di rango basso non possono essere completate, ed enunciare il teorema di ricostruzione per matrici incoerenti;
- completare una matrice con soft-impute lungo un percorso di penalità, e dimostrare che ogni passo diminuisce la funzione obiettivo;
- completare una matrice con i minimi quadrati alternati, con una regressione ridge per ogni riga;
- enunciare la decomposizione di una matrice in una parte di rango basso e una parte sparsa.

## Prerequisiti

Da A1 ti servono i [[singular-value|valori singolari]] e la [[svd|SVD]] (@thm:svd) e il [[rank-of-matrix|rango]]. Da C3 ti servono le [[schatten-norm|norme di Schatten]] (@def:cond-schatten), la disuguaglianza sulla traccia di von Neumann (@eq:cond-trace-inequality), la [[dual-norm|norma duale]] (@def:cond-dual-norm) e la [[truncated-svd|SVD troncata]] (@prop:svdc-truncated-error). Da C4 ti servono il [[subdifferential|sottodifferenziale]] (@def:cvxf-subgradient, @prop:cvxf-optimality-subgradient), l'[[proximal-operator|operatore prossimale]] (@def:prox-operator, @prop:prox-characterization), la [[soft-thresholding|soglia morbida]] (@def:prox-soft-thresholding) e il [[admm|metodo delle direzioni alternate]] (@def:prox-admm). Da P2 ti serve la [[ridge-regression|regressione ridge]] (@prop:ols-ridge-svd). Da questo volume ti servono i dati mancanti del Capitolo 1 (@def:dmx-missing-mechanisms) e il teorema di Eckart-Young-Mirsky del Capitolo 3 (@thm:eym-mirsky-approximation).
