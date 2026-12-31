---
title: Diagnostica
source: content/P2-statistics/10-least-squares-regression/06-ols-diagnostics.md
source_hash: "2a17feeb"
translator: agent
reviewed_by: ""
---

Le formule delle due sezioni precedenti valgono quando il modello è corretto. I dati possono dire quando è sbagliato, ma solo se li si osserva. Questa sezione inizia con quattro insiemi di dati che danno gli stessi numeri e immagini diverse, e poi costruisce strumenti che trovano i punti da cui dipende un adattamento.

## Quattro insiemi di dati con una sola retta

Anscombe costruì quattro insiemi di dati, ognuno di undici punti [@anscombe1973]. In tutti e quattro, la media di $x$ è 9, la media di $y$ è $7.50$, la correlazione è $0.816$, la retta dei minimi quadrati è $y = 3.00 + 0.500x$ e $R^2 = 0.67$, con due decimali. La @fig:ols-anscombe mostra che i quattro insiemi non hanno altro in comune.

::: figure fig:ols-anscombe {fig=p2-ols-anscombe width=1}
I quattro insiemi di dati di Anscombe con la loro comune retta dei minimi quadrati $y = 3.00 + 0.500x$. (a) Una nube attorno a una retta. (b) Una curva liscia. (c) Una retta con un punto lontano da essa, cerchiato. (d) Dieci punti con un solo valore di $x$ e un punto lontano a destra, cerchiato.
:::

L'insieme 1 si adatta al modello. L'insieme 2 richiede un termine quadratico, come mostrò l'@ex:ols-anscombe-two. Nell'insieme 3, dieci punti stanno esattamente su una retta di pendenza minore, e un punto tira l'adattamento verso l'alto. Nell'insieme 4, la pendenza è decisa da un solo punto: senza di esso, i dieci valori di $x$ sono uguali e nessuna pendenza è stimabile. Disegna i dati, e i residui rispetto ai valori previsti, prima di calcolare qualsiasi intervallo.

## Valori di leva

Il valore previsto $\hat Y_i = \sum_j h_{ij}Y_j$ è una somma pesata delle risposte. Il peso di $Y_i$ in questa somma misura quanto il punto $i$ tira l'adattamento verso se stesso.

::: definition def:ols-hat-value (Valore di leva)
Il **valore di leva** dell'osservazione $i$ è l'elemento diagonale $h_{ii}$ della matrice cappello $H$.
:::

::: lean def:ols-hat-value
:::

In inglese il valore di leva si chiama *hat value* o *leverage*. Poiché $h_{ii} = \frac{\partial \hat Y_i}{\partial Y_i}$, una variazione di 1 in $Y_i$ sposta il valore previsto di $h_{ii}$. Il valore di leva dipende solo da $X$, non dalle risposte.

::: proposition prop:ols-hat-value-bounds (Limiti per i valori di leva)
Sia $X$ una matrice $n \times p$ di rango $p$ con una colonna dell'intercetta. Allora
$$ \frac1n \le h_{ii} \le 1 \quad \text{per ogni } i , \qquad \sum_{i=1}^n h_{ii} = p . $$
:::

::: proof
La somma è $\operatorname{tr} H = p$, per la @prop:ols-hat-properties. Poiché $H$ è simmetrica e idempotente, $h_{ii} = (H^2)_{ii} = \sum_j h_{ij}^2 \ge h_{ii}^2$, quindi $0 \le h_{ii} \le 1$. Lo stesso ragionamento applicato alla matrice simmetrica idempotente $H - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$ dà $h_{ii} \ge \frac1n$ (@exr:ols-line-hat-values).
:::

::: lean prop:ols-hat-value-bounds
:::

La media dei valori di leva è $\frac pn$. Una regola pratica comune segnala un punto con $h_{ii} > \frac{2p}{n}$. Per una retta, $h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}}$ per la @prop:ols-simple-formulas, quindi un valore di leva grande significa un $x_i$ lontano dagli altri. Nell'insieme 4 di Anscombe, dieci valori di leva sono $0.1$ e il punto con $x = 19$ ha $h_{ii} = 1$: la retta lo attraversa, qualunque sia il suo valore di $y$.

Un valore di leva grande è un avvertimento, non un difetto. La @fig:ols-hat-value aggiunge un punto con $h = 0.68$ al primo insieme di Anscombe, a due altezze. Sulla retta, il punto conferma l'adattamento e rende la pendenza più precisa. Fuori dalla retta, il punto tira l'adattamento verso se stesso.

::: figure fig:ols-hat-value {fig=p2-ols-hat-value width=0.8}
Il primo insieme di dati di Anscombe con un dodicesimo punto a $x = 24$, che ha valore di leva $0.68$. La linea tratteggiata è l'adattamento senza di esso, la linea continua l'adattamento con esso. (a) Il punto sta sulla linea tratteggiata, e i due adattamenti coincidono. (b) Il punto sta sotto di essa, e l'adattamento ruota verso $y = 6.26 + 0.109x$.
:::

## Residui standardizzati

Per il @thm:ols-moments, $\operatorname{Var} e_i = \sigma^2(1 - h_{ii})$. I residui dei punti con valori di leva grandi sono piccoli perché l'adattamento segue quei punti. Per confrontare i residui su una sola scala, dividi ognuno per la sua deviazione standard stimata. Il **residuo standardizzato** dell'osservazione $i$ è
$$ r_i = \frac{e_i}{s\sqrt{1 - h_{ii}}} . $$
Se il modello è giusto, quasi tutti gli $r_i$ stanno tra $-2$ e $2$. Nell'insieme 3 di Anscombe, il punto $(13, 12.74)$ ha $h_{ii} = 0.236$ e $r_i = 3.00$.

## Distanza di Cook

Un punto conta quando l'adattamento cambia molto senza di esso. Sia $\hat{\boldsymbol{\beta}}_{(i)}$ la stima dei minimi quadrati dai dati senza l'osservazione $i$.

::: definition def:ols-cooks-distance (Distanza di Cook)
La **distanza di Cook** dell'osservazione $i$ è
$$ D_i = \frac{\lVert X\hat{\boldsymbol{\beta}} - X\hat{\boldsymbol{\beta}}_{(i)} \rVert^2}{p s^2} . $$
:::

::: lean def:ols-cooks-distance
:::

Misura quanto si spostano tutti i valori previsti quando si elimina il punto, in unità di $s^2$. R. Dennis Cook la propose nel 1977 come misura del contributo di ogni punto alla stima [@cook1977]. La definizione richiede $n$ adattamenti. Il lemma seguente li riduce a uno.

::: lemma lem:ols-delete-one (Eliminazione di un'osservazione)
Supponi che $X$ senza la riga $i$ abbia ancora rango $p$. Allora $h_{ii} < 1$,
$$ \hat{\boldsymbol{\beta}} - \hat{\boldsymbol{\beta}}_{(i)} = \frac{(X^{\mathsf T}X)^{-1}\mathbf{x}_i e_i}{1 - h_{ii}} , \qquad Y_i - \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)} = \frac{e_i}{1 - h_{ii}} . $$
:::

::: proof
Sia $\hat y_{(i)} = \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)}$, e sia $\mathbf{y}^*$ il vettore dei dati con $Y_i$ sostituito da $\hat y_{(i)}$. La somma dei quadrati di $\mathbf{y}^*$ è $\sum_{j \ne i}(Y_j - \mathbf{x}_j^{\mathsf T}\mathbf{b})^2 + (\hat y_{(i)} - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2$. In $\mathbf{b} = \hat{\boldsymbol{\beta}}_{(i)}$ la prima somma è al suo minimo e l'ultimo termine è 0. Quindi $\hat{\boldsymbol{\beta}}_{(i)}$ è la stima dei minimi quadrati per $\mathbf{y}^*$, e
$$ \hat{\boldsymbol{\beta}} - \hat{\boldsymbol{\beta}}_{(i)} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}(\mathbf{Y} - \mathbf{y}^*) = (X^{\mathsf T}X)^{-1}\mathbf{x}_i(Y_i - \hat y_{(i)}) . $$
Moltiplica per $\mathbf{x}_i^{\mathsf T}$ per ottenere $\hat Y_i - \hat y_{(i)} = h_{ii}(Y_i - \hat y_{(i)})$. Allora $Y_i - \hat y_{(i)} = e_i + (\hat Y_i - \hat y_{(i)}) = e_i + h_{ii}(Y_i - \hat y_{(i)})$, quindi $(1 - h_{ii})(Y_i - \hat y_{(i)}) = e_i$. Se $h_{ii} = 1$, allora $h_{ij} = 0$ per $j \ne i$ per la dimostrazione della @prop:ols-hat-value-bounds, e $H\mathbf{u} = \mathbf{u}$ per il vettore unitario $\mathbf{u}$ della riga $i$. Quindi $\mathbf{u} \in C(X)$, e le colonne di $X$ senza la riga $i$ sono dipendenti, contro l'ipotesi. Perciò $h_{ii} < 1$, e si può dividere.
:::

::: lean lem:ols-delete-one
:::

Sostituisci la prima formula nella definizione. Poiché $\mathbf{x}_i^{\mathsf T}(X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1}\mathbf{x}_i = h_{ii}$,
$$ D_i = \frac{e_i^2 h_{ii}}{p s^2 (1 - h_{ii})^2} = \frac{r_i^2}{p} \cdot \frac{h_{ii}}{1 - h_{ii}} . $$ {#eq:ols-cook-formula}
Un punto ha una distanza grande quando il suo residuo standardizzato o il suo valore di leva è grande. Una regola pratica comune considera grande $D_i > 1$.

::: example ex:ols-spring-diagnostics (Diagnostica per la molla)
Per la molla, $s = 0.796$ e i valori di leva sono $0.6, 0.3, 0.2, 0.3, 0.6$. I residui standardizzati sono $-0.40, -0.15, 1.41, -1.35, 0.40$, e l'@eq:ols-cook-formula dà le distanze di Cook $0.12, 0.005, 0.25, 0.39, 0.12$. Il terzo punto ha il residuo più grande, ma il quarto ha la distanza maggiore, perché il suo valore di leva è più grande. Nessun punto spicca.
:::

La @fig:ols-cooks confronta gli insiemi 1 e 3 di Anscombe. Nell'insieme 1, la distanza maggiore è $0.49$. Nell'insieme 3, il punto $(13, 12.74)$ ha $D = 1.39$, e tutti gli altri sono sotto $0.31$. Nell'insieme 4, il punto con $x = 19$ ha $h_{ii} = 1$, e la sua distanza non è definita: la retta senza di esso non esiste.

::: figure fig:ols-cooks {fig=p2-ols-cooks width=0.8}
Le distanze di Cook degli insiemi 1 e 3 di Anscombe, rispetto al numero del punto nei dati. (a) Nessun punto spicca. (b) Il punto 3, in $(13, 12.74)$, ha $D = 1.39$.
:::

## La decomposizione di R quadro

Sia $\operatorname{TSS} = \sum_i (Y_i - \bar Y)^2$, la somma totale dei quadrati, e $\operatorname{ESS} = \sum_i (\hat Y_i - \bar Y)^2$, la somma dei quadrati spiegata dall'adattamento.

::: proposition prop:ols-r2-decomposition (La decomposizione delle somme dei quadrati)
Se $X$ ha una colonna dell'intercetta, allora $\operatorname{TSS} = \operatorname{ESS} + \operatorname{RSS}$. Quindi
$$ R^2 = \frac{\operatorname{ESS}}{\operatorname{TSS}} = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}} $$
appartiene a $[0, 1]$. Per una retta, $R^2 = r^2$, il quadrato della correlazione tra $x$ e $y$.
:::

::: proof
Scrivi $\mathbf{Y} - \bar Y\mathbf{1} = (\hat{\mathbf{Y}} - \bar Y\mathbf{1}) + \mathbf{e}$. Il primo vettore appartiene a $C(X)$, poiché $\mathbf{1}$ vi appartiene, e $\mathbf{e}$ è ortogonale a $C(X)$ per la @prop:ols-hat-properties. Il teorema di Pitagora dà l'identità. Per una retta, $\hat Y_i - \bar Y = \hat\beta_1(x_i - \bar x)$, quindi $\operatorname{ESS} = \hat\beta_1^2 S_{xx} = \frac{S_{xy}^2}{S_{xx}}$, e $\frac{\operatorname{ESS}}{\operatorname{TSS}} = \frac{S_{xy}^2}{S_{xx}S_{yy}} = r^2$.
:::

::: lean prop:ols-r2-decomposition
:::

Per la molla, $\operatorname{TSS} = 10$ e $\operatorname{RSS} = 1.9$, quindi $R^2 = 0.81 = 0.9^2$: l'adattamento spiega l'81% della variazione degli allungamenti.

::: pitfall pit:ols-r-squared (Un R quadro alto non dimostra niente sul modello)
Tutti e quattro gli insiemi di Anscombe hanno $R^2 = 0.67$, e solo uno si adatta al modello. Una curva adattata con una retta può avere $R^2 = 0.99$ e residui con un chiaro andamento ad arco. Inoltre, $R^2$ non diminuisce mai quando si aggiunge una colonna (@exr:ols-add-column), quindi un modello più grande sembra sempre migliore secondo questa misura. La @sec:ols-model-choice dà modi migliori per confrontare modelli.
:::

::: check chk:ols-diagnostics
1. Un disegno con $n = 30$ righe e $p = 3$ colonne ha un valore di leva $0.45$. È grande secondo la regola pratica?
2. Un punto ha $r_i = 2$ e $h_{ii} = 0.5$ in un modello con $p = 2$. Calcola $D_i$.
3. Perché $R^2$ è lo stesso per la regressione di $y$ su $x$ e per la regressione di $x$ su $y$?
:::
