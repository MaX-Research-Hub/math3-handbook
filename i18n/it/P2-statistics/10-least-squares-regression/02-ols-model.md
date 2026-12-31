---
title: Il modello lineare
source: content/P2-statistics/10-least-squares-regression/02-ols-model.md
source_hash: "2d0fe0d0"
translator: agent
reviewed_by: ""
---

Una retta con un solo ingresso è troppo poco per quasi tutti i dati. Il peso di un pesce dipende dalla sua lunghezza e dalla sua età; il prezzo di un appartamento dipende dalla sua superficie, dal piano e dal quartiere. Le matrici trattano tutti questi casi in una volta sola. Il modello di questa sezione contiene la retta, i polinomi, i gruppi e le loro combinazioni, e il resto del capitolo li tratta con un unico insieme di formule.

## Il modello in forma matriciale

::: definition def:ols-linear-model (Modello di regressione lineare)
Sia $X$ una matrice nota $n \times p$ di rango $p$, con $p < n$. Il **modello di regressione lineare** dice che il vettore aleatorio $\mathbf{Y}$ di $\mathbb{R}^n$ soddisfa
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad E\boldsymbol{\varepsilon} = \mathbf{0} , \qquad \operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n , $$
dove $\boldsymbol{\beta} \in \mathbb{R}^p$ e $\sigma^2 > 0$ sono parametri incogniti. Il modello ha errori normali quando inoltre $\boldsymbol{\varepsilon} \sim \mathcal{N}_n(\mathbf{0}, \sigma^2 I_n)$.
:::

::: lean def:ols-linear-model
:::

La condizione $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$ è la forma matriciale di «varianze uguali e nessuna correlazione» (vedi [[covariance-matrix|matrice di covarianza]]). La riga $i$ del modello si scrive $Y_i = \mathbf{x}_i^{\mathsf T}\boldsymbol{\beta} + \varepsilon_i$, dove $\mathbf{x}_i^{\mathsf T}$ è la riga $i$ di $X$. Quindi la media di $Y_i$ è una combinazione lineare dei numeri nella riga $i$, con gli stessi pesi $\beta_1, \dots, \beta_p$ per ogni riga.

::: definition def:ols-design-matrix (Matrice del disegno)
La matrice $X$ della @def:ols-linear-model è la **matrice del disegno**. Le sue colonne sono i regressori, e le sue righe $\mathbf{x}_1^{\mathsf T}, \dots, \mathbf{x}_n^{\mathsf T}$ descrivono le $n$ osservazioni. Una colonna di uni è la colonna dell'intercetta, e il suo coefficiente è l'intercetta.
:::

::: lean def:ols-design-matrix
:::

Per il modello semplice della @sec:ols-line, $p = 2$, e la matrice del disegno ha righe $(1, x_i)$. La condizione $\operatorname{rank} X = p$ dice allora che gli $x_i$ non sono tutti uguali. In generale dice che nessuna colonna è una combinazione delle altre. Senza questa condizione, due vettori $\boldsymbol{\beta}$ diversi danno la stessa media $X\boldsymbol{\beta}$, e i dati non riescono a distinguerli.

La parola lineare si riferisce ai parametri, non ai regressori. Le colonne di $X$ possono essere qualsiasi funzione nota degli ingressi: $x^2$, $\ln x$, $\sin x$, o un prodotto di due ingressi. Il modello è lineare perché la media è lineare in $\boldsymbol{\beta}$.

## Termini polinomiali

Una curva che si piega una volta spesso si si può approssimare con una parabola. La matrice del disegno riceve una terza colonna: le righe sono $(1, x_i, x_i^2)$, e il modello è $Y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \varepsilon_i$.

::: example ex:ols-anscombe-two (Una curva che una retta non cattura)
Il secondo dei quattro insiemi di dati di Anscombe [@anscombe1973] ha $x = 4, 5, \dots, 14$ in un certo ordine, e valori di $y$ su un arco regolare. La retta dei minimi quadrati è $y = 3.00 + 0.500x$. I suoi errori sono positivi al centro e negativi alle due estremità. La parabola dei minimi quadrati è
$$ y = -5.9957 + 2.7808x - 0.12671x^2 , $$
e i suoi errori sono tutti di modulo inferiore a $0.003$. I dati stanno su una parabola, arrotondati a due decimali.
:::

La @fig:ols-residual-plot mostra come trovare una curva così. Disegna gli errori dell'adattamento rispetto a $x$: è un grafico dei residui. Se il modello è giusto, gli errori si disperdono attorno a 0 senza nessuno schema. Un arco nel grafico dice che la media non è una retta, e un termine quadratico elimina l'arco.

::: figure fig:ols-residual-plot {fig=p2-ols-residual-plot width=0.8}
Il secondo insieme di dati di Anscombe. (a) I dati con la retta dei minimi quadrati e la parabola dei minimi quadrati. (b) Gli errori della retta formano un arco. (c) Gli errori della parabola sono tutti vicini a 0.
:::

## Colonne indicatrici e interazioni

Un regressore può indicare un gruppo. Un **indicatore di gruppo** è una colonna con l'elemento 1 per le osservazioni in un gruppo e 0 per le altre. Il suo coefficiente è la differenza tra la media del gruppo e la media degli altri, tenendo fissi gli altri regressori.

::: example ex:ols-indicator (Due gruppi come regressione)
Ana coltiva sei piantine: tre senza fertilizzante, con altezze 4, 5 e 6 cm, e tre con fertilizzante, con altezze 7, 8 e 9 cm. Sia $d_i = 1$ per una piantina con fertilizzante e $d_i = 0$ altrimenti, e adatta $Y_i = \beta_0 + \beta_1 d_i + \varepsilon_i$. Con $n_1 = 3$ piante fertilizzate su $n = 6$,
$$ X^{\mathsf T}X = \begin{bmatrix} 6 & 3 \\ 3 & 3 \end{bmatrix} , \qquad X^{\mathsf T}\mathbf{y} = \begin{bmatrix} 39 \\ 24 \end{bmatrix} , $$
e le equazioni normali danno $\hat\beta_0 = 5$ e $\hat\beta_1 = 3$. L'intercetta è la media delle piante senza fertilizzante, e il pendenza è la differenza tra le due medie. Una regressione con un indicatore confronta due gruppi.
:::

Con più gruppi, usa un indicatore per ogni gruppo tranne uno, il gruppo di riferimento. Ogni coefficiente è allora la differenza tra un gruppo e il gruppo di riferimento. Il Capitolo 11 sviluppa questo modo di vedere l'analisi della varianza.

Un'interazione permette all'effetto di un regressore di dipendere da un altro. Per gli ingressi $x$ e $d$, il modello
$$ Y_i = \beta_0 + \beta_1 x_i + \beta_2 d_i + \beta_3 x_i d_i + \varepsilon_i $$
ha la colonna $x_i d_i$. Nel gruppo $d = 0$ la retta è $\beta_0 + \beta_1 x$, e nel gruppo $d = 1$ è $(\beta_0 + \beta_2) + (\beta_1 + \beta_3)x$. Quindi $\beta_3$ è la differenza tra i due pendenze. Adattare questo modello dà le stesse rette che si otterrebbero adattando ogni gruppo separatamente, ma con una sola stima di $\sigma^2$ ricavata da tutti e due i gruppi.

::: example ex:ols-interaction (Due rette con pendenze diversi)
Kenji misura la crescita di una pianta alle temperature $x = 15, 20, 25$ °C in due tipi di terreno, una pianta a ogni temperatura in ogni terreno. La matrice del disegno ha sei righe. Le tre righe per il terreno con $d = 0$ sono $(1, x, 0, 0)$, e le tre righe per $d = 1$ sono $(1, x, 1, x)$. Ha rango 4, perché le prime due colonne e le ultime due colonne danno ognuna una retta per tre punti distinti.
:::

::: pitfall pit:ols-dummy-trap (Un indicatore di troppo)
Con un'intercetta e $k$ gruppi, non usare $k$ indicatori. Ogni riga ha esattamente un indicatore uguale a 1, quindi la somma delle $k$ colonne indicatrici è la colonna dell'intercetta. Allora $X$ ha rango minore di $p$, e i coefficienti non sono determinati. Usa $k - 1$ indicatori, oppure togli l'intercetta.
:::

::: check chk:ols-model
1. Scrivi la matrice del disegno per il modello $Y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \varepsilon_i$ con $x = -1, 0, 1, 2$. Qual è il suo rango?
2. Nell'@ex:ols-indicator, quali sono i valori previsti delle sei piante?
3. Il modello $Y_i = \beta_0 e^{\beta_1 x_i} + \varepsilon_i$ è un modello di regressione lineare? E $Y_i = \beta_0 + \beta_1 e^{x_i} + \varepsilon_i$?
:::
