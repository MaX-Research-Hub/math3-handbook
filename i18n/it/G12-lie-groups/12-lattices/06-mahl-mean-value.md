---
title: Il teorema del valore medio di Siegel
source: content/G12-lie-groups/12-lattices/06-mahl-mean-value.md
source_hash: "19174cd9"
translator: agent
reviewed_by: ""
---

Torniamo alla questione iniziale. La legge $\lambda_1$ su $X_n$ esiste per il @thm:mahl-finite-volume, e con lo svolgimento possiamo usarla nei calcoli.

::: theorem thm:mahl-siegel-formula (Teorema del valore medio di Siegel) {lean="none: not in Mathlib"}
Sia $n \ge 2$ e sia $f \ge 0$ una funzione di Borel su $\mathbb{R}^n$. Allora
$$ \int_{X_n} \sum_{v \in \Lambda, \, v \ne 0} f(v) \, d\lambda_1(\Lambda) = \int_{\mathbb{R}^n} f(x) \, dx . $$ {#eq:mahl-siegel-formula}
Se la somma è estesa solo ai vettori primitivi di $\Lambda$, il secondo membro è $\frac{1}{\zeta(n)}\int f(x) \, dx$, dove $\zeta(n) = \sum_{m \ge 1} m^{-n}$.
:::

::: proof
Dimostriamo il teorema per $n = 2$. La dimostrazione di Siegel per ogni $n$ è in [@siegel1945b]; vedi anche [@macbeathrogers1958].

Sia $G = SL(2, \mathbb{R})$, sia $\Gamma = SL(2, \mathbb{Z})$ e sia $U \subset \Gamma$ il gruppo delle matrici $u_m = \begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$ con $m \in \mathbb{Z}$. Ogni vettore primitivo di $\mathbb{Z}^2$ è la prima colonna $\gamma e_1$ di un $\gamma \in \Gamma$, e $\gamma e_1 = \gamma'e_1$ esattamente quando $\gamma' \in \gamma U$.

Nelle coordinate $g = kan$ con $x = n_{12}$ poni $\varphi(g) = f(ge_1)$ se $0 \le x < 1$, e $\varphi(g) = 0$ altrimenti. La matrice $gu_m$ ha la stessa $k$ e la stessa $a$ di $g$, e $x + m$ al posto di $x$. Quindi per ogni $g$ esattamente uno tra i $gu_m$ soddisfa $0 \le x + m < 1$. Raggruppiamo gli elementi di $\Gamma$ in classi $\gamma U$ e otteniamo
$$ \sum_{\gamma \in \Gamma} \varphi(g\gamma) = \sum_{\gamma U \in \Gamma/U} \sum_{m \in \mathbb{Z}} \varphi(g\gamma u_m) = \sum_{\gamma U \in \Gamma/U} f(g\gamma e_1) = \sum_{v \in g\mathbb{Z}^2 \text{ primitivo}} f(v) . $$ {#eq:mahl-primitive-sum}
Ora applichiamo l'@eq:mahl-unfold a $\varphi$ con la misura dell'@eq:mahl-hyperbolic. Vale $ge_1 = a_1k_1$ con $a_1 = r$, $y = r^{-2}$ e $dy/y^2 = 2r \, dr$ a meno del verso. Quindi
$$ \int_{G/\Gamma} \sum_{v \text{ primitivo}} f(v) \, d\lambda = \int_K \int_0^\infty \int_0^1 f(rk_1) \, dx \, 2r \, dr \, dk = \frac1\pi \int_{\mathbb{R}^2} f(x) \, dx . $$ {#eq:mahl-polar}
L'ultimo passaggio è l'integrazione in coordinate polari, dove $dk = d\theta/2\pi$. La massa totale di $\lambda$ è $\frac\pi6$ per il @thm:mahl-modular. Dividi per questa massa e ottieni il fattore $6/\pi^2$, che è $1/\zeta(2)$ per la @prop:hilb-basel.

Ogni $v \in \Lambda$ non nullo è della forma $mw$ con un solo $m \ge 1$ e un solo vettore primitivo $w$. Applica il risultato a $x \mapsto f(mx)$, il cui integrale è $m^{-2}\int f$. La somma su $m$ dà $\frac{1}{\zeta(2)}\sum_m m^{-2}\int f = \int f$. Tutti i termini sono $\ge 0$, quindi per il @thm:fub-tonelli l'ordine di somme e integrali non conta.
:::

Con $f = \mathbf{1}_B$ il teorema dice quello che l'introduzione prometteva. Il numero medio di punti non nulli del reticolo in un insieme di Borel $B$ è il suo volume, per ogni forma di $B$.

::: example ex:mahl-count-five (Area cinque)
Sia $B$ un insieme di area $5$. Il numero medio di punti non nulli in $B$ è $5$ e il numero medio di punti primitivi è $30/\pi^2 \approx 3.0396$. Un programma con il metodo della Sezione 12.9 sceglie $20000$ reticoli casuali e conta in tre regioni di area $5$ (@fig:mahl-count). Le medie coincidono. I tre istogrammi sono diversi, quindi la legge del numero dipende dalla forma di $B$. Per una regione con $B = -B$ i numeri sono pari.
:::

::: figure fig:mahl-count {fig=g12-mahl-count width=1.0}
Il numero di punti primitivi di un reticolo casuale in tre regioni di area $5$, con $20000$ reticoli per regione. Le distribuzioni sono diverse, ma la media è $30/\pi^2 \approx 3.04$ in tutti e tre i casi (linea tratteggiata).
:::

Il teorema dà anche la misura della cuspide, e qui la legge è esatta.

::: example ex:mahl-short-probability (Quante volte c'è un vettore corto?)
Sia $n = 2$ e $0 < r \le 1$, e sia $B$ il disco aperto di raggio $r$. Due vettori linearmente indipendenti $v, w$ di un reticolo di covolume $1$ soddisfano $|v||w| \ge |\det(v, w)| \ge 1$. Quindi i vettori primitivi di $\Lambda$ in $B$ formano una coppia $\pm v$ oppure non ce ne sono. Il loro numero medio è $2\lambda_1(\ell < r)$, e
$$ \lambda_1(\ell < r) = \frac12 \cdot \frac{6}{\pi^2} \cdot \pi r^2 = \frac{3r^2}{\pi} \qquad (0 < r \le 1) . $$ {#eq:mahl-short}
Per $r = \frac12$ ottieni $0.2387$, e per $r = 1$ ottieni $0.9549$. Quindi solo il $4.5\%$ di tutti i reticoli del piano ha $\ell \ge 1$. Per $r > 1$ la formula non vale, perché un reticolo può avere diverse coppie in $B$.
:::

::: pitfall pit:mahl-variance
Una media finita non garantisce una varianza finita. Un reticolo del piano con $\ell(\Lambda) = s$ ha, per $s$ piccolo, circa $2/s$ punti non nulli nel disco unitario, tutti multipli di uno stesso vettore. Per l'@eq:mahl-short la densità di $s$ è $6s/\pi$, e $\int_0 s^{-2} \cdot s \, ds$ diverge. Quindi per $n = 2$ la media su un campione converge lentamente per il numero di tutti i punti non nulli. Il numero di punti primitivi in un disco non ha questo problema.
:::

Il teorema è una fonte di dimostrazioni di esistenza. Se $B$ ha volume minore di $1$, allora il numero medio di punti non nulli in $B$ è minore di $1$, quindi almeno un reticolo non ha punti non nulli in $B$. L'@exr:mahl-density ne ricava una stima dal basso per la densità del migliore impacchettamento con centri in un reticolo di $\mathbb{R}^n$.

::: check chk:mahl-mean-value
1. Perché l'@eq:mahl-siegel-formula esclude $v = 0$?
2. Dimostra che il teorema è falso per $n = 1$. Quale passaggio della dimostrazione non ha un analogo?
3. Una regione ha area $1$ e $B = -B$. Dimostra che almeno un reticolo di covolume $1$ non ha punti non nulli in $B$.
:::
