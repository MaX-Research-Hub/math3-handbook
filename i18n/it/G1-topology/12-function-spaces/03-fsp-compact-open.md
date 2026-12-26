---
title: La topologia compatto-aperta
source: content/G1-topology/12-function-spaces/03-fsp-compact-open.md
source_hash: "0173b550"
translator: agent
reviewed_by: ""
---

La topologia della convergenza compatta usa la metrica di $Y$. Sull'insieme $C(X, Y)$ delle applicazioni continue c'è una definizione che dà gli stessi aperti usando solo le topologie di $X$ e $Y$.

::: definition def:fsp-compact-open (Topologia compatto-aperta)
Siano $X$ e $Y$ spazi topologici. Per $K \subseteq X$ compatto e $U \subseteq Y$ aperto, sia
$$ V(K, U) = \{ f \in C(X, Y) : f(K) \subseteq U \} . $$
La **topologia compatto-aperta** su $C(X, Y)$ è la topologia che ha questi insiemi come sottobase.
:::

::: lean def:fsp-compact-open
:::

D'ora in poi $C(X, Y)$ ha la topologia compatto-aperta, se non diciamo altro. Un insieme di un punto è compatto, quindi gli insiemi $V(\{ x \}, U)$ sono aperti, e la topologia compatto-aperta è più fine della topologia puntuale su $C(X, Y)$. La @fig:fsp-opening mostra un insieme $V(K, U)$.

::: theorem thm:fsp-compact-open-metric (Topologia compatto-aperta con codominio metrico)
Sia $X$ uno spazio topologico e $(Y, d)$ uno spazio metrico. Su $C(X, Y)$ la topologia compatto-aperta coincide con la topologia della convergenza compatta.
:::

::: proof
Primo passo: ogni $V(K, U)$ è aperto per la convergenza compatta. Sia $f \in V(K, U)$. L'insieme $f(K)$ è compatto e contenuto in $U$, quindi la sua distanza $\varepsilon$ dall'insieme chiuso $Y \setminus U$ è positiva, oppure $U = Y$. Allora $B_K(f, \varepsilon) \subseteq V(K, U)$.

Secondo passo: ogni $B_K(f, \varepsilon)$ con $f$ continua contiene un intorno di $f$ nella topologia compatto-aperta. Per $x \in K$, per continuità esiste un aperto $W_x \ni x$ tale che $f(W_x) \subseteq B(f(x), \varepsilon/4)$. Allora $f(\overline{W_x}) \subseteq \overline{B}(f(x), \varepsilon/4) \subseteq U_x$, dove $U_x = B(f(x), \varepsilon/3)$. L'insieme $K_x = \overline{W_x} \cap K$ è compatto. Un numero finito di insiemi $W_{x_1}, \dots, W_{x_m}$ ricopre $K$, e $f$ appartiene a
$$ W = V(K_{x_1}, U_{x_1}) \cap \dots \cap V(K_{x_m}, U_{x_m}) . $$
Sia $g \in W$ e $y \in K$. Allora $y \in K_{x_i}$ per qualche $i$, e i punti $f(y)$ e $g(y)$ appartengono tutti e due alla palla $U_{x_i}$ di raggio $\varepsilon/3$. Quindi $d(f(y), g(y)) < 2 \varepsilon/3$, e $\sup_K d(f, g) \le 2 \varepsilon/3 < \varepsilon$. Quindi $W \subseteq B_K(f, \varepsilon)$.

Così ogni aperto di una topologia è aperto nell'altra. Il primo passo lo mostra per la sottobase della topologia compatto-aperta, il secondo per un insieme della base attorno al suo centro $f$.
:::

Quindi la topologia compatto-aperta non dipende dalla metrica di $Y$, e due metriche con la stessa topologia danno la stessa topologia della convergenza compatta. Per $X$ compatto coincide con la topologia della metrica uniforme, per la @prop:fsp-comparison. Per $X$ discreto coincide con la topologia puntuale, poiché i compatti sono finiti (@exr:fsp-discrete).

::: proposition prop:fsp-hausdorff (Un codominio di Hausdorff)
Se $Y$ è uno spazio di Hausdorff, allora $C(X, Y)$ è uno spazio di Hausdorff.
:::

::: proof
Sia $f \ne g$, e sia $x$ un punto con $f(x) \ne g(x)$. Prendi due aperti disgiunti $U \ni f(x)$ e $U' \ni g(x)$. Allora $V(\{ x \}, U)$ e $V(\{ x \}, U')$ sono aperti disgiunti che contengono $f$ e $g$.
:::

::: lean prop:fsp-hausdorff
:::

Anche la topologia puntuale su $C(X, Y)$ è di Hausdorff, con la stessa dimostrazione. La topologia compatto-aperta conserva altre proprietà di $Y$: se $Y$ è regolare, lo è anche $C(X, Y)$ (@exr:fsp-regular).

::: check chk:fsp-compact-open
1. In $C([0, 1], \mathbb{R})$, descrivi l'insieme $V([0, 1], (0, \infty))$. È aperto nella metrica uniforme? Perché?
2. Dimostra che $V(K, U) \cap V(K', U) = V(K \cup K', U)$.
3. In $C(\mathbb{R}, \mathbb{R})$, l'insieme delle applicazioni con $f(0) = 0$ è chiuso?
:::
