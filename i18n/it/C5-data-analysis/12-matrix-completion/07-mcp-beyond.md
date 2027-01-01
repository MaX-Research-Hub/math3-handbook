---
title: Oltre il completamento
source: content/C5-data-analysis/12-matrix-completion/07-mcp-beyond.md
source_hash: "59745296"
translator: agent
reviewed_by: ""
---

La norma nucleare sa anche separare una matrice di rango basso da errori grossolani. Questa sezione enuncia tale risultato e indica i metodi e i volumi che approfondiscono l'argomento.

## Rango basso più sparsità

Un sensore difettoso o un pixel che satura produce un elemento sbagliato di una grande quantità. Un solo elemento di questo tipo può allontanare molto le componenti principali, come ha mostrato la @sec:eym-beyond. Supponi che $M = L_0 + S_0$, con $L_0$ di rango basso e $S_0$ sparsa, e che non conosciamo né le posizioni né i valori degli errori. L'**analisi delle componenti principali robusta**, o **PCA robusta**, ricostruisce $L_0$ e $S_0$ a partire da $M$. L'**inseguimento delle componenti principali** (principal component pursuit) risolve
$$ \text{minimizza } \lVert L \rVert_* + \lambda \lVert S \rVert_1 \quad \text{con il vincolo} \quad L + S = M , $$ {#eq:mcp-pcp}
dove $\lVert S \rVert_1 = \sum_{ij} |S_{ij}|$. Le due norme sono i sostituti convessi del rango e del numero di elementi non nulli.

Il problema chiede più del completamento: nel completamento si sa quali elementi mancano, mentre qui gli elementi sbagliati sono ignoti. Una matrice che è sia di rango basso sia sparsa, come $e_1 e_1^{\mathsf T}$, si può spezzare in due modi, quindi serve di nuovo l'incoerenza. Il risultato seguente è dovuto a Candès, Li, Ma e Wright. Lo enunciamo senza dimostrazione.

::: proposition prop:mcp-rpca (Recupero esatto con inseguimento delle componenti principali) {lean="none: the proof of Candes, Li, Ma and Wright builds a dual certificate by golfing with concentration inequalities for random matrices, which Mathlib does not have"}
Sia $L_0 \in \mathbb{R}^{n \times n}$ di rango $r$ e con SVD compatta $U \Sigma V^{\mathsf T}$, con spazi delle colonne e delle righe di coerenza al più $\mu$ e $\lVert U V^{\mathsf T} \rVert_\infty \le \sqrt{\mu r} / n$. Sia il supporto di $S_0$ scelto uniformemente tra gli insiemi di $s$ posizioni, con segni fissati in anticipo o casuali. Esistono costanti $c, \rho_r, \rho_s > 0$ tali che, se $r \le \rho_r n \mu^{-1} (\log n)^{-2}$ e $s \le \rho_s n^2$, allora con probabilità almeno $1 - c n^{-10}$ l'unica soluzione dell'@eq:mcp-pcp con $\lambda = 1 / \sqrt n$ è $(L_0, S_0)$ [@candes2011].
:::

Il valore di $\lambda$ non richiede taratura e una frazione costante degli elementi può essere sbagliata. Il problema è risolto dal metodo delle direzioni alternate della @def:prox-admm. Con moltiplicatore $W$ e passo $\rho > 0$, un ciclo è
$$ L \leftarrow \mathcal{D}_{1/\rho}(M - S + W / \rho) , \qquad S \leftarrow S_{\lambda / \rho}(M - L + W / \rho) , \qquad W \leftarrow W + \rho (M - L - S) , $$
con soglia sui valori singolari per $L$ e sugli elementi per $S$. La funzione `RPCA` del pacchetto `complete` usa $\rho = n^2 / (4 \lVert M \rVert_1)$ e si ferma quando $\lVert M - L - S \rVert_F \le 10^{-7} \lVert M \rVert_F$.

La @fig:mcp-rpca mostra un esempio simulato. $L_0 = A B^{\mathsf T}$ è $30 \times 30$ di rango 2, con $A$ e $B$ a elementi normali standard del seme 21. Ciascun elemento di $S_0$ vale $\pm 10$ con probabilità $0.1$, secondo i numeri uniformi del seme 22, e 86 elementi sono sbagliati. Dopo 41 cicli entrambe le parti hanno errori relativi inferiori a $10^{-6}$, $L$ ha rango 2 e $S$ ha il supporto di $S_0$. Con probabilità $0.15$, 143 elementi sono sbagliati. Il metodo trova comunque entrambe le parti con errori relativi inferiori a $10^{-5}$, ma richiede 629 cicli.

::: figure fig:mcp-rpca {fig=c5-mcp-rpca width=0.95}
PCA robusta simulata: $M = L_0 + S_0$ con $L_0$ di rango 2 e 86 elementi di $S_0$ uguali a $\pm 10$, e le parti $L$ e $S$ dell'inseguimento delle componenti principali. Il blu indica i valori positivi e l'arancione i valori negativi.
:::

## Altre direzioni

Le maschere di questo capitolo nascondono gli elementi in modo completamente casuale. Per le valutazioni di un servizio di film non è così, poiché gli utenti valutano i film che si aspettano di gradire. Le valutazioni mancano quindi non a caso nel senso della @def:dmx-missing-mechanisms, e il modello uniforme del @thm:mcp-recovery non vale. Un modello della probabilità che un elemento sia osservato può ponderare i campioni e correggere una parte della distorsione.

La fattorizzazione in matrici non negative scrive una matrice a elementi non negativi come $W H$ con $W \ge 0$ e $H \ge 0$ elemento per elemento. Nelle immagini, le colonne di $W$ sono parti, come i tratti di una cifra, e non configurazioni con segno come nelle componenti principali. Il vincolo rende il problema più difficile e nessuna versione rilassata convessa di questo capitolo si applica.

Il volume C12 Matematica dell'apprendimento automatico tratta le fattorizzazioni come modelli che apprendono e si chiede quando la discesa del gradiente su $U V^{\mathsf T}$ preferisca soluzioni di norma nucleare bassa senza alcuna penalizzazione. Il volume C26 Algebra lineare numerica randomizzata sostituisce la SVD completa in ogni passo di soft-impute con la SVD randomizzata della @prop:svdc-randomized [@halko2011]. Questo metodo richiede solo prodotti con $P_\Omega(Y) + P_{\Omega^\perp}(Z) = P_\Omega(Y - Z) + Z$, una matrice sparsa più i fattori di $Z$.

::: check chk:mcp-beyond
1. Perché l'inseguimento delle componenti principali non può distinguere $L_0 = e_1 e_1^{\mathsf T}$, $S_0 = 0$ da $L_0 = 0$, $S_0 = e_1 e_1^{\mathsf T}$?
2. Che cosa fa il passo per $S$ a un elemento di $M - L + W / \rho$ con valore assoluto inferiore a $\lambda / \rho$?
3. Ciascun elemento di $S_0$ nella @fig:mcp-rpca è sbagliato con probabilità $0.1$. Quanti elementi sbagliati ti aspetti e quanti ce ne sono?
:::
