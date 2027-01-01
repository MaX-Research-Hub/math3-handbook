---
title: La norma nucleare
source: content/C5-data-analysis/12-matrix-completion/02-mcp-nuclear.md
source_hash: "e54ef7d2"
translator: agent
reviewed_by: ""
---

Il rango di una matrice diagonale $\operatorname{diag}(x)$ è il numero di elementi non nulli di $x$. Il lasso del Capitolo 4 sostituisce questo conteggio con la norma 1 $\sum_i |x_i|$, che è convessa. Per una matrice generale lo stesso passaggio sostituisce il numero di valori singolari non nulli con la loro somma.

## La definizione

Scrivi $\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$ per il prodotto scalare delle matrici reali $m \times n$, in modo che $\langle A, A \rangle = \lVert A \rVert_F^2$. Sia $\nu = \min(m, n)$.

::: definition def:mcp-nuclear (Norma nucleare)
Sia $A \in \mathbb{R}^{m \times n}$ con valori singolari $\sigma_1 \ge \dots \ge \sigma_\nu \ge 0$. La **norma nucleare** di $A$, chiamata anche **norma traccia**, è
$$ \lVert A \rVert_* = \sum_{i=1}^\nu \sigma_i . $$
:::

::: lean def:mcp-nuclear
:::

È la norma 1 di Schatten della @def:cond-schatten, quindi è una norma unitariamente invariante, e il @cor:eym-nuclear fornisce le sue migliori approssimazioni di rango basso. Per $B$ con $\lVert B \rVert_2 \le 1$ la disuguaglianza sulla traccia @eq:cond-trace-inequality dà $|\langle B, A \rangle| \le \sum_i \sigma_i(A) \sigma_i(B) \le \lVert A \rVert_*$. Se $A = U \Sigma V^{\mathsf T}$, la matrice $B = U V^{\mathsf T}$ dà l'uguaglianza. Quindi, come nella dualità di C3,
$$ \lVert A \rVert_* = \max \{ \langle B, A \rangle : \lVert B \rVert_2 \le 1 \} , $$ {#eq:mcp-dual}
e la norma nucleare è la norma duale (@def:cond-dual-norm) della norma spettrale. Una matrice semidefinita positiva ha i suoi autovalori come valori singolari, quindi la sua norma nucleare è la sua traccia (@exr:mcp-psd-trace). Questo spiega il secondo nome.

Il risultato successivo afferma che sulla palla unitaria spettrale nessuna funzione convessa che sta sotto il rango è maggiore della norma nucleare. Lo enunciamo senza dimostrazione.

::: proposition prop:mcp-fazel (Inviluppo convesso del rango) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear norm and no spectral norm"}
Sia $\mathcal{B} = \{ A \in \mathbb{R}^{m \times n} : \lVert A \rVert_2 \le 1 \}$. Se $g \colon \mathcal{B} \to \mathbb{R}$ è convessa e $g(A) \le \operatorname{rank} A$ per ogni $A \in \mathcal{B}$, allora $g(A) \le \lVert A \rVert_*$ per ogni $A \in \mathcal{B}$ [@fazel2002].
:::

La norma nucleare è a sua volta una $g$ di questo tipo: su $\mathcal{B}$ ogni $\sigma_i(A) \le 1$, quindi $\lVert A \rVert_* = \sum_{i \le \operatorname{rank} A} \sigma_i(A) \le \operatorname{rank} A$. È quindi la più grande funzione convessa che sta sotto il rango su $\mathcal{B}$, l'inviluppo convesso del rango.

La @fig:mcp-balls confronta le palle unitarie sulle matrici simmetriche $2 \times 2$. Sulle matrici diagonali la palla nucleare è il quadrato $|x| + |z| \le 1$, con i suoi vertici sugli assi, che contengono le matrici di rango uno. Una palla piccola che incontra una retta in posizione generale la tocca prima in un vertice, quindi sceglie una matrice di rango uno.

::: figure fig:mcp-balls {fig=c5-mcp-balls width=0.95}
Le palle unitarie della norma nucleare (in colore), della norma di Frobenius e della norma spettrale (linea tratteggiata) sulle matrici simmetriche $2 \times 2$. (a) Le matrici diagonali $\operatorname{diag}(x, z)$. (b) Le matrici di traccia $\frac12$, in coordinate in cui le palle sono dischi di raggio $\frac12$, $\frac{\sqrt 7}{4}$ e $\frac34$, e le matrici di rango uno formano il cerchio di raggio $\frac14$. Il disco più scuro al suo interno contiene le matrici semidefinite positive, dove la norma nucleare è la traccia $\frac12$.
:::

## Il sottodifferenziale

La norma nucleare non è differenziabile in una matrice di rango basso, proprio come $|x|$ in 0. Il suo sottodifferenziale (@def:cvxf-subgradient) è un insieme.

::: theorem thm:mcp-subdifferential (Sottodifferenziale della norma nucleare) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear and spectral norms, from which the subdifferential is built"}
Sia $A \in \mathbb{R}^{m \times n}$ di rango $r$ e con SVD compatta $A = U_r \Sigma_r V_r^{\mathsf T}$, con $U_r \in \mathbb{R}^{m \times r}$ e $V_r \in \mathbb{R}^{n \times r}$. Allora
$$ \partial \lVert A \rVert_* = \{ G : \lVert G \rVert_2 \le 1 , \ \langle G, A \rangle = \lVert A \rVert_* \} = \{ U_r V_r^{\mathsf T} + W : U_r^{\mathsf T} W = 0 , \ W V_r = 0 , \ \lVert W \rVert_2 \le 1 \} . $$
:::

::: proof
*Il primo insieme.* $G$ è un sottogradiente quando $\lVert B \rVert_* \ge \lVert A \rVert_* + \langle G, B - A \rangle$ per ogni $B$. Se $\lVert G \rVert_2 \le 1$ e $\langle G, A \rangle = \lVert A \rVert_*$, il secondo membro è $\langle G, B \rangle \le \lVert B \rVert_*$ per l'@eq:mcp-dual. Viceversa, $B = 0$ dà $\langle G, A \rangle \ge \lVert A \rVert_*$ e $B = 2A$ dà $\langle G, A \rangle \le \lVert A \rVert_*$. Allora la disuguaglianza diventa $\langle G, B \rangle \le \lVert B \rVert_*$, e $B = x y^{\mathsf T}$ con vettori unitari $x, y$ dà $x^{\mathsf T} G y \le 1$, quindi $\lVert G \rVert_2 \le 1$.

*Il secondo insieme.* Sia $G$ un elemento del primo insieme, con le colonne $u_i$ di $U_r$ e $v_i$ di $V_r$. Allora $\sum_{i \le r} \sigma_i \, u_i^{\mathsf T} G v_i = \langle G, A \rangle = \sum_{i \le r} \sigma_i$, ogni $u_i^{\mathsf T} G v_i \le 1$ e ogni $\sigma_i > 0$. Quindi $u_i^{\mathsf T} G v_i = 1$. Poiché $\lVert G v_i \rVert \le 1$, l'uguaglianza nella disuguaglianza di Cauchy-Schwarz dà $G v_i = u_i$ e allo stesso modo $G^{\mathsf T} u_i = v_i$. Poni $W = G - U_r V_r^{\mathsf T}$. Allora $W V_r = U_r - U_r = 0$ e $U_r^{\mathsf T} W = V_r^{\mathsf T} - V_r^{\mathsf T} = 0$. Con $P = V_r V_r^{\mathsf T}$, si ha $W = W(I - P) = G(I - P)$, quindi $\lVert W \rVert_2 \le 1$.

Viceversa, sia $G = U_r V_r^{\mathsf T} + W$ come nel secondo insieme. Allora $\langle W, A \rangle = \operatorname{tr}(W^{\mathsf T} U_r \Sigma_r V_r^{\mathsf T}) = 0$ e $\langle U_r V_r^{\mathsf T}, A \rangle = \operatorname{tr} \Sigma_r = \lVert A \rVert_*$. Scrivi un vettore come $x = V_r a + y$ con $V_r^{\mathsf T} y = 0$. Allora $G x = U_r a + W y$, e i due termini sono ortogonali perché $U_r^{\mathsf T} W = 0$. Quindi $\lVert G x \rVert^2 = \lVert a \rVert^2 + \lVert W y \rVert^2 \le \lVert a \rVert^2 + \lVert y \rVert^2 = \lVert x \rVert^2$.
:::

In $A = 0$ il sottodifferenziale è la palla unitaria spettrale. Per $A$ di rango pieno $\nu$, $U_r$ o $V_r$ è quadrata e ortogonale, quindi $W = 0$ e la norma nucleare ha gradiente $U_r V_r^{\mathsf T}$.

## Una forma variazionale

Una matrice di rango al più $k$ è un prodotto $U V^{\mathsf T}$ con $k$ colonne in ogni fattore. La norma nucleare è il costo minimo di un prodotto di questo tipo.

::: theorem thm:mcp-variational (Forma variazionale della norma nucleare) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear norm"}
Sia $Z \in \mathbb{R}^{m \times n}$ e $k \ge \operatorname{rank} Z$. Allora
$$ \lVert Z \rVert_* = \min \Big\{ \tfrac12 \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) : U \in \mathbb{R}^{m \times k} , \ V \in \mathbb{R}^{n \times k} , \ U V^{\mathsf T} = Z \Big\} . $$ {#eq:mcp-variational}
:::

::: proof
Sia $Z = U_z \Sigma V_z^{\mathsf T}$ una SVD compatta di rango $r$. Se $U V^{\mathsf T} = Z$, allora
$$ \lVert Z \rVert_* = \operatorname{tr}(U_z^{\mathsf T} Z V_z) = \langle U^{\mathsf T} U_z , V^{\mathsf T} V_z \rangle \le \lVert U^{\mathsf T} U_z \rVert_F \, \lVert V^{\mathsf T} V_z \rVert_F \le \lVert U \rVert_F \, \lVert V \rVert_F \le \tfrac12 \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) , $$
per la disuguaglianza di Cauchy-Schwarz, perché $U_z$ e $V_z$ hanno colonne ortonormali, e per $2st \le s^2 + t^2$. Prendi $U = [U_z \Sigma^{1/2}, 0]$ e $V = [V_z \Sigma^{1/2}, 0]$, con $k - r$ colonne nulle. Allora $U V^{\mathsf T} = Z$ e $\lVert U \rVert_F^2 = \lVert V \rVert_F^2 = \operatorname{tr} \Sigma = \lVert Z \rVert_*$, quindi il minimo è raggiunto.
:::

Il teorema trasforma una penalità sulla norma nucleare in una penalità di tipo ridge su due fattori. La @sec:mcp-als la usa.

::: check chk:mcp-nuclear
1. Calcola la norma nucleare di $\operatorname{diag}(3, -4)$ e della matrice $2 \times 2$ con tutti gli elementi uguali a 1.
2. Dai un sottogradiente di $\lVert \cdot \rVert_*$ in $e_1 e_1^{\mathsf T} \in \mathbb{R}^{2 \times 2}$ diverso da $e_1 e_1^{\mathsf T}$.
3. Per $Z$ con righe $(1, 2)$ e $(2, 4)$, trova $U$ e $V$ con una colonna che raggiungono il minimo nell'@eq:mcp-variational.
:::
