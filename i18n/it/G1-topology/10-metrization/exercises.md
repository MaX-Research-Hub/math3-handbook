---
title: Esercizi
source: content/G1-topology/10-metrization/exercises.md
source_hash: "243ff020"
translator: agent
reviewed_by: ""
---

::: exercise exr:metz-which {level=1}
Quali di questi spazi sono metrizzabili? Trova una metrica compatibile, oppure una proprietà della @prop:metz-necessary che non vale.

1. $\mathbb{R}$ con la topologia cofinita.
2. Un insieme non numerabile con la topologia discreta.
3. Il sottospazio $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ di $\mathbb{R}$.
4. Lo spazio degli ordinali $[0, \omega_1]$.
5. Il cubo di Cantor $\{ 0, 1 \}^{\mathbb{N}}$.
:::

::: exercise exr:metz-intervals {level=1}
Quali di queste famiglie sono localmente finite?

1. Gli intervalli $[n, n + 1]$ con $n \in \mathbb{Z}$, in $\mathbb{R}$.
2. Gli intervalli $(-n, n)$ con $n \ge 1$, in $\mathbb{R}$.
3. I punti $1/n$ con $n \ge 1$, in $\mathbb{R}$ e in $\mathbb{R} \setminus \{ 0 \}$.
:::

::: exercise exr:metz-cantor-metric {level=1}
Su $\{ 0, 1 \}^{\mathbb{N}}$ poni $D(x, y) = \sum_{n \ge 0} 2^{-n} |x_n - y_n|$. Dimostra che $D(x, y) \le 2^{-k}$ quando $x$ e $y$ coincidono nelle coordinate $0, \dots, k + 1$, e che $x$ e $y$ coincidono nelle coordinate $0, \dots, k$ quando $D(x, y) < 2^{-k}$. Descrivi la palla $B_D(x, 2^{-k})$ confrontandola con due aperti della base.
:::

::: exercise exr:metz-compact {level=2}
Dimostra che uno spazio di Hausdorff compatto è metrizzabile esattamente quando è secondo numerabile.
:::

::: exercise exr:metz-manifold {level=2}
Dimostra che ogni varietà topologica (@def:ury-manifold) è metrizzabile. (Dimostra prima che è regolare, usando le palle chiuse nelle carte.)
:::

::: exercise exr:metz-two-origins {level=2}
La retta con due origini è il quoziente di $\mathbb{R} \times \{ 0, 1 \}$ che incolla $(x, 0)$ a $(x, 1)$ per ogni $x \ne 0$. Dimostra che è secondo numerabile e localmente metrizzabile, ma non è metrizzabile. Quale condizione del @thm:metz-urysohn non vale?
:::

::: exercise exr:metz-sup-metric {level=2}
Siano $(X_n, d_n)$ spazi metrici per $n \ge 0$. Dimostra che
$$ D'(x, y) = \sup_{n \ge 0} \frac{\min(d_n(x_n, y_n), 1)}{n + 1} $$
è una metrica su $\prod_n X_n$ compatibile con la topologia prodotto.
:::

::: exercise exr:metz-closed-paracompact {level=2}
Dimostra che un sottospazio chiuso di uno spazio paracompatto è paracompatto.
:::

::: exercise exr:metz-lean {level=2 lean=true}
In Lean con Mathlib, enuncia e dimostra tre teoremi di questo capitolo: il teorema di metrizzazione di Urysohn, il teorema di Stone per gli spazi metrici e il teorema di Dieudonné. In Mathlib `T3Space` è uno spazio regolare nel senso della @def:sax-regular. Stampa gli assiomi usati nelle dimostrazioni.
:::

::: lean exr:metz-lean
:::

::: exercise exr:metz-partition {level=3}
Dimostra il @thm:metz-partition. Sia $X$ paracompatto di Hausdorff e $(U_i)_{i \in I}$ un ricoprimento aperto.

1. Dimostra che esiste un ricoprimento aperto localmente finito $(V_i)_{i \in I}$ con $\overline{V_i} \subseteq U_i$ per ogni $i$. (Raffina un ricoprimento con aperti la cui chiusura è contenuta negli insiemi $U_i$, e raccogli gli insiemi del raffinamento per indice.)
2. Usa due volte il passo 1 e poi il lemma di Urysohn, e completa la dimostrazione come nel @thm:ury-partition.
:::

::: exercise exr:metz-sigma-compact {level=3}
Sia $X$ uno spazio di Hausdorff localmente compatto che è unione numerabile di insiemi compatti. Dimostra che esistono insiemi compatti $K_1 \subseteq K_2 \subseteq \dots$ con unione $X$ e $K_n$ contenuto nella parte interna di $K_{n + 1}$. Usali, come nell'@ex:metz-real-line, per dimostrare che $X$ è paracompatto.
:::

::: exercise exr:metz-long-line {level=3}
Sia $\alpha$ un ordinale numerabile e sia $L_\alpha$ l'insieme dei punti della retta lunga sotto $(\alpha + 1, 0)$. Dimostra che $L_\alpha$ è aperto in $L$ e omeomorfo a $[0, 1)$. (Dimostra che $L_\alpha$ è un ordine denso con un elemento minimo, nessun elemento massimo, un sottoinsieme denso numerabile ed estremi superiori, e confrontalo con $[0, 1)$ grazie al @thm:dfn-cantor.)
:::

::: exercise exr:metz-urysohn-paper {level=4 source=urysohn1925a}
Leggi l'articolo di Urysohn sul problema della metrizzazione. Trova la famiglia numerabile di funzioni che usa la sua immersione e confrontala con le coppie buone del @thm:metz-urysohn. Quale ipotesi fa Urysohn sullo spazio, e quale passo della dimostrazione nella Sezione 2 permette un'ipotesi più debole con lo stesso effetto?
:::

::: exercise exr:metz-rudin-paper {level=4 source=rudin1969}
Leggi la nota di M. E. Rudin, che dà la dimostrazione del @thm:metz-stone nella Sezione 4. Deducine dalla sua costruzione che per ogni $n$ fissato la famiglia $\{ V_{\alpha, n} \}_\alpha$ è discreta. Concludi che ogni spazio metrizzabile ha una base che è unione numerabile di famiglie discrete, la metà facile del @thm:metz-bing.
:::

::: exercise exr:metz-bing-paper {level=4 source=bing1951}
L'articolo di Bing chiama **collettivamente normale** uno spazio $T_1$ quando per ogni famiglia discreta $(F_s)_{s \in S}$ di insiemi chiusi esistono aperti disgiunti $U_s \supseteq F_s$. Dimostra che ogni spazio metrizzabile è collettivamente normale. (Per $x \in F_s$, usa la distanza da $x$ all'unione degli insiemi $F_t$ con $t \ne s$.) Poi dimostra che uno spazio collettivamente normale è normale.
:::
