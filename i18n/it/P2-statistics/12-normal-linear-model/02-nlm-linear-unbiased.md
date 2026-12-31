---
title: Stimatori lineari non distorti
source: content/P2-statistics/12-normal-linear-model/02-nlm-linear-unbiased.md
source_hash: "0c88339c"
translator: agent
reviewed_by: ""
---

I minimi quadrati sono un modo per stimare $\boldsymbol{\beta}$. Ce ne sono molti altri: una retta per gli due estremi, una retta per le due medie di gruppo, una mediana delle pendenze. Per dire che i minimi quadrati sono il modo migliore, dobbiamo prima fissare la classe dei rivali e la misura di qualità. La classe di questa sezione è quella degli stimatori lineari non distorti, e la misura è la varianza.

## La classe

In questa sezione e nella successiva usiamo solo le prime due condizioni della @def:nlm-normal-linear-model: $E\boldsymbol{\varepsilon} = \mathbf{0}$ e $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$. Non serve che gli errori siano normali. Stimiamo una funzione lineare $\theta = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$, come un coefficiente, una differenza tra due coefficienti, o la risposta media $\mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$ in una nuova riga.

::: definition def:nlm-linear-unbiased (Stimatore lineare non distorto)
Uno stimatore di $\theta = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ è **lineare** se ha la forma $\mathbf{c}^{\mathsf T}\mathbf{Y}$ per un vettore fisso $\mathbf{c} \in \mathbb{R}^n$. È uno **stimatore lineare non distorto** se inoltre $E\,\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ per ogni $\boldsymbol{\beta} \in \mathbb{R}^p$.
:::

::: lean def:nlm-linear-unbiased
:::

La media è $E\,\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{c}^{\mathsf T}X\boldsymbol{\beta}$. È uguale a $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ per ogni $\boldsymbol{\beta}$ esattamente quando le due funzioni lineari coincidono, cioè
$$ X^{\mathsf T}\mathbf{c} = \mathbf{a} . $$ {#eq:nlm-unbiased}
La varianza è $\operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{c}^{\mathsf T}(\sigma^2 I_n)\mathbf{c} = \sigma^2\lVert \mathbf{c} \rVert^2$. Quindi il confronto tra stimatori lineari non distorti è un problema di geometria: tra i vettori $\mathbf{c}$ che soddisfano l'@eq:nlm-unbiased, bisogna trovare il più corto.

::: definition def:nlm-blue (Miglior stimatore lineare non distorto)
Uno stimatore lineare non distorto $\mathbf{c}_*^{\mathsf T}\mathbf{Y}$ di $\theta$ è il **miglior stimatore lineare non distorto** se $\operatorname{Var}\mathbf{c}_*^{\mathsf T}\mathbf{Y} \le \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y}$ per ogni stimatore lineare non distorto $\mathbf{c}^{\mathsf T}\mathbf{Y}$ di $\theta$ e per ogni valore di $\boldsymbol{\beta}$ e $\sigma^2$.
:::

::: lean def:nlm-blue
:::

Il nome breve è BLUE. Dato che tutti gli stimatori della classe sono non distorti, la varianza più piccola è anche il più piccolo [[mean-squared-error|errore quadratico medio]] della classe.

::: example ex:nlm-weighted-means (Medie pesate di cinque letture)
Prendi $X = \mathbf{1}$, così che gli $Y_i$ abbiano media comune $\mu$, e $\theta = \mu$. La condizione dell'@eq:nlm-unbiased dice $\sum_i c_i = 1$: ogni media pesata con pesi di somma 1 è non distorta. Scrivi $\mathbf{c} = \frac{1}{n}\mathbf{1} + \mathbf{d}$, dove $\sum_i d_i = 0$. I vettori $\mathbf{1}$ e $\mathbf{d}$ sono ortogonali, quindi
$$ \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\Big(\frac{1}{n} + \lVert \mathbf{d} \rVert^2\Big) . $$
Con $n = 5$, la media di tutte e cinque le letture ha varianza $0.2\sigma^2$, la media di tre letture ha $\frac{1}{3}\sigma^2$, la media di due ha $0.5\sigma^2$, e una sola lettura ha $\sigma^2$. I pesi uguali sono i migliori, e ogni altra scelta paga in più $\sigma^2\lVert\mathbf{d}\rVert^2$.
:::

Lo stesso schema vale per ogni modello lineare, e la @sec:nlm-gauss-markov lo dimostra. Il miglior vettore $\mathbf{c}$ appartiene allo spazio delle colonne di $X$, e ogni altro $\mathbf{c}$ non distorto aggiunge una parte ortogonale che aumenta solo la varianza.

::: example ex:nlm-slopes (Tre stimatori della pendenza della molla)
Per la molla, con $x_i = i$ per $i = 1, \dots, 5$, ecco tre stimatori lineari non distorti della pendenza $\beta_1$. La retta per gli estremi dà $\frac{Y_5 - Y_1}{4}$, con $\mathbf{c} = \frac{1}{4}(-1, 0, 0, 0, 1)$ e varianza $\frac{2}{16}\sigma^2 = 0.125\sigma^2$. La retta per la media dei primi due punti e la media degli ultimi due dà $\frac{(Y_4 + Y_5) - (Y_1 + Y_2)}{6}$, con varianza $\frac{4}{36}\sigma^2 = 0.111\sigma^2$. I minimi quadrati danno $\frac{\sigma^2}{S_{xx}} = 0.1\sigma^2$. Ogni $\mathbf{c}$ soddisfa $\sum_i c_i = 0$ e $\sum_i c_i x_i = 1$, cioè l'@eq:nlm-unbiased con $\mathbf{a} = (0, 1)$.
:::

## Funzioni stimabili

Quando $X$ ha rango $p$, ogni funzione lineare $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ ha uno stimatore lineare non distorto, per esempio $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$. Alcuni disegni sono scritti con più coefficienti di quanti i dati riescano a separare. Solo per questa sottosezione, supponi che $X$ abbia rango $r < p$.

::: definition def:nlm-estimable (Funzione stimabile)
Una funzione lineare $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ è una **funzione stimabile** se ha almeno uno stimatore lineare non distorto.
:::

::: lean def:nlm-estimable
:::

::: proposition prop:nlm-estimable (Quali funzioni sono stimabili)
Sia $X$ una matrice $n \times p$ di rango qualsiasi.

1. La funzione $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ è stimabile se e solo se $\mathbf{a}$ appartiene allo [[row-space|spazio delle righe]] di $X$.
2. Se $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ è stimabile, allora $\mathbf{a}^{\mathsf T}\mathbf{b}$ assume lo stesso valore per ogni soluzione $\mathbf{b}$ delle [[normal-equations|equazioni normali]] $X^{\mathsf T}X\mathbf{b} = X^{\mathsf T}\mathbf{y}$.
:::

::: proof
1. Per l'@eq:nlm-unbiased, esiste un $\mathbf{c}$ non distorto se e solo se $\mathbf{a} = X^{\mathsf T}\mathbf{c}$ per qualche $\mathbf{c}$, cioè se $\mathbf{a}$ è una combinazione delle righe di $X$.
2. Scrivi $\mathbf{a} = X^{\mathsf T}\mathbf{c}$. Allora $\mathbf{a}^{\mathsf T}\mathbf{b} = \mathbf{c}^{\mathsf T}X\mathbf{b}$. Ogni soluzione $\mathbf{b}$ delle equazioni normali dà lo stesso vettore $X\mathbf{b}$, cioè la proiezione ortogonale di $\mathbf{y}$ sullo spazio delle colonne (@prop:lsq-projection). Quindi $\mathbf{a}^{\mathsf T}\mathbf{b}$ non dipende dalla scelta di $\mathbf{b}$.
:::

::: lean prop:nlm-estimable
:::

::: example ex:nlm-two-groups (Due gruppi con troppi coefficienti)
Scriviamo due gruppi di osservazioni come $Y_{ij} = \mu + \alpha_i + \varepsilon_{ij}$, per $i = 1, 2$. Le righe di $X$ sono $(1, 1, 0)$ per il gruppo 1 e $(1, 0, 1)$ per il gruppo 2, quindi $p = 3$ e $r = 2$. Le medie di gruppo $\mu + \alpha_1$ e $\mu + \alpha_2$ sono stimabili, così come la loro differenza $\alpha_1 - \alpha_2$, con $\mathbf{a} = (0, 1, -1) = (1, 1, 0) - (1, 0, 1)$. La funzione $\mu$ non lo è: $s(1, 1, 0) + t(1, 0, 1) = (1, 0, 0)$ impone $s = t = 0$ e quindi $s + t = 1$, una contraddizione. I dati non separano $\mu$ da $\alpha_1$ e $\alpha_2$.
:::

::: pitfall pit:nlm-not-estimable (I risultati dei programmi per coefficienti non stimabili)
Un programma che incontra un disegno di rango $r < p$ lo rende di rango pieno a modo suo. Un programma elimina l'ultima colonna indicatrice, un altro aggiunge il vincolo $\sum_i \alpha_i = 0$. La «stima di $\alpha_1$» riportata cambia quindi da un programma all'altro. Solo le funzioni stimabili, come le differenze tra medie di gruppo, hanno la stessa stima per ogni scelta. Leggi un coefficiente solo dopo aver scoperto quale vincolo ha usato il programma.
:::

D'ora in poi $X$ ha di nuovo rango $p$, a meno che un enunciato non dica il contrario.

::: check chk:nlm-linear-unbiased
1. $\frac{Y_1 + 2Y_2 + Y_3}{4}$ è uno stimatore lineare non distorto di $\mu$ quando $X = \mathbf{1}$ e $n = 3$? Trova la sua varianza.
2. Nell'@ex:nlm-slopes, verifica che $\mathbf{c} = \frac{1}{6}(-1, -1, 0, 1, 1)$ soddisfa l'@eq:nlm-unbiased.
3. Nell'@ex:nlm-two-groups, $2\mu + \alpha_1 + \alpha_2$ è stimabile?
:::
