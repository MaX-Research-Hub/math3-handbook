---
title: Quando le ipotesi non valgono
source: content/P2-statistics/12-normal-linear-model/09-nlm-robustness.md
source_hash: "7b274594"
translator: agent
reviewed_by: ""
---

Il modello lineare normale fa tre ipotesi sugli errori: media 0, covarianza $\sigma^2 I_n$ e legge normale. Gli errori reali non sono quasi mai esattamente normali e le loro varianze sono spesso diverse. Questa sezione ordina i risultati del capitolo secondo le ipotesi che richiedono e dà un rimedio per il caso di varianze diverse.

## Senza normalità

Il teorema di Gauss e Markov e i momenti del @thm:ols-moments richiedono solo le prime due ipotesi. Quindi, senza normalità, $\hat{\boldsymbol{\beta}}$ è comunque non distorto con covarianza $\sigma^2(X^{\mathsf T}X)^{-1}$, è comunque il miglior stimatore lineare non distorto e $s^2$ è comunque non distorto. Quello che non vale più è la legge esatta: $\frac{\operatorname{RSS}}{\sigma^2}$ non è più $\chi^2(n - p)$, $\hat{\boldsymbol{\beta}}$ non è più normale e la statistica $F$ non ha più legge $F(q, n - p)$.

Per campioni grandi la legge esatta riappare come limite. Lo stimatore $\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} = G X^{\mathsf T}\boldsymbol{\varepsilon}$ è una somma pesata degli errori indipendenti e un teorema del limite centrale rende la sua legge quasi normale quando nessun peso domina gli altri. I pesi sono misurati dai [[hat-value|valori di leva]] $h_{ii}$.

::: proposition prop:nlm-large-sample (Il test F in campioni grandi) {lean="none: needs the central limit theorem for triangular arrays in several dimensions; Mathlib does not have it"}
Supponi che gli errori siano i.i.d. con media 0 e varianza finita $\sigma^2$, e che il disegno vari con $n$ in modo che $\max_i h_{ii} \to 0$ per $n \to \infty$, con $p$ e $C$ fissati. Allora sotto $H_0 : C\boldsymbol{\beta} = \mathbf{0}$, la statistica $qF$ converge in legge a $\chi^2(q)$, e il test $F$ di livello $\alpha$ ha probabilità di rifiuto che tende ad $\alpha$.
:::

Non dimostriamo la proposizione qui. La dimostrazione usa il teorema del limite centrale di Lindeberg per le somme pesate $\mathbf{a}^{\mathsf T}X^{\mathsf T}\boldsymbol{\varepsilon}$ e la legge dei grandi numeri per $s^2$. P7, *Statistica matematica*, dà la dimostrazione. La condizione sui valori di leva è necessaria. Se un'osservazione ha sempre un valore di leva vicino a 1, il suo errore ha un peso grande nella stima. La legge della stima resta vicina alla legge di quell'errore, qualunque sia $n$.

Poiché $qF(q, m)$ tende a $\chi^2(q)$ per $m \to \infty$, i punti $F$ e i punti chi-quadrato coincidono in campioni grandi. Il test $F$ è esatto sotto normalità e quasi corretto senza, quindi è la scelta sicura in tutti e due i casi.

## Varianze diverse

Ora supponi che gli errori siano indipendenti con media 0 e varianze $\sigma_1^2, \dots, \sigma_n^2$, che possono essere diverse. Questo si chiama **eteroschedasticità**. Per l'@eq:nlm-ols-wrong-cov con $\sigma^2V = \operatorname{diag}(\sigma_i^2)$, la covarianza di $\hat{\boldsymbol{\beta}}$ è
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = G\Big(\sum_{i=1}^n \sigma_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\Big)G , \qquad G = (X^{\mathsf T}X)^{-1} . $$ {#eq:nlm-sandwich-true}
La stima classica $s^2G$ suppone che tutti i $\sigma_i^2$ siano uguali e può essere troppo piccola o troppo grande. Se le varianze fossero note, si applicherebbe il @thm:nlm-aitken. Quando non lo sono, possiamo comunque stimare l'@eq:nlm-sandwich-true. La formula ha la matrice $G$ su tutti e due i lati di una parte centrale, e questo dà il nome allo stimatore qui sotto.

::: proposition prop:nlm-sandwich (Lo stimatore sandwich)
Siano gli errori indipendenti con media 0 e varianze $\sigma_i^2$, e sia $\mathbf{e} = (I - H)\mathbf{Y}$ il vettore dei residui.

1. $E\,e_i^2 = (1 - h_{ii})^2\sigma_i^2 + \sum_{j \ne i} h_{ij}^2\sigma_j^2$. Se tutti i $\sigma_j^2 = \sigma^2$, questa media vale $(1 - h_{ii})\sigma^2$.
2. Lo **stimatore sandwich** $\hat V = G\big(\sum_i e_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\big)G$ dell'@eq:nlm-sandwich-true soddisfa
$$ E\hat V = G\Big(\sum_{i=1}^n E(e_i^2)\,\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\Big)G . $$
:::

::: proof
1. Poiché $(I - H)X = 0$, si ha $\mathbf{e} = (I - H)\boldsymbol{\varepsilon}$, quindi $e_i = \sum_j(\delta_{ij} - h_{ij})\varepsilon_j$, dove $\delta_{ij}$ vale 1 per $i = j$ e 0 altrimenti. Gli $\varepsilon_j$ sono indipendenti con media 0, quindi $E\,e_i^2 = \sum_j(\delta_{ij} - h_{ij})^2\sigma_j^2$, che è la formula. Con varianze uguali si ha $\sigma^2(1 - 2h_{ii} + \sum_j h_{ij}^2) = \sigma^2(1 - h_{ii})$, perché $\sum_j h_{ij}^2 = (H^2)_{ii} = h_{ii}$.
2. La matrice $\hat V$ è lineare nei numeri $e_i^2$, con coefficienti matriciali fissi. Prendi la media di ogni termine.
:::

::: lean prop:nlm-sandwich
:::

Quando tutti gli $h_{ij}$ sono piccoli, $E\,e_i^2$ è vicino a $\sigma_i^2$ e $\hat V$ è in media vicino al valore vero. Sotto le condizioni della @prop:nlm-large-sample con varianze diverse ma limitate, gli intervalli $\hat\beta_j \pm z_{\alpha/2}\sqrt{\hat V_{jj}}$ hanno copertura vicina a $1 - \alpha$ per $n$ grande, comunque siano fatte le varianze. Halbert White dimostrò un risultato di questo tipo nel 1980 e ne ricavò un test per scoprire varianze diverse [@white1980].

::: example ex:nlm-spring-sandwich (Errori standard sandwich per la molla)
I residui della molla sono $\mathbf{e} = (-0.2, -0.1, 1.0, -0.9, 0.2)$, con valori di leva $0.6, 0.3, 0.2, 0.3, 0.6$. La matrice centrale è $\sum_i e_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T} = \begin{pmatrix} 1.9 & 6.5 \\ 6.5 & 23.04 \end{pmatrix}$ e
$$ \hat V = \begin{pmatrix} 0.0826 & -0.0302 \\ -0.0302 & 0.0114 \end{pmatrix} . $$
Gli errori standard sandwich sono $0.287$ e $0.107$, contro i valori classici $0.835$ e $0.252$. Sono molto più piccoli qui perché i due residui grandi sono in $x = 3$ e $x = 4$, vicino al centro, dove spostano poco la pendenza. I due punti estremi hanno valore di leva $0.6$ e i loro residui sono ridotti in media del fattore $1 - h_{ii} = 0.4$.
:::

La @fig:nlm-sandwich mostra i due lati della questione. Le varianze diverse rendono sbagliato l'intervallo classico per ogni dimensione del campione, e avere più dati non aiuta. L'intervallo sandwich è corretto in campioni grandi, ma in campioni piccoli è troppo corto, come ha mostrato l'esempio.

::: figure fig:nlm-sandwich {fig=p2-nlm-sandwich width=1}
La copertura dell'intervallo $t$ nominale al 95% per la pendenza con varianze diverse, in funzione della dimensione del campione, da 4000 simulazioni per ogni $n$ (seme 3). Il disegno ha $x_i = \frac{i - 0.5}{n}$ su $(0, 1)$, la media $1 + 2x$ e la deviazione standard dell'errore $0.1 + 2x^2$, che è massima all'estremo destro. L'intervallo classico resta vicino all'89% per ogni $n$. L'intervallo sandwich è peggiore per $n = 10$ e si avvicina al 95% al crescere di $n$.
:::

::: pitfall pit:nlm-sandwich-small-n (Gli errori standard sandwich sono troppo piccoli in campioni piccoli)
Per la parte 1 della @prop:nlm-sandwich, i residui nei punti con valori di leva grandi sono ridotti, quindi lo stimatore sandwich è distorto verso il basso. Con $n = 10$ o 20 la distorsione è grande e gli intervalli coprono meno spesso di quanto dichiarano. I programmi offrono correzioni che dividono $e_i^2$ per $1 - h_{ii}$ o moltiplicano $\hat V$ per $\frac{n}{n - p}$; usa una di queste in campioni piccoli e non fidarti di nessuna versione quando un valore di leva è vicino a 1.
:::

::: check chk:nlm-robustness
1. Quali risultati di questo capitolo valgono senza errori normali e quali no?
2. Un disegno di $n = 100$ righe ha un valore di leva uguale a $0.9$. La @prop:nlm-large-sample protegge il test $F$?
3. Nell'@ex:nlm-spring-sandwich, calcola $E\,e_1^2$ con varianze uguali.
:::
