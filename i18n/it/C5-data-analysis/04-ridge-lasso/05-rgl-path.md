---
title: Il percorso del lasso
source: content/C5-data-analysis/04-ridge-lasso/05-rgl-path.md
source_hash: "5f0c5928"
translator: agent
reviewed_by: ""
---

Quando $\lambda$ scende da un valore grande a 0, il lasso passa da $b = 0$ ai minimi quadrati. Questa sezione dimostra che il passaggio avviene lungo tratti rettilinei e calcola esattamente questi tratti.

::: definition def:rgl-path (Percorso di regolarizzazione)
Supponi che l'@eq:rgl-lasso abbia un punto di minimo unico $\hat\beta_\lambda$ per ogni $\lambda > 0$. Il **percorso di regolarizzazione** del lasso, o percorso del lasso, è l'applicazione $\lambda \mapsto \hat\beta_\lambda$ su $(0, \infty)$.
:::

::: lean def:rgl-path
:::

## Il punto di partenza e l'adattamento

::: proposition prop:rgl-lambda-max (Il peso massimo utile)
Il vettore $0$ minimizza @eq:rgl-lasso se e solo se
$$ \lambda \ge \lambda_{\max} = \frac{1}{n} \lVert X^{\mathsf T} y \rVert_\infty . $$ {#eq:rgl-lambda-max}
:::

::: proof
In $\hat b = 0$ il residuo è $y$ e ogni coefficiente è 0. Quindi l'@eq:rgl-kkt richiede $\lvert x_j^{\mathsf T} y \rvert / n \le \lambda$ per ogni $j$, cioè l'@eq:rgl-lambda-max. Questo è @prop:prox-lasso-zero dopo il ridimensionamento dell'@eq:rgl-lasso.
:::

::: lean prop:rgl-lambda-max
:::

Per colonne standardizzate, $x_j^{\mathsf T} y / n$ è la covarianza della misura $j$ con la qualità. Sui vini $\lambda_{\max} = 0.394$, la covarianza dell'alcol. Segue l'acidità volatile con $-0.318$.

Quando $X$ ha più colonne che righe, il lasso può avere molti punti di minimo. I loro adattamenti coincidono.

::: proposition prop:rgl-fit-unique (L'adattamento è unico)
Sia $\lambda > 0$. Tutti i punti di minimo dell'@eq:rgl-lasso hanno gli stessi valori adattati $X \hat b$ e la stessa norma 1. Quindi il vettore $X^{\mathsf T} (y - X\hat b)/n$ e l'insieme $E = \{ j : \lvert x_j^{\mathsf T} (y - X\hat b) \rvert / n = \lambda \}$ sono gli stessi per tutti loro.
:::

::: proof
Siano $\hat b$ e $\tilde b$ punti di minimo con valore minimo $m$, e supponi che $X\hat b \ne X\tilde b$. La funzione $u \mapsto \lVert y - u \rVert^2$ è strettamente convessa e $\lVert \cdot \rVert_1$ è convessa. Quindi nel punto medio $c = (\hat b + \tilde b)/2$,
$$ F(c) < \frac12 F(\hat b) + \frac12 F(\tilde b) = m , $$
il che è impossibile. Quindi $X\hat b = X\tilde b$, le due parti quadratiche sono uguali, e l'uguaglianza $F(\hat b) = F(\tilde b)$ dà $\lVert \hat b \rVert_1 = \lVert \tilde b \rVert_1$. Il residuo è lo stesso, e lo sono anche le covarianze e $E$.
:::

::: lean prop:rgl-fit-unique
:::

Per l'@eq:rgl-kkt, ogni coefficiente non nullo di ogni punto di minimo ha il proprio indice in $E$. I coefficienti stessi possono differire: con due colonne uguali, qualsiasi ripartizione di un coefficiente tra loro con gli stessi segni dà lo stesso $F$. R. J. Tibshirani ha dimostrato che il punto di minimo è unico quando le colonne sono in posizione generale, il che vale con probabilità 1 quando gli elementi di $X$ hanno una legge continua [@tibshirani2013]. Se $X$ ha rango $p$, come per i vini, l'unicità segue dalla convessità stretta di $F$.

## Tratti rettilinei

::: theorem thm:rgl-path-linear (Il percorso è lineare a tratti)
Supponi che l'@eq:rgl-lasso abbia un punto di minimo unico $\hat\beta_\lambda$ per ogni $\lambda > 0$. Allora esistono un numero finito di nodi $0 < \lambda_K < \dots < \lambda_1 = \lambda_{\max}$ tali che $\lambda \mapsto \hat\beta_\lambda$ è affine su ogni intervallo tra nodi consecutivi e su $(0, \lambda_K]$, e $\hat\beta_\lambda = 0$ per $\lambda \ge \lambda_{\max}$. Il percorso è continuo.
:::

::: proof
Fissa un insieme $A$ di indici le cui colonne $X_A$ sono linearmente indipendenti, e dei segni $s \in \{-1, 1\}^A$. Per $\lambda > 0$ sia $b(\lambda)$ uguale a 0 fuori da $A$ e
$$ b_A(\lambda) = (X_A^{\mathsf T} X_A)^{-1} \big( X_A^{\mathsf T} y - n\lambda s \big) $$ {#eq:rgl-piece}
su $A$. Questa è affine in $\lambda$, e lo è anche il suo residuo $r(\lambda) = y - X_A b_A(\lambda)$. Per costruzione $X_A^{\mathsf T} r(\lambda)/n = \lambda s$. Quindi per l'@eq:rgl-kkt il vettore $b(\lambda)$ è il punto di minimo esattamente quando $s_j b_j(\lambda) \ge 0$ per $j \in A$ e $\lvert x_k^{\mathsf T} r(\lambda) \rvert / n \le \lambda$ per $k \notin A$. Sono finitamente molte disuguaglianze tra funzioni affini di $\lambda$. Quindi l'insieme $\Lambda(A, s)$ dei $\lambda > 0$ per cui valgono è un intervallo, chiuso in $(0, \infty)$, e su di esso $\hat\beta_\lambda = b(\lambda)$ è affine.

Ogni $\lambda > 0$ appartiene a un certo $\Lambda(A, s)$. Prendi per $A$ il supporto di $\hat\beta_\lambda$ e per $s$ i suoi segni. Supponi che $X_A c = 0$ per un certo $c \ne 0$ su $A$. Per $\lvert t \rvert$ piccolo il vettore $\hat\beta_\lambda + tc$ ha lo stesso adattamento e gli stessi segni, e la sua norma 1 è $\lVert \hat\beta_\lambda \rVert_1 + t s^{\mathsf T} c$. La minimalità impone $s^{\mathsf T} c = 0$, e allora tutti questi vettori sono punti di minimo, contro l'unicità. Quindi $X_A$ ha colonne indipendenti.

Esistono al massimo $3^p$ coppie $(A, s)$ e i loro intervalli coprono $(0, \infty)$. I nodi sono i loro estremi, in numero finito. Un intervallo tra nodi consecutivi non ha estremi interni, quindi ogni $\Lambda(A, s)$ che lo interseca lo contiene, e il percorso è affine lì. In un nodo $\kappa$, l'intervallo alla sua destra appartiene a un certo $\Lambda(A, s)$ chiuso, che quindi contiene $\kappa$, per cui il percorso è continuo da destra. Lo stesso vale da sinistra. L'ultima affermazione è la @prop:rgl-lambda-max.
:::

::: lean thm:rgl-path-linear
:::

Su un tratto con insieme attivo $A$ e segni $s$, @eq:rgl-piece mostra che i coefficienti si muovono con pendenza $-n (X_A^{\mathsf T} X_A)^{-1} s$ al crescere di $\lambda$. Un nodo si ha quando un coefficiente raggiunge 0 o quando una covarianza esterna ad $A$ raggiunge $\pm\lambda$.

## Regressione ad angolo minimo

La dimostrazione dice come seguire il percorso. Parti da $\lambda_{\max}$ con $b = 0$ e l'insieme attivo della colonna con la covarianza più grande in valore assoluto. Avanza lungo il tratto corrente fino all'evento successivo, aggiorna $A$ e $s$, e ripeti. Questa è la **regressione ad angolo minimo** (LARS) con la modifica del lasso di B. Efron, T. Hastie, I. Johnstone e R. Tibshirani [@efron2004]. Lungo ogni tratto tutte le covarianze attive restano uguali a $\pm\lambda$, quindi l'adattamento si muove con angoli uguali rispetto alle colonne attive.

::: algorithm alg:rgl-lars (Regressione ad angolo minimo per il lasso)
Input: $X$ con $n \ge p$ e rango $p$, la risposta $y$.
1. $c \leftarrow X^{\mathsf T} y / n$, $\lambda \leftarrow \lVert c \rVert_\infty$, $b \leftarrow 0$, $A \leftarrow \{ j \}$ per un $j$ con $\lvert c_j \rvert = \lambda$, e $s_j \leftarrow \operatorname{sign} c_j$
2. mentre $\lambda > 0$:
3. | $d_A \leftarrow (X_A^{\mathsf T} X_A / n)^{-1} s$ e $a \leftarrow X^{\mathsf T} X_A d_A / n$
4. | per ogni $k \notin A$: il passo $\gamma_k$ è il più piccolo $\gamma \in (0, \lambda]$ con $c_k - \gamma a_k = \pm(\lambda - \gamma)$, se esiste
5. | per ogni $j \in A$: il passo $\gamma_j$ è $-b_j/d_j$ quando questo appartiene a $(0, \lambda]$
6. | $\gamma \leftarrow$ il più piccolo tra questi passi e $\lambda$
7. | $b_A \leftarrow b_A + \gamma d_A$, $c \leftarrow c - \gamma a$ e $\lambda \leftarrow \lambda - \gamma$
8. | se un passo $\gamma_k$ della riga 4 realizza $\gamma$: aggiungi $k$ ad $A$ con $s_k \leftarrow \operatorname{sign} c_k$
9. | se un passo $\gamma_j$ della riga 5 realizza $\gamma$: rimuovi $j$ da $A$
10. restituisci i nodi $\lambda$ e i vettori $b$ in essi
:::

La riga 3 dà la direzione del tratto: per l'@eq:rgl-piece, $b_A$ si muove di $d_A$ per ogni unità di diminuzione di $\lambda$. La riga 9 è la modifica del lasso. Senza di essa, LARS mantiene ogni variabile una volta che entra, e fornisce un percorso diverso. Il metodo `Lars` di `examples/C5/shrink/lars.go` risolve il sistema della riga 3 con una fattorizzazione LU, e ogni tratto costa $O(np)$ operazioni più quelle per il sistema.

## Il percorso dei vini

La @fig:rgl-lasso-path disegna il percorso dei vini. L'alcol entra a $\lambda_{\max} = 0.394$, l'acidità volatile a 0.298 e i solfati a 0.1492. Poi entrano l'anidride solforosa totale a 0.0745, i cloruri a 0.0717, l'acidità fissa a 0.0624 e il pH a 0.0571. L'acidità fissa esce a 0.0418. Entrano l'anidride solforosa libero a 0.01435, l'acido citrico a 0.0113 e lo zucchero residuo a 0.00859. L'acidità fissa rientra a 0.00675, e infine la densità a 0.00148. A $\lambda = 0$ il percorso termina ai minimi quadrati.

::: figure fig:rgl-lasso-path {fig=c5-rgl-lasso-path width=0.9}
Il percorso del lasso dei vini di addestramento: gli undici coefficienti in funzione di $\lambda$ da $\lambda_{\max} = 0.394$ a $\lambda_{\max}/1000$, su una scala logaritmica che decresce verso destra. Colori come nella @fig:rgl-ridge-path. La linea tratteggiata indica $\lambda = 0.0298$.
:::

L'uscita e il rientro dell'acidità fissa mostrano che il lasso non aggiunge variabili in un ordine fisso. L'acidità fissa entra dopo i cloruri, e poi entra il pH. L'acidità fissa ha una forte correlazione negativa con il pH. Al crescere del coefficiente del pH, il pH spiega in parte ciò che spiegava l'acidità fissa, e la covarianza dell'acidità fissa con il residuo scende sotto $\lambda$. La discesa per coordinate con partenze a caldo della @sec:rgl-coordinate concorda con LARS in ogni nodo entro $10^{-8}$.

::: check chk:rgl-path
1. Con colonne standardizzate, che cosa ci dice $\lambda_{\max}$ sulle correlazioni delle misure con la qualità?
2. Da' due punti di minimo diversi del lasso quando $X$ ha due colonne uguali e $\lambda < \lambda_{\max}$.
3. Quanti coefficienti dei vini sono non nulli a $\lambda = 0.05$, e quali?
:::
