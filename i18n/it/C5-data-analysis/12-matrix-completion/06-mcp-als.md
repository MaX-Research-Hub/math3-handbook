---
title: Minimi quadrati alternati
source: content/C5-data-analysis/12-matrix-completion/06-mcp-als.md
source_hash: "3b8b23ec"
translator: agent
reviewed_by: ""
---

Soft-impute richiede una SVD a ogni passo e conserva la matrice completa $Z$. Un servizio di film ha milioni di utenti e questo è troppo. Una matrice di rango $k$ è $U V^{\mathsf T}$ e i fattori contengono solo $(m + n) k$ numeri. La forma variazionale @eq:mcp-variational ci dice quale penalità applicare a essi.

## La funzione obiettivo

::: definition def:mcp-als (Minimi quadrati alternati)
Siano $Y$, $\Omega$ e $\lambda > 0$ come nell'@eq:mcp-objective, e $k \ge 1$. Per $U \in \mathbb{R}^{m \times k}$ e $V \in \mathbb{R}^{n \times k}$ sia
$$ F(U, V) = \tfrac12 \lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F^2 + \tfrac{\lambda}{2} \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) . $$ {#eq:mcp-als}
I **minimi quadrati alternati**, o **ALS**, parte da $V_0$ e ripete: $U_{t+1}$ minimizza $F(\cdot, V_t)$, poi $V_{t+1}$ minimizza $F(U_{t+1}, \cdot)$.
:::

::: lean def:mcp-als
:::

A $V$ fissata, la funzione $F(U, V)$ è una somma sulle righe di $U$. Sia $\Omega_i = \{ j : (i, j) \in \Omega \}$, siano $V_i$ le righe $j \in \Omega_i$ di $V$ e siano $y_i$ gli elementi $Y_{ij}$, $j \in \Omega_i$.

::: proposition prop:mcp-als-ridge (Ogni riga è una regressione ridge)
A $V$ fissata, il punto di minimo di $F(\cdot, V)$ è unico e la sua riga $i$ è
$$ u_i = (V_i^{\mathsf T} V_i + \lambda I)^{-1} V_i^{\mathsf T} y_i , $$
la regressione ridge di $y_i$ sulle righe di $V_i$ con la penalità $\lambda$. Lo stesso vale per $V$ con $U$ fissata, con le colonne di $Y$ al posto delle righe.
:::

::: lean prop:mcp-als-ridge
:::

La dimostrazione è nell'@exr:mcp-als-ridge. La regressione ridge è la @prop:ols-ridge-svd di P2 e il Capitolo 4 di questo volume la studia. Una riga senza campioni ha $u_i = 0$.

::: algorithm alg:mcp-als (Minimi quadrati alternati)
In ingresso: $Y$ e la maschera di $\Omega$, $k$, $\lambda > 0$, una matrice iniziale $V_0 \in \mathbb{R}^{n \times k}$ e il numero di passi $T$.
1. ripeti $T$ volte:
2. per ogni riga $i$: risolvi $(V_i^{\mathsf T} V_i + \lambda I) u_i = V_i^{\mathsf T} y_i$ con la fattorizzazione di Cholesky
3. per ogni colonna $j$: risolvi $(U_j^{\mathsf T} U_j + \lambda I) v_j = U_j^{\mathsf T} y^j$, con $U_j$ le righe $i$ di $U$ con $(i, j) \in \Omega$ e $y^j$ gli elementi osservati della colonna $j$
4. restituisci $U$ e $V$, e la stima $U V^{\mathsf T}$
:::

Un passo costa circa $|\Omega| k^2 + (m + n) k^3$ operazioni. Le righe sono indipendenti, quindi il lavoro si distribuisce su molte macchine. La funzione `ALS` del pacchetto `complete` segue l'algoritmo e `RidgeRows` esegue il passo 2.

## Il legame con la norma nucleare

::: theorem thm:mcp-als-descent (ALS diminuisce la funzione obiettivo)
Sia $f$ la funzione dell'@eq:mcp-objective con la stessa $\lambda$. Allora:

1. $F(U_{t+1}, V_{t+1}) \le F(U_{t+1}, V_t) \le F(U_t, V_t)$ per ogni $t \ge 1$, dove $U_t$ e $V_t$ sono i fattori dopo il passo $t$ a partire da $V_0$, quindi $F(U_t, V_t)$ converge;
2. $F(U, V) \ge f(U V^{\mathsf T}) \ge f^*$ per ogni $U$ e $V$;
3. se un punto di minimo $\hat Z$ di $f$ ha $\operatorname{rank} \hat Z \le k$, allora il valore minimo di $F$ è $f^*$ e i fattori di $\hat Z$ nel @thm:mcp-variational lo raggiungono.
:::

::: proof
Punto 1: ogni semipasso minimizza $F$ su un fattore con l'altro fissato, quindi non aumenta $F$, e $F \ge 0$. Punto 2: la dimostrazione del @thm:mcp-variational mostra che $\lVert U V^{\mathsf T} \rVert_* \le \frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$ per ogni $U$ e $V$, quindi $F(U, V) \ge f(U V^{\mathsf T})$. Punto 3: per $U = [U_z \Sigma^{1/2}, 0]$ e $V = [V_z \Sigma^{1/2}, 0]$ dalla SVD di $\hat Z$, vale l'uguaglianza nell'@eq:mcp-variational, quindi $F(U, V) = f(\hat Z) = f^*$.
:::

::: lean thm:mcp-als-descent
:::

Quindi per $k$ almeno pari al rango della soluzione, il problema nei fattori ha lo stesso valore minimo del problema convesso. Ma $F$ non è convessa e ALS può fermarsi in un punto che non è un punto di minimo. Ge, Lee e Ma hanno studiato una matrice simmetrica $d \times d$, $M = Z Z^{\mathsf T}$ di rango $r$ e numero di condizionamento $\kappa$, con incoerenza $\mu$. Adattano $U U^{\mathsf T}$ ai campioni, con $U$ a $r$ colonne e una penalità sulle righe di $U$ di norma grande. Ogni elemento è osservato in modo indipendente con probabilità $p$ dell'ordine di un polinomio in $\mu$, $r$ e $\kappa$ moltiplicato per $\log^2 d / d$. Hanno dimostrato che allora ogni minimo locale è un minimo globale, con alta probabilità [@ge2016]. Quindi i metodi locali non restano bloccati lì, anche se nulla in questo capitolo lo dimostra per $F$.

La @fig:mcp-als esegue ALS sulle cifre centrate con $f = \frac12$ e $\lambda_3 = 105.90$, dove soft-impute fornisce una soluzione di rango 16 e $f^* = 406745.80$. Le 20 inizializzazioni $V_0$ contengono numeri normali standard dei semi da 1 a 20. Con $k = 12$ ogni esecuzione si ferma a un divario $F - f^*$ vicino a 362.7: i fattori hanno troppo poche colonne per la soluzione di rango 16. Con $k = 16$ il divario dopo 100 passi è compreso tra circa $10^{-7}$ e $2.9$, poiché alcune esecuzioni restano più a lungo su un altopiano. Con $k = 20$ è compreso tra $3.6 \times 10^{-3}$ e $8.7 \times 10^{-3}$.

::: figure fig:mcp-als {fig=c5-mcp-als width=0.85}
Lo scarto $F(U_t, V_t) - f^*$ dei minimi quadrati alternati sulle cifre centrate con $f = \frac12$ e $\lambda = 105.90$, con $k = 12$, 16 e 20 colonne, ciascuno a partire da 20 matrici iniziali casuali, su scala logaritmica.
:::

::: check chk:mcp-als
1. A $V$ fissata, quanto vale $u_i$ quando la riga $i$ non ha campioni?
2. Dimostra dall'@eq:mcp-variational che $F(U, V) \ge f(U V^{\mathsf T})$.
3. Quanti numeri contengono i fattori delle cifre per $k = 16$, rispetto ai 115008 elementi?
:::
