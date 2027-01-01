---
title: Soluzioni
source: content/C5-data-analysis/06-model-selection/solutions.md
source_hash: "a3a0172f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:msel-opening
1. Maggiore. La media è l'adattamento di grado 0 e le sue colonne sono tra le colonne della retta, quindi la retta ha al massimo lo stesso errore di addestramento.
2. L'adattamento ai minimi quadrati di grado 11 è anche un polinomio di grado al massimo 12. L'adattamento di grado 12 minimizza l'RSS su un insieme che lo contiene.
3. No. Sulle 332 auto di prova con al massimo 200 cavalli, il grado 2 ha errore di prova 19.6 e il grado 12 ha 1786. La curva di grado 12 oscilla anche tra le auto di addestramento.
:::

::: answer chk:msel-bias-variance
1. La distorsione è $-f(x_0)$ e la varianza è 0.
2. $\sigma^2 p / n$, poiché la varianza in $x_i$ è $\sigma^2 \lVert s(x_i) \rVert^2$. Qui $s(x_i)$ è la riga $i$ della matrice cappello $H$, e $\sum_i \lVert s(x_i) \rVert^2 = \operatorname{tr}(H^{\mathsf T} H) = \operatorname{tr} H = p$.
3. Per $k = n$ l'insieme $N_n(x_0)$ contiene tutte le righe, quindi l'adattamento è $\bar y$ in ogni punto, che è l'adattamento ai minimi quadrati sulla colonna costante.
:::

::: answer chk:msel-optimism
1. L'errore di addestramento è 0, $S = I$ ha traccia $n$ e l'ottimismo è $2\sigma^2$: l'errore interno al campione è $E(y^0_i - y_i)^2 = 2\sigma^2$.
2. L'insieme dei coefficienti non nulli dipende da $y$, quindi il lasso non è $Sy$ con una matrice $S$ fissa. Perciò la @prop:msel-smoother-optimism non si applica. L'@exr:msel-stein mostra che per $X = I$ la stima resta corretta in media.
3. Non solo per questo. Un'unità di $\operatorname{tr} S$ aggiunge $2\hat\sigma^2/n = 0.00069$ a $C_p$, e il rumore di $C_p$ tra due modelli simili è maggiore di 0.001.
:::

::: answer chk:msel-criteria
1. Per l'AIC, $-2\ell$ deve calare di più di 2. Per il BIC, di più di $\log 100 = 4.61$.
2. Tutti gli altri termini dell'@eq:msel-gauss-loglik sono gli stessi per tutti i modelli sulle stesse righe. Quindi un modello vince per il proprio RSS solo attraverso $n \log \operatorname{RSS}$, ed è il rapporto tra i valori di RSS a contare, non la loro differenza.
3. No. Le densità di $\log \text{mpg}$ e di mpg differiscono per lo Jacobiano $1/\text{mpg}$, quindi le due log-verosimiglianze sono su scale diverse. Aggiungi $2\sum_i \log y_i$ all'AIC del modello per $\log \text{mpg}$ prima di confrontare.
:::

::: answer chk:msel-cv
1. $9 \cdot 100 = 900$ righe.
2. $\operatorname{tr}(H)/n = p/n$.
3. Le medie e le scale usano le misurazioni di ogni riga nella standardizzazione. Se le righe tenute fuori partecipano, l'adattamento di un blocco dipende da esse, una forma lieve del @pit:msel-select-outside.
:::

::: answer chk:msel-pitfalls
1. I 120 vini tenuti fuori nel primo blocco.
2. All'interno di ogni blocco, le caratteristiche selezionate sono rumore per le righe tenute fuori, qualunque sia $m$. Le etichette delle righe tenute fuori sono indipendenti da tutto ciò che la regola ha visto.
3. Ogni blocco esterno esegue $10 \cdot 20 = 200$ adattamenti e un riadattamento, quindi $5 \cdot 201 = 1005$ adattamenti. La scelta del modello finale su tutte le righe richiede altri 201.
:::

::: answer chk:msel-bootstrap
1. Circa $50(1 - 0.364) = 31.8$ automobili distinte.
2. Nella stima semplice, una riga del campione è il proprio primo vicino, quindi la sua perdita è 0, e circa il 63 per cento delle righe ha perdita 0. In $\widehat{\operatorname{Err}}^{(1)}$ ogni riga è prevista da campioni che non la contengono, quindi non prevede mai sé stessa.
3. No. L'errore di addestramento è 0, quindi $\widehat{\operatorname{Err}}^{(.632)} = 0.632\,\widehat{\operatorname{Err}}^{(1)}$, mentre una stima onesta per questo adattamento è vicina a $\widehat{\operatorname{Err}}^{(1)}$ o superiore. Lo stimatore .632 è troppo piccolo quando l'adattamento presenta un forte sovradattamento.
:::

## Esercizi

::: solution exr:msel-mean-model
L'errore di addestramento è $\frac1n\sum_i (y_i - \bar y)^2 = \frac{n-1}{n} s^2$. Per un nuovo $Y^0$ indipendente dai dati, $Y^0 - \bar y$ ha media 0 e varianza $\tau^2 + \tau^2/n$. Quindi l'errore di prova atteso è $\tau^2(1 + 1/n)$ e l'errore di addestramento atteso è $\tau^2 (n-1)/n$.
:::

::: solution exr:msel-df-ls
$\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T} X)^{-1} X^{\mathsf T} X\big) = \operatorname{tr} I_p = p$, per $\operatorname{tr}(AB) = \operatorname{tr}(BA)$. L'ottimismo è $2 \cdot 20 \cdot 3 / 50 = 2.4$.
:::

::: solution exr:msel-left-out
Ciascuna delle $n$ estrazioni manca la riga con probabilità $1 - 1/n$, quindi la riga viene esclusa con probabilità $(1 - 1/n)^n$. Per $n = 50$ questo dà 0.364 e un campione esclude circa $50 \cdot 0.364 = 18.2$ automobili.
:::

::: solution exr:msel-bias-variance-random
Condiziona su $X^0 = x$. Allora il @thm:msel-bias-variance si applica con $x_0 = x$, poiché $X^0$ è indipendente dai dati di addestramento e da $\varepsilon^0$. L'errore condizionale è $\sigma^2 + b(x)^2 + v(x)$. Prendi la media su $X^0$. Con $X^0$ uniforme sui 201 punti, la media è la media sui punti.
:::

::: solution exr:msel-knn-weights
L'adattamento è lineare con $s_j = w_j$ su $N_k(x_0)$, quindi la sua varianza è $\sigma^2 \sum_j w_j^2$ per l'@eq:msel-smoother-bv. Per la disuguaglianza di Cauchy-Schwarz, $1 = (\sum_j w_j)^2 \le k \sum_j w_j^2$, con uguaglianza esattamente quando tutti i $w_j$ sono uguali. Quindi la varianza minima è $\sigma^2/k$.
:::

::: solution exr:msel-correlated
Ora $\operatorname{Cov}(\hat y_i, y_i) = \sum_j S_{ij} \Sigma_{ji} = (S\Sigma)_{ii}$. La dimostrazione del @thm:msel-optimism usava solo $E\varepsilon_i = 0$ e l'indipendenza di $y^0$ da $y$, e vale con $\operatorname{Var}\varepsilon_i = \Sigma_{ii}$ al posto di $\sigma^2$. Quindi $\omega = 2\operatorname{tr}(S\Sigma)/n$. Se due righe condividono il rumore, $\Sigma_{ij} = \sigma^2$ per quella coppia, e l'ottimismo cresce di $2\sigma^2 (S_{ij} + S_{ji})/n$. Un adattamento che prevede una riga dalla sua gemella sembra migliore sui dati di addestramento di quanto non sia in realtà.
:::

::: solution exr:msel-distinct-once
1. Il numero di estrazioni che prendono la riga ha legge binomiale con $n$ prove e probabilità $1/n$. Quindi è 1 con probabilità $n \cdot \frac1n (1 - 1/n)^{n-1} = (1 - 1/n)^{n-1}$. Questo vale $(1 - 1/n)^n / (1 - 1/n) \to e^{-1}$.
2. La media geometrica degli $n + 1$ numeri è $(1 - 1/n)^{n/(n+1)}$, e la loro media aritmetica è $\frac{1 + n - 1}{n + 1} = \frac{n}{n+1} = 1 - \frac{1}{n+1}$. Quindi $(1 - 1/n)^{n/(n+1)} \le 1 - 1/(n+1)$, e elevando alla potenza $n + 1$ si ottiene $(1 - 1/n)^n \le (1 - 1/(n+1))^{n+1}$.
:::

::: solution exr:msel-gcv-ls
Per i minimi quadrati $S = H$ e $\operatorname{tr} H = p$, quindi $\operatorname{GCV} = \frac{\operatorname{RSS}/n}{(1 - p/n)^2}$. Per $p/n$ piccolo, $(1 - p/n)^{-2} \approx 1 + 2p/n$, e $\operatorname{GCV} \approx \frac{\operatorname{RSS}}{n} + \frac{2p}{n} \cdot \frac{\operatorname{RSS}}{n}$. Questo è $C_p$ con $\hat\sigma^2 = \operatorname{RSS}/n$.
:::

::: solution exr:msel-knn-shortcut
La riga $x_i$ è uno dei $k$ punti in $N_k(x_i)$, con peso $1/k$, quindi $S_{ii} = 1/k$. Allora $\hat y_i = y_i/k + \frac{k-1}{k} m_i$, e
$$ \frac{y_i - \hat y_i}{1 - 1/k} = \frac{\frac{k-1}{k}(y_i - m_i)}{\frac{k-1}{k}} = y_i - m_i . $$
L'adattamento leave-one-out dei $k$ primi vicini in $x_i$ usa gli altri $k$ punti più prossimi, quindi è diverso.
:::

::: solution exr:msel-lean
L'identità è un'identità polinomiale in tre variabili reali, quindi `ring` la dimostra. La dimostrazione è passata con il Mathlib del manuale.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Ring

example (y c m : ℝ) :
    (y - c) ^ 2 = (y - m) ^ 2 + 2 * (y - m) * (m - c) + (m - c) ^ 2 := by
  ring
```
:::

::: solution exr:msel-ridge-cv
Il test `TestRidgeCV` calcola le tre curve. La validazione incrociata a 10 blocchi sceglie $\lambda = 39.8$, con $\operatorname{df}(\lambda) = 10.12$ e un errore di 0.4225. La leave-one-out sceglie $\lambda = 44.7$, con $\operatorname{df}(\lambda) = 10.03$ e un errore di 0.4215. La GCV sceglie $\lambda = 35.5$, con $\operatorname{df}(\lambda) = 10.20$ e un errore di 0.4199, lo stesso peso di $C_p$ nella @sec:msel-optimism. Tutte e tre le scelte hanno un errore di prova di 0.433. La leave-one-out e la GCV usano la standardizzazione su tutti i 1199 vini, che usa solo le misurazioni, e la scelta a 10 blocchi è la stessa con entrambe le standardizzazioni. Con 1199 righe le tre stime sono vicine e scelgono quasi lo stesso adattamento.
:::

::: solution exr:msel-cars-folds
I semi da 1 a 6 e da 8 a 10 scelgono il grado 2. Il seme 7 sceglie il grado 1. Con cinque auto per blocco, una singola auto con un residuo grande può spostare l'errore di un blocco abbastanza da cambiare la scelta tra due gradi vicini. Il test `TestCarsCV` verifica le dieci scelte.
:::

::: solution exr:msel-stein
1. Scrivi $\varphi$ per la densità normale con varianza $\sigma^2$. Fissate le altre coordinate, $\operatorname{Cov}(g_i, y_i) = E[g_i(y)(y_i - \mu_i)]$, e $(y_i - \mu_i)\varphi(y_i - \mu_i) = -\sigma^2 \varphi'(y_i - \mu_i)$. L'integrazione per parti in $y_i$ sposta la derivata su $g_i$; i termini di bordo si annullano perché $g_i$ cresce al più linearmente. Quindi $\operatorname{Cov}(g_i, y_i) = \sigma^2 E[\partial g_i/\partial y_i]$.
2. Per il @thm:msel-optimism, $\omega = \frac{2}{n}\sum_i \operatorname{Cov}(\hat y_i, y_i) = \frac{2\sigma^2}{n} E\sum_i \partial g_i/\partial y_i$. Confronta con $2\sigma^2 \operatorname{df}/n$.
3. La derivata di $S_\lambda(t)$ è 1 per $\lvert t \rvert > \lambda$ e 0 per $\lvert t \rvert < \lambda$. Quindi $\sum_i \partial g_i/\partial y_i$ è il numero di coefficienti non nulli, salvo su un insieme di probabilità 0.
:::

::: solution exr:msel-cp-sigma
1. Se $\mathbf f = X\beta$, allora $y - Hy = (I - H)\varepsilon$, e $E\lVert (I - H)\varepsilon \rVert^2 = \sigma^2 \operatorname{tr}(I - H) = \sigma^2(n - p)$. Il teorema si applica quindi a ogni lisciatore, poiché richiede solo $E\hat\sigma^2 = \sigma^2$.
2. Ora $y - Hy = (I - H)\mathbf f + (I - H)\varepsilon$, e $E\operatorname{RSS} = \lVert (I - H)\mathbf f \rVert^2 + \sigma^2(n - p) > \sigma^2 (n-p)$. Quindi $E\hat\sigma^2 > \sigma^2$, e $C_p$ sovrastima l'errore interno al campione di $2(E\hat\sigma^2 - \sigma^2)\operatorname{tr}(S)/n$. L'eccesso cresce con $\operatorname{tr} S$, quindi $C_p$ favorisce modelli più piccoli.
:::

::: solution exr:msel-sherman-morrison
Poni $h = S_{ii} = x_i^{\mathsf T} A^{-1} x_i$ e $u = A^{-1} x_i$. La formula dà $A_{-i}^{-1} = A^{-1} + u u^{\mathsf T}/(1 - h)$. Quindi
$$ \hat b_{-i} = \Big(A^{-1} + \frac{u u^{\mathsf T}}{1 - h}\Big)(X^{\mathsf T} y - y_i x_i) = \hat b - y_i u + \frac{u\,(\hat y_i - h y_i)}{1 - h} , $$
usando $u^{\mathsf T} X^{\mathsf T} y = x_i^{\mathsf T} \hat b = \hat y_i$ e $u^{\mathsf T} x_i = h$. Allora $x_i^{\mathsf T} \hat b_{-i} = \hat y_i - h y_i + \frac{h(\hat y_i - h y_i)}{1 - h} = \frac{\hat y_i - h y_i}{1 - h}$. Quindi $y_i - x_i^{\mathsf T}\hat b_{-i} = \frac{y_i - h y_i - \hat y_i + h y_i}{1 - h} = \frac{y_i - \hat y_i}{1 - h}$.
:::

::: solution exr:msel-gcv-rotation
1. $\tilde S = W S W^{*} = F U^{\mathsf T} U D U^{\mathsf T} U F^{*} = F D F^{*}$. L'elemento $(j, l)$ di $F D F^{*}$ è $\frac1n \sum_k d_k e^{2\pi \mathrm{i} k(j - l)/n}$, che dipende solo da $j - l$ modulo $n$. Quindi $\tilde S$ è circolante, e i suoi elementi diagonali sono tutti uguali a $\frac1n \sum_k d_k = \operatorname{tr}(S)/n$.
2. $\tilde y - \tilde S\tilde y = W(y - Sy)$, e $W$ è unitaria.
3. La scorciatoia con $\tilde S_{ii} = \operatorname{tr}(S)/n$ dà $\frac1n\sum_i \lvert \tilde y_i - (\tilde S\tilde y)_i \rvert^2 / (1 - \operatorname{tr}(S)/n)^2 = \frac{\lVert y - Sy \rVert^2/n}{(1 - \operatorname{tr}(S)/n)^2}$ per la parte 2. Questa è la GCV. La rotazione distribuisce uniformemente l'influenza di ogni riga, quindi nessuna riga ha un $S_{ii}$ insolitamente grande.
:::

::: solution exr:msel-aic
1. Sviluppa $\ell$ attorno a $\hat\theta$, dove $\nabla\ell(\hat\theta) = 0$: $\ell(\theta_0) \approx \ell(\hat\theta) - \frac12 (\hat\theta - \theta_0)^{\mathsf T} J_n (\hat\theta - \theta_0)$, con $J_n = -\nabla^2 \ell \approx nI$ per la legge dei grandi numeri.
2. $T(\theta) = -2n E\log f_\theta(Z)$ ha gradiente 0 in $\theta_0$, poiché $\theta_0$ minimizza $D(g \,\|\, f_\theta)$, e hessiana $2nI$. Uno sviluppo del secondo ordine dà la tesi.
3. Per la forma a più parametri del @thm:mle-asymptotic-normal nella @sec:mle-asymptotic, $\sqrt n(\hat\theta - \theta_0)$ tende in legge a $N(0, I^{-1})$, quindi $n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$ tende a $\chi^2_p$, con media $p$. Per le parti 1 e 2, le differenze $2\ell(\hat\theta) - 2\ell(\theta_0)$ e $T(\hat\theta) - T(\theta_0)$ differiscono da questa forma per termini che tendono a 0 in probabilità, quindi hanno la stessa legge limite. Per l'ipotesi del @thm:msel-aic le loro medie convergono a $p$, quindi $E[-2\ell(\hat\theta)] = T(\theta_0) - p + o(1)$ e $E\,T(\hat\theta) = T(\theta_0) + p + o(1)$. Sottrai.
4. Ora $\sqrt n(\hat\theta - \theta^*)$ tende a $N(0, J^{-1} K J^{-1})$, e ogni forma quadratica con matrice $J$ ha limite della media $\operatorname{tr}(J \cdot J^{-1} K J^{-1}) = \operatorname{tr}(J^{-1} K)$. In un modello corretto $K = J = I$ e la penalità è di nuovo $2p$.
:::

::: solution exr:msel-ambroise
1. Con migliaia di geni di solo rumore e pochi tessuti, alcuni geni separano per caso le due classi dei tessuti dati. La selezione su tutti i tessuti li trova e separano anche i tessuti tenuti da parte, perché questi tessuti hanno partecipato alla selezione. La @fig:msel-pitfall mostra l'errore che scende a 0.010 con 100 su 1000 caratteristiche.
2. All'interno dei blocchi: per ogni blocco, seleziona i geni e adatta la regola sugli altri tessuti, e conta gli errori sul blocco. Bootstrap: per ogni campione, seleziona i geni e adatta la regola solo sul campione, e misura la regola sui tessuti che il campione omette. Poi combina con l'errore di addestramento con i pesi .632+ di Efron e Tibshirani [@efron1997]. In entrambi i casi, i tessuti tenuti da parte servono solo per contare gli errori.
3. L'etichetta tenuta da parte è indipendente dai geni e da tutte le altre righe, quindi è indipendente dalla previsione $\hat c$. Allora $P(\text{error}) = P(\hat c = 0)P(\text{label} = 1) + P(\hat c = 1)P(\text{label} = 0) = \frac12$.
:::
