---
title: Soglie sui valori singolari
source: content/C5-data-analysis/12-matrix-completion/03-mcp-svt.md
source_hash: "7eeda694"
translator: agent
reviewed_by: ""
---

La soglia morbida $S_\lambda$ della @def:prox-soft-thresholding è l'operatore prossimale di $\lambda$ volte la norma 1. La norma nucleare è la norma 1 dei valori singolari e il suo operatore prossimale applica loro la soglia morbida. Identifichiamo $\mathbb{R}^{m \times n}$ con $\mathbb{R}^{mn}$, così che la norma di Frobenius sia la norma euclidea e l'operatore prossimale della @def:prox-operator si applichi alle matrici.

## L'operatore

::: definition def:mcp-svt (Soglia sui valori singolari)
Sia $A = U \operatorname{diag}(\sigma_1, \dots, \sigma_\nu) V^{\mathsf T}$ una SVD e $\lambda \ge 0$. La **soglia sui valori singolari** di $A$ in $\lambda$, o **SVT**, è
$$ \mathcal{D}_\lambda(A) = U \operatorname{diag}\big( S_\lambda(\sigma_1), \dots, S_\lambda(\sigma_\nu) \big) V^{\mathsf T} , \qquad S_\lambda(\sigma) = \max(\sigma - \lambda, 0) . $$
:::

::: lean def:mcp-svt
:::

Se $\sigma_i = \sigma_{i+1}$, la SVD non è unica, ma entrambi i valori si spostano della stessa quantità, quindi $\mathcal{D}_\lambda(A)$ non dipende dalla scelta. Il suo rango è il numero dei $\sigma_i$ maggiori di $\lambda$, e $\mathcal{D}_\lambda(A) = 0$ quando $\lambda \ge \lVert A \rVert_2$.

::: theorem thm:mcp-svt (L'operatore prossimale della norma nucleare) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no singular value thresholding and no nuclear norm"}
Sia $A \in \mathbb{R}^{m \times n}$ e $\lambda > 0$. Allora $\mathcal{D}_\lambda(A)$ è l'unico punto di minimo di
$$ \tfrac12 \lVert A - Z \rVert_F^2 + \lambda \lVert Z \rVert_* $$ {#eq:mcp-prox}
per $Z \in \mathbb{R}^{m \times n}$. Quindi $\mathcal{D}_\lambda = \operatorname{prox}_{\lambda \lVert \cdot \rVert_*}$.
:::

::: proof
La norma nucleare è una norma, quindi è convessa e continua, e la @prop:prox-well-defined garantisce un punto di minimo. Per la @prop:prox-characterization, $Z$ è il punto di minimo se e solo se $(A - Z) / \lambda \in \partial \lVert Z \rVert_*$. Spezza la SVD di $A$ nei termini con $\sigma_i > \lambda$, raccolti in $U_0 \Sigma_0 V_0^{\mathsf T}$, e negli altri termini $U_1 \Sigma_1 V_1^{\mathsf T}$. Allora $Z = \mathcal{D}_\lambda(A) = U_0 (\Sigma_0 - \lambda I) V_0^{\mathsf T}$ è una SVD compatta di $Z$, e
$$ A - Z = \lambda U_0 V_0^{\mathsf T} + U_1 \Sigma_1 V_1^{\mathsf T} = \lambda \big( U_0 V_0^{\mathsf T} + W \big) , \qquad W = \lambda^{-1} U_1 \Sigma_1 V_1^{\mathsf T} . $$
Le colonne di $U_0$ sono ortogonali a quelle di $U_1$, e quelle di $V_0$ a quelle di $V_1$, quindi $U_0^{\mathsf T} W = 0$ e $W V_0 = 0$. I valori singolari di $W$ sono i $\sigma_i / \lambda \le 1$ del secondo gruppo, quindi $\lVert W \rVert_2 \le 1$. Per il @thm:mcp-subdifferential, $(A - Z) / \lambda \in \partial \lVert Z \rVert_*$.
:::

::: algorithm alg:mcp-svt (Soglia sui valori singolari)
In ingresso: una matrice $A \in \mathbb{R}^{m \times n}$ con $n \le m$, e $\lambda \ge 0$.
1. calcola gli autovalori $\sigma_i^2$ e gli autovettori ortonormali $v_i$ di $A^{\mathsf T} A$
2. $w_i \leftarrow \max(\sigma_i - \lambda, 0) / \sigma_i$, e $w_i \leftarrow 0$ quando $\sigma_i = 0$
3. restituisci $Z = A \big( \sum_i w_i v_i v_i^{\mathsf T} \big)$, il suo rango $\#\{ i : \sigma_i > \lambda \}$ e $\lVert Z \rVert_* = \sum_i \max(\sigma_i - \lambda, 0)$
:::

Poiché $A v_i = \sigma_i u_i$, il passo 3 dà $\sum_i (\sigma_i - \lambda)_+ u_i v_i^{\mathsf T}$. La funzione `SVT` del pacchetto `complete` segue l'algoritmo, con il programma per gli autovalori delle matrici simmetriche del Capitolo 10. Per le cifre $n = 64$, quindi il problema agli autovalori è piccolo anche quando $m = 1797$. Passando ai quadrati, i $\sigma_i$ piccoli si perdono negli arrotondamenti, ma la soglia li porta comunque a zero.

## Soglia rigida

La soglia rigida $H_\tau(A)$ conserva i termini della SVD con $\sigma_i > \tau$ e scarta gli altri. Risolve un problema con il rango al posto della norma nucleare:
$$ H_\tau(A) \in \operatorname*{arg\,min}_Z \ \tfrac12 \lVert A - Z \rVert_F^2 + \tfrac{\tau^2}{2} \operatorname{rank} Z . $$
Tra le $Z$ di rango $k$ la migliore è $A_k$, con valore $\frac12 \sum_{j > k} \sigma_j^2 + \frac12 \tau^2 k$, per il @thm:eym-mirsky-approximation. Passare da $k$ a $k + 1$ cambia il valore di $\frac12 (\tau^2 - \sigma_{k+1}^2)$, che è negativo esattamente quando $\sigma_{k+1} > \tau$. Quindi il miglior $k$ è il numero dei $\sigma_i$ maggiori di $\tau$. La soglia rigida lascia intatti i valori singolari grandi, ma fa un salto quando un $\sigma_i$ attraversa $\tau$. La soglia morbida varia in modo continuo con $A$ e riduce di $\lambda$ ogni valore conservato.

La @fig:mcp-svt mostra entrambe sulle cifre della @sec:mcp-opening con $f = \frac12$. La matrice è quella delle cifre centrate, con zeri negli elementi nascosti, e $\lambda = 105.90$, la terza penalità del percorso della @sec:mcp-soft-impute. Dei 64 valori singolari, da $\sigma_1 = 308.75$ in giù, 33 superano $\lambda$.

::: figure fig:mcp-svt {fig=c5-mcp-svt width=0.9}
I valori singolari delle cifre centrate con gli elementi nascosti posti a zero, per $f = \frac12$ (vuoti), le loro soglie rigide e le loro soglie morbide a $\lambda = 105.90$ (linee tratteggiate).
:::

::: check chk:mcp-svt
1. Trova $\mathcal{D}_1(A)$ e $H_1(A)$ per $A = \operatorname{diag}(3, \frac12)$.
2. Per quali $\lambda$ è $\mathcal{D}_\lambda(A) = 0$?
3. Perché il @thm:mcp-svt richiede il secondo insieme del @thm:mcp-subdifferential e non solo il primo?
:::
