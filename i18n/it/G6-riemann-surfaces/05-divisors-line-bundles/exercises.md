---
title: Esercizi
source: content/G6-riemann-surfaces/05-divisors-line-bundles/exercises.md
source_hash: "286b4713"
translator: agent
reviewed_by: ""
---

::: exercise exr:divl-rational {level=1}
Sia $f = (z^2 - 1)/z$ su $\mathbb{P}^1$.

1. Trova $\operatorname{div} f$ e verifica che il suo grado è $0$.
2. Trova $\operatorname{div}(df)$ e verifica che il suo grado è $-2$.
:::

::: exercise exr:divl-equivalence {level=1}
1. Dimostra che $\sim$ è una relazione di equivalenza su $\operatorname{Div}(X)$, e che $D \sim D'$ e $E \sim E'$ implicano $D + E \sim D' + E'$.
2. Dimostra che $D \geq 0$ e $\deg D = 0$ implicano $D = 0$.
:::

::: exercise exr:divl-sphere-space {level=1}
Su $\mathbb{P}^1$ trova una base di $L(D)$ e verifica $l(D) = \deg D + 1$ per:

1. $D = 2 \infty$;
2. $D = [0] + [1]$;
3. $D = 3 \infty - 2 [1]$.
:::

::: exercise exr:divl-base-points {level=1}
Sia $X$ la superficie $y^2 = x^5 - 1$. Usa l'@eq:divl-genus-two-dimensions per stabilire per ogni $n$ con $0 \leq n \leq 6$ se $\infty$ è un punto base di $|n \infty|$. Dimostra che nessun altro punto è un punto base di $|n \infty|$.
:::

::: exercise exr:divl-sphere-bundle {level=1}
Usa il ricoprimento $U_0 = \mathbb{C}$, $U_1 = \mathbb{P}^1 \setminus \{ 0 \}$ di $\mathbb{P}^1$ e $w = 1/z$.

1. Dimostra che $f_0 = z (z - 1)$ e $f_1 = 1 - w$ sono equazioni locali di $[0] + [1]$, e che danno la funzione di transizione di $O(2)$.
2. Trova i divisori delle sezioni di $O(2)$ con $s_0 = z^2 + 1$, $s_0 = z$ e $s_0 = 1$.
:::

::: exercise exr:divl-torsion {level=2}
Sia $X$ la superficie $y^2 = x^5 - 1$ e $P_+ = (0, i)$.

1. Dimostra che $\operatorname{div}(y - i) = 5 P_+ - 5 \infty$.
2. Dimostra che la classe di $P_+ - \infty$ in $\operatorname{Cl}^0(X)$ ha ordine $5$.
3. Trova i divisori di $x - 1$ e di $dy$.
:::

::: exercise exr:divl-degree-zero {level=2}
Sia $D$ un divisore di grado $0$ su una superficie di Riemann compatta $X$.

1. Dimostra che $l(D) = 1$ se $D$ è principale, e $l(D) = 0$ altrimenti.
2. Sia $K$ un divisore canonico su una superficie $X$ di genere $1$. Deduci che $K$ è principale se e solo se $X$ ammette un differenziale olomorfo non nullo, e che in tal caso questo differenziale non ha zeri.
:::

::: exercise exr:divl-tensor {level=2}
Siano $D$ ed $E$ divisori su una superficie di Riemann compatta.

1. Dimostra che $O(D) \otimes O(E) \cong O(D + E)$, con equazioni locali su un ricoprimento comune.
2. Quale applicazione bilineare $L(D) \times L(E) \to L(D + E)$ induce il prodotto delle sezioni? Mostra con un esempio su $\mathbb{P}^1$ che i prodotti possono non generare $L(D + E)$ quando $\deg D < 0$.
:::

::: exercise exr:divl-torus-functions {level=2}
Sia $X = \mathbb{C}/\Lambda$.

1. Trova $l(n [0])$ per $0 \leq n \leq 4$ a partire dagli ordini possibili dei poli in $[0]$, senza usare la @prop:divl-torus-spaces.
2. Esprimi $\wp^2$ nella base $1, \wp, \wp', \wp''$ di $L(4 [0])$.
3. Siano $a \neq b$ punti diversi da $0$ con $a + b \neq 0$. Scrivi una funzione di $L(3 [0])$ con zeri semplici oppure con uno zero doppio in $a$, $b$ e $-(a + b)$ come determinante in $\wp$ e $\wp'$.
:::

::: exercise exr:divl-degree-two {level=2}
Sia $X = \mathbb{C}/\Lambda$, e sia $D$ un divisore di grado $2$ su $X$.

1. Dimostra che $|D|$ è formato dai divisori $[p] + [q]$ con $p + q = S(D)$.
2. Dimostra che $|D|$ è privo di punti base, e che $\varphi_D \colon X \to \mathbb{P}^1$ ha grado $2$.
3. Trova i punti di ramificazione di $\varphi_D$.
:::

::: exercise exr:divl-dimension-equality {level=3}
Sia $X$ una superficie di Riemann compatta, e sia $D$ un divisore di grado $d \geq 1$ con $l(D) = d + 1$. Dimostra che $X$ è biolomorfa a $\mathbb{P}^1$. Prima abbassa il grado a $1$.
:::

::: exercise exr:divl-trivial-bundle {level=3}
Sia $L$ un fibrato in rette olomorfo su una superficie di Riemann compatta $X$. Non usare il @thm:divl-meromorphic-section.

1. Dimostra che $L$ è banale se e solo se ammette una sezione olomorfa senza zeri.
2. Dimostra che $L$ è banale se e solo se sia $L$ sia il suo duale $L^{-1}$ hanno sezioni olomorfe non nulle.
3. Dimostra che ogni isomorfismo da $L$ a se stesso è la moltiplicazione per una costante.
:::

::: exercise exr:divl-canonical-metric {level=3}
Su $\mathbb{P}^1$ definisci una metrica sul fibrato canonico ponendo $|dz|^2 = (1 + |z|^2)^2$.

1. Dimostra che si estende a una metrica in $\infty$.
2. Calcola direttamente l'integrale @eq:divl-degree-curvature per questa metrica, e confrontalo con $2g - 2$.
3. Calcola $\frac{i}{2 \pi} \int_{|z| < R} \Theta$ per la metrica $h_0$ su $O(1)$ con il teorema di Stokes sul disco, senza l'integrale @eq:divl-fs-disc.
:::

::: exercise exr:divl-quartic {level=3}
Sia $X = \mathbb{C}/\Lambda$.

1. Dimostra che $1, \wp, \wp', \wp^2$ è una base di $L(4 [0])$.
2. Dimostra che $\varphi = (1 : \wp : \wp' : \wp^2)$ è un embedding di $X$ in $\mathbb{P}^3$, e trova $\varphi(0)$.
3. Dimostra che l'immagine è l'intersezione delle due quadriche $X_0 X_3 = X_1^2$ e $X_2^2 = 4 X_1 X_3 - g_2 X_0 X_1 - g_3 X_0^2$.
:::

::: exercise exr:divl-dedekind-weber {level=4 source=dedekindweber1882}
Dedekind e Weber ricavarono i punti di una superficie dal suo campo di funzioni. Sia $X$ la superficie $y^2 = h(x)$, dove $h$ ha grado $2g + 1$, $g \geq 1$, e radici distinte, e sia $M$ il campo delle funzioni meromorfe su $X$. Una valutazione discreta di $M$ è un'applicazione $v$ da $M \setminus \{ 0 \}$ su $\mathbb{Z}$ con $v(fg) = v(f) + v(g)$, $v(f + g) \geq \min(v(f), v(g))$ se $f + g \neq 0$, e $v(c) = 0$ per le costanti $c \neq 0$. Ogni $\operatorname{ord}_p$ ne è una.

1. Sia $v$ una valutazione discreta con $v(x) \geq 0$. Dimostra che $v(y) \geq 0$, e che $I = \{ f \in \mathbb{C}[x, y] : f = 0 \text{ oppure } v(f) > 0 \}$ è l'insieme delle funzioni in $\mathbb{C}[x, y]$ che si annullano in un punto $P \in X$, $P \neq \infty$.
2. Dimostra che ogni $f \in M$ con $\operatorname{ord}_P f = 0$ è un quoziente $q_1/q_2$ con $q_1, q_2 \in \mathbb{C}[x, y]$ e $q_1(P) \neq 0$, $q_2(P) \neq 0$. Deduci $v = \operatorname{ord}_P$.
3. Dimostra che $v(x) < 0$ dà $v = \operatorname{ord}_\infty$. Quindi i punti di $X$ corrispondono alle valutazioni discrete di $M$.
:::

::: exercise exr:divl-brill-noether {level=4 source=brillnoether1874}
Brill e Noether studiarono gruppi di punti che si muovono in famiglie più grandi del previsto. Sia $X$ una superficie di Riemann compatta, e sia $D = p_1 + \dots + p_d$ con $d \geq 1$ punti distinti. Siano $\omega_1, \dots, \omega_m$ una base di $\Omega(X)$, e sia $z_k$ una carta centrata in $p_k$. Scrivi $\omega_i = w_i \, dz_k$ vicino a $p_k$ e $B_{ik} = w_i(p_k)$.

1. Sia $f \in L(D)$ con coefficiente $c_k$ in $1/z_k$ vicino a $p_k$. Dimostra che $\sum_k B_{ik} c_k = 0$ per ogni $i$.
2. Deduci che $l(D) \leq d + 1 - \operatorname{rank} B$.
3. Sia $X$ la superficie $y^2 = x^5 - 1$ e sia $D = p + q$ con $p \neq q$, tutti e due diversi da $\infty$. Dimostra che $l(D) = 2$ se $x(p) = x(q)$, e $l(D) = 1$ altrimenti.
:::

::: exercise exr:divl-compute {level=2 compute=true}
Usa il pacchetto `divisors`, oppure un programma tuo, per $y^2 = x^5 - 1$.

1. Stampa una base di $L(n \infty)$ per $0 \leq n \leq 10$, e confronta $l(n \infty)$ con $n + 1 - g$, dove $g = 2$. Per quali $n$ i numeri differiscono?
2. Stampa i divisori di $x$, $y$ e $x - 1 + y$, e verifica che i loro gradi sono $0$.
:::

::: exercise exr:divl-lean {level=2 lean=true}
In Mathlib il divisore di una funzione $f \colon \mathbb{C} \to \mathbb{C}$ su un insieme $U$ è `MeromorphicOn.divisor f U`. Dimostra in Lean che il divisore di una costante è $0$, e che un fattore costante $c \neq 0$ non cambia il divisore. I teoremi `MeromorphicOn.divisor_const` e `MeromorphicOn.divisor_const_smul` aiutano.

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.Meromorphic.Divisor

open MeromorphicOn

example (c : ℂ) (U : Set ℂ) : divisor (fun _ : ℂ => c) U = 0 := by
  sorry

example (c : ℂ) (hc : c ≠ 0) (f : ℂ → ℂ) (U : Set ℂ) :
    divisor (c • f) U = divisor f U := by
  sorry
```
:::
