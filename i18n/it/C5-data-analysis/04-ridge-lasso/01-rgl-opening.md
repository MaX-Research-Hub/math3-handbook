---
title: Undici misure di un vino
source: content/C5-data-analysis/04-ridge-lasso/01-rgl-opening.md
source_hash: "40ca2bcc"
translator: agent
reviewed_by: ""
---

I vini rossi del 1599 del Capitolo 1 hanno undici misure chimiche e un punteggio di qualità, il valore mediano dei voti di almeno tre assaggiatori [@cortez2009]. I punteggi nel file vanno da 3 a 8. Le misure riescono a prevedere il punteggio?

## Un insieme di prova

Teniamo da parte 400 vini come insieme di prova e stimiamo sugli altri 1199. Il generatore SplitMix64 di `examples/C5/cluster` con il seme 4 estrae un numero uniforme per ogni vino, nell'ordine del file. I 400 vini con i numeri più piccoli formano l'insieme di prova. Contando i vini a partire da 1, i primi vini di prova sono le righe 9, 18, 20, 22 e 24 del file.

Sia $n = 1199$ e $p = 11$. Da ogni colonna di addestramento sottraiamo la sua media e dividiamo per la sua scala $s_j$, la radice quadrata della media delle deviazioni al quadrato. Il divisore è $n$, non $n - 1$ come nella @def:dmx-standardized. Quindi ogni colonna $x_j$ della matrice di addestramento $X$ ha media 0 e $\lVert x_j \rVert^2 = n$, e $X^{\mathsf T} X / n$ è la matrice di correlazione. La risposta $y_i$ è la qualità meno la sua media di addestramento $\bar y = 5.641$.

I vini di prova vengono standardizzati con le medie e le scale di addestramento. Un vettore $b$ di coefficienti prevede $\bar y + z^{\mathsf T} b$ per un vino con le misure standardizzate $z$. Sia $T$ l'insieme di prova e $q_i$ la qualità del vino $i$. L'errore di prova di $b$ è
$$ \frac{1}{400} \sum_{i \in T} \big( q_i - \bar y - z_i^{\mathsf T} b \big)^2 . $$ {#eq:rgl-test-error}
Ogni affermazione sulla previsione in questo capitolo è un errore di prova, e nessuna stima vede i vini di prova.

## Minimi quadrati

La @fig:rgl-opening mostra i coefficienti dei minimi quadrati $\hat\beta$ dei vini di addestramento, con due errori standard per parte. Gli errori standard usano $\hat\sigma = 0.645$, con il divisore $n - 12$ per le undici misure e l'intercetta $\bar y$.

L'alcol ha il coefficiente più grande, 0.317: un vino con un'unità di scala in più di alcol ottiene 0.317 punti in più, quando le altre misure restano fisse. Seguono i solfati con 0.167, e l'acidità volatile ha $-0.196$. Cinque barre attraversano lo zero: acidità fissa, acido citrico, zucchero residuo, anidride solforosa libera e densità.

Le barre più larghe sono quelle dell'acidità fissa, con errore standard 0.052, e della densità, con 0.047. Queste due colonne hanno i fattori di inflazione della varianza più grandi, 7.78 e 6.24 (@prop:ols-vif). L'acidità fissa ha correlazione 0.663 con la densità e 0.675 con l'acido citrico. Questa è una [[multicollinearity|multicollinearità]] lieve: il numero di condizionamento di $X$ è 7.18, e nessun fattore è vicino a 10.

Sui vini di prova, i minimi quadrati hanno errore 0.436. La previsione $\bar y$, con $b = 0$, ha errore 0.635. Quindi le misure aiutano, ma alcuni degli undici coefficienti potrebbero solo aggiungere varianza. Questo capitolo prova due rimedi: ridurre tutti i coefficienti verso 0 (@sec:rgl-ridge), oppure porne alcuni esattamente a 0 (@sec:rgl-lasso). Ciascuno ha un peso $\lambda$, e la @sec:rgl-choose lo sceglie.

::: check chk:rgl-opening
1. Perché l'intercetta non compare in $b$ dopo la centratura?
2. Una misura è espressa in grammi per litro. Il suo coefficiente standardizzato cambia se lo esprimiamo in milligrammi per litro?
3. Perché i vini di prova devono usare le medie e le scale di addestramento, e non le loro?
:::
