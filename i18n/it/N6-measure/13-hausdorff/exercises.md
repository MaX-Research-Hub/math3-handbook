---
title: Esercizi
source: content/N6-measure/13-hausdorff/exercises.md
source_hash: "6f0f6490"
translator: agent
reviewed_by: ""
---

::: exercise exr:haus-middle-half {level=1}
L'insieme di Cantor che si ottiene togliendo la metà centrale è l'attrattore di $x/4$ e $x/4 + \frac34$. Trova la sua dimensione di similitudine e la sua dimensione di Hausdorff.
:::

::: exercise exr:haus-finite {level=1}
Sia $E$ un insieme di $k$ punti in uno spazio metrico. Trova $\mathcal{H}^0(E)$, $\mathcal{H}^s(E)$ per $s > 0$ e $\dim_H E$.
:::

::: exercise exr:haus-delta-not-metric {level=1}
Dimostra che $\mathcal{H}^0_1$ non è una misura esterna metrica su $\mathbb{R}$. Usa $A = \{0\}$ e $B = \{\frac12\}$.
:::

::: exercise exr:haus-heuristic {level=2}
Sia $F$ l'attrattore delle similitudini $f_1, \dots, f_q$ di $\mathbb{R}^n$ con rapporti $r_i \in (0, 1)$. Supponi che gli insiemi $f_i(F)$ siano disgiunti e che $0 < \mathcal{H}^t(F) < \infty$ per qualche $t$. Dimostra che $t$ è la dimensione di similitudine.
:::

::: exercise exr:haus-even-digits {level=2}
Sia $E$ l'insieme dei numeri $\sum_{k \ge 1} a_k 10^{-k}$ con ogni $a_k \in \{0, 2, 4, 6, 8\}$. Dimostra che $E$ è autosimile e trova $\dim_H E$.
:::

::: exercise exr:haus-carpet {level=2}
Dividi il quadrato unitario in $9$ quadrati di lato $\frac13$ e rimuovi quello centrale aperto. Ripeti l'operazione in ogni quadrato rimanente. Ciò che resta è il tappeto di Sierpiński. Dimostra che la sua dimensione di Hausdorff è $\log 8/\log 3$.
:::

::: exercise exr:haus-one-over-n {level=2}
Sia $E = \{1/n : n \ge 1\}$. Dimostra che $\dim_H E = 0$ e che $\lfloor \delta^{-1/2} \rfloor \le N_\delta(E) \le 2 \delta^{-1/2} + 1$ per $0 < \delta < 1$, quindi $\dim_B E = \frac12$.
:::

::: exercise exr:haus-cantor-box {level=2}
Dimostra che $2^k \le N_{3^{-k}}(C) \le 2^{k+1}$ per l'insieme di Cantor $C$ e deduci $\dim_B C = \log 2/\log 3$.
:::

::: exercise exr:haus-unequal {level=2}
Sia $F$ l'attrattore di $x/2$ e $x/4 + \frac34$ su $\mathbb{R}$. Dimostra che $\dim_H F = \log\frac{1 + \sqrt5}{2} / \log 2$.
:::

::: exercise exr:haus-graph {level=2}
Sia $f : [0, 1] \to \mathbb{R}$ di Lipschitz con costante $L$ e sia $G = \{ (x, f(x)) : 0 \le x \le 1 \}$. Dimostra che $1 \le \mathcal{H}^1(G) \le \sqrt{1 + L^2}$, quindi $\dim_H G = 1$.
:::

::: exercise exr:haus-metric-converse {level=3}
Sia $\mu^*$ una misura esterna su uno spazio metrico $X$ per la quale ogni insieme chiuso è misurabile. Dimostra che $\mu^*$ è una misura esterna metrica.
:::

::: exercise exr:haus-content {level=3}
Sia $\mathcal{H}^s_\infty(E)$ l'estremo inferiore di $\sum_j (\operatorname{diam} U_j)^s$ su tutti i ricoprimenti numerabili di $E$, senza vincolo sui diametri. Dimostra che $\mathcal{H}^s(E) = 0$ esattamente quando $\mathcal{H}^s_\infty(E) = 0$.
:::

::: exercise exr:haus-hausdorff {level=4 source=hausdorff1918}
L'articolo di Hausdorff [@hausdorff1918] dimostrò che l'insieme di Cantor ha misura positiva e finita di ordine $s = \log 2/\log 3$. Dimostra che $\mathcal{H}^s(C) = 1$ nel modo seguente.

1. Dimostra che $c(y) - c(x) \le (y - x)^s$ per gli estremi $x \le y$ degli intervalli di $C_k$, per induzione su $k$. Per $x \le \frac13$ e $y \ge \frac23$, poni $u = \frac13 - x$ e $v = y - \frac23$ e usa il fatto che $t^s$ è concava e $2^{1/s} = 3$.
2. Estendi la stima a tutti gli $0 \le x \le y \le 1$ e concludi con il @thm:haus-mass-distribution.
:::

::: exercise exr:haus-hutchinson {level=4 source=hutchinson1981}
L'articolo di Hutchinson [@hutchinson1981] dimostrò la parte (2) del @thm:haus-self-similar sotto la condizione dell'insieme aperto. Dimostra che la condizione è necessaria: per $x/2$, $x/2 + \frac14$ e $x/2 + \frac12$ su $\mathbb{R}$, trova la dimensione di similitudine $s$, l'attrattore e la sua dimensione. Poi dimostra direttamente che la condizione dell'insieme aperto non vale.
:::

::: exercise exr:haus-compute {level=2 compute=true}
Con l'@alg:haus-box-count, fai girare il gioco del caos per $x/2$ e $x/4 + \frac34$ con $10^6$ punti e trova la pendenza per $\delta = 2^{-k}$, $k = 4, \dots, 14$. Confrontala con l'@exr:haus-unequal. Che numeri sono i conteggi $N_\delta$?
:::

::: exercise exr:haus-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che l'insieme dei numeri razionali in $\mathbb{R}$ ha dimensione di Hausdorff $0$: `dimH (Set.range ((↑) : ℚ → ℝ)) = 0`. Usa `Set.Countable.dimH_zero`.
:::
