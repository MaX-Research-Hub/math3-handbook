---
title: Esercizi
source: content/A8-representations-of-finite-groups/09-young-tableaux/exercises.md
source_hash: "39383806"
translator: agent
reviewed_by: ""
---

::: exercise exr:ytab-small-shapes {level=1}
Elenca i tableaux standard delle forme $(2, 2)$ e $(3, 1, 1)$. Confronta i loro numeri con il @thm:ytab-hook-length.
:::

::: exercise exr:ytab-hook-lengths {level=1}
Trova le lunghezze degli uncini di $(3, 3)$ e di $(4, 2, 1)$, e calcola $f^{(3, 3)}$ e $f^{(4, 2, 1)}$.
:::

::: exercise exr:ytab-polytabloid-21 {level=1}
Sia $t = 31|2$. Scrivi $e_t$ come combinazione di tabloidi, e poi nella base $e_{12|3}, e_{13|2}$.
:::

::: exercise exr:ytab-kostka-four {level=1}
Calcola $K_{\lambda\mu}$ per tutte le partizioni $\lambda$ e $\mu$ di $4$. Usa la regola di Young per scomporre ogni $\xi^\mu$, e confronta con la @sec:symr-tables.
:::

::: exercise exr:ytab-lean-transpose {level=1 lean=true}
Mathlib ha i diagrammi di Young come `YoungDiagram`, con il coniugato `μ.transpose`, e il lemma `YoungDiagram.transpose_transpose` afferma che `μ.transpose.transpose = μ`. Usalo per dimostrare che due diagrammi con lo stesso coniugato sono uguali.

```lean
import Mathlib.Combinatorics.Young.YoungDiagram

example (μ ν : YoungDiagram) (h : μ.transpose = ν.transpose) : μ = ν := by
  sorry
```
:::

::: lean exr:ytab-lean-transpose
:::

::: exercise exr:ytab-n-cycle-mn {level=2}
Dimostra di nuovo la @prop:ytab-n-cycle usando il @thm:ytab-murnaghan-nakayama. Dimostra che $\lambda$ ha una striscia di bordo di dimensione $n$ solo se $\lambda$ è un uncino $(n - k, 1^k)$, e trova la sua altezza.
:::

::: exercise exr:ytab-sum-squares-lattice {level=2}
Sia $\mu \vdash n$. Usa il @thm:ytab-branching e il @thm:indr-frobenius-reciprocity per dimostrare che $\operatorname{Ind}_{S_n}^{S_{n + 1}}\chi^\mu = \sum_\lambda \chi^\lambda$ con la somma sui $\lambda \vdash n + 1$ che coprono $\mu$. Deduci $\sum_\lambda f^\lambda = (n + 1)f^\mu$, e poi la @prop:ytab-sum-squares per induzione su $n$ dalla ricorrenza della @sec:symr-lattice.
:::

::: exercise exr:ytab-standard-rep {level=2}
Dimostra che i politabloidi standard di $S^{(n - 1, 1)}$ sono i $b_k = v_k - v_1$ per $k = 2, \dots, n$, nella notazione della @sec:ytab-specht. Trova la matrice dell'$n$-ciclo $(1\ 2\ \cdots\ n)$ in questa base, e verifica che la sua traccia sia $\chi^{(n - 1, 1)}$ in un $n$-ciclo.
:::

::: exercise exr:ytab-straighten {level=2}
Raddrizza $e_{123|54}$ con le relazioni di Garnir. Dimostra che $e_{123|54} = e_{123|45} - e_{134|25} + e_{135|24}$.
:::

::: exercise exr:ytab-conjugate {level=2}
Dimostra $f^{\lambda'} = f^\lambda$ in due modi: riflettendo i tableaux standard rispetto alla diagonale, e con il @thm:ytab-hook-length. Spiega perché questo è coerente con $\chi^{\lambda'} = \varepsilon\chi^\lambda$ della @prop:symr-conjugate.
:::

::: exercise exr:ytab-dominance-tabloids {level=2}
1. Sia $t$ il tableau di forma $(2, 1)$ con le righe $1\ 3$ e $2$. Applica il punto 1 del @lem:ytab-dominance-tabloids con $k = 2$ e $l = 3$, e verifica l'affermazione sui numeri $m_{ir}$.
2. Dimostra che il punto 2 del @lem:ytab-dominance-tabloids richiede che $t$ sia standard. Trova un tableau $t$ di forma $(2, 1)$ e $q \in C_t$ con $\{qt\} \triangleright \{t\}$.
:::

::: exercise exr:ytab-hooks-ten {level=2 compute=true}
Usa l'@alg:ytab-hook per calcolare $f^\lambda$ per le $42$ partizioni $\lambda$ di $10$. Verifica che $\sum_\lambda (f^\lambda)^2 = 10!$, e trova il più grande $f^\lambda$.
:::

::: exercise exr:ytab-submodule-field {level=3}
Sul campo $\mathbb{F}_2$ con due elementi, definisci $M^\lambda$, $e_t$ e $S^\lambda$ come nel capitolo, con la forma bilineare per cui i tabloidi sono ortonormali. Prendi $n = 2$ e $\lambda = (1, 1)$.

1. Dimostra che $S^{(1, 1)} \subseteq (S^{(1, 1)})^\perp$.
2. Dimostra che $S^{(1, 1)}$ non ha un complemento in $M^{(1, 1)}$ che sia un sottomodulo.
3. Quale passaggio della dimostrazione del @thm:ytab-irreducible non vale più?
:::

::: exercise exr:ytab-branching-young {level=3}
Dimostra la regola di ramificazione dalla regola di Young. Sia $\mu \vdash n - 1$, e sia $(\mu, 1)$ la partizione $\mu$ con una parte $1$ aggiunta.

1. Dimostra che $K_{\lambda(\mu, 1)} = \sum_\nu K_{\nu\mu}$ con la somma sui $\nu$ che $\lambda$ copre. Suggerimento: dove si trova l'elemento più grande?
2. Dimostra che $\xi^{(\mu, 1)} = \operatorname{Ind}_{S_{n - 1}}^{S_n}\xi^\mu$ con la @prop:indr-transitivity.
3. Deduci $\operatorname{Ind}\chi^\nu = \sum_\lambda \chi^\lambda$ con la somma sui $\lambda$ che coprono $\nu$, e poi il @thm:ytab-branching.
:::

::: exercise exr:ytab-hook-frobenius {level=3}
Sia $\lambda$ una partizione con $k$ parti, e poni $l_i = \lambda_i + k - i$. Dimostra che le lunghezze degli uncini nella riga $i$ sono i numeri $1, \dots, l_i$ senza gli $l_i - l_j$ per $j > i$. Deduci
$$ f^\lambda = \frac{n!}{l_1! \cdots l_k!}\prod_{i < j}(l_i - l_j) . $$
:::

::: exercise exr:ytab-basis-count {level=3}
Dai una seconda dimostrazione della @prop:ytab-sum-squares a partire dal reticolo. Siano $U$ e $D$ le applicazioni lineari sullo spazio con la base di tutte le partizioni, con $U\mu = \sum_{\lambda \text{ copre } \mu}\lambda$ e $D\lambda = \sum_{\lambda \text{ copre } \mu}\mu$.

1. Dimostra che in ogni diagramma le caselle che si possono aggiungere sono una in più di quelle che si possono togliere. Deduci $DU - UD = 1$.
2. Dimostra che $U^n\emptyset = \sum_{\lambda \vdash n} f^\lambda\lambda$, e che $D^nU^n\emptyset = n!\,\emptyset$.
3. Deduci $\sum_\lambda (f^\lambda)^2 = n!$. Poi dimostra che la parte di indipendenza lineare del @thm:ytab-standard-basis, insieme al @cor:chor-sum-squares, implica la parte di generazione.
:::

::: exercise exr:ytab-mn-proof {level=4 source=sagan2001}
Dimostra il @thm:ytab-murnaghan-nakayama. Sia $\lambda$ una partizione con al più $k$ parti, poni $l_i = \lambda_i + k - i$, e sia $L = \{l_1, \dots, l_k\}$.

1. Dimostra che le strisce di bordo di dimensione $r$ di $\lambda$ corrispondono agli $l \in L$ con $l - r \ge 0$ e $l - r \notin L$. Rimuovere la striscia sostituisce $l$ con $l - r$, e l'altezza è il numero di elementi di $L$ tra $l - r$ e $l$.
2. Usa l'@exr:symr-frobenius-formula, con il fatto di Frobenius che $\omega_\lambda = \chi^\lambda$, per dimostrare che $\chi^\lambda$ nel tipo di ciclo $\rho$ è il coefficiente di $x_1^{l_1} \cdots x_k^{l_k}$ in $\prod_{i < j}(x_i - x_j)\prod_m (x_1^{\rho_m} + \dots + x_k^{\rho_m})$.
3. Moltiplica per $x_1^{\rho_1} + \dots + x_k^{\rho_1}$ per ultimo, e usa il punto 1 per ricavarne la regola.
:::

::: exercise exr:ytab-jucys-murphy {level=4 source=okounkovvershik1996}
Per $k = 2, \dots, n$, l'elemento di Jucys-Murphy è $X_k = \sum_{i < k}(i\ k)$ in $\mathbb{C}[S_n]$. Il contenuto della casella $(i, j)$ è $j - i$.

1. Dimostra che gli $X_k$ commutano, e che $T_k = X_2 + \dots + X_k$ è la somma delle trasposizioni di $S_k$, che è centrale in $\mathbb{C}[S_k]$.
2. Sia $t$ un tableau standard. Dimostra che il coefficiente di $\{t\}$ in $e_{\tau t}$, per una trasposizione $\tau$, è $1$ se $\tau$ scambia due numeri di una riga di $t$, $-1$ se scambia due numeri di una colonna, e $0$ altrimenti. Deduci che $T_n$ agisce su $S^\lambda$ come la somma dei contenuti delle caselle di $\lambda$.
3. La regola di ramificazione scompone $S^\lambda$ in rette, una per ogni tableau standard $t$, per restrizione a $S_{n - 1}, S_{n - 2}, \dots, S_1$. Dimostra che $X_k$ agisce sulla retta di $t$ come il contenuto della casella di $k$.
:::
