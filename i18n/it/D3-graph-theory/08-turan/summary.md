---
title: Riepilogo
source: content/D3-graph-theory/08-turan/summary.md
source_hash: "d533ad7e"
translator: agent
reviewed_by: ""
---

- Il numero estremale $\operatorname{ex}(n, H)$ è il massimo numero di archi di un grafo privo di $H$ con $n$ vertici.
- Mantel: $\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$, e $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ è l'unico grafo estremale. Un grafo con $m$ archi ha almeno $m(4m - n^2)/(3n)$ triangoli.
- Il grafo di Turán $T_r(n)$ è completo $r$-partito con parti quasi uguali, e $t_r(n) \le (1 - \frac{1}{r}) \frac{n^2}{2}$. Turán: $\operatorname{ex}(n, K_{r+1}) = t_r(n)$, e $T_r(n)$ è l'unico grafo estremale. Dimostrazioni: induzione su un $K_r$, e simmetrizzazione di Zykov, che sostituisce un vertice con un altro di grado maggiore.
- Caro-Wei: $\alpha(G) \ge \sum_v 1/(\deg v + 1)$, per un ordine casuale. Nel complemento dà la stima di Turán. Motzkin-Straus: il massimo di $\sum_{uv \in E} x_u x_v$ sul simplesso è $\frac{1}{2}(1 - 1/\omega)$.
- Stabilità: un grafo senza triangoli con $\delta > 2n/5$ è bipartito. Il blow-up di $C_5$ mostra che $2/5$ è ottimale.
- Kővári-Sós-Turán: $\operatorname{ex}(n, K_{s,t}) = O(n^{2 - 1/s})$, con un doppio conteggio delle stelle. Il grafo di polarità $\operatorname{ER}_p$ non contiene $C_4$, quindi $\operatorname{ex}(n, C_4) = (\frac{1}{2} + o(1)) n^{3/2}$.
- Erdős-Stone: $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ archi obbligano ad avere $K_{r+1}(t)$. Quindi $\operatorname{ex}(n, H) = (1 - \frac{1}{\chi(H) - 1} + o(1)) \frac{n^2}{2}$, e la densità di Turán è $\pi(H) = 1 - \frac{1}{\chi(H) - 1}$. Per $H$ bipartito l'ordine di grandezza di $\operatorname{ex}(n, H)$ è spesso un problema aperto.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{ex}(n, H)$ | il numero estremale di $H$ | @sec:tur-mantel |
| $T_r(n)$ | il grafo di Turán | @sec:tur-turan |
| $t_r(n)$ | il numero di archi di $T_r(n)$ | @sec:tur-turan |
| $\operatorname{ER}_p$ | il grafo di polarità su $\mathbb{F}_p$ | @sec:tur-bipartite |
| $\pi(H)$ | la densità di Turán di $H$ | @sec:tur-erdos-stone |
