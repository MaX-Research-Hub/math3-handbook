---
title: Le misure esterne metriche
source: content/N6-measure/13-hausdorff/02-haus-metric-outer.md
source_hash: "26e90d42"
translator: agent
reviewed_by: ""
---

D'ora in poi $(X, d)$ è uno spazio metrico. Il [[set-diameter|diametro]] di un insieme non vuoto $U \subseteq X$ è $\operatorname{diam} U = \sup\{ d(x, y) : x, y \in U \}$, e $\operatorname{diam} \varnothing = 0$. La distanza tra due insiemi non vuoti è $\operatorname{dist}(A, B) = \inf\{ d(a, b) : a \in A, b \in B \}$, e $\operatorname{dist}(x, B) = \operatorname{dist}(\{x\}, B)$.

Il Capitolo 3 ha costruito la misura di Lebesgue in due passi: una misura esterna su tutti i sottoinsiemi (@def:omeas-outer-measure), poi il criterio di Carathéodory (@def:omeas-caratheodory). Facciamo lo stesso per le somme della @sec:haus-thin. Una misura sugli insiemi di uno spazio metrico serve a poco se gli insiemi di Borel non superano il criterio. La proprietà seguente garantisce che sia così.

::: definition def:haus-metric-outer (Misura esterna metrica)
Una misura esterna $\mu^*$ su uno spazio metrico $X$ è una **misura esterna metrica** se $\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$ per ogni $A, B \subseteq X$ non vuoti con $\operatorname{dist}(A, B) > 0$.
:::

La misura di conteggio è una misura esterna metrica, poiché è additiva su insiemi disgiunti. Su un insieme $X$ con almeno due punti, poni $\mu^*(E) = 1$ per $E$ non vuoto e $\mu^*(\varnothing) = 0$. Questa è una misura esterna ma non metrica: due punti $a \ne b$ danno $\mu^*(\{a, b\}) = 1 \ne 2$. Con l'insieme di prova $\{a, b\}$, nessun insieme $A$ con $a \in A$ e $b \notin A$ supera il criterio di Carathéodory. Quindi solo $\varnothing$ e $X$ sono misurabili.

::: theorem thm:haus-metric-borel (Carathéodory)
Sia $\mu^*$ una misura esterna metrica su uno spazio metrico $X$. Allora ogni insieme di Borel di $X$ è $\mu^*$-misurabile, e $\mu^*$ è una misura sugli insiemi di Borel.
:::

::: proof
Per il @thm:omeas-caratheodory gli insiemi misurabili formano una σ-algebra e $\mu^*$ è una misura su di essa. Dunque basta mostrare che ogni insieme chiuso $A$ è misurabile. Come nella @fig:omeas-split, prendiamo un insieme di prova $E$ con $\mu^*(E) < \infty$. Sia $E_k = \{ x \in E : \operatorname{dist}(x, A) \ge 1/k \}$. La sua distanza da $E \cap A$ è almeno $1/k$, quindi
$$ \mu^*(E \cap A) + \mu^*(E_k) = \mu^*\big( (E \cap A) \cup E_k \big) \le \mu^*(E) . $$
Resta da mostrare che $\mu^*(E_k) \to \mu^*(E \setminus A)$. Poiché $A$ è chiuso, $\operatorname{dist}(x, A) > 0$ per $x \notin A$, quindi $E \setminus A = E_k \cup \bigcup_{j \ge k} R_j$, con gli anelli $R_j = \{ x \in E \setminus A : \frac{1}{j+1} \le \operatorname{dist}(x, A) < \frac1j \}$. Se $j \ge i + 2$, con $x \in R_i$ e $y \in R_j$, allora $d(x, y) \ge \operatorname{dist}(x, A) - \operatorname{dist}(y, A) \ge \frac{1}{i+1} - \frac{1}{i+2} > 0$. Quindi gli anelli di indice pari sono a distanza positiva l'uno dall'altro, e $\sum_{i \le N} \mu^*(R_{2i}) = \mu^*(\bigcup_{i \le N} R_{2i}) \le \mu^*(E)$. Lo stesso vale per gli indici dispari, quindi $\sum_j \mu^*(R_j) \le 2 \mu^*(E) < \infty$. Allora $\mu^*(E \setminus A) \le \mu^*(E_k) + \sum_{j \ge k} \mu^*(R_j)$ e la coda tende a $0$.
:::

Questa è la dimostrazione dell'@exr:omeas-metric-outer, che usava solo le distanze. L'@exr:haus-metric-converse dimostra il viceversa: se tutti gli insiemi chiusi sono misurabili, allora $\mu^*$ è metrica.

::: check chk:haus-metric-outer
1. Trova il diametro del quadrato unitario in $\mathbb{R}^2$, e la distanza tra $[0, 1]$ e $[2, 3]$ in $\mathbb{R}$.
2. Gli insiemi $(0, 1)$ e $(1, 2)$ sono disgiunti. La @def:haus-metric-outer dice qualcosa su di loro?
3. In quale punto della dimostrazione del @thm:haus-metric-borel si usa che $A$ è chiuso?
:::
