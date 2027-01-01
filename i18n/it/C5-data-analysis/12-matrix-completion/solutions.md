---
title: Soluzioni
source: content/C5-data-analysis/12-matrix-completion/solutions.md
source_hash: "b59a2add"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mcp-opening
1. $115008 - 57646 = 57362$ elementi sono nascosti. Gli elementi osservati di un pixel di questo tipo sono tutti 0, quindi la sua media di colonna è 0, e gli elementi nascosti ricevono il valore corretto 0.
2. $5 (1797 + 64 - 5) = 9280$.
3. Gli utenti scelgono i film che valutano, e scelgono film che sperano di apprezzare. Quindi la probabilità che un elemento sia osservato dipende dal suo valore.
:::

::: answer chk:mcp-nuclear
1. $\operatorname{diag}(3, -4)$ ha valori singolari 4 e 3, quindi la norma nucleare è 7. La matrice con tutti gli elementi uguali a 1 è $2 u u^{\mathsf T}$ con $u = (1, 1) / \sqrt2$, quindi ha valori singolari 2 e 0 e norma nucleare 2.
2. Qui $U_r = V_r = e_1$, e $W$ deve annullarsi ovunque tranne nell'elemento $(2, 2)$. Quindi $e_1 e_1^{\mathsf T} + t \, e_2 e_2^{\mathsf T}$ con $0 < |t| \le 1$ funziona, per esempio l'identità.
3. $Z = x x^{\mathsf T}$ con $x = (1, 2)$, quindi $\lVert Z \rVert_* = \lVert x \rVert^2 = 5$. I fattori $U = V = x$ danno $\frac12 (5 + 5) = 5$.
:::

::: answer chk:mcp-svt
1. $\mathcal{D}_1(A) = \operatorname{diag}(2, 0)$ e $H_1(A) = \operatorname{diag}(3, 0)$.
2. Per $\lambda \ge \sigma_1 = \lVert A \rVert_2$.
3. La dimostrazione scrive $(A - Z) / \lambda$ come $U_0 V_0^{\mathsf T} + W$ con $W$ ortogonale a entrambi gli spazi di $Z$. Il secondo insieme dice subito che una matrice di questo tipo è un sottogradiente. Con il primo insieme dovremmo ancora dimostrare che $\lVert U_0 V_0^{\mathsf T} + W \rVert_2 \le 1$.
:::

::: answer chk:mcp-problem
1. La proiezione è $\frac12 (e_1 + e_2)(e_1 + e_2)^{\mathsf T}$, quindi $\lVert P_{\mathcal U} e_1 \rVert^2 = \lVert P_{\mathcal U} e_2 \rVert^2 = \frac12$ e le altre due sono 0. La coerenza è $\frac41 \cdot \frac12 = 2$.
2. Per la disuguaglianza di Boole è al più $100 \cdot 0.95^{100} \approx 0.59$.
3. La matrice $x e_1^{\mathsf T}$ con $x = (1, \dots, 1)$ ha uno spazio delle colonne con coerenza 1, ma il suo spazio delle righe è lo spazio generato da $e_1$, con la massima coerenza. Tutti i suoi elementi non nulli si trovano nella colonna 1. Se nessun campione cade nella colonna 1, la matrice sembra nulla, come nella parte 1 della @prop:mcp-unrecoverable. La trasposizione scambia i due spazi, quindi entrambi richiedono la condizione.
:::

::: answer chk:mcp-soft-impute
1. Il passo da $Z = 0$ è $\mathcal{D}_\lambda(P_\Omega(Y))$. Tutti i valori singolari di $P_\Omega(Y)$ sono al più $\lambda$, quindi il passo dà 0.
2. La serie dei termini non negativi $\lVert Z_{k+1} - Z_k \rVert_F^2$ converge, quindi i suoi termini tendono a 0.
3. Per $\lambda \to 0$ la penalità si annulla, e le soluzioni si adattano esattamente ai campioni. Gli elementi nascosti sono determinati solo dal basso rango. Le cifre non hanno rango basso, quindi l'adattamento con norma nucleare minima non le riproduce.
:::

::: answer chk:mcp-als
1. $V_i$ non ha righe, quindi $u_i = (\lambda I)^{-1} 0 = 0$.
2. Con $Z = U V^{\mathsf T}$, l'@eq:mcp-variational dà $\lVert U V^{\mathsf T} \rVert_* \le \frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$. Moltiplica per $\lambda$ e aggiungi $\frac12 \lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F^2$.
3. $(1797 + 64) \cdot 16 = 29776$, circa un quarto degli elementi.
:::

::: answer chk:mcp-beyond
1. Entrambe le coppie hanno $L_0 + S_0 = e_1 e_1^{\mathsf T}$, ed entrambe hanno una parte di rango basso e una parte sparsa. La matrice $M$ è la stessa, quindi nessun metodo può distinguerle.
2. Pone a 0 l'elemento di $S$.
3. Ce ne aspettiamo $0.1 \cdot 900 = 90$, e ce ne sono 86.
:::

## Esercizi

::: solution exr:mcp-two-by-two
$\sigma_1^2 + \sigma_2^2 = \operatorname{tr}(A^{\mathsf T} A) = \lVert A \rVert_F^2$ e $\sigma_1^2 \sigma_2^2 = \det(A^{\mathsf T} A) = (\det A)^2$, quindi $\sigma_1 \sigma_2 = |\det A|$. Allora $(\sigma_1 + \sigma_2)^2 = \lVert A \rVert_F^2 + 2 |\det A|$. Per la matrice data $\lVert A \rVert_F^2 = 30$ e $\det A = -2$, quindi $\lVert A \rVert_* = \sqrt{34} \approx 5.831$.
:::

::: solution exr:mcp-threshold
$\mathcal{D}_1(A) = \operatorname{diag}(4, 1, 0)$, con rango 2 e norma nucleare 5. $H_1(A) = \operatorname{diag}(5, 2, 0)$, con rango 2 e norma nucleare 7. Il valore dell'@eq:mcp-prox è $\frac12 (1 + 1 + 0.25) + 5 = 6.125$ in $\mathcal{D}_1(A)$ e $\frac12 \cdot 0.25 + 7 = 7.125$ in $H_1(A)$.
:::

::: solution exr:mcp-degrees
Siano le colonne di $A$ una base dello spazio delle colonne di $X$. Ogni colonna di $X$ è $A$ per un vettore di coefficienti, quindi $X = A B^{\mathsf T}$, e $r = \operatorname{rank} X \le \operatorname{rank} B \le r$. Se $A B^{\mathsf T} = A' B'^{\mathsf T}$, sia $A$ che $A'$ generano lo spazio delle colonne di $X$, quindi $A' = A R$ con $R$ invertibile. Allora $A (B^{\mathsf T} - R B'^{\mathsf T}) = 0$, e $A$ ha colonne indipendenti, quindi $B' = B R^{-\mathsf T}$. Il viceversa è chiaro. Le coppie hanno $(n + p) r$ numeri e $R$ ne ha $r^2$, e quindi restano $r (n + p - r)$ gradi di libertà. Per $n = p = 200$ e $r = 5$ questo è $5 \cdot 395 = 1975$.
:::

::: solution exr:mcp-unrecoverable
1. $P_\Omega(M) = M$ quando $(1, 1) \in \Omega$ e $P_\Omega(M) = 0$ altrimenti. Il secondo caso ha probabilità $1 - q$. Allora una regola $R$ vede gli stessi campioni per $M$ e per $0$, quindi restituisce la stessa matrice $R(0)$ in entrambi i casi, che non può essere uguale sia a $M$ sia a $0$.
2. $M' = (I + e_i e_i^{\mathsf T}) M$, ed $I + e_i e_i^{\mathsf T}$ è diagonale e invertibile, quindi $\operatorname{rank} M' = \operatorname{rank} M$. $M' - M = e_i e_i^{\mathsf T} M$ è la riga $i$ di $M$, che non è nulla, quindi $M' \ne M$. Questa differenza sta nella riga $i$, dove $\Omega$ non ha nessuna posizione, quindi $P_\Omega(M' - M) = 0$. La riga $i$ è vuota quando tutte le sue $n$ posizioni sono fuori da $\Omega$, con probabilità $(1 - q)^n$ per indipendenza.
:::

::: solution exr:mcp-als-ridge
Con $V$ fissata,
$$ F(U, V) = \sum_{i=1}^m \Big( \tfrac12 \lVert y_i - V_i u_i \rVert^2 + \tfrac{\lambda}{2} \lVert u_i \rVert^2 \Big) + \tfrac{\lambda}{2} \lVert V \rVert_F^2 , $$
e le righe $u_i$ compaiono in termini separati. Il termine $i$ è una funzione quadratica di $u_i$ con matrice hessiana $V_i^{\mathsf T} V_i + \lambda I$, che è definita positiva. Quindi ha un unico minimo, dove il gradiente $-V_i^{\mathsf T} (y_i - V_i u_i) + \lambda u_i$ è 0. Questa è la formula. È la regressione ridge della @prop:ols-ridge-svd. Per $V$ con $U$ fissata, usa $\lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F = \lVert P_{\Omega'}(Y^{\mathsf T} - V U^{\mathsf T}) \rVert_F$, dove $\Omega'$ contiene le posizioni $(j, i)$ per $(i, j) \in \Omega$.
:::

::: solution exr:mcp-trace-subgradient
Tutti i valori singolari non nulli di $U V^{\mathsf T}$ sono 1, quindi per ogni $B$ la disuguaglianza sulla traccia dà $\langle U V^{\mathsf T}, B \rangle \le \sum_i \sigma_i(B) = \lVert B \rVert_*$. Inoltre $\langle U V^{\mathsf T}, X \rangle = \operatorname{tr}(V U^{\mathsf T} U \Sigma V^{\mathsf T}) = \operatorname{tr} \Sigma = \lVert X \rVert_*$. Quindi $\lVert X \rVert_* + \langle U V^{\mathsf T}, B - X \rangle = \langle U V^{\mathsf T}, B \rangle \le \lVert B \rVert_*$ per ogni $B$.
:::

::: solution exr:mcp-psd-trace
Sia $A = Q \Lambda Q^{\mathsf T}$ con $Q$ ortogonale, e sia $D$ diagonale con $D_{ii} = 1$ quando $\lambda_i \ge 0$ e $-1$ altrimenti. Allora $A = Q |\Lambda| (Q D)^{\mathsf T}$ è una SVD, quindi i valori singolari sono gli $|\lambda_i|$ e $\lVert A \rVert_* = \sum_i |\lambda_i|$. Per $A$ semidefinita positiva questa somma è $\sum_i \lambda_i = \operatorname{tr} A$. Per ogni $A$ quadrata, $\pm I$ ha norma spettrale 1, quindi l'@eq:mcp-dual dà $\pm \operatorname{tr} A = \langle \pm I, A \rangle \le \lVert A \rVert_*$. Per $A$ simmetrica, $|\sum_i \lambda_i| = \sum_i |\lambda_i|$ esattamente quando tutti gli $\lambda_i$ hanno lo stesso segno, cioè quando $A$ o $-A$ è semidefinita positiva.
:::

::: solution exr:mcp-norm-chain
Sia $s = (\sigma_1, \dots, \sigma_r)$, tutti positivi. Allora $\lVert A \rVert_2 = \max_i \sigma_i$, $\lVert A \rVert_F = \lVert s \rVert$ e $\lVert A \rVert_* = \sum_i \sigma_i$. Ora $\max_i \sigma_i \le \lVert s \rVert$, e $\lVert s \rVert^2 \le (\sum_i \sigma_i)^2$ poiché i termini misti sono positivi. La disuguaglianza di Cauchy-Schwarz con il vettore di $r$ elementi uguali a 1 dà $\sum_i \sigma_i \le \sqrt r \lVert s \rVert$, e $\lVert s \rVert^2 \le r \max_i \sigma_i^2$. L'uguaglianza nella terza vale esattamente quando tutti i $\sigma_i$ sono uguali, cioè per $A = c \, U_r V_r^{\mathsf T}$ con $c > 0$.
:::

::: solution exr:mcp-diagonal-subdifferential
(a) Se $\lVert g \rVert_D \le 1$ e $\langle g, x \rangle = \lVert x \rVert$, allora $\lVert x \rVert + \langle g, b - x \rangle = \langle g, b \rangle \le \lVert g \rVert_D \lVert b \rVert \le \lVert b \rVert$. Viceversa, $b = 0$ e $b = 2x$ danno $\langle g, x \rangle = \lVert x \rVert$. Quindi $\langle g, b \rangle \le \lVert b \rVert$ per ogni $b$, e con $-b$ anche $|\langle g, b \rangle| \le \lVert b \rVert$, quindi $\lVert g \rVert_D \le 1$. La duale della norma 1 è la norma $\infty$, per cui $g$ soddisfa $|g_i| \le 1$ e $\sum_i g_i x_i = \sum_i |x_i|$. Questo vale esattamente quando $g_i$ è il segno di $x_i$ per $x_i \ne 0$, e $g_i \in [-1, 1]$ per $x_i = 0$.

(b) La norma duale della norma nucleare è la norma spettrale. Infatti $\langle G, B \rangle \le \lVert G \rVert_2 \lVert B \rVert_*$ per l'@eq:mcp-dual, e $B = x y^{\mathsf T}$ con vettori singolari principali unitari $x, y$ di $G$ dà l'uguaglianza. Quindi per (a), $G$ è un sottogradiente quando $\lVert G \rVert_2 \le 1$ e $\sum_{i \le r} \sigma_i G_{ii} = \sum_{i \le r} \sigma_i$. Ciascun $|G_{ii}| \le \lVert G \rVert_2 \le 1$ e ogni $\sigma_i > 0$, quindi $G_{ii} = 1$ per $i \le r$. La riga $i$ di $G$ ha norma al più $\lVert G \rVert_2 \le 1$, e contiene l'elemento 1, quindi gli altri suoi elementi sono 0. Lo stesso vale per la colonna $i$. Quindi $G$ ha i blocchi $I_r$ e $W$, e $\lVert G \rVert_2 = \max(1, \lVert W \rVert_2)$ dà $\lVert W \rVert_2 \le 1$. Viceversa, un $G$ di questo tipo soddisfa entrambe le condizioni.

(c) $\lVert \tilde U^{\mathsf T} B \tilde V \rVert_* = \lVert B \rVert_*$ e $\langle G, \tilde U B' \tilde V^{\mathsf T} \rangle = \langle \tilde U^{\mathsf T} G \tilde V, B' \rangle$. Sostituisci $B = \tilde U B' \tilde V^{\mathsf T}$ nella definizione di sottogradiente. Allora $G \in \partial \lVert A \rVert_*$ esattamente quando $\tilde U^{\mathsf T} G \tilde V \in \partial \lVert \Sigma \rVert_*$. Per (b), $G = U_r V_r^{\mathsf T} + \tilde U_2 W \tilde V_2^{\mathsf T}$, dove $\tilde U_2$ e $\tilde V_2$ contengono le altre colonne di $\tilde U$ e $\tilde V$. Le matrici $\tilde U_2 W \tilde V_2^{\mathsf T}$ con $\lVert W \rVert_2 \le 1$ sono esattamente le $W'$ con $U_r^{\mathsf T} W' = 0$, $W' V_r = 0$ e $\lVert W' \rVert_2 \le 1$.
:::

::: solution exr:mcp-balanced
La catena nella dimostrazione del @thm:mcp-variational dà $\lVert Z \rVert_* \le \lVert U \rVert_F \lVert V \rVert_F$ per ogni fattorizzazione, e i fattori $U_z \Sigma^{1/2}$ e $V_z \Sigma^{1/2}$, con l'aggiunta di colonne nulle, danno $\lVert U \rVert_F \lVert V \rVert_F = \lVert Z \rVert_*$.

Sia $(U, V)$ un punto di minimo dell'@eq:mcp-variational, e sia $E$ una matrice $k \times k$. Per $t$ piccolo, $I + t E$ è invertibile, e $U (I + t E)$ e $V (I + t E)^{-\mathsf T}$ sono fattori di $Z$. Poiché $(I + t E)^{-\mathsf T} = I - t E^{\mathsf T} + O(t^2)$, il costo $g(t)$ di questi fattori ha
$$ g'(0) = \langle U, U E \rangle - \langle V, V E^{\mathsf T} \rangle = \operatorname{tr} \big( (U^{\mathsf T} U - V^{\mathsf T} V) E \big) . $$
Il minimo in $t = 0$ dà $g'(0) = 0$ per ogni $E$. La matrice $D = U^{\mathsf T} U - V^{\mathsf T} V$ è simmetrica, e $E = D$ dà $\lVert D \rVert_F^2 = 0$.
:::

::: solution exr:mcp-svt-trace
Sia $a_i = \sigma_i(A)$ e $s_i = \sigma_i(Z)$. Per la disuguaglianza sulla traccia $\langle A, Z \rangle \le \sum_i a_i s_i$, quindi
$$ \tfrac12 \lVert A - Z \rVert_F^2 + \lambda \lVert Z \rVert_* = \tfrac12 \big( \lVert A \rVert_F^2 - 2 \langle A, Z \rangle + \lVert Z \rVert_F^2 \big) + \lambda \sum_i s_i \ge \sum_i \Big( \tfrac12 (a_i - s_i)^2 + \lambda s_i \Big) . $$
Il termine $i$ è minimo rispetto a $s_i \ge 0$ in $s_i = \max(a_i - \lambda, 0) = S_\lambda(a_i)$. Questi valori decrescono con $i$, quindi sono i valori singolari di una matrice, e la minorazione vale per ogni $Z$. $\mathcal{D}_\lambda(A)$ ha questi valori singolari e i vettori singolari di $A$, quindi $\langle A, \mathcal{D}_\lambda(A) \rangle = \sum_i a_i S_\lambda(a_i)$, e la minorazione è raggiunta. La funzione obiettivo è la somma di una funzione strettamente convessa e di una convessa, quindi il suo punto di minimo è unico.
:::

::: solution exr:mcp-soft-impute-rate
La dimostrazione del @thm:mcp-soft-impute dà $Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$ e $Q_k(Z_{k+1}) \ge f(Z_{k+1})$. Inoltre $Q_k(Z) = f(Z) + \frac12 \lVert P_{\Omega^\perp}(Z_k - Z) \rVert_F^2 \le f(Z) + \frac12 \lVert Z_k - Z \rVert_F^2$. In $Z = Z^*$,
$$ f(Z_{k+1}) - f^* \le \tfrac12 \lVert Z_k - Z^* \rVert_F^2 - \tfrac12 \lVert Z_{k+1} - Z^* \rVert_F^2 . $$
Sommando su $k = 0, \dots, K - 1$ i termini intermedi si cancellano e resta $\sum_{k=1}^K (f(Z_k) - f^*) \le \frac12 \lVert Z_0 - Z^* \rVert_F^2$. Per la parte 1 i valori $f(Z_k)$ decrescono, quindi la somma è almeno $K (f(Z_K) - f^*)$.
:::

::: solution exr:mcp-certificate
$P_{T^\perp}$ è una proiezione ortogonale, poiché $\langle (I - U U^{\mathsf T}) H (I - V V^{\mathsf T}), K \rangle = \langle H, (I - U U^{\mathsf T}) K (I - V V^{\mathsf T}) \rangle$, e il suo nucleo è $T$. Un punto ammissibile dell'@eq:mcp-nuclear-min è $M + H$ con $P_\Omega(H) = 0$. Sia $P_{T^\perp}(H) = \tilde U S \tilde V^{\mathsf T}$ una SVD compatta e $W = \tilde U \tilde V^{\mathsf T}$. Le colonne di $\tilde U$ sono ortogonali a quelle di $U$, e quelle di $\tilde V$ a quelle di $V$. Quindi $U^{\mathsf T} W = 0$, $W V = 0$, $\lVert W \rVert_2 \le 1$ e $\langle W, P_{T^\perp}(H) \rangle = \lVert P_{T^\perp}(H) \rVert_*$. Per il @thm:mcp-subdifferential, $G = U V^{\mathsf T} + W$ è un sottogradiente in $M$.

$\langle \Lambda, H \rangle = \langle P_\Omega(\Lambda), H \rangle = \langle \Lambda, P_\Omega(H) \rangle = 0$, e $G - \Lambda = W - P_{T^\perp}(\Lambda)$ appartiene all'immagine di $P_{T^\perp}$. Quindi
$$ \lVert M + H \rVert_* - \lVert M \rVert_* \ge \langle G - \Lambda, H \rangle = \langle W - P_{T^\perp}(\Lambda), P_{T^\perp}(H) \rangle \ge \big( 1 - \lVert P_{T^\perp}(\Lambda) \rVert_2 \big) \lVert P_{T^\perp}(H) \rVert_* , $$
per l'@eq:mcp-dual. Se $H \ne 0$, allora $P_{T^\perp}(H) \ne 0$ per (a), e il secondo membro è positivo. Quindi $M$ è l'unica soluzione.
:::

::: solution exr:mcp-tangent-bound
$P_{T^\perp}(e_a e_b^{\mathsf T}) = (I - P_{\mathcal U}) e_a \, e_b^{\mathsf T} (I - P_{\mathcal V})$ ha norma al quadrato $(1 - \alpha)(1 - \beta)$. $P_T$ è la proiezione ortogonale complementare, quindi $\lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2 = 1 - (1 - \alpha)(1 - \beta) = \alpha + \beta - \alpha \beta$. Questo è al più $\alpha + \beta$, e la coerenza dà $\alpha \le \mu_0 r / n_1$ e $\beta \le \mu_0 r / n_2$.

$P_\Omega(A) = \sum_{a, b} \delta_{ab} A_{ab} e_a e_b^{\mathsf T}$ con $\delta_{ab}$ indipendenti di media $q$, quindi $\mathbb{E} P_\Omega = q I$ e $\mathbb{E} P_T P_\Omega P_T = q P_T^2 = q P_T$. Inoltre, $P_T P_\Omega P_T$ è la somma dei termini indipendenti $\delta_{ab} \langle P_T(e_a e_b^{\mathsf T}), \cdot \rangle P_T(e_a e_b^{\mathsf T})$. Ciascuno ha norma operatoriale $\delta_{ab} \lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2$. Una disuguaglianza di Bernstein per somme di operatori aleatori richiede una maggiorazione di ogni termine. Con la prima stima essa mostra che $\lVert q^{-1} P_T P_\Omega P_T - P_T \rVert \le \frac12$ con alta probabilità quando $q n_1 n_2$ supera una certa costante per $\mu_0 r (n_1 + n_2) \log n_2$. Questo implica la condizione (a) dell'@exr:mcp-certificate.
:::

::: hint exr:mcp-fractions
Centra ogni colonna con la media dei suoi elementi osservati, come nella @sec:mcp-soft-impute, e riaggiungi le medie prima di misurare l'errore. Le funzioni `Mask`, `Centre`, `Grid`, `Path`, `ALS` e `RelErr` del pacchetto `complete` eseguono ciascuna un passaggio. Soft-impute dovrebbe dare 0.458, 0.406 e 0.366.
:::

::: hint exr:mcp-phase
La figura esegue soft-impute lungo $\lambda_{\max} 0.5^j$ per $j = 1, \dots, 20$, con al più 200 passi per ogni penalità e $\varepsilon = 10^{-12}$. Sotto la frazione $r (2n - r) / n^2$ i campioni sono meno dei gradi di libertà dell'@exr:mcp-degrees, e non ci si aspetta che un tentativo riesca.
:::

::: hint exr:mcp-rpca-border
Usa `LowRank` con il seme 21 e `SparseNoise` con il seme 22, e $\lambda = 1 / \sqrt{30}$. Concedi fino a 3000 cicli, poiché il metodo rallenta vicino al confine.
:::

::: solution exr:mcp-lean-rank
Il teorema di Mathlib vale su ogni campo ordinato, quindi si applica a $\mathbb{R}$.

```lean
import Mathlib

open Matrix

theorem mcp_rank_gram {m n : Type*} [Fintype m] [Fintype n] (X : Matrix m n ℝ) :
    (Xᵀ * X).rank = X.rank :=
  Matrix.rank_transpose_mul_self X
```
:::
