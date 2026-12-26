---
title: Spazi di Fréchet
source: content/N7-functional-analysis/12-schwartz-distributions/03-lcvx-frechet.md
source_hash: "b09a0271"
translator: agent
reviewed_by: ""
---

G1 ha trovato una metrica completa sulle funzioni reali di $C(\mathbb{R})$ a partire dalle sue seminorme $p_k$ (@exr:fsp-metric-r). Per le funzioni complesse si usano la parte reale e la parte immaginaria. La stessa formula vale per ogni famiglia numerabile.

::: theorem thm:lcvx-frechet-metric (Una famiglia numerabile dà una metrica)
Sia $X$ uno spazio localmente convesso la cui famiglia è una successione $p_1, p_2, \ldots$ di seminorme, e sia
$$ d(x, y) = \sum_{k \ge 1} 2^{-k} \min \big( 1, p_k(x - y) \big) . $$ {#eq:lcvx-metric}
1. $d$ è una metrica su $X$ con $d(x + z, y + z) = d(x, y)$.
2. La metrica $d$ induce la topologia della famiglia.
3. Una successione $(x_j)$ è una successione di Cauchy per $d$ esattamente quando $p_k(x_i - x_j) \to 0$ per $i, j \to \infty$, per ogni $k$.
:::

::: proof
Parte 1. Ogni termine è al più $2^{-k}$, e $d$ dipende solo da $x - y$. Poiché $p_k(-z) = p_k(z)$, si ha $d(x, y) = d(y, x)$. Se $d(x, y) = 0$, allora $p_k(x - y) = 0$ per ogni $k$, quindi $x = y$. Poiché $t \mapsto \min(1, t)$ è crescente e $\min(1, a + b) \le \min(1, a) + \min(1, b)$ per $a, b \ge 0$, la disuguaglianza triangolare vale termine a termine.

Parte 2. Sia $\varepsilon > 0$ e scegli $N$ tale che $2^{-N} < \varepsilon/2$. Se $\max_{k \le N} p_k(y - x) < \varepsilon/2$, allora
$$ d(x, y) < \sum_{k \le N} 2^{-k} \frac{\varepsilon}{2} + \sum_{k > N} 2^{-k} < \frac{\varepsilon}{2} + 2^{-N} < \varepsilon . $$
Quindi ogni palla $B_d(x, \varepsilon)$ contiene un insieme di base in $x$. Viceversa, sia $U(x; p_{k_1}, \dots, p_{k_m}; r)$ un insieme di base con $r \le 1$, e sia $K = \max_i k_i$. Se $d(x, y) < 2^{-K} r$, allora per $k \le K$ il singolo termine dà $\min(1, p_k(y - x)) < r \le 1$, quindi $p_k(y - x) < r$. Dunque la palla $B_d(x, 2^{-K} r)$ è contenuta nell'insieme di base.

Parte 3. Le stesse due stime, con $x_i$ e $x_j$ al posto di $x$ e $y$, mostrano che $d(x_i, x_j) \to 0$ esattamente quando ogni $p_k(x_i - x_j) \to 0$.
:::

::: lean thm:lcvx-frechet-metric
:::

La metrica non è una norma, poiché $d \le 1$ su tutto $X$. Se sostituisci $p_k$ con $\max_{j \le k} p_j$ ottieni la stessa topologia e una famiglia crescente.

::: definition def:lcvx-frechet (Spazio di Fréchet)
Uno **spazio di Fréchet** è uno spazio localmente convesso la cui topologia viene da una successione $p_1, p_2, \ldots$ di seminorme, ed è completo: ogni successione $(x_j)$ con $p_k(x_i - x_j) \to 0$ per $i, j \to \infty$ per ogni $k$ converge in $X$.
:::

::: lean def:lcvx-frechet
:::

Per il @thm:lcvx-frechet-metric, uno spazio di Fréchet è uno spazio metrico completo con la metrica invariante @eq:lcvx-metric.

::: example ex:lcvx-frechet-spaces (Spazi di Fréchet)
1. Ogni spazio di Banach, con la sua norma.
2. $C(\mathbb{R})$ con le seminorme $p_k$. La sua metrica @eq:lcvx-metric è completa per l'@exr:fsp-metric-r, applicata alle parti reale e immaginaria.
3. $C^\infty[0, 1]$ con le norme $q_k$. L'@exr:lcvx-smooth-complete chiede di dimostrare che è completo.
4. $\mathbb{R}^{\mathbb{N}}$ con $p_n(x) = |x_n|$. Una successione di Cauchy converge in ogni coordinata, quindi converge. Questo spazio di Fréchet non ha una norma continua, per il @cor:lcvx-no-norm.
:::

## Vale il teorema di Baire

Uno spazio di Fréchet è uno spazio metrico completo, quindi vale il teorema di Baire (@thm:baire-category).

::: theorem thm:lcvx-frechet-baire (Applicazione aperta e Banach-Steinhaus negli spazi di Fréchet)
Siano $X$ e $Y$ spazi di Fréchet con le famiglie $(p_k)$ e $(q_l)$.

1. Un'applicazione lineare continua $T$ di $X$ su $Y$ manda insiemi aperti in insiemi aperti. Quindi una biiezione lineare continua $T : X \to Y$ ha inversa continua.
2. Siano $T_j : X \to Y$ applicazioni lineari continue tali che $T_j x$ converga per ogni $x \in X$. Allora $T x = \lim_j T_j x$ è un'applicazione lineare continua. Per ogni $l$ esistono una costante $C$ e un indice $k$ tali che $q_l(T_j x) \le C \max_{i \le k} p_i(x)$ per ogni $j$ e ogni $x$.
:::

::: lean thm:lcvx-frechet-baire
:::

Le dimostrazioni del Capitolo 5 valgono con gli insiemi di base al posto delle palle, e non le ripetiamo. Nella dimostrazione del @thm:omap-open-mapping, il passo 1 applica il teorema di Baire in $Y$ alle chiusure degli insiemi $n \, T(V)$, per un insieme di base $V$ convesso e bilanciato in $0$. Il passo 2 usa solo la completezza di $X$. Per la parte 2, gli insiemi
$$ F_n = \{ x \in X : q_l(T_j x) \le n \text{ per ogni } j \} $$
sono chiusi e ricoprono $X$. Per il teorema di Baire uno di questi contiene un insieme di base, e questo dà la maggiorazione, come nel @thm:baire-uniform-boundedness.

G1 aveva promesso che N7 rende $C(K)$ un esempio fondamentale di spazio di Banach, con il teorema di Baire alla base dei suoi teoremi principali. Il @thm:lcvx-frechet-baire mostra che lo stesso teorema è alla base delle versioni di Fréchet, per $C(\mathbb{R})$, $C^\infty[0, 1]$ e gli spazi della sezione successiva.

::: check chk:lcvx-frechet
1. In $\mathbb{R}^{\mathbb{N}}$ con la metrica @eq:lcvx-metric, calcola $d(0, x)$ per $x = (1, 1, 1, \ldots)$ e per $x = (0, 5, 0, 0, \ldots)$.
2. La successione $x_j = (j, 0, 0, \ldots)$ ha una sottosuccessione convergente in $\mathbb{R}^{\mathbb{N}}$? È limitata rispetto alla metrica?
3. In $C(\mathbb{R})$, la successione $g_j(x) = x/j$ converge? Trova il suo limite.
:::
