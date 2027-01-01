---
title: Regressione quantilica
source: content/C5-data-analysis/02-linear-models/07-linm-quantile.md
source_hash: "68ed5c07"
translator: agent
reviewed_by: ""
---

I minimi quadrati adattano la media di $y$ per ogni $x$. Un acquirente che teme un'auto scarsa vuole la percorrenza che il 90 per cento delle auto di un dato peso raggiunge, un quantile di $y$ per ogni $x$. Questa sezione lo adatta con una perdita il cui punto di minimo è un quantile e con i programmi lineari del Capitolo 5 di C4.

## La perdita quantilica

La mediana minimizza $\sum_i \lvert y_i - q \rvert$ (@prop:desc-median-minimizes). Per raggiungere gli altri quantili deformiamo il valore assoluto.

::: definition def:linm-check-loss (Perdita quantilica)
Sia $0 < \tau < 1$. La **perdita quantilica** al livello $\tau$ è
$$ \rho_\tau(u) = u \bigl( \tau - \mathbf{1}[u < 0] \bigr) = \begin{cases} \tau u , & u \ge 0 , \\ (\tau - 1) u , & u < 0 . \end{cases} $$ {#eq:linm-check}
Si chiama anche perdita pinball.
:::

::: lean def:linm-check-loss
:::

Per $\tau = 1/2$ è $\lvert u \rvert / 2$. Con $u^+ = \max(u, 0)$ e $u^- = \max(-u, 0)$, $\rho_\tau(u) = \tau u^+ + (1 - \tau) u^-$: un punto sopra l'adattamento costa $\tau$ per unità e un punto sotto costa $1 - \tau$.

::: theorem thm:linm-quantile-minimizer (I quantili minimizzano la perdita quantilica)
Siano $y_1, \ldots, y_n$ reali, con statistiche d'ordine $y_{(1)} \le \cdots \le y_{(n)}$, sia $0 < \tau < 1$ e sia $f(q) = \sum_i \rho_\tau(y_i - q)$.
1. Un numero $q$ minimizza $f$ se e solo se $\#\{i : y_i < q\} \le n\tau \le \#\{i : y_i \le q\}$.
2. Il [[sample-quantile|quantile campionario]] $y_{(\lceil n\tau \rceil)}$ (@def:desc-sample-quantile) minimizza $f$. Se $n\tau$ non è intero, è l'unico punto di minimo. Se $n\tau = k$ è intero, i punti di minimo sono l'intervallo $[y_{(k)}, y_{(k+1)}]$.
:::

::: proof
1. Ciascun termine $q \mapsto \rho_\tau(y_i - q)$ è convesso e lineare a tratti, con pendenza $-\tau$ per $q < y_i$ e $1 - \tau$ per $q > y_i$. Quindi $f$ è convessa e ha derivate laterali ovunque. Quando $q$ si sposta a destra, i termini con $y_i \le q$ crescono con pendenza $1 - \tau$ e i termini con $y_i > q$ decrescono con pendenza $\tau$. Quindi
$$ f'_+(q) = (1 - \tau)\, \#\{y_i \le q\} - \tau\, \#\{y_i > q\} = \#\{y_i \le q\} - n\tau , $$
e allo stesso modo $f'_-(q) = \#\{y_i < q\} - n\tau$. Una funzione convessa di una variabile ha un minimo in $q$ se e solo se $f'_-(q) \le 0 \le f'_+(q)$, che è la condizione della parte 1. Nelle parole del Capitolo 2 di C4, $0$ è un [[subgradient|subgradiente]] di $f$ in $q$.
2. Sia $k = \lceil n\tau \rceil$ e $q = y_{(k)}$. Al più $k - 1 < n\tau$ valori sono sotto $q$, e almeno $k \ge n\tau$ valori sono al più $q$, quindi la parte 1 vale. Se due punti $q < q'$ minimizzano, allora $f$ è costante su $[q, q']$, quindi $f'_+(r) = 0$ per un certo $r$ tra loro, e $n\tau = \#\{y_i \le r\}$ è intero. Se $n\tau = k$, la parte 1 vale esattamente per i $q$ con al più $k$ valori sotto e almeno $k$ valori al più $q$, che è $[y_{(k)}, y_{(k+1)}]$.
:::

::: lean thm:linm-quantile-minimizer
:::

Per le 392 auto, i quantili campionari della percorrenza ai livelli 0.1, 0.5 e 0.9 sono 14.0, 22.5 e 34.2 miglia per gallone. Per $\tau = 1/2$, $n\tau = 196$, quindi ogni $q$ da $y_{(196)} = 22.5$ a $y_{(197)} = 23.0$ minimizza.

## Quantili di regressione

Sostituisci la costante $q$ con una funzione lineare $x_i^{\mathsf T} \beta$. Il punto di minimo di
$$ F_\tau(\beta) = \sum_{i=1}^{n} \rho_\tau(y_i - x_i^{\mathsf T} \beta) $$ {#eq:linm-quantile-objective}
è il quantile di regressione al livello $\tau$, e adattarlo è la **regressione quantilica** [@koenker1978]. Per $\tau = 1/2$ sono i minimi valori assoluti. L'obiettivo è convesso e lineare a tratti, il che lo rende un programma lineare.

::: theorem thm:linm-quantile-lp (La regressione quantilica è un programma lineare)
Sia $X$ una matrice $n \times p$ di rango $p$, sia $y \in \mathbb{R}^n$ e sia $0 < \tau < 1$.
1. Il minimo di $F_\tau$ è uguale al minimo del [[linear-program|programma lineare]]
$$ \min_{\beta, u, v}\ \tau\, \mathbf{1}^{\mathsf T} u + (1 - \tau)\, \mathbf{1}^{\mathsf T} v \quad \text{con il vincolo} \quad X\beta + u - v = y ,\ u \ge 0 ,\ v \ge 0 , $$ {#eq:linm-quantile-lp}
con $\beta$ libero. Un vettore $\beta$ minimizza $F_\tau$ se e solo se $(\beta, r^+, r^-)$ risolve l'@eq:linm-quantile-lp, dove $r = y - X\beta$ e le parti sono prese componente per componente.
2. $F_\tau$ ha un punto di minimo $\beta$ per cui $y_i = x_i^{\mathsf T} \beta$ vale per $p$ indici $i$ le cui righe $x_i$ sono linearmente indipendenti.
:::

::: proof
1. Sia $(\beta, u, v)$ ammissibile e $r = y - X\beta$. Allora $u = r + v \ge r$ e $u \ge 0$, quindi $u \ge r^+$. Allo stesso modo $v \ge r^-$. Quindi l'obiettivo è almeno $\tau \mathbf{1}^{\mathsf T} r^+ + (1 - \tau) \mathbf{1}^{\mathsf T} r^- = F_\tau(\beta)$, con uguaglianza per $u = r^+$ e $v = r^-$, che sono ammissibili. Quindi il programma ha valore ottimo $\min_\beta F_\tau(\beta)$, e le sue soluzioni sono le terne $(\beta, r^+, r^-)$ con $\beta$ un punto di minimo di $F_\tau$.
2. Esiste un punto di minimo: con $m = \min(\tau, 1 - \tau)$, $F_\tau(\beta) \ge m (\lVert X\beta \rVert_1 - \lVert y \rVert_1)$, che tende a $\infty$ con $\lVert \beta \rVert$ poiché $X$ ha rango $p$.

Sia $\beta$ un punto di minimo, $r = y - X\beta$ e $Z = \{i : r_i = 0\}$. Supponi che le righe $x_i$ con $i \in Z$ non generino $\mathbb{R}^p$. Prendi $\delta \ne 0$ ortogonale a tutte loro. Poiché $X\delta \ne 0$, un certo $i \notin Z$ ha $x_i^{\mathsf T} \delta \ne 0$. Lungo $\beta + t\delta$ i residui sono $r_i - t\, x_i^{\mathsf T} \delta$. Quelli in $Z$ restano 0, e gli altri mantengono i loro segni finché uno raggiunge 0, al $t^*$ di modulo minimo. Tra un multiplo piccolo negativo di $t^*$ e $t^*$, $F_\tau(\beta + t\delta)$ è affine in $t$ con un minimo nel punto interno 0, quindi è costante. Quindi $\beta + t^*\delta$ è un punto di minimo con un residuo nullo in più, su una riga fuori dallo spazio generato dalle precedenti. Dopo al più $p$ passi simili, le righe in $Z$ generano $\mathbb{R}^p$.
:::

::: lean thm:linm-quantile-lp
:::

Per una retta, una delle $\binom{n}{2}$ rette per due punti è ottima, una verifica lenta ma esatta. Nella forma standard della @def:lpsx-standard-form le soluzioni ammissibili di base sono, a meno di degenerazione, questi adattamenti, e il @thm:lpsx-fundamental afferma che una di essi è ottima.

Se $X$ ha una colonna di uni, sposta l'intercetta di un $\beta$ ottimo verso l'alto e verso il basso. Come nella dimostrazione del @thm:linm-quantile-minimizer, le derivate laterali $\#\{r_i \le 0\} - n\tau \ge 0$ e $\#\{r_i < 0\} - n\tau \le 0$ danno
$$ \#\{i : y_i < x_i^{\mathsf T} \beta\} \ \le\ n\tau\ \le\ \#\{i : y_i \le x_i^{\mathsf T} \beta\} . $$ {#eq:linm-quantile-count}

Per il [[lp-duality-theorem|teorema di dualità]] (@thm:lpsx-duality), @eq:linm-quantile-lp ha un duale con lo stesso valore ottimo, che l'@exr:linm-quantile-dual deriva dalla @def:lpsx-dual:
$$ \max_{d}\ y^{\mathsf T} d \quad \text{con il vincolo} \quad X^{\mathsf T} d = 0 ,\quad \tau - 1 \le d_i \le \tau . $$ {#eq:linm-quantile-dual}
Con $a = d + (1 - \tau) \mathbf{1}$, i vincoli diventano $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$ e $0 \le a_i \le 1$. Per la complementarità (@prop:lpsx-complementary-slackness), $a_i$ vale 1 per un punto sopra l'adattamento e 0 per un punto sotto. In funzione di $\tau$ questi sono i punteggi di rango della regressione, e per $X = \mathbf{1}$ portano i ranghi degli $y_i$.

::: algorithm alg:linm-quantile (Regressione quantilica con il metodo del simplesso)
**Input:** $X$ di rango $p$, $y$ e un livello $\tau$ in $(0, 1)$.

1. Scrivi $\beta = \beta^+ - \beta^-$ con $\beta^\pm \ge 0$. Allora l'@eq:linm-quantile-lp è in forma standard con le variabili $(\beta^+, \beta^-, u, v) \ge 0$, la matrice $n \times (2p + 2n)$ $A = [X, -X, I, -I]$, il termine noto $y$ e il costo $(0, 0, \tau \mathbf{1}, (1 - \tau) \mathbf{1})$.
2. Adatta i minimi quadrati e sposta i residui del loro quantile $\tau$. Prendi le righe nell'ordine crescente dei residui spostati. Mantieni una riga se la sua componente ortogonale alle righe finora mantenute supera $0.1$ della sua lunghezza, finché non hai $p$ righe mantenute.
3. Sia $\beta$ l'adattamento per le righe mantenute. La prima base ha la colonna di $\beta_j^+$ o $\beta_j^-$ per ogni $j$, secondo il segno di $\beta_j$, e per ogni altra riga la colonna di $u_i$ o $v_i$, secondo il segno di $y_i - x_i^{\mathsf T} \beta$. È ammissibile, e la sua matrice è invertibile perché le righe mantenute sono indipendenti.
4. Esegui il metodo del simplesso rivisto (@alg:lpsx-revised) con la regola di Dantzig a partire da questa base.

**Output:** $\beta = \beta^+ - \beta^-$, le righe sull'adattamento, il duale $a = d + (1 - \tau) \mathbf{1}$ e il numero di pivot.
:::

Il codice Go costruisce il programma del passo 1 e poi chiama `simplex.Revised` da `examples/C4/simplex`.

```go file=examples/C5/linmodel/linmodel.go region=quantile-lp
A := make([][]float64, n) // [X  -X  I  -I]
for i := range A {
    A[i] = make([]float64, 2*p+2*n)
    for j := 0; j < p; j++ {
        A[i][j], A[i][p+j] = X.At(i, j), -X.At(i, j)
    }
    A[i][2*p+i], A[i][2*p+n+i] = 1, -1
}
cost := make([]float64, 2*p+2*n)
for i := 0; i < n; i++ {
    cost[2*p+i], cost[2*p+n+i] = tau, 1-tau
}
```

## Le auto

Per la percorrenza in funzione del peso in 1000 libbre, i tre livelli danno questi adattamenti, disegnati nella @fig:linm-quantile.

| $\tau$ | retta | $F_\tau$ | pivot | auto sulla retta | sotto |
| --- | --- | --- | --- | --- | --- |
| 0.1 | $35.951 - 5.825\, x$ | 244.273 | 26 | Ford Pinto (sw), Plymouth Volare Premier V8 | 38 |
| 0.5 | $44.103 - 7.105\, x$ | 636.552 | 23 | Plymouth Fury Gran Sedan, Subaru DL | 195 |
| 0.9 | $55.456 - 8.858\, x$ | 328.227 | 19 | Ford Country, Peugeot 504 | 352 |

La ricerca su tutte le 76 636 coppie di auto trova le stesse tre rette, ciascuna con un'unica coppia ottima. I conteggi soddisfano @eq:linm-quantile-count: $38 \le 39.2 \le 40$, $195 \le 196 \le 197$ e $352 \le 352.8 \le 354$.

::: figure fig:linm-quantile {fig=c5-linm-quantile width=0.85}
Le rette dei quantili di regressione della percorrenza in funzione del peso per $\tau = 0.1$, $0.5$ e $0.9$, con 38, 195 e 352 delle 392 auto sotto di esse. Le rette si allontanano a sinistra e si avvicinano a destra. La retta superiore è 13.4 miglia per gallone sopra la più bassa a 2000 libbre e 4.3 sopra di essa a 5000 libbre.
:::

Le rette non sono parallele. Questa è la dispersione crescente della @sec:linm-diagnostics, osservata senza un modello per la varianza: le auto leggere differiscono molto di più nella percorrenza rispetto a quelle pesanti.

La retta della mediana è meno ripida della retta dei minimi quadrati $46.217 - 7.647\, x$: a 2000 libbre dà 29.89 miglia per gallone contro 30.92. Le auto leggere con residui positivi grandi tirano verso l'alto la media, e 209 auto si trovano sotto la retta dei minimi quadrati.

Questo capitolo ha omesso i modelli lineari generalizzati, come il modello logistico del Capitolo 5, e le spline di lisciamento.

::: check chk:linm-quantile
1. Calcola $\rho_{0.9}(2)$ e $\rho_{0.9}(-2)$.
2. Per i dati 1, 2, 3, 4, 5 e $\tau = 0.3$, trova tutti i punti di minimo di $\sum_i \rho_\tau(y_i - q)$.
3. Una retta quantilica per 100 punti con $\tau = 0.25$ ne ha 3 sulla retta. Quanti punti possono trovarsi sotto di essa?
:::
