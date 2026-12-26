---
title: Esercizi
source: content/G1-topology/08-filters-nets/exercises.md
source_hash: "ed75f6e7"
translator: agent
reviewed_by: ""
---

::: exercise exr:fil-directed-which {level=1}
Quali di questi sono insiemi diretti?

1. $\mathbb{Z}$ con il suo ordine.
2. I sottoinsiemi di $\{ 1, 2, 3 \}$ con al massimo due elementi, ordinati per inclusione.
3. Gli insiemi aperti non vuoti di $\mathbb{R}$, con $U \le V$ quando $V \subseteq U$.
4. $\mathbb{R} \setminus \{ 0 \}$, con $x \le y$ quando $|x| \le |y|$.
:::

::: exercise exr:fil-tails {level=1}
Descrivi il filtro delle code di ogni successione in $\mathbb{R}$, e di' se converge.

1. $x_n = 1/n$.
2. $x_n = 5$ per ogni $n$.
3. $0, 1, 0, 1, \dots$
:::

::: exercise exr:fil-finite-nbhd {level=1}
Sia $X = \{ a, b, c \}$ con la topologia $\{ \emptyset, \{ a \}, \{ a, b \}, X \}$. Scrivi i filtri degli intorni $\mathcal{N}(a)$, $\mathcal{N}(b)$ e $\mathcal{N}(c)$ come filtri principali (@def:club-principal). A quali punti converge l'ultrafiltro principale in $a$?
:::

::: exercise exr:fil-open-nets {level=2}
Dimostra che un insieme $U$ di uno spazio $X$ è aperto esattamente quando ogni rete che converge a un punto di $U$ è definitivamente in $U$. Usa questo fatto per dimostrare di nuovo che una funzione che conserva i limiti di tutte le reti è continua.
:::

::: exercise exr:fil-unique-limit {level=2}
Dimostra che in uno spazio di Hausdorff una rete ha al più un limite. Poi sia $\mathbb{R}_c$ la retta conumerabile e costruisci, come nella dimostrazione del @thm:fil-hausdorff-nets, una rete che converge sia a $0$ sia a $1$.
:::

::: exercise exr:fil-image-ultra {level=2}
Dimostra la @prop:fil-image-ultrafilter. Dimostra che l'immagine dell'ultrafiltro principale in $a$ è l'ultrafiltro principale in $f(a)$.
:::

::: exercise exr:fil-riemann {level=2}
Sia $f(x) = x$ su $[0, 1]$, e sia $S(P) = \sum_i s_i (t_i - t_{i-1})$ la somma di Riemann di una partizione marcata $P$ (@sec:fil-nets).

1. Dimostra che $|S(P) - \tfrac12| \le \tfrac12 \max_i (t_i - t_{i-1})$. (Confronta ogni punto scelto con il punto medio del suo intervallo.)
2. Dimostra che la rete $(S(P))$, indicizzata dalle partizioni marcate ordinate per raffinamento, converge a $\tfrac12$.
3. Sia $g$ la funzione uguale a $1$ sui numeri razionali e a $0$ sugli altri. Dimostra che la rete delle somme di Riemann di $g$ non ha limite.
:::

::: exercise exr:fil-cocountable-net {level=2}
Sia $D$ la famiglia dei sottoinsiemi numerabili di $\mathbb{R}$, ordinata per inclusione. Per ogni $C \in D$ scegli un punto $x_C \in [0, 1] \setminus C$. Dimostra che $D$ è un insieme diretto, e che la rete $(x_C)_{C \in D}$ converge nella retta conumerabile $\mathbb{R}_c$ a ogni punto di $\mathbb{R}$.
:::

::: exercise exr:fil-universal-sequence {level=2}
Dimostra che una successione universale è costante da un certo indice in poi. (Se la successione non assume nessun valore infinite volte, scegli indici $n_1 < n_2 < \dots$ con valori distinti, e considera l'insieme dei valori $x_{n_1}, x_{n_3}, x_{n_5}, \dots$)
:::

::: exercise exr:fil-lean {level=2 lean=true}
Dimostra in Lean che una successione in uno spazio di Hausdorff ha al più un limite, con `tendsto_nhds_unique`. Poi dimostra che un insieme $s$ è compatto quando ogni ultrafiltro $\mathcal{U}$ con $s \in \mathcal{U}$ converge a un punto di $s$, con `isCompact_iff_ultrafilter_le_nhds`.
:::

::: lean exr:fil-lean
:::

::: exercise exr:fil-nets-filters-proof {level=3}
1. Dimostra la parte 4 del @thm:fil-nets-filters.
2. Sia $(x_d)_{d \in D}$ una rete, e sia $\mathcal{G}$ un filtro che contiene il suo filtro delle code. Sia $E$ l'insieme delle coppie $(d, A)$ con $A \in \mathcal{G}$ e $x_d \in A$, con $(d, A) \le (d', A')$ quando $d \le d'$ e $A' \subseteq A$. Dimostra che $E$ è diretto, e che $y_{(d, A)} = x_d$ è una sottorete il cui filtro delle code è $\mathcal{G}$.
:::

::: exercise exr:fil-compact-proof {level=3}
Dimostra che l'enunciato 3 del @thm:fil-compact-ultrafilters implica l'enunciato 1. (Sia $\mathcal{C}$ una famiglia di insiemi chiusi con la proprietà dell'intersezione finita. Estendi a un ultrafiltro il filtro generato, e usa il @thm:tcpt-fip.)
:::

::: exercise exr:fil-universal-subnet {level=3}
Usa l'@exr:fil-nets-filters-proof e il @thm:club-ultrafilter-exists per dimostrare che ogni rete ha una sottorete universale. Poi dimostra che uno spazio è compatto se e solo se ogni sua rete universale converge.
:::

::: exercise exr:fil-arens {level=3 source=arens1950}
Lo spazio di Arens $X$ ha i punti $\infty$, $a_n$ e $a_{n, m}$ per $n, m \ge 1$. Un insieme $U \subseteq X$ è aperto quando valgono due condizioni: se $a_n \in U$, allora $a_{n, m} \in U$ per ogni $m$ abbastanza grande; e se $\infty \in U$, allora $a_n \in U$ per ogni $n$ abbastanza grande.

1. Verifica che questi insiemi formano una topologia.
2. Sia $A$ l'insieme dei punti $a_{n, m}$. Dimostra che $\infty \in \overline{A}$, e che nessuna successione di punti di $A$ converge a $\infty$.
3. Dimostra che $X$ è uno spazio sequenziale.
4. Concludi che $X$ non è primo numerabile.
:::

::: exercise exr:fil-product-convergence {level=3}
Sia $X = \prod_i X_i$ con le proiezioni $p_i$.

1. Dimostra che una rete $(x_d)$ in $X$ converge a $x$ esattamente quando $p_i(x_d) \to p_i(x)$ per ogni $i$.
2. Dimostra che un filtro $\mathcal{F}$ su $X$ converge a $x$ esattamente quando $p_i(\mathcal{F}) \to p_i(x)$ per ogni $i$.
:::

::: exercise exr:fil-moore-smith {level=4 source=moore1922}
Leggi le prime sezioni dell'articolo di Moore e Smith [@moore1922]. Scrivi la loro definizione di sistema diretto e confrontala con la @def:fil-directed-set. Poi dimostra il criterio di Cauchy per reti di numeri reali: una rete $(x_d)$ in $\mathbb{R}$ converge esattamente quando per ogni $\varepsilon > 0$ esiste un $d_0$ tale che $|x_d - x_e| < \varepsilon$ per ogni $d, e \ge d_0$.
:::

::: exercise exr:fil-cartan {level=4 source=cartan1937}
Leggi le due note di Cartan del 1937 [@cartan1937]. Confronta la sua definizione di filtro con la @def:club-filter, e la sua convergenza di un filtro con la @def:fil-filter-limit. Poi dimostra usando solo ultrafiltri che l'immagine continua di uno spazio compatto è compatta.
:::
