---
title: Misture finite
source: content/C5-data-analysis/08-mixture-models/02-gmm-mixtures.md
source_hash: "cf7aba61"
translator: agent
reviewed_by: ""
---

## Misture e variabili latenti

::: definition def:gmm-mixture (Mistura finita)
Siano $f_1, \dots, f_k$ densità su $\mathbb{R}^p$ e siano $\pi_1, \dots, \pi_k \ge 0$ con $\pi_1 + \dots + \pi_k = 1$. La densità
$$ f(x) = \sum_{j=1}^{k} \pi_j f_j(x) $$ {#eq:gmm-mixture}
è una **mistura finita** con componenti $f_j$ e pesi $\pi_j$. Un **modello mistura** è una famiglia di tali densità in cui ciascuna $f_j$ varia in una famiglia parametrica.
:::

::: lean def:gmm-mixture
:::

Una mistura è la legge di un esperimento a due stadi. Innanzitutto si estrae un'etichetta $z \in \{1, \dots, k\}$ con $P(z = j) = \pi_j$. Poi si estrae $x$ da $f_z$. La coppia $(x, z)$ ha densità congiunta $\pi_z f_z(x)$ e sommando su $z$ si ottiene l'@eq:gmm-mixture come [[marginal-distribution|densità marginale]] di $x$. L'etichetta è una **variabile latente**: fa parte del modello e non è osservata.

::: definition def:gmm-gaussian-mixture (Mistura gaussiana)
Una **mistura gaussiana** con $k$ componenti su $\mathbb{R}^p$ ha densità
$$ f(x; \theta) = \sum_{j=1}^{k} \pi_j \, f(x; \mu_j, \Sigma_j) , \qquad f(x; \mu, \Sigma) = \frac{\exp\big( -\tfrac12 (x - \mu)^{\mathsf T} \Sigma^{-1} (x - \mu) \big)}{(2\pi)^{p/2} \det(\Sigma)^{1/2}} , $$ {#eq:gmm-density}
con parametro $\theta = (\pi_1, \dots, \pi_k, \mu_1, \dots, \mu_k, \Sigma_1, \dots, \Sigma_k)$, dove ogni $\mu_j \in \mathbb{R}^p$ e ogni $\Sigma_j$ è simmetrica e [[positive-definite|definita positiva]]. La famiglia di queste densità è il **modello mistura gaussiana**.
:::

::: lean def:gmm-gaussian-mixture
:::

L'esponente nell'@eq:gmm-density è $-\frac12$ volte la distanza di [[mahalanobis-distance|Mahalanobis]] al quadrato di $x$ da $\mu_j$ rispetto a $\Sigma_j$, come nella @def:dmx-mahalanobis. Gli insiemi di livello di ciascuna componente sono ellissoidi. Il modello ha
$$ d = (k - 1) + kp + k \, \frac{p(p+1)}{2} $$ {#eq:gmm-params}
parametri liberi: $k - 1$ pesi, $k$ medie e $k$ matrici simmetriche. Per $p = 2$ e $k = 2$ si ha $d = 11$.

Assegnato un campione $x_1, \dots, x_n$, la log-verosimiglianza è
$$ \ell(\theta) = \sum_{i=1}^{n} \log \sum_{j=1}^{k} \pi_j \, f(x_i; \mu_j, \Sigma_j) . $$ {#eq:gmm-loglik}
Il logaritmo di una somma non si spezza e le equazioni del punto critico accoppiano tutti i parametri, senza soluzione in forma chiusa.

## Scambio di etichette

L'ordine delle componenti è arbitrario. Per una permutazione $\sigma$ di $\{1, \dots, k\}$ si indichi con $\theta^\sigma$ il parametro con pesi $\pi_{\sigma(j)}$, medie $\mu_{\sigma(j)}$ e covarianze $\Sigma_{\sigma(j)}$.

::: proposition prop:gmm-label-switching (Scambio di etichette)
Per ogni permutazione $\sigma$, $f(x; \theta^\sigma) = f(x; \theta)$ per ogni $x$, quindi $\ell(\theta^\sigma) = \ell(\theta)$. Se le coppie $(\mu_j, \Sigma_j)$ sono distinte, i $k!$ parametri $\theta^\sigma$ sono distinti. Quindi ogni punto di massimo di $\ell$ con componenti distinte è uno di almeno $k!$ punti di massimo.
:::

::: proof
La somma nell'@eq:gmm-density non dipende dall'ordine dei suoi termini, quindi la densità è la stessa. La log-verosimiglianza è una funzione della densità nei punti del campione, quindi è anch'essa la stessa. Se $\sigma \ne \tau$, esiste un $j$ tale che $\sigma(j) \ne \tau(j)$ e allora la $j$-esima componente di $\theta^\sigma$ differisce da quella di $\theta^\tau$, perché le coppie sono distinte.
:::

::: lean prop:gmm-label-switching
:::

Questo è lo **scambio di etichette**. Non è un problema per una singola stima. Conta quando si confrontano più stime o se ne fa la media: la componente 1 di un'esecuzione può essere la componente 2 di un'altra.

Una componente di peso 0, oppure due componenti uguali, danno anch'esse densità uguali. Un teorema di Yakowitz e Spragins afferma che non esistono altri casi [@yakowitz1968]. Due misture gaussiane con pesi positivi, componenti distinte e la stessa densità hanno le stesse componenti e gli stessi pesi, a meno dell'ordine [@mclachlan2000]. Quindi il modello è [[identifiable-model|identificabile]] a meno dell'ordine delle sue componenti.

## La verosimiglianza non è limitata

::: theorem thm:gmm-unbounded (La verosimiglianza di una mistura gaussiana non è limitata)
Sia $k \ge 2$ e siano $x_1, \dots, x_n \in \mathbb{R}^p$.

1. La log-verosimiglianza dell'@eq:gmm-loglik non è limitata superiormente sui parametri della @def:gmm-gaussian-mixture.
2. Sia $\varepsilon > 0$. Sui parametri per cui ogni [[eigenvalue|autovalore]] di ogni $\Sigma_j$ è almeno $\varepsilon$, si ha $\ell(\theta) \le -\frac{np}{2} \log(2\pi\varepsilon)$.
:::

::: proof
Per la parte 1, fissati un $\mu_1$ e una qualsiasi $\Sigma_1$ definita positiva, poni $\pi_1 = \pi_2 = \frac12$ e $\pi_j = 0$ per $j > 2$, e poni $\mu_2 = x_1$ e $\Sigma_2 = s^2 I$ con $s > 0$. Ogni termine della somma interna nell'@eq:gmm-loglik è almeno 0. Per $i \ge 2$ si mantiene il primo termine: $f(x_i; \theta) \ge \frac12 f(x_i; \mu_1, \Sigma_1)$. Per $i = 1$ si mantiene il secondo termine, dove l'esponente è 0:
$$ f(x_1; \theta) \ge \tfrac12 \, (2\pi s^2)^{-p/2} . $$
Quindi $\ell(\theta) \ge c - p \log s$, dove $c$ non dipende da $s$. Per $s \to 0$ il secondo membro tende a $+\infty$.

Per la parte 2, sia $\Sigma$ una matrice con tutti gli autovalori almeno $\varepsilon$. Allora $\det \Sigma \ge \varepsilon^p$, poiché il determinante è il prodotto degli autovalori, e l'esponente nell'@eq:gmm-density è al più 0, poiché $\Sigma^{-1}$ è definita positiva. Quindi $f(x; \mu, \Sigma) \le (2\pi\varepsilon)^{-p/2}$. La densità della mistura è una media di questi valori con pesi $\pi_j$, quindi vale per essa la stessa maggiorazione. Si prendono i logaritmi e si somma sugli $n$ punti.
:::

::: lean thm:gmm-unbounded
:::

La @fig:gmm-unbounded mostra la parte 1 sui tempi di attesa. Il primo tempo di attesa è di 80 minuti e 13 tempi di attesa sono esattamente 80, poiché i tempi di attesa sono registrati in minuti interi. Ognuno dei 13 guadagna $-\log s$, quindi la curva sale di $13 \log 10 \approx 29.93$ per ogni fattore 10 in $s$.

::: figure fig:gmm-unbounded {fig=c5-gmm-unbounded width=0.85}
(La log-verosimiglianza delle attese per la mistura $\frac12 \mathcal{N}(72.31, 13.87^2) + \frac12 \mathcal{N}(80, s^2)$ in funzione di $s$ su scala logaritmica. Il valore minimo, $-1362.98$, si ha vicino a $s = 0.26$ e poi la log-verosimiglianza cresce senza limite per $s \to 0$. La linea tratteggiata è la log-verosimiglianza $-1157.54$ dell'adattamento della @sec:gmm-opening, che la curva raggiunge per $s = 3.3 \cdot 10^{-8}$.)
:::

Un picco su un singolo punto è un modello inadeguato per dati arrotondati a minuti interi. Si può porre una soglia minima agli autovalori, come nella parte 2, aggiungere una legge a priori che penalizzi le varianze piccole, oppure avviare EM lontano dai picchi. In questo capitolo si usano la prima e la terza di queste strategie. Ogni adattamento impone agli autovalori la soglia minima $\varepsilon = 10^{-6}$. Negli adattamenti riportati nel testo la soglia non interviene. L'@exr:gmm-waits-bic ne mostra uno in cui interviene, e la @sec:gmm-convergence scarta gli adattamenti di questo tipo.

## Responsabilità

::: definition def:gmm-responsibility (Responsabilità)
Per la mistura dell'@eq:gmm-mixture e un punto $x$ con $f(x) > 0$, la **responsabilità** della componente $j$ per $x$ è
$$ \gamma_j(x) = P(z = j \mid x) = \frac{\pi_j f_j(x)}{\sum_{l=1}^{k} \pi_l f_l(x)} . $$ {#eq:gmm-responsibility}
Per un campione si scrive $\gamma_{ij} = \gamma_j(x_i)$ e $N_j = \sum_{i=1}^n \gamma_{ij}$ per il conteggio morbido della componente $j$.
:::

::: lean def:gmm-responsibility
:::

Le responsabilità di un punto sono almeno 0 e hanno somma 1, quindi formano un'etichetta morbida. L'etichetta con la responsabilità massima dà un clustering rigido. Dei 299 tempi di attesa, 19 hanno entrambe le responsabilità comprese tra 0.1 e 0.9.

::: check chk:gmm-mixtures
1. Quanti parametri liberi ha una mistura gaussiana con $k = 3$ componenti in $p = 2$ dimensioni?
2. Nella dimostrazione del @thm:gmm-unbounded, perché si possono eliminare tutti i termini della somma interna tranne uno?
3. Una componente ha peso 0.5 e covarianza $\varepsilon I$ in $p = 2$. Qual è il valore massimo che la sua parte $\pi_j f(x; \mu_j, \Sigma_j)$ può assumere?
:::
