---
title: La dimensione di Hausdorff
source: content/N6-measure/13-hausdorff/04-haus-dimension.md
source_hash: "0a1fe2ae"
translator: agent
reviewed_by: ""
---

Per l'insieme di Cantor, il ricoprimento con $C_k$ dà $\mathcal{H}^s_\delta(C) \le (2 \cdot 3^{-s})^k$ con $\delta = 3^{-k}$. La @fig:haus-jump mostra queste maggiorazioni in funzione di $s$. Al crescere di $k$ tendono a $\infty$ a sinistra di $\log 2/\log 3$ e a $0$ alla sua destra. Il teorema successivo mostra che ogni insieme si comporta in questo modo.

::: figure fig:haus-jump {fig=n6-haus-jump width=0.8}
Le maggiorazioni $(2 \cdot 3^{-s})^k$ per $\mathcal{H}^s(C)$, in funzione di $s \in [0, 1]$, per $k = 1, 2, 4, 8, 16$, troncate all'altezza $3$. Tutte passano per $(s_0, 1)$ con $s_0 = \log 2/\log 3 \approx 0.6309$ (tratteggiata).
:::

::: theorem thm:haus-jump (Il salto)
Sia $E \subseteq X$ e $0 \le s < t$. Se $\mathcal{H}^s(E) < \infty$, allora $\mathcal{H}^t(E) = 0$. Quindi se $\mathcal{H}^t(E) > 0$, allora $\mathcal{H}^s(E) = \infty$.
:::

::: proof
Per un δ-ricoprimento $\{U_j\}$ di $E$, $\sum_j (\operatorname{diam} U_j)^t \le \delta^{t - s} \sum_j (\operatorname{diam} U_j)^s$. Quindi $\mathcal{H}^t_\delta(E) \le \delta^{t - s} \mathcal{H}^s_\delta(E) \le \delta^{t - s} \mathcal{H}^s(E)$, che tende a $0$ con $\delta$.
:::

Quindi $s \mapsto \mathcal{H}^s(E)$ è $\infty$ fino a un certo punto e $0$ da lì in poi. Solo in quel punto può assumere un valore in $(0, \infty)$.

::: definition def:haus-dimension (Dimensione di Hausdorff)
La **dimensione di Hausdorff** di $E \subseteq X$ è
$$ \dim_H E = \sup\{ s \ge 0 : \mathcal{H}^s(E) = \infty \} = \inf\{ s \ge 0 : \mathcal{H}^s(E) = 0 \} , $$
con $\sup \varnothing = 0$ e $\inf \varnothing = \infty$.
:::

Le due formule coincidono per il @thm:haus-jump. Nel punto $s = \dim_H E$, $\mathcal{H}^s(E)$ può essere $0$, $\infty$ o un numero intermedio. Se $0 < \mathcal{H}^s(E) < \infty$, allora $\dim_H E = s$.

::: proposition prop:haus-countable-stability
Siano $A, E, E_1, E_2, \dots \subseteq X$.

1. Se $A \subseteq E$, allora $\dim_H A \le \dim_H E$.
2. $\dim_H \bigcup_i E_i = \sup_i \dim_H E_i$.
3. Un insieme numerabile ha dimensione di Hausdorff $0$.
4. Se $f : E \to Y$ è di Lipschitz con costante $L$, allora $\dim_H f(E) \le \dim_H E$.
:::

::: proof
(1) $\mathcal{H}^s$ è monotona. (2) La disuguaglianza $\ge$ segue da (1). Se $s > \sup_i \dim_H E_i$, allora $\mathcal{H}^s(E_i) = 0$ per ogni $i$, quindi $\mathcal{H}^s(\bigcup_i E_i) \le \sum_i \mathcal{H}^s(E_i) = 0$. (3) Un punto ha $\mathcal{H}^0 = 1$ e quindi dimensione $0$; usiamo poi (2). (4) Se $s > \dim_H E$, allora $\mathcal{H}^s(f(E)) \le L^s \mathcal{H}^s(E) = 0$ per la @prop:haus-lipschitz.
:::

::: example ex:haus-dimension-examples
1. In $\mathbb{R}^n$, $\dim_H E \le n$ per ogni $E$. Infatti $\mathbb{R}^n$ è un'unione numerabile di cubi unitari, ciascuno con $\mathcal{H}^n = \kappa_n < \infty$ (@prop:haus-lebesgue-line), quindi $\mathcal{H}^t(\mathbb{R}^n) = 0$ per $t > n$. Un aperto non vuoto contiene un cubo $Q'$ con $\mathcal{H}^n(Q') = \kappa_n m_n(Q') > 0$, quindi la sua dimensione è $n$.
2. Sia $\gamma : [a, b] \to \mathbb{R}^n$ con derivata continua e non costante. Per la disuguaglianza del valor medio, $\gamma$ è di Lipschitz, quindi $\dim_H \gamma([a, b]) \le 1$. Prendiamo un versore $v$ tale che $t \mapsto \gamma(t) \cdot v$ non sia costante. L'applicazione $p(x) = x \cdot v$ è di Lipschitz con $L = 1$, e $p(\gamma([a, b]))$ è un intervallo di lunghezza positiva. Quindi $0 < m(p(\gamma([a,b]))) \le \mathcal{H}^1(\gamma([a, b]))$, e la curva ha dimensione $1$.
3. Gli insiemi $\mathbb{Q}$, $\mathbb{Q}^n$ e i numeri algebrici sono numerabili, quindi hanno dimensione $0$.
:::

::: check chk:haus-dimension
1. Se $\mathcal{H}^1(E) = 5$, quanto valgono $\mathcal{H}^{1/2}(E)$, $\mathcal{H}^2(E)$ e $\dim_H E$?
2. Calcola $\dim_H \big( ([0, 1] \times \{0\}) \cup \mathbb{Q}^2 \big)$ in $\mathbb{R}^2$.
3. Dai un'applicazione di Lipschitz che abbassa la dimensione del quadrato unitario.
:::
