---
title: Esercizi
source: content/C5-data-analysis/12-matrix-completion/exercises.md
source_hash: "d0a6cd54"
translator: agent
reviewed_by: ""
---

::: exercise exr:mcp-two-by-two {level=1}
Dimostra che per ogni $A \in \mathbb{R}^{2 \times 2}$ vale $\lVert A \rVert_*^2 = \lVert A \rVert_F^2 + 2 |\det A|$. Calcola la norma nucleare della matrice con righe $(1, 2)$ e $(3, 4)$.
:::

::: exercise exr:mcp-threshold {level=1}
Sia $A = \operatorname{diag}(5, 2, 0.5)$. Calcola $\mathcal{D}_1(A)$ e $H_1(A)$, con i rispettivi ranghi e norme nucleari. Calcola l'@eq:mcp-prox con $\lambda = 1$ in entrambi e verifica che $\mathcal{D}_1(A)$ dà il valore minore.
:::

::: exercise exr:mcp-degrees {level=1}
Dimostra che ogni matrice $n \times p$ di rango $r$ è della forma $A B^{\mathsf T}$ con $A$ di dimensione $n \times r$ e $B$ di dimensione $p \times r$, entrambe di rango $r$. Dimostra che $A B^{\mathsf T} = A' B'^{\mathsf T}$ per due coppie di questo tipo se e solo se $A' = A R$ e $B' = B R^{-\mathsf T}$ per una matrice invertibile $R$ di dimensione $r \times r$. Concludi che queste matrici hanno $r (n + p - r)$ gradi di libertà e calcola il numero per $n = p = 200$ e $r = 5$.
:::

::: exercise exr:mcp-unrecoverable {level=2}
Dimostra la @prop:mcp-unrecoverable.
:::

::: exercise exr:mcp-als-ridge {level=2}
Dimostra la @prop:mcp-als-ridge.
:::

::: exercise exr:mcp-trace-subgradient {level=2}
Sia $X = U \Sigma V^{\mathsf T}$ una SVD compatta. Dimostra, usando la disuguaglianza sulla traccia @eq:cond-trace-inequality e senza il @thm:mcp-subdifferential, che $U V^{\mathsf T}$ è un sottogradiente della norma nucleare in $X$.
:::

::: exercise exr:mcp-psd-trace {level=2}
Dimostra che la norma nucleare di una matrice semidefinita positiva è la sua traccia e che una matrice simmetrica con autovalori $\lambda_i$ ha norma nucleare $\sum_i |\lambda_i|$. Dimostra che $|\operatorname{tr} A| \le \lVert A \rVert_*$ per ogni matrice quadrata $A$. Quando vale l'uguaglianza per una matrice simmetrica $A$?
:::

::: exercise exr:mcp-norm-chain {level=2}
Sia $A$ di rango $r \ge 1$. Dimostra che $\lVert A \rVert_2 \le \lVert A \rVert_F \le \lVert A \rVert_* \le \sqrt r \, \lVert A \rVert_F \le r \lVert A \rVert_2$. Quali matrici danno l'uguaglianza nella terza disuguaglianza?
:::

::: exercise exr:mcp-diagonal-subdifferential {level=3}
Fornisci una seconda dimostrazione del @thm:mcp-subdifferential. (a) Sia $\lVert \cdot \rVert$ una norma su $\mathbb{R}^d$ con norma duale $\lVert \cdot \rVert_D$ della @def:cond-dual-norm. Dimostra che $\partial \lVert x \rVert = \{ g : \lVert g \rVert_D \le 1 , \ \langle g, x \rangle = \lVert x \rVert \}$ e calcola il sottodifferenziale della norma 1. (b) Sia $\Sigma \in \mathbb{R}^{m \times n}$ diagonale con $\Sigma_{ii} = \sigma_i > 0$ per $i \le r$ e tutti gli altri elementi nulli. Dimostra che i sottogradienti di $\lVert \cdot \rVert_*$ in $\Sigma$ sono le matrici con blocchi $I_r$ e $W$ sulla diagonale, blocchi nulli altrove e $\lVert W \rVert_2 \le 1$. (c) Deduci il teorema da una SVD completa $A = \tilde U \Sigma \tilde V^{\mathsf T}$.
:::

::: exercise exr:mcp-balanced {level=3}
Sia $Z \in \mathbb{R}^{m \times n}$ e $k \ge \operatorname{rank} Z$. Dimostra che $\lVert Z \rVert_*$ è il minimo valore di $\lVert U \rVert_F \lVert V \rVert_F$ sulle fattorizzazioni $Z = U V^{\mathsf T}$ con $k$ colonne. Poi dimostra che ogni punto di minimo dell'@eq:mcp-variational è bilanciato: $U^{\mathsf T} U = V^{\mathsf T} V$. Considera i fattori $U (I + t E)$ e $V (I + t E)^{-\mathsf T}$ per $t$ piccolo.
:::

::: exercise exr:mcp-svt-trace {level=3}
Fornisci una seconda dimostrazione del @thm:mcp-svt che non usi il @thm:mcp-subdifferential. Dimostra, con la disuguaglianza sulla traccia @eq:cond-trace-inequality, che l'@eq:mcp-prox è almeno $\sum_i \big( \frac12 (\sigma_i(A) - \sigma_i(Z))^2 + \lambda \sigma_i(Z) \big)$, minimizza questa espressione rispetto ai numeri $\sigma_i(Z) \ge 0$ e verifica che $\mathcal{D}_\lambda(A)$ raggiunge la minorazione. Perché il punto di minimo è unico?
:::

::: exercise exr:mcp-soft-impute-rate {level=3}
Sia $Z^*$ il punto di minimo dell'@eq:mcp-objective. Estendi il @thm:mcp-soft-impute: dimostra che le matrici $Z_k$ di soft-impute soddisfano $f(Z_K) - f^* \le \lVert Z_0 - Z^* \rVert_F^2 / (2K)$ per $K \ge 1$. Usa la disuguaglianza $Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$ dalla dimostrazione del teorema con $Z = Z^*$.
:::

::: exercise exr:mcp-certificate {level=4 source=candes2009}
Sia $M$ di rango $r$ e con SVD compatta $U \Sigma V^{\mathsf T}$. Sia $T$ l'insieme delle matrici $U A^{\mathsf T} + B V^{\mathsf T}$ e siano $P_{T^\perp}(H) = (I - U U^{\mathsf T}) H (I - V V^{\mathsf T})$ e $P_T = I - P_{T^\perp}$. Supponi che (a) l'unico $H \in T$ con $P_\Omega(H) = 0$ sia $H = 0$ e (b) esista un $\Lambda$ con $P_\Omega(\Lambda) = \Lambda$ tale che $P_T(\Lambda) = U V^{\mathsf T}$ e $\lVert P_{T^\perp}(\Lambda) \rVert_2 < 1$. Dimostra che $M$ è l'unica soluzione dell'@eq:mcp-nuclear-min.
:::

::: exercise exr:mcp-tangent-bound {level=4 source=recht2011}
Sia $M \in \mathbb{R}^{n_1 \times n_2}$ e sia $T$ come nell'@exr:mcp-certificate, con spazio delle colonne $\mathcal{U}$ e spazio delle righe $\mathcal{V}$ di coerenza al più $\mu_0$. Dimostra che $\lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2 = \alpha + \beta - \alpha \beta$ con $\alpha = \lVert P_{\mathcal U} e_a \rVert^2$ e $\beta = \lVert P_{\mathcal V} e_b \rVert^2$ e concludi che è al più $\mu_0 r (n_1 + n_2) / (n_1 n_2)$. Per $\Omega$ del modello di Bernoulli con probabilità $q$, dimostra che $\mathbb{E} \, P_T P_\Omega P_T = q P_T$. Spiega perché la prima stima è importante per dimostrare che $q^{-1} P_T P_\Omega P_T$ è vicino a $P_T$.
:::

::: exercise exr:mcp-fractions {level=2 compute=true}
Completa il 30%, il 50% e il 70% degli elementi, con le maschere del seme 12 della @sec:mcp-opening. Usa soft-impute lungo il percorso dell'@alg:mcp-soft-impute e ALS con $k = 16$ e $\lambda = \lambda_3$ a partire dall'inizio del seme 1. Stampa l'errore relativo @eq:mcp-test-error sugli elementi nascosti per entrambi i metodi e per le medie di colonna.
:::

::: exercise exr:mcp-phase {level=2 compute=true}
Ripeti la @fig:mcp-phase con il pacchetto `complete`, per i ranghi da 1 a 6 e le frazioni da 0.1 a 0.9, con i seme della @sec:mcp-problem. Conta un tentativo come riuscito quando l'errore relativo di tutta la matrice è inferiore a $10^{-3}$. Poi ripeti con matrici $60 \times 60$ e confronta i confini.
:::

::: exercise exr:mcp-rpca-border {level=2 compute=true}
Esegui `RPCA` sulle matrici della @fig:mcp-rpca per i ranghi da 1 a 5 e con probabilità da 0.05 a 0.3 che un elemento sia sbagliato. Registra il numero di cicli, l'errore relativo di $L$ e se $S$ ha il supporto di $S_0$.
:::

::: exercise exr:mcp-lean-rank {level=2 lean=true}
In Lean con Mathlib, dimostra che $\operatorname{rank}(X^{\mathsf T} X) = \operatorname{rank} X$ per una matrice reale $X$. È per questo che gli autovalori di $A^{\mathsf T} A$ nell'@alg:mcp-svt contano i valori singolari non nulli. Mathlib contiene questo fatto come `Matrix.rank_transpose_mul_self`.

```lean
import Mathlib

open Matrix

theorem mcp_rank_gram {m n : Type*} [Fintype m] [Fintype n] (X : Matrix m n ℝ) :
    (Xᵀ * X).rank = X.rank := by
  sorry
```
:::

::: lean exr:mcp-lean-rank
:::
