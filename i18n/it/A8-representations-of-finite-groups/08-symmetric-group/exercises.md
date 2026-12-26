---
title: Esercizi
source: content/A8-representations-of-finite-groups/08-symmetric-group/exercises.md
source_hash: "737ce032"
translator: agent
reviewed_by: ""
---

::: exercise exr:symr-five-classes {level=1}
Scrivi ogni partizione di $5$ come tipo di ciclo di una permutazione in $S_5$, e determina la dimensione di ogni classe con la @prop:symr-centralizer-order. Quali classi appartengono ad $A_5$?
:::

::: exercise exr:symr-z-221 {level=1}
Calcola $z_{(2, 2, 1)}$. Elenca gli elementi del centralizzatore di $(1\ 2)(3\ 4)$ in $S_5$ e trova la dimensione della sua classe.
:::

::: exercise exr:symr-dim-m32 {level=1}
Dimostra che $\dim M^{(3, 2)} = 10$. Calcola $\xi^{(3, 2)}$ sulle sette classi di $S_5$ contando i tabloidi fissati.
:::

::: exercise exr:symr-incomparable {level=1}
Dimostra che due partizioni qualsiasi di $5$ sono confrontabili nell'ordine di dominanza. Trova tutte le coppie di partizioni di $6$ che non sono confrontabili.
:::

::: exercise exr:symr-centralizer-count {level=2}
Dimostra la @prop:symr-centralizer-order in un altro modo. Scrivi i cicli di una permutazione di tipo $\lambda$ come parentesi delle lunghezze $\lambda_1, \lambda_2, \dots$, e riempi le parentesi con $1, \dots, n$ in tutti gli $n!$ modi possibili. Dimostra che ogni permutazione di tipo $\lambda$ deriva da esattamente $z_\lambda$ riempimenti.
:::

::: exercise exr:symr-transpose-min {level=2}
Dimostra la @prop:symr-dominance-transpose in un altro modo. Dimostra che $\lambda'_1 + \dots + \lambda'_j = \min_{r \ge 0}\left(rj + \sum_{i > r}\lambda_i\right)$, e usa questa formula per confrontare $\lambda'$ e $\mu'$.
:::

::: exercise exr:symr-hook-character {level=2}
Dimostra che $\chi^{(2, 1^{n - 2})} = \varepsilon(\pi - 1)$, dove $\pi$ è il carattere di permutazione su $n$ punti. Calcola i suoi valori in una trasposizione e in un $n$-ciclo.
:::

::: exercise exr:symr-rational-powers {level=2}
Dimostra il @cor:symr-rational in un altro modo. Sia $\sigma \in S_n$ di ordine $m$. Dimostra che $\sigma^k$ è coniugata a $\sigma$ per ogni $k$ primo con $m$. Fai la media di $\chi(\sigma^k)$ su questi $k$, e dimostra che $\chi(\sigma)$ è razionale per ogni carattere $\chi$.
:::

::: exercise exr:symr-sum-z {level=2}
Dimostra che $\sum_\lambda 1/z_\lambda = 1$ e, per $n \ge 2$, $\sum_\lambda \varepsilon(\lambda)/z_\lambda = 0$, con le somme sulle partizioni di $n$. Qui $\varepsilon(\lambda)$ è il segno di una permutazione di tipo di ciclo $\lambda$.
:::

::: exercise exr:symr-s4-matrices {level=2}
Calcola $\langle \xi^\lambda, \xi^\mu \rangle$ per tutte le partizioni $\lambda$ e $\mu$ di $4$ contando le matrici (@prop:symr-gram). Usa la @prop:symr-triangular per scrivere ogni $\xi^\lambda$ come somma dei $\chi^\mu$.
:::

::: exercise exr:symr-lean-inverse {level=2 lean=true}
Mathlib scrive il tipo di ciclo di una permutazione $\sigma$ come `σ.cycleType`, e `Equiv.Perm.isConj_iff_cycleType_eq` afferma che due permutazioni sono coniugate esattamente quando hanno lo stesso tipo di ciclo. Usa questo per mostrare che ogni permutazione è coniugata alla sua inversa, così che i caratteri di $S_n$ siano reali.

```lean
import Mathlib.GroupTheory.Perm.Cycle.Type

example {n : ℕ} (σ : Equiv.Perm (Fin n)) : IsConj σ σ⁻¹ := by
  sorry
```
:::

::: lean exr:symr-lean-inverse
:::

::: exercise exr:symr-s6-table {level=2 compute=true}
Usa l'@alg:symr-gram-schmidt per calcolare la tabella di $S_6$ a partire dai caratteri $\xi^\lambda$. Verifica che le righe siano ortonormali, che i gradi siano $1, 5, 9, 10, 5, 16, 10, 5, 9, 5, 1$, e che solo $\chi^{(3, 2, 1)}$ si annulli su tutte le permutazioni dispari.
:::

::: exercise exr:symr-row-column-sort {level=3}
Dimostra il punto 1 del @lem:symr-row-column in un altro modo. Sposta i numeri di $s$ all'interno di ogni colonna, procedendo riga per riga per le righe $i = 1, 2, \dots$ di $t$. Al passo $i$, metti i numeri delle prime $i$ righe di $t$ nelle prime $i$ righe del nuovo riempimento.
:::

::: exercise exr:symr-unique-orbits {level=3}
Dimostra il punto 3 del @thm:symr-unique-common senza la formula di Mackey. Usa la reciprocità per scrivere $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = \langle \operatorname{Res}_{S_{\lambda'}}\xi^\lambda, \varepsilon \rangle$. Poi dimostra che $\varepsilon$ compare nel carattere di permutazione di un'orbita di $S_{\lambda'}$ sui tabloidi esattamente quando lo stabilizzatore è $1$, e trova l'unica orbita con questa proprietà.
:::

::: exercise exr:symr-split-direct {level=3}
Dimostra i punti 1 e 2 della @prop:symr-alternating-split senza la teoria di Clifford. Dimostra che $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_{A_n} = 1 + \langle \chi, \varepsilon\chi \rangle$. Quando $\chi = \varepsilon\chi$, scrivi $\operatorname{Res}\chi = \theta_1 + \theta_2$, e dimostra che il coniugio per $(1\ 2)$ scambia $\theta_1$ e $\theta_2$.
:::

::: exercise exr:symr-s5-gram-schmidt {level=3}
Calcola le righe $\chi^{(2, 2, 1)}$, $\chi^{(2, 1^3)}$ e $\chi^{(1^5)}$ della tabella di $S_5$ con il processo di Gram-Schmidt, a partire dai caratteri $\xi^\lambda$ e dalle righe trovate nella @sec:symr-tables. Verifica il risultato con la @prop:symr-conjugate.
:::

::: exercise exr:symr-frobenius-formula {level=4 source=frobenius1900}
Per un elenco $\alpha = (\alpha_1, \dots, \alpha_k)$ di interi con somma $n$, sia $\xi^\alpha = \xi^\mu$ quando gli $\alpha_i \ge 0$ ordinati danno la partizione $\mu$, e sia $\xi^\alpha = 0$ quando almeno un $\alpha_i$ è negativo. Sia $\lambda$ una partizione con $k$ parti, e poni $\delta = (k - 1, k - 2, \dots, 0)$.

1. Dimostra che $\xi^\alpha$ in una permutazione di tipo di ciclo $\rho$ è il coefficiente di $x_1^{\alpha_1} \cdots x_k^{\alpha_k}$ in $\prod_j (x_1^{\rho_j} + \dots + x_k^{\rho_j})$.
2. Poni $\omega_\lambda = \sum_{w \in S_k}\varepsilon(w)\,\xi^{\lambda + \delta - w(\delta)}$, dove $w(\delta)_i = \delta_{w(i)}$. Dimostra che il termine di ogni $w \ne 1$ ha una partizione che domina strettamente $\lambda$. Deduci che $\omega_\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} c_\mu\chi^\mu$ con interi $c_\mu$.
3. Verifica che $\omega_\lambda = \chi^\lambda$ per tutte le partizioni di $4$. Frobenius dimostrò che $\omega_\lambda = \chi^\lambda$ in generale.
:::

::: exercise exr:symr-column-sums {level=4 source=young1901}
Per un riempimento $t$ di $(2, 2)$, sia $e_t = \sum_q \varepsilon(q)\{qt\}$ in $M^{(2, 2)}$, con la somma sulle permutazioni $q$ che mandano ogni colonna di $t$ in sé stessa. Sia $t_1$ il riempimento con le righe $1, 2$ e $3, 4$, e sia $t_2$ quello con le righe $1, 3$ e $2, 4$.

1. Dimostra che $\sigma e_t = e_{\sigma t}$ per $\sigma \in S_4$.
2. Dimostra che $e_{t_1}$ e $e_{t_2}$ generano un sottomodulo di $M^{(2, 2)}$ di dimensione $2$, e trova le matrici di $(1\ 2)$, $(2\ 3)$ e $(3\ 4)$ in questa base.
3. Dimostra che il suo carattere è $\chi^{(2, 2)}$.
:::
