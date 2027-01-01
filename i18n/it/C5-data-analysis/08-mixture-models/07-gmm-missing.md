---
title: Valori mancanti con EM
source: content/C5-data-analysis/08-mixture-models/07-gmm-missing.md
source_hash: "cd441595"
translator: agent
reviewed_by: ""
---

In una tabella con lacune, i valori mancanti sono le variabili latenti. La @sec:dmx-missing ha riempito i 6 cavalli mancanti di Auto MPG con la media e con una retta di regressione. Questa sezione li riempie con EM.

## Il modello

Siano $(x_i, y_i)$, $i = 1, \dots, n$, coppie indipendenti da una legge normale bivariata con medie $\mu_x, \mu_y$ e matrice di covarianza con elementi $\sigma_{xx}, \sigma_{xy}, \sigma_{yy}$. Ogni $x_i$ è osservato. Il valore $y_i$ è osservato per $i$ in un insieme $O$ e mancante per $i$ nell'insieme $\mathcal{M}$ degli altri $m$ indici, con $1 \le m < n$. I valori mancano a caso dato $x$, come nella @def:dmx-missing-mechanisms, e i parametri del meccanismo sono distinti da quelli della legge normale. Allora possiamo massimizzare la verosimiglianza dei valori osservati come se la disposizione delle lacune fosse fissa [@rubin1976].

La [[bivariate-normal-distribution|legge normale bivariata]] fornisce una retta per $y$ dato $x$. Con
$$ \beta = \frac{\sigma_{xy}}{\sigma_{xx}} , \qquad \tau^2 = \sigma_{yy} - \beta^2 \sigma_{xx} , $$ {#eq:gmm-cond}
la legge condizionale di $y_i$ dato $x_i$ è normale con media $\mu_y + \beta (x_i - \mu_x)$ e varianza $\tau^2$.

## I due passi

La log-verosimiglianza a dati completi è lineare nelle cinque somme di $x_i$, $y_i$, $x_i^2$, $x_i y_i$ e $y_i^2$, quindi il passo E sostituisce ogni somma con il suo valore atteso condizionato. Per $i \in \mathcal{M}$,
$$ E(y_i \mid x_i) = \hat y_i = \mu_y + \beta (x_i - \mu_x) , \qquad E(y_i^2 \mid x_i) = \hat y_i^2 + \tau^2 , $$
calcolate con i parametri correnti. Per $i \in O$ poni $\hat y_i = y_i$. Il passo M è l'adattamento a massima verosimiglianza di un campione normale alle somme completate, con divisore $n$:
$$ \mu_y' = \frac1n \sum_i \hat y_i , \qquad \sigma_{xy}' = \frac1n \sum_i (x_i - \mu_x')(\hat y_i - \mu_y') , \qquad \sigma_{yy}' = \frac1n \sum_i (\hat y_i - \mu_y')^2 + \frac{m}{n} \tau^2 , $$
e $\mu_x'$ e $\sigma_{xx}'$ sono la media e la varianza degli $x_i$. Il termine $\frac{m}{n}\tau^2$ è la parte che il riempimento per regressione della @sec:dmx-missing omette: un riempimento è una congettura con la dispersione $\tau^2$.

::: algorithm alg:gmm-em-missing (EM per una coppia normale con $y$ mancante)
1. in ingresso le coppie, con $y_i$ mancante per $i \in \mathcal{M}$, e un punto di partenza, come la media e la covarianza dopo l'imputazione della media
2. ripeti finché $\ell$ cambia per meno di una tolleranza:
3. | passo E: per $i \in \mathcal{M}$, $\hat y_i \leftarrow \mu_y + \beta (x_i - \mu_x)$; per $i \in O$, $\hat y_i \leftarrow y_i$
4. | passo M: calcola le cinque somme con $\hat y_i$, aggiungi $m \tau^2$ alla somma degli $\hat y_i^2$, e prendi le medie e la covarianza con divisore $n$
5. restituisci i parametri e i riempimenti $\hat y_i$
:::

```go file=examples/C5/mixture/missing.go region=gmm-em-missing
n := float64(len(x))
fill := make([]float64, len(x))
var sx, sy, sxx, sxy, syy float64
for i := range x {
    yi, extra := y[i], 0.0
    if math.IsNaN(yi) { // the E step: E(y | x) and E(y^2 | x) = E(y | x)^2 + tau^2
        yi, extra = d.Cond(x[i]), d.Tau2()
    }
    fill[i] = yi
    sx += x[i]
    sy += yi
    sxx += x[i] * x[i]
    sxy += x[i] * yi
    syy += yi*yi + extra
}
mx, my := sx/n, sy/n // the M step: the mean and covariance of the completed sums
next := Normal2{Mx: mx, My: my, Sxx: sxx/n - mx*mx, Sxy: sxy/n - mx*my, Syy: syy/n - my*my}
```

## Il limite di EM

Scrivi $d_i = x_i - \bar x$, dove $\bar x$ è la media di tutti gli $n$ valori $x_i$. Sia $\hat a + \hat b \, d$ la retta dei minimi quadrati di $y$ su $d$ adattata solo agli indici in $O$, e sia $\mathrm{RSS}_O$ la sua somma dei quadrati dei [[residual|residui]].

::: theorem thm:gmm-missing-normal (EM per una coppia normale con valori mancanti) {lean="none: the theorem is about the iterates of EM for a normal pair, and Mathlib has no EM algorithm and no conditional moments of a bivariate normal law, which define its steps"}
Supponi che gli $x_i$ con $i \in O$ non siano tutti uguali, e avvia EM con $\tau^2 \ge 0$.

1. Dopo il primo passo, $\mu_x = \bar x$ e $\sigma_{xx} = \frac1n \sum_i d_i^2$, e restano fissi.
2. Sia $\theta_t = (\mu_y, \beta)$ dopo il passo $t \ge 1$ e $\theta^* = (\hat a, \hat b)$. Allora $\theta_{t+1} - \theta^* = J (\theta_t - \theta^*)$ per una matrice fissa $J$, di tipo $2 \times 2$, i cui autovalori stanno in $[0, 1)$. Quindi i riempimenti $\hat y_i$ tendono a $\hat a + \hat b \, d_i$, i riempimenti dei minimi quadrati sui casi completi.
3. $\tau^2$ tende a $\tau_*^2 = \mathrm{RSS}_O / (n - m)$. Quando $\theta_t = \theta^*$, si ha $\tau^2_{t+1} - \tau_*^2 = \frac{m}{n} (\tau^2_t - \tau_*^2)$.
:::

::: proof
La parte 1 vale perché gli $x_i$ sono tutti osservati, quindi il passo M calcola la loro media e la loro varianza dai dati a ogni passo.

Per la parte 2, prendi $t \ge 1$, così che $\mu_x = \bar x$ e $\hat y_i = \mu_y + \beta d_i$ per $i \in \mathcal{M}$. Poiché $\sum_i d_i = 0$, il passo M e l'@eq:gmm-cond danno
$$ \mu_y' = \frac1n \sum_i \hat y_i , \qquad \beta' = \frac{\sigma'_{xy}}{\sigma'_{xx}} = \frac{\sum_i d_i \hat y_i}{\sum_i d_i^2} . $$
Sia $u_i = (1, d_i)^{\mathsf T}$, $A = \sum_{i} u_i u_i^{\mathsf T} = \operatorname{diag}(n, \sum_i d_i^2)$ e $C = \sum_{i \in \mathcal{M}} u_i u_i^{\mathsf T}$. Allora le due equazioni si scrivono
$$ A \, \theta_{t+1} = \sum_i u_i \hat y_i = \sum_{i \in O} u_i y_i + C \, \theta_t . $$
La matrice $B = A - C = \sum_{i \in O} u_i u_i^{\mathsf T}$ è definita positiva, perché i $d_i$ con $i \in O$ non sono tutti uguali. Le equazioni normali dei minimi quadrati su $O$ dicono $B \theta^* = \sum_{i \in O} u_i y_i$, quindi $A \theta^* = \sum_{i \in O} u_i y_i + C \theta^*$. Sottraendo si ottiene $A(\theta_{t+1} - \theta^*) = C(\theta_t - \theta^*)$, quindi $J = A^{-1} C$. Questa matrice ha gli stessi autovalori di $A^{-1/2} C A^{-1/2}$, che è simmetrica. Per un vettore unitario $v$ e $w = A^{-1/2} v$,
$$ v^{\mathsf T} A^{-1/2} C A^{-1/2} v = \frac{w^{\mathsf T} C w}{w^{\mathsf T} A w} = \frac{w^{\mathsf T} C w}{w^{\mathsf T} C w + w^{\mathsf T} B w} \in [0, 1) , $$
quindi gli autovalori stanno in $[0, 1)$, e $J^t \to 0$.

Per la parte 3, scrivi $r_i = \hat y_i - \mu_y' - \beta' d_i$ per tutti gli $i$. Il passo M e l'@eq:gmm-cond danno $\tau^{2\prime} = \sigma_{yy}' - \beta'^2 \sigma_{xx}' = \frac1n \sum_i r_i^2 + \frac{m}{n} \tau^2$, il quadrato medio dei residui dei dati completi più il termine dal passo E. Quando $\theta_t = \theta^*$, anche $\theta_{t+1} = \theta^*$, i residui sono 0 per $i \in \mathcal{M}$, e $\sum_i r_i^2 = \mathrm{RSS}_O$. Quindi $\tau^{2\prime} = \mathrm{RSS}_O / n + \frac{m}{n} \tau^2$, il cui punto fisso è $\tau_*^2$, e la differenza si riduce di un fattore $\frac{m}{n}$. In generale $\sum_i r_i^2 \to \mathrm{RSS}_O$ per $\theta_t \to \theta^*$, e la stessa ricorsione con un primo termine convergente dà il limite.
:::

L'@exr:gmm-missing-factor mostra che questo limite è la stima di massima verosimiglianza.

## Auto MPG

Prendi come $x$ il peso e come $y$ la potenza in cavalli delle 398 auto, con $m = 6$ lacune. Parti dall'imputazione della media della @prop:dmx-mean-imputation, dove $\ell = -4964.4461$. EM raggiunge $\ell = -4964.3451$ dopo 5 passi, con pendenza $\beta = 0.039177$ e $\tau^2 = 373.25$, che coincidono con $\hat b$ e $\mathrm{RSS}_O / 392$ per le 392 auto complete. I sei riempimenti sono quelli della retta di regressione nella @sec:dmx-missing.

| stima dei cavalli | media | varianza | correlazione con il peso |
| --- | --- | --- | --- |
| le 392 auto complete | 104.47 | 1481.57 | 0.8645 |
| imputazione della media | 104.47 | 1459.18 | 0.8606 |
| EM | 104.19 | 1474.89 | 0.8639 |

Le varianze usano il divisore $n - 1$, come nella @sec:dmx-missing. La media di EM è più bassa, perché le auto con lacune sono leggere (@fig:gmm-missing).

::: figure fig:gmm-missing {fig=c5-gmm-missing width=0.85}
Potenza in cavalli in funzione del peso per le 392 auto complete di Auto MPG, con la retta dei minimi quadrati $-12.18 + 0.03918 \cdot \mathrm{weight}$. Le sei auto senza il valore della potenza sono mostrate due volte: punti vuoti nel riempimento con la media 104.47, e punti pieni nel riempimento EM sulla retta. Le barre si estendono fino a una deviazione standard condizionale $\tau = 19.32$ sopra e sotto ogni riempimento EM.
:::

La matrice $J$ del teorema dà il tasso. Il suo elemento in alto a sinistra è $\frac{m}{n} = 0.0151$, la quota di valori mancanti di $y$. Il suo autovalore massimo è 0.0209. Il rapporto tra errori successivi in $\beta$ tende a questo valore. Con metà dei valori di $y$ mancanti, l'errore in $\tau^2$ si ridurrebbe solo del fattore $\frac12$ a ogni passo.

::: check chk:gmm-missing
1. Perché EM per questo modello non cambia mai $\mu_x$ e $\sigma_{xx}$ dopo il primo passo?
2. Per Auto MPG, cosa aggiunge EM alla somma dei quadrati dei riempimenti, e perché?
3. Un insieme di dati ha il 40 per cento dei valori di $y$ mancanti. Di quanto si riduce approssimativamente l'errore in $\tau^2$ a ogni passo vicino al limite?
:::

## Legame: EM ed entropia relativa {#sec:gmm-link-p3 link=P3}

Le dimostrazioni della @sec:gmm-em usavano somme su un insieme finito di valori latenti. Con l'entropia relativa di P3, l'identità $\ell(\theta) - F(q, \theta) = D(q \,\|\, f(\cdot \mid x; \theta))$ vale per qualsiasi variabile latente, discreta, continua o mista, e la dimostrazione dell'ascesa è la stessa.
