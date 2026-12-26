---
title: Lo schema di Godunov
source: content/N9-partial-differential-equations/10-conservation-laws/09-pcs-godunov.md
source_hash: "5c78fc4d"
translator: agent
reviewed_by: ""
---

Come si calcola una soluzione con urti per un flusso convesso generale? Dividi la retta in celle $C_j = [jh, (j + 1)h]$ di lunghezza $h$, e il tempo in passi $\tau$. Sia $U_j^k$ un'approssimazione della media di $u(\cdot, k\tau)$ su $C_j$. Cominciamo con le medie esatte di $g$. Il bilancio dell'@eq:pcs-balance su una cella dice come cambia la media: per il flusso attraverso i due estremi. Quindi uno schema dovrebbe avere la forma
$$ U_j^{k+1} = U_j^k - \frac\tau h \Big( F(U_j^k, U_{j+1}^k) - F(U_{j-1}^k, U_j^k) \Big) $$ {#eq:pcs-conservative}
con una funzione $F(a, b)$, il flusso attraverso il punto fra due celle con i valori $a$ e $b$, dove $F(a, a) = f(a)$. Uno schema di questo tipo si chiama [conservativo]{.idx}. Quello che esce da una cella entra nella successiva.

Questo dà la velocità giusta degli urti. Supponi che $U_j^k = u_-$ per tutti i $j$ abbastanza a sinistra e $U_j^k = u_+$ abbastanza a destra. Somma l'@eq:pcs-conservative su un intervallo lungo di celle. Tutti i flussi interni si cancellano, e la quantità $h\sum_j U_j$ cresce in un passo di $\tau(f(u_-) - f(u_+))$. Un fronte netto con velocità $s$ cambia questa quantità di $\tau s(u_- - u_+)$. Quindi in media il fronte calcolato ha la velocità dell'@eq:pcs-speed, per ogni $h$.

Uno schema che parte dalla forma $u_t + uu_x = 0$ non funziona. Per $u \ge 0$ l'idea upwind della @sec:pfo-upwind suggerisce
$$ U_j^{k+1} = U_j^k - \frac\tau h U_j^k \big( U_j^k - U_{j-1}^k \big) . $$ {#eq:pcs-wrong-scheme}
Prendi i dati $1$ per $x < 0$ e $0$ per $x > 0$. Dove $U_j^k = 0$, il nuovo valore è $0$, e dove tutti i valori sono $1$ non cambia niente. Quindi il salto non si muove mai, per ogni $h$ e $\tau$. Per i dati $1.2$ e $0.4$ il fronte si muove, ma per $\tau = \frac h2$ ha velocità $0.692$ e non $0.8$, e celle più piccole non aiutano. La @fig:pcs-godunov lo mostra.

::: figure fig:pcs-godunov {fig=n9-pcs-godunov width=0.95}
Due schemi per l'equazione di Burgers al tempo $t = 2$ con $h = \frac{1}{20}$ e $\tau = \frac h2$. La linea è l'urto esatto, i punti pieni sono calcolati con lo schema di Godunov e i punti vuoti con l'@eq:pcs-wrong-scheme. (a) I dati $1$ per $x < 0$ e $0$ per $x > 0$. (b) I dati $1.2$ e $0.4$.
:::

## Il flusso dal problema di Riemann

Quale $F$ dovremmo prendere? L'idea di Godunov è risolvere esattamente l'equazione per un tempo breve [@godunov1959]. La funzione che vale $U_j^k$ su ogni cella ha un problema di Riemann in ogni punto fra due celle. La sua soluzione dipende solo da $\frac xt$, quindi il valore nel punto è costante nel tempo, e così pure il flusso. Lo **schema di Godunov** è l'@eq:pcs-conservative con
$$ F(a, b) = f(w) , \qquad w = \text{il valore in } x = 0 \text{ della soluzione con } u_- = a , \; u_+ = b . $$ {#eq:pcs-godunov-flux}
Sia $f$ strettamente convessa con $f'(u_*) = 0$, quindi $u_*$ è il punto di minimo. Per $a > b$ l'urto si muove a destra se $f(a) > f(b)$ e a sinistra se $f(a) < f(b)$, quindi $f(w)$ è il più grande fra $f(a)$ e $f(b)$. Per $a < b$ il valore $w$ è $a$, $u_*$ oppure $b$, se $u_* \le a$, $a \le u_* \le b$ oppure $b \le u_*$. In tutti i casi
$$ F(a, b) = \max\Big( f(\max(a, u_*)) , \; f(\min(b, u_*)) \Big) . $$ {#eq:pcs-godunov-formula}
Se $f' > 0$ ovunque, allora $F(a, b) = f(a)$, e se $f' < 0$ ovunque, allora $F(a, b) = f(b)$. Questi sono i casi $u_* = -\infty$ e $u_* = \infty$, e la dimostrazione qui sotto li contiene.

::: algorithm alg:pcs-godunov (Un passo dello schema di Godunov)
1. In ingresso: i valori $U_j$, il rapporto $\frac\tau h$, e $f$ con il suo punto di minimo $u_*$
2. Per ogni punto fra due celle calcola il flusso $F(U_j, U_{j+1})$ con l'@eq:pcs-godunov-formula
3. Sostituisci ogni $U_j$ con $U_j - \frac\tau h (F(U_j, U_{j+1}) - F(U_{j-1}, U_j))$, usando i valori vecchi a destra
:::

```go file=examples/N9/conservation/conservation.go region=step
func (c Convex) Flux(a, b float64) float64 {
    return math.Max(c.F(math.Max(a, c.Low)), c.F(math.Min(b, c.Low)))
}

func (c Convex) Step(u []float64, mu float64) []float64 {
    n := len(u)
    v := make([]float64, n)
    left := c.Flux(u[0], u[0])
    for j := range v {
        right := c.Flux(u[j], u[min(j+1, n-1)])
        v[j] = u[j] - mu*(right-left)
        left = right
    }
    return v
}
```

::: proposition prop:pcs-godunov (Proprietà dello schema di Godunov) {lean="none: needs the monotonicity of the Godunov flux with the CFL condition and a total variation bound, a long computation not done here"}
Sia $f$ strettamente convessa, sia $|U_j^0| \le B$ per ogni $j$, sia $M$ il numero dell'@eq:pcs-speed-bound, e sia $\frac\tau h M \le 1$.

1. Lo schema è monotono: se $V_j^0$ è un secondo insieme di dati con $|V_j^0| \le B$ e $U_j^0 \le V_j^0$ per ogni $j$, allora $U_j^k \le V_j^k$ per ogni $j$ e $k$. In particolare tutti i valori restano fra $\inf_j U_j^0$ e $\sup_j U_j^0$.
2. La [variazione totale]{.idx} $\sum_j |U_{j+1}^k - U_j^k|$ non cresce con $k$.
:::

::: proof
Sia $\mu = \frac\tau h$. Basta trattare un passo.

Parte 1. Poiché $f$ cresce su $[u_*, \infty)$ e decresce su $(-\infty, u_*]$, la formula dell'@eq:pcs-godunov-formula mostra che $F(a, b)$ è non decrescente in $a$ e non crescente in $b$. Quindi il nuovo valore $b - \mu(F(b, c) - F(a, b))$ non diminuisce se $a$ o $c$ cresce. Fai crescere $b$ da $b_1$ a $b_2$, restando da una parte di $u_*$. Se $b_1 \ge u_*$, allora $F(a, b)$ resta costante, e $F(b, c)$ cresce al più di $M(b_2 - b_1)$. Se $b_2 \le u_*$, allora $F(b, c)$ resta costante, e $F(a, b)$ diminuisce al più di $M(b_2 - b_1)$. In entrambi i casi il nuovo valore non diminuisce, perché $\mu M \le 1$. Se $b$ attraversa $u_*$, usa entrambi i passi. Questo dimostra la prima affermazione. I valori costanti non cambiano in un passo, e un confronto con le costanti $\inf U_j^0$ e $\sup U_j^0$ dà la seconda.

Parte 2. Per $a \ne b$ sia $p(a, b) = \frac{f(a) - F(a, b)}{b - a}$ e $q(a, b) = \frac{f(b) - F(a, b)}{b - a}$, e $p = q = 0$ per $a = b$. Poiché $F(a, a) = f(a)$ e $F(b, b) = f(b)$, la parte 1 dà $p, q \ge 0$. Vale $p + q \le M$: se $F(a, b)$ è uno fra $f(a)$, $f(b)$, allora $p + q = \frac{|f(b) - f(a)|}{|b - a|}$. Altrimenti $a < u_* < b$ e $F(a, b) = f(u_*)$, e allora $(b - a)(p + q) = (f(a) - f(u_*)) + (f(b) - f(u_*)) \le M(b - a)$.

Sia $d_j = U_{j+1} - U_j$, $p_j = p(U_j, U_{j+1})$ e $q_j = q(U_j, U_{j+1})$. Inserisci $f(U_j)$ fra i due flussi, e il nuovo valore è $U_j + \mu p_jd_j - \mu q_{j-1}d_{j-1}$. Le nuove differenze sono
$$ d_j' = \big( 1 - \mu(p_j + q_j) \big) d_j + \mu p_{j+1}d_{j+1} + \mu q_{j-1}d_{j-1} . $$
Tutti i coefficienti sono $\ge 0$. Prendi i valori assoluti e somma su $j$. Nella somma $|d_j|$ ha coefficiente $1 - \mu(p_j + q_j) + \mu p_j + \mu q_j = 1$. Quindi $\sum |d_j'| \le \sum |d_j|$.
:::

La condizione $\frac\tau h M \le 1$ è quella del Capitolo 2, con la velocità massima $M$ al posto di $b$. In un passo un'onda attraversa al più una cella.

Lo schema contrae anche la distanza $h\sum_j |U_j - V_j|$, come le soluzioni nel @thm:pcs-kruzkov (@exr:pcs-l1-scheme). Per i dati $1$ su $[0, 1]$ al tempo $t = 4$ il programma mette l'urto a meno di due celle da $2\sqrt2$. L'errore in media diminuisce un po' più lentamente di $h$ (@exr:pcs-order). Le dimostrazioni di convergenza per schemi di questo tipo sono in [@leveque2002].

Godunov costruì il suo schema per le equazioni di un gas, un sistema di leggi di conservazione per la densità, la quantità di moto e l'energia. Anche lì ci sono urti e ventagli, ma non c'è un confronto fra soluzioni, e la teoria è diversa. È l'oggetto di N22.

::: check chk:pcs-godunov
1. Calcola un passo dello schema di Godunov per l'equazione di Burgers con $\frac\tau h = \frac12$ e i valori $\dots, 1, 1, 0, 0, \dots$
2. Quanto vale $F(-1, 1)$ per $f(u) = \frac12 u^2$? E $F(1, -1)$?
3. Quale parte della @prop:pcs-godunov esclude le oscillazioni che la @fig:pfo-upwind mostra per lo schema centrato?
:::
