---
title: Il teorema di Erdős-Stone
source: content/D3-graph-theory/08-turan/06-tur-erdos-stone.md
source_hash: "74b3b443"
translator: agent
reviewed_by: ""
---

Per $H = K_{r+1}$ il numero estremale è circa $(1 - \frac{1}{r}) \frac{n^2}{2}$, e per un $H$ bipartito è $o(n^2)$. Un solo numero decide la risposta per ogni grafo $H$: il suo numero cromatico.

## Il teorema

Scrivi $K_{r+1}(t)$ per il grafo completo $(r+1)$-partito con tutte le parti di dimensione $t$, che è $T_{r+1}((r+1)t)$. È un grafo grande con $\chi = r + 1$.

::: theorem thm:tur-erdos-stone (Il teorema di Erdős-Stone)
Sia $r \ge 1$, $t \ge 1$ e $\varepsilon > 0$. Esiste un $n_0$ tale che ogni grafo con $n \ge n_0$ vertici con almeno $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ archi contiene $K_{r+1}(t)$.
:::

::: lean thm:tur-erdos-stone
:::

Il teorema di Turán dice che $(1 - \frac{1}{r}) \frac{n^2}{2}$ archi bastano, all'incirca, per avere un $K_{r+1}$. Il teorema di Erdős-Stone dice che $\varepsilon n^2$ archi in più danno un blow-up di $K_{r+1}$ con parti grandi quanto si vuole. Non ne diamo qui la dimostrazione. La dimostrazione in D7 Combinatoria estremale, Capitolo 2 conta i sottografi completi nello spirito del @thm:tur-kst. Il Capitolo 5 di quel volume dà una seconda dimostrazione con il lemma di regolarità.

::: theorem thm:tur-erdos-simonovits (Erdős e Simonovits) {lean="none: Mathlib has the Erdős-Stone-Simonovits theorem only as an asymptotic equivalence with the Turán density, without its explicit value"}
Sia $H$ un grafo con almeno un arco, e sia $\chi(H) = r + 1$. Allora
$$ \operatorname{ex}(n, H) = \left(1 - \frac{1}{r} + o(1)\right) \frac{n^2}{2} . $$
:::

::: proof
Il grafo di Turán $T_r(n)$ è $r$-colorabile, con un colore per ogni parte. Ogni suo sottografo è anch'esso $r$-colorabile, quindi $T_r(n)$ non contiene $H$. Contiene $T_r(r \lfloor n/r \rfloor)$, quindi per la @prop:tur-edge-count,
$$ \operatorname{ex}(n, H) \ge t_r(n) \ge \left(1 - \frac{1}{r}\right) \frac{(n - r)^2}{2} = \left(1 - \frac{1}{r} - o(1)\right) \frac{n^2}{2} . $$
Per la stima dall'alto, coloriamo $H$ con $r + 1$ colori. I suoi $|V(H)| = t$ vertici appartengono allora a $r + 1$ insiemi indipendenti di dimensione al più $t$, quindi $H$ è un sottografo di $K_{r+1}(t)$. Per il @thm:tur-erdos-stone, per ogni $\varepsilon > 0$ e ogni $n$ abbastanza grande, un grafo con $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ archi contiene $K_{r+1}(t)$ e quindi $H$. Quindi $\operatorname{ex}(n, H) < (1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ per ogni $n$ abbastanza grande.
:::

## Densità di Turán

Il rapporto $\operatorname{ex}(n, H) / \binom{n}{2}$ è la massima densità di archi di un grafo privo di $H$ con $n$ vertici. Non cresce con $n$. Prendi un grafo privo di $H$, sia $G$, con $n$ vertici con $\operatorname{ex}(n, H)$ archi, e togli i vertici uno alla volta, ogni volta dal grafo intero. Ogni arco resta in $n - 2$ degli $n$ grafi $G - v$, e ogni $G - v$ è privo di $H$, quindi $n \operatorname{ex}(n - 1, H) \ge (n - 2) \operatorname{ex}(n, H)$. Dividendo per $n(n-1)(n-2)/2$ si ottiene l'affermazione. Quindi il limite qui sotto esiste.

::: definition def:tur-turan-density (Densità di Turán)
La **densità di Turán** di un grafo $H$ è
$$ \pi(H) = \lim_{n \to \infty} \frac{\operatorname{ex}(n, H)}{\binom{n}{2}} . $$
:::

::: lean def:tur-turan-density
:::

Per il @thm:tur-erdos-simonovits, $\pi(H) = 1 - \frac{1}{\chi(H) - 1}$ per ogni $H$ con un arco. Quindi $\pi(K_3) = \pi(C_5) = \pi(\text{grafo di Petersen}) = \frac{1}{2}$, $\pi(K_4) = \frac{2}{3}$, e $\pi(H) = 0$ per $H$ bipartito. I valori $1 - 1/r$ sono le uniche densità possibili. La @fig:tur-erdos-stone mostra le densità per tre grafi.

::: figure fig:tur-erdos-stone {fig=d3-tur-erdos-stone width=0.75}
La densità $\operatorname{ex}(n, H)/\binom{n}{2}$ per $4 \le n \le 40$. Per $K_4$ e $K_3$ i valori esatti $t_3(n)$ e $\lfloor n^2/4 \rfloor$ tendono ai limiti $2/3$ e $1/2$. Per $C_4$ la curva è la stima dall'alto dell'@exr:tur-reiman, e i punti sono i grafi di polarità $\operatorname{ER}_2$, $\operatorname{ER}_3$, $\operatorname{ER}_5$; entrambi tendono a 0.
:::

Il teorema stabilisce il termine principale di $\operatorname{ex}(n, H)$ per ogni $H$ non bipartito. Per $H$ bipartito dice solo che $\operatorname{ex}(n, H) = o(n^2)$, e l'ordine esatto è la parte ancora aperta della teoria. Erdős e Simonovits congetturarono che per ogni $H$ bipartito esista un razionale $\gamma \in [1, 2)$ tale che $\operatorname{ex}(n, H) = \Theta(n^{\gamma})$. La sezione precedente ha mostrato che $\gamma = 3/2$ per $C_4$.

::: check chk:tur-erdos-stone
1. Trova $\pi(H)$ per la ruota $W_5$ (un 5-ciclo e un vertice unito a tutti i suoi vertici) e per il cubo $Q_3$.
2. Usa il @thm:tur-erdos-simonovits per trovare $\lim_n \operatorname{ex}(n, K_{3,3,3}) / n^2$.
3. Trova un grafo $H$ con $\pi(H) = \pi(K_3)$ che contiene $K_3$ ma non è $K_3$.
:::
