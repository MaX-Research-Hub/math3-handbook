---
title: Soft-impute
source: content/C5-data-analysis/12-matrix-completion/05-mcp-soft-impute.md
source_hash: "1904acfd"
translator: agent
reviewed_by: ""
---

I dati sono rumorosi e le cifre sono solo approssimativamente di rango basso. Non chiediamo quindi a $Z$ di coincidere con i campioni. Cerchiamo un compromesso tra l'aderenza ai dati e la norma nucleare, come fa il lasso tra l'aderenza e la norma 1.

## Il metodo

Per $\lambda > 0$ sia
$$ f(Z) = \tfrac12 \lVert P_\Omega(Y - Z) \rVert_F^2 + \lambda \lVert Z \rVert_* . $$ {#eq:mcp-objective}
È convessa e ammette un punto di minimo perché $f(Z) \ge \lambda \lVert Z \rVert_*$ cresce senza limite. Indichiamo con $f^*$ il suo valore minimo.

::: definition def:mcp-soft-impute (Soft-impute)
Sia $Y \in \mathbb{R}^{m \times n}$, $\Omega$ un insieme di posizioni e $\lambda > 0$. **Soft-impute** parte da una matrice $Z_0$ e ripete
$$ Z_{k+1} = \mathcal{D}_\lambda \big( P_\Omega(Y) + P_{\Omega^\perp}(Z_k) \big) . $$
:::

::: lean def:mcp-soft-impute
:::

Ogni passo riempie gli elementi nascosti con l'attuale approssimazione e applica la soglia ai valori singolari della matrice completa. Per $Z = 0$ il primo passo è $\mathcal{D}_\lambda(P_\Omega(Y))$, che vale $0$ quando $\lambda \ge \lambda_{\max} = \lVert P_\Omega(Y) \rVert_2$. Quindi $0$ è un punto fisso, e per tutte queste penalità è anche il punto di minimo.

::: theorem thm:mcp-soft-impute (Soft-impute diminuisce la funzione obiettivo)
Sia $(Z_k)$ la successione prodotta da soft-impute a partire da un $Z_0$. Allora:

1. $f(Z_{k+1}) \le f(Z_k) - \frac12 \lVert Z_{k+1} - Z_k \rVert_F^2$ per ogni $k$;
2. $\sum_{k \ge 0} \lVert Z_{k+1} - Z_k \rVert_F^2 \le 2 (f(Z_0) - f^*)$;
3. un punto fisso del passo minimizza $f$, e lo fa anche ogni punto limite di $(Z_k)$; di punti limite ne esiste almeno uno.
:::

::: proof
*Parte 1.* Poni $A_k = P_\Omega(Y) + P_{\Omega^\perp}(Z_k)$ e $Q_k(Z) = \frac12 \lVert A_k - Z \rVert_F^2 + \lambda \lVert Z \rVert_*$. Le due parti di $A_k - Z$ stanno su $\Omega$ e fuori da $\Omega$, quindi
$$ Q_k(Z) = f(Z) + \tfrac12 \lVert P_{\Omega^\perp}(Z_k - Z) \rVert_F^2 \ge f(Z) , \qquad Q_k(Z_k) = f(Z_k) . $$
Per il @thm:mcp-svt, $Z_{k+1}$ minimizza $Q_k$, e per la @prop:prox-characterization $G = A_k - Z_{k+1} \in \lambda \partial \lVert Z_{k+1} \rVert_*$. Quindi $\lambda \lVert Z \rVert_* \ge \lambda \lVert Z_{k+1} \rVert_* + \langle G, Z - Z_{k+1} \rangle$, mentre $\frac12 \lVert A_k - Z \rVert_F^2 = \frac12 \lVert G \rVert_F^2 - \langle G, Z - Z_{k+1} \rangle + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$. Sommando si ottiene $Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$. Per $Z = Z_k$,
$$ f(Z_k) = Q_k(Z_k) \ge Q_k(Z_{k+1}) + \tfrac12 \lVert Z_k - Z_{k+1} \rVert_F^2 \ge f(Z_{k+1}) + \tfrac12 \lVert Z_k - Z_{k+1} \rVert_F^2 . $$

*Parte 2.* Somma la parte 1 per $k = 0, \dots, K - 1$ e usa $f(Z_K) \ge f^*$.

*Parte 3.* $Z$ è un punto fisso quando $Z = \mathcal{D}_\lambda(P_\Omega(Y) + P_{\Omega^\perp}(Z))$. Per il @thm:mcp-svt e la @prop:prox-characterization questo vale se e solo se $P_\Omega(Y - Z) \in \lambda \partial \lVert Z \rVert_*$. Il gradiente del primo termine di $f$ è $-P_\Omega(Y - Z)$, quindi questo significa $0 \in \partial f(Z)$ per la @prop:cvxf-subdifferential-rules, e $Z$ minimizza $f$ per la @prop:cvxf-optimality-subgradient. Per la parte 1, $\lambda \lVert Z_k \rVert_* \le f(Z_0)$, quindi la successione $(Z_k)$ è limitata e ammette punti limite. Sia $Z_{k_j} \to \bar Z$. Il passo $T$ è continuo, poiché $\mathcal{D}_\lambda$ è fermamente non espansivo per il @thm:prox-firmly-nonexpansive. Per la parte 2, $Z_{k_j + 1} - Z_{k_j} \to 0$, quindi $T(\bar Z) = \lim T(Z_{k_j}) = \lim Z_{k_j + 1} = \bar Z$, un punto fisso.
:::

::: lean thm:mcp-soft-impute
:::

## Un percorso di penalità

Il valore ottimale di $\lambda$ non è noto in anticipo. Risolviamo per una successione decrescente di penalità e iniziamo ogni esecuzione dalla soluzione della precedente. Una soluzione per un $\lambda$ grande ha rango basso, quindi le prime esecuzioni costano poco.

::: algorithm alg:mcp-soft-impute (Soft-impute lungo un percorso)
In ingresso: $Y$ e la maschera di $\Omega$, penalità $\lambda_1 > \dots > \lambda_L$, una tolleranza $\varepsilon$ e un numero massimo di passi $K$.
1. $Z \leftarrow 0$
2. per $l = 1, \dots, L$: ripeti $Z' \leftarrow \mathcal{D}_{\lambda_l}(P_\Omega(Y) + P_{\Omega^\perp}(Z))$, poi $Z \leftarrow Z'$, finché $\lVert Z' - Z \rVert_F^2 \le \varepsilon \lVert Z \rVert_F^2$ per il vecchio $Z$ oppure dopo $K$ passi
3. restituisci le soluzioni $Z_{\lambda_1}, \dots, Z_{\lambda_L}$
:::

La funzione `SoftImpute` del pacchetto `complete` esegue il passo 2 per una penalità. Il suo ciclo è:

```go file=examples/C5/complete/complete.go region=mcp-soft-impute
Zn, k, nuc := SVT(Fill(Y, M, Z), lam)
res.Objs = append(res.Objs, Objective(Y, M, Zn, lam, nuc))
d, z := 0.0, 0.0
for i, row := range Zn {
    for j, v := range row {
        d += (v - Z[i][j]) * (v - Z[i][j])
        z += Z[i][j] * Z[i][j]
    }
}
Z = Zn
res.Steps, res.Rank = it, k
if d <= tol*z {
    break
}
```

`Fill` forma $P_\Omega(Y) + P_{\Omega^\perp}(Z)$, e `Path` esegue le penalità $\lambda_j = \lambda_{\max} \, 0.7^j$ per $j = 1, \dots, 14$ con $\varepsilon = 10^{-9}$ e $K = 2000$.

## Le cifre

Centriamo le cifre della @sec:mcp-opening con $f = \frac12$ con le medie degli elementi osservati di ogni colonna e completiamo $Y$, la matrice centrata. Allora $\lambda_{\max} = 308.75$. La @fig:mcp-soft-impute esegue soft-impute da $Z_0 = 0$ con $\lambda_7 = 25.43$. Il primo valore è $f(Z_1) = 152889.3$, il valore minimo è $f^* = 142162.45$, e la soluzione ha rango 48. La funzione obiettivo diminuisce a ogni passo, come afferma la parte 1, e il divario scende sotto $10^{-2}$ dopo 100 passi.

::: figure fig:mcp-soft-impute {fig=c5-mcp-soft-impute width=0.85}
Il divario $f(Z_k) - f^*$ di soft-impute da $Z_0 = 0$ sulle cifre centrate con $f = \frac12$ e $\lambda_7 = 25.43$, su scala logaritmica.
:::

Lungo il percorso tutte le 14 esecuzioni richiedono in totale 257 passi, e le partenze a caldo rendono brevi quasi tutte le esecuzioni. La @fig:mcp-path mostra la radice dell'errore quadratico medio, in livelli di grigio. Per $\lambda_1 = 216.13$ la soluzione ha rango 4 e l'errore è 4.014 sugli elementi nascosti, contro 4.332 delle medie di colonna. Per $\lambda_3 = 105.90$ ha rango 16 e l'errore è 3.412. Per $\lambda_{14} = 2.09$ ha rango 57, l'errore è 3.171 sugli elementi nascosti e 0.066 su quelli osservati. Le penalità piccole si adattano quasi esattamente ai campioni ma migliorano poco gli elementi nascosti, perché le cifre non sono di rango basso.

::: figure fig:mcp-path {fig=c5-mcp-path width=0.85}
La radice dell'errore quadratico medio di soft-impute sugli elementi nascosti e su quelli osservati delle cifre con $f = \frac12$ lungo il percorso, in funzione di $\lambda$ su scala logaritmica. La linea tratteggiata rappresenta le medie di colonna.
:::

Una matrice simulata si comporta diversamente. Sia $M = A B^{\mathsf T}$ di dimensione $200 \times 200$ e rango 5, con $A$ e $B$ a elementi normali standard estratti con il seme 5, e osserviamola con la maschera del seme 6 a $q = 0.4$. Restano 16015 elementi, otto volte i $5 \cdot 395 = 1975$ gradi di libertà. Lungo il percorso $\lambda_{\max} 0.7^j$, con $\varepsilon = 10^{-12}$, l'errore relativo di tutta la matrice è $1.0 \times 10^{-2}$ per $j = 14$ e $3.7 \times 10^{-5}$ per $j = 30$. Per $\lambda \to 0$ le soluzioni si avvicinano a una soluzione dell'@eq:mcp-nuclear-min, e l'errore piccolo indica che qui questa soluzione è $M$.

::: check chk:mcp-soft-impute
1. Dimostra che $Z = 0$ è un punto fisso di soft-impute quando $\lambda \ge \lVert P_\Omega(Y) \rVert_2$.
2. Perché la parte 2 del @thm:mcp-soft-impute implica che $\lVert Z_{k+1} - Z_k \rVert_F \to 0$?
3. Perché l'errore sugli elementi osservati tende a 0 per $\lambda \to 0$, mentre quello sugli elementi nascosti no?
:::
