---
title: Il modello di regressione logistica
source: content/C5-data-analysis/05-classification/04-clf-logistic.md
source_hash: "067241ad"
translator: agent
reviewed_by: ""
---

Con classi gaussiane a covarianza comune, il logaritmo della quota @eq:clf-lda-odds è una funzione affine di $x$. Il secondo modo di stimare il classificatore di Bayes prende questo come modello e lo adatta senza alcun modello per le densità $f_k$.

## Il modello

Abbiamo $n$ coppie $(x_i, y_i)$ con $y_i \in \{0, 1\}$. Mettiamo una prima coordinata 1 davanti a ciascun vettore di misurazione, in modo che $x_i \in \mathbb{R}^q$ con $q = p + 1$, e il primo coefficiente sia un'intercetta. Sia $X$ la matrice $n \times q$ con righe $x_i^T$, e sia $\sigma(t) = 1 / (1 + e^{-t})$ la [[logistic-function|funzione logistica]].

::: definition def:clf-logistic-model (Modello di regressione logistica)
Il **modello di regressione logistica** afferma che $Y_1, \dots, Y_n$ sono indipendenti, con
$$ P(Y_i = 1) = p_i = \sigma(x_i^T \beta) , \quad \text{cioè} \quad \log \frac{p_i}{1 - p_i} = x_i^T \beta , $$
per un vettore di coefficienti $\beta \in \mathbb{R}^q$. Il classificatore stimato assegna a $x$ la classe 1 quando $\sigma(x^T \hat\beta) > 1/2$, cioè quando $x^T \hat\beta > 0$.
:::

::: lean def:clf-logistic-model
:::

Un coefficiente $\beta_j$ è la variazione del logaritmo della quota quando $x_j$ aumenta di un'unità. Quindi $e^{\beta_j}$ è il fattore per cui si moltiplica la quota (gli *odds*).

Con $\eta_i = x_i^T \beta$, la log-verosimiglianza è
$$ \ell(\beta) = \sum_{i=1}^n \big( y_i \log p_i + (1 - y_i) \log (1 - p_i) \big) = \sum_{i=1}^n \big( y_i \eta_i - \log (1 + e^{\eta_i}) \big) . $$ {#eq:clf-loglik}
Poni $s_i = 2 y_i - 1 \in \{-1, 1\}$. Ciascun termine è uguale a $-\log (1 + e^{-s_i \eta_i})$, quindi $-\ell$ è la somma della [[logistic-loss|perdita logistica]] (@def:sgd-logistic-loss) sui margini $s_i \eta_i$. C4 l'ha minimizzata con gradienti stocastici; qui massimizziamo $\ell$ con il metodo di Newton.

::: proposition prop:clf-concave (La log-verosimiglianza è concava)
Siano $p = (p_1, \dots, p_n)$ e $W = \operatorname{diag}(p_i (1 - p_i))$. Il gradiente e l'hessiana di $\ell$ sono
$$ \nabla \ell(\beta) = X^T (y - p) , \qquad \nabla^2 \ell(\beta) = -X^T W X . $$ {#eq:clf-gradient}
Quindi $\ell$ è concava, e strettamente concava quando $X$ ha rango massimo per colonne.
:::

::: proof
Poiché $\sigma' = \sigma (1 - \sigma)$, il termine $y_i \eta - \log (1 + e^{\eta})$ ha derivata $y_i - \sigma(\eta)$ e derivata seconda $-\sigma(\eta)(1 - \sigma(\eta))$ rispetto a $\eta$. Con $\eta_i = x_i^T \beta$, la regola della catena dà il gradiente $\sum_i (y_i - p_i) x_i$ e l'hessiana $-\sum_i p_i (1 - p_i) x_i x_i^T$. Per $v \in \mathbb{R}^q$,
$$ v^T X^T W X v = \sum_{i=1}^n p_i (1 - p_i) (x_i^T v)^2 \ge 0 . $$
Ciascun peso è positivo. Se $X$ ha rango massimo per colonne e $v \ne 0$, allora $X v \ne 0$ e la somma è positiva. Il test dell'[[hessian-matrix|hessiana]] (@prop:cvxf-hessian-test) applicato a $-\ell$ dà le affermazioni.
:::

::: lean prop:clf-concave
:::

L'hessiana non dipende da $y$. Questo fatto rende il metodo di Newton e lo scoring di Fisher lo stesso metodo nella @sec:clf-irls.

## Quando la stima esiste

Una funzione concava non necessariamente raggiunge il suo estremo superiore. Qui l'insuccesso ha una causa chiara nei dati.

::: theorem thm:clf-logistic-existence (Albert e Anderson)
Supponi che $X$ abbia rango massimo per colonne. Diciamo che le classi sono separate se esiste un $b \ne 0$ tale che
$$ x_i^T b \ge 0 \text{ per ogni } y_i = 1 \quad \text{e} \quad x_i^T b \le 0 \text{ per ogni } y_i = 0 . $$
La separazione è completa se tutte queste disuguaglianze sono strette, e quasi completa altrimenti. La stima di massima verosimiglianza $\hat\beta$ esiste esattamente quando le classi non sono separate e in tal caso è unica.
:::

::: proof
Ciascun termine dell'@eq:clf-loglik, $-\log (1 + e^{-s_i \eta_i})$, cresce con $s_i \eta_i$. Supponi che le classi siano separate da $b$. Allora $s_i x_i^T b \ge 0$ per ogni $i$, quindi $t \mapsto \ell(\beta + t b)$ non decresce per $t \ge 0$, per ogni $\beta$. Se $\beta$ fosse un punto di massimo, allora $\ell(\beta + t b) = \ell(\beta)$ per ogni $t \in [0, 1]$. Ciò contraddice la concavità stretta della @prop:clf-concave, poiché $b \ne 0$.

Supponi che le classi non siano separate. Per un vettore unitario $b$, sia $g(b) = \max_i (-s_i x_i^T b)$. Allora $g(b) > 0$ per ogni $b$ unitario: se $g(b) \le 0$, allora $b$ separerebbe le classi. Poiché $g$ è continua sulla sfera unitaria compatta, lì $g(b) \ge m > 0$. Scrivi $\beta = r b$ con $r = |\beta|$ e $|b| = 1$. Un certo $i$ ha $s_i \eta_i \le -r m$, quindi il suo termine è al più $-\log (1 + e^{r m}) < -r m$. Tutti gli altri termini sono negativi, quindi $\ell(\beta) < -r m$. Così l'insieme $\{\beta : \ell(\beta) \ge \ell(0)\}$ è contenuto nella palla di raggio $-\ell(0) / m = n \log 2 / m$. Quell'insieme è chiuso e limitato, quindi la funzione continua $\ell$ ha un punto di massimo su di esso, e tale punto di massimo è un punto di massimo su $\mathbb{R}^q$. È unico poiché $\ell$ è strettamente concava.
:::

::: lean thm:clf-logistic-existence
:::

In presenza di separazione, $\ell(\beta + t b)$ tende al suo estremo superiore per $t \to \infty$. Con separazione completa tale estremo superiore è 0, il valore di un modello che assegna a ogni punto la propria classe con probabilità 1.

Nella @fig:clf-separation la direzione $b = (-2, 1, 1)$ ha $x_1 + x_2 - 2$ al più $-0.46$ sulla classe 0 e almeno $0.93$ sulla classe 1. Lungo di essa, $\ell(t b)$ vale $-27.73$, $-6.40$, $-1.86$, $-0.31$ e $-0.028$ per $t = 0, 1, 2, 4, 8$. Nessun $\beta$ finito è ottimale.

::: figure fig:clf-separation {fig=c5-clf-separation width=0.95}
Nel primo riquadro: due classi simulate di 20 punti ciascuna (seme 20260503), normali con covarianza $0.25 I$ e medie $(0, 0)$ (punti pieni) e $(2, 2)$ (punti vuoti). La retta $x_1 + x_2 = 2$ le separa completamente. Nel secondo riquadro: la log-verosimiglianza $\ell(t b)$ con $b = (-2, 1, 1)$ sale da $-27.73$ a $t = 0$ verso 0 e non lo raggiunge mai.
:::

I tumori offrono un caso reale. Con tutte le 30 misurazioni, le iterazioni della @sec:clf-irls classificano correttamente tutti i 400 tumori di addestramento, quindi separano completamente le classi. Per il @thm:clf-logistic-existence, la stima di massima verosimiglianza non esiste per le 30 misurazioni. Trenta numeri per tumore lasciano spazio sufficiente a tracciare un iperpiano tra 153 punti maligni e 247 punti benigni.

## L'adattamento ai tumori

Con le 10 misurazioni medie, standardizzate come nella @sec:clf-opening, le classi non sono separate e la stima esiste. I coefficienti più grandi sono 12.95 per l'area, $-11.76$ per il raggio e 5.36 per il perimetro. Queste tre misurano la dimensione dello stesso nucleo e sono quasi collineari. I loro coefficienti grandi di segno opposto si cancellano in gran parte, e nessuno di essi ha un significato autonomo. Il coefficiente 1.61 della tessitura è più leggibile: una deviazione standard in più di tessitura, fissate le altre misurazioni, moltiplica la quota di malignità per $e^{1.61} \approx 5.0$. L'intercetta è 0.96 e il coefficiente dei punti concavi è 2.03.

Il classificatore adattato commette 12 errori sui 169 tumori di prova e 24 sui 400 tumori di addestramento. Nella @fig:clf-logistic la maggior parte dei tumori si trova lontano da $\eta = 0$, dove la probabilità è vicina a 0 o a 1. Gli errori cadono nella fascia in cui la curva sale.

::: figure fig:clf-logistic {fig=c5-clf-logistic width=0.95}
La probabilità adattata $\sigma(\eta)$ di malignità in funzione del predittore lineare $\eta = x^T \hat\beta$ delle 10 misurazioni medie. I segni sono i 169 tumori di prova, maligni in alto e benigni in basso; 14 tumori maligni con $\eta > 15$ sono oltre il bordo destro. La regola $\eta > 0$ classifica come maligni 9 tumori benigni e come benigni 3 tumori maligni.
:::

::: check chk:clf-logistic
1. Se $p = 0.8$, quali sono la quota e il suo logaritmo?
2. Perché l'hessiana $-X^T W X$ non dipende dalle classi $y_i$?
3. Tre punti su una retta, in $x = 1, 2, 3$, hanno le classi 0, 1, 0. Con un'intercetta, la stima di massima verosimiglianza esiste?
:::
