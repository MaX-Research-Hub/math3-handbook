---
title: Adattare una retta
source: content/P2-statistics/10-least-squares-regression/01-ols-line.md
source_hash: "665cc843"
translator: agent
reviewed_by: ""
---

Molte domande nelle scienze chiedono come una quantità varia al variare di un'altra. Di quanto si allunga una molla sotto un carico più pesante? Di quanto cambia la resa di un campo con la quantità di fertilizzante? La risposta più semplice è una retta. Questa sezione adatta la retta, spiega perché è meno ripida della nube di punti e scrive il modello che il resto del capitolo studia.

## La retta dei minimi quadrati

Osserviamo $n$ coppie $(x_1, y_1), \dots, (x_n, y_n)$ e vogliamo una retta $y = a + bx$ che passi vicino a tutte. Per ogni punto, la distanza verticale $y_i - a - bx_i$ è l'errore della retta in quel punto. Il metodo dei minimi quadrati sceglie $a$ e $b$ che rendono la somma dei quadrati degli errori il più piccola possibile:
$$ S(a, b) = \sum_{i=1}^n (y_i - a - bx_i)^2 . $$
A1 risolve questo problema (@def:regression-line). Scrivi $\bar x$ e $\bar y$ per le medie, e
$$ S_{xx} = \sum_{i=1}^n (x_i - \bar x)^2 , \qquad S_{xy} = \sum_{i=1}^n (x_i - \bar x)(y_i - \bar y) . $$
Quando gli $x_i$ non sono tutti uguali, $S$ ha esattamente un minimo, in
$$ \hat b = \frac{S_{xy}}{S_{xx}} , \qquad \hat a = \bar y - \hat b \bar x , $$ {#eq:ols-line}
per la @prop:regression-line. La retta passa per il punto delle medie $(\bar x, \bar y)$ e nel minimo la somma degli errori è 0.

::: example ex:ols-spring (La molla)
Lan appende carichi da 1 a 5 kg a una molla e misura di quanto si allunga, in centimetri:

| carico $x$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| allungamento $y$ | 2 | 3 | 5 | 4 | 6 |

Qui $\bar x = 3$, $\bar y = 4$, $S_{xx} = 4 + 1 + 0 + 1 + 4 = 10$ e $S_{xy} = (-2)(-2) + (-1)(-1) + 0 + 0 + 2 \cdot 2 = 9$. Quindi $\hat b = 0.9$ e $\hat a = 4 - 0.9 \cdot 3 = 1.3$. La retta è $y = 1.3 + 0.9x$: ogni chilogrammo allunga la molla di circa 0.9 cm. Gli errori della retta nei cinque punti sono $-0.2, -0.1, 1.0, -0.9, 0.2$ e la somma dei loro quadrati è $1.9$.
:::

La @fig:ols-residuals disegna il quadrato di ogni errore come un vero quadrato, di cui è l'area. La retta $y = 1 + x$ passa per tre dei cinque punti, ma i suoi quadrati hanno area totale 2, che è più di $1.9$. Una retta che tocca esattamente molti punti può comunque essere peggiore nel senso dei minimi quadrati.

::: figure fig:ols-residuals {fig=p2-ols-residuals width=0.8}
I cinque punti della molla con due rette. Ogni segmento verticale è l'errore della retta in un punto e il quadrato costruito su di esso ha per area il quadrato dell'errore. (a) La retta dei minimi quadrati, con area totale $1.9$. (b) La retta $y = 1 + x$, con area totale 2.
:::

## Correlazione ed effetto di regressione

Siano $s_x$ e $s_y$ le deviazioni standard dei valori di $x$ e $y$, e $r$ la loro correlazione. Allora $S_{xy} = r\sqrt{S_{xx}S_{yy}}$, quindi la pendenza dell'@eq:ols-line è
$$ \hat b = r \, \frac{s_y}{s_x} . $$
Scrivi la retta in unità standard, $u = \frac{x - \bar x}{s_x}$ e $v = \frac{y - \bar y}{s_y}$. Diventa $v = ru$. Per un punto che in $x$ sta una deviazione standard sopra la media, la $y$ prevista sta solo $r$ deviazioni standard sopra la media. Poiché $|r| \le 1$, la previsione è sempre più vicina alla media, in unità standard, del valore di partenza. Questo è l'**effetto di regressione**, che ha dato il nome al metodo.

La **retta delle deviazioni standard** $v = u$, con pendenza $\frac{s_y}{s_x}$, segue l'asse maggiore della nube quando le due deviazioni standard sono uguali. È la retta tratteggiata della @fig:ols-opening. Per i padri alti a destra della figura, la maggior parte dei figli sta sotto la retta delle deviazioni standard, perché la loro altezza media è minore. La retta dei minimi quadrati passa per queste medie. Nei dati di Galton, la deviazione dei figli dalla media era in media due terzi della deviazione dei loro genitori [@galton1886].

::: pitfall pit:ols-regression-fallacy (L'effetto di regressione non è una causa)
Tom dà un test a 200 studenti e fa ripetizioni ai 20 con i punteggi più bassi. Al secondo test la loro media sale. Questo non dimostra che le ripetizioni siano state utili. Un punteggio dipende in parte dall'abilità e in parte dalla fortuna, e i punteggi più bassi del primo test includono molti studenti sfortunati, che al secondo test andranno meglio senza nessun aiuto. Uno studio corretto richiede un gruppo di punteggi bassi senza ripetizioni, scelto a caso.
:::

## Il modello

Finora la retta è una sintesi dei dati. Per chiedersi di quanto la pendenza adattata possa essere lontana dalla verità, serve un modello per i dati. Il modello di regressione lineare semplice dice che
$$ Y_i = \beta_0 + \beta_1 x_i + \varepsilon_i , \qquad i = 1, \dots, n , $$
dove $\beta_0$ e $\beta_1$ sono numeri sconosciuti, gli $x_i$ sono numeri noti e gli errori $\varepsilon_i$ sono aleatori con media 0, la stessa varianza $\sigma^2$ e nessuna correlazione tra loro. La retta $y = \beta_0 + \beta_1 x$ è la retta vera, che dà la media di $Y$ per ogni $x$. La retta adattata $\hat\beta_0 + \hat\beta_1 x$ dell'@eq:ols-line è una sua stima.

Il modello tratta gli $x_i$ come fissi. Nel suo esperimento Lan ha scelto i carichi, quindi questo è naturale. Quando gli $x_i$ sono aleatori, come le altezze dei padri, usiamo il modello per la legge di $Y$ dati gli $x_i$ osservati. Tutti i risultati di questo capitolo valgono allora condizionatamente a $x_1, \dots, x_n$.

Le tre condizioni sugli errori hanno pesi diversi. Una media pari a 0 dice che la relazione vera è una retta. Varianze uguali e assenza di correlazione rendono lo stimatore dei minimi quadrati una buona scelta e danno le formule semplici della @sec:ols-moments. La @sec:ols-inference aggiunge una quarta condizione, errori normali, e ottiene intervalli esatti.

::: example ex:ols-spring-model (Che cosa dice il modello sulla molla)
Per la molla, il modello dice che l'allungamento medio sotto un carico di $x$ kg è $\beta_0 + \beta_1 x$, e che le letture si disperdono attorno a questa media con la stessa dispersione sotto ogni carico. La legge di Hooke prevede $\beta_0 = 0$. Il valore stimato $\hat\beta_0 = 1.3$ non è 0. Con cinque letture, è una differenza reale o è il caso? L'@ex:ols-spring-interval risponde con un intervallo.
:::

::: check chk:ols-line
1. Sono dati i punti $(0, 1)$, $(1, 3)$ e $(2, 2)$. Trova la retta dei minimi quadrati.
2. Le altezze di padri e figli hanno $r = 0.5$ e deviazioni standard uguali. Un padre è di 14 cm sopra la media dei padri. Qual è l'altezza prevista di suo figlio, rispetto alla media dei figli?
3. Perché la retta dei minimi quadrati di $y$ su $x$ passa per $(\bar x, \bar y)$?
:::
