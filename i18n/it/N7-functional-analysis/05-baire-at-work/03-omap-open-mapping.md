---
title: Il teorema dell'applicazione aperta
source: content/N7-functional-analysis/05-baire-at-work/03-omap-open-mapping.md
source_hash: "ed62a838"
translator: agent
reviewed_by: ""
---

Le controimmagini di insiemi aperti tramite un'applicazione continua sono aperte. Un'applicazione [[open-map|aperta]] lavora nell'altro verso: trasforma insiemi aperti in insiemi aperti. La proiezione $(x, y) \mapsto x$ di $\mathbb{R}^2$ su $\mathbb{R}$ è aperta, e un'applicazione lineare di $\mathbb{R}^n$ su $\mathbb{R}^m$ è aperta. Le note di N3 avevano promesso che il teorema di Baire estende questo fatto agli spazi di Banach. Qui e nel seguito, $B_X$ è la palla unitaria aperta di $X$, e $B(y, r)$ è la palla aperta di $Y$ con centro $y$ e raggio $r$.

::: theorem thm:omap-open-mapping (Teorema dell'applicazione aperta)
Siano $X$ e $Y$ spazi di Banach e sia $T \in B(X, Y)$ suriettiva.

1. $T$ trasforma ogni insieme aperto di $X$ in un insieme aperto di $Y$.
2. Esiste una costante $c$ tale che ogni $y \in Y$ è della forma $T x$ per qualche $x$ con $\lVert x \rVert \le c \lVert y \rVert$.
:::

::: lean thm:omap-open-mapping
:::

Questo è il **teorema dell'applicazione aperta per gli spazi di Banach**. La dimostrazione ha tre passi. Il primo passo usa la completezza di $Y$ e il teorema di Baire. Il secondo passo usa la completezza di $X$.

::: proof
*Passo 1: la chiusura di $T(B_X)$ contiene una palla.* Sia $K$ la chiusura di $T(B_X)$. L'insieme $T(B_X)$ è convesso e simmetrico, $-y \in T(B_X)$ per ogni $y \in T(B_X)$, e lo stesso vale per la sua chiusura $K$. Poiché $T$ è suriettiva, $Y = \bigcup_n T(n B_X) \subseteq \bigcup_n n K$. Ogni $n K$ è chiuso e $Y$ è completo. Per la parte 3 del @cor:baire-category, qualche $n K$ contiene una palla $B(y_0, r)$. Per simmetria $n K$ contiene anche $B(-y_0, r)$. Ogni $y$ con $\lVert y \rVert < r$ è il punto medio $\frac12 (y_0 + y) + \frac12 (-y_0 + y)$ di due punti di $n K$, quindi $y \in n K$ per convessità. Con $\delta = r/n$ si ottiene $B(0, \delta) \subseteq K$, come nella @fig:omap-baire-step. Per omogeneità, la chiusura di $T(t B_X)$ contiene $B(0, t \delta)$ per ogni $t > 0$.

*Passo 2: approssimazioni successive.* Sia $\lVert y \rVert < \delta$. Per il passo 1 esiste $x_1$ con $\lVert x_1 \rVert < 1$ e $\lVert y - T x_1 \rVert < \delta/2$. Per il passo 1 con $t = \frac12$, esiste $x_2$ con $\lVert x_2 \rVert < \frac12$ e $\lVert y - T x_1 - T x_2 \rVert < \delta/4$. Per induzione si ottengono $x_k$ con
$$ \lVert x_k \rVert < 2^{1-k} , \qquad \lVert y - T s_k \rVert < \delta \, 2^{-k} , \qquad s_k = x_1 + \dots + x_k , $$ {#eq:omap-approximation}
come nella @fig:omap-approximation. La serie $\sum_k x_k$ converge assolutamente, quindi converge a un elemento $x$ dello spazio di Banach $X$ (@thm:nsp-absolute-series). Allora $\lVert x \rVert \le \sum_k \lVert x_k \rVert < 2$, e $T x = \lim_k T s_k = y$. Questo mostra che $B(0, \delta) \subseteq T(2 B_X)$, quindi $B(0, \delta/2) \subseteq T(B_X)$.

*Passo 3: insiemi aperti.* Sia $U \subseteq X$ aperto e sia $x \in U$ con $x + \varepsilon B_X \subseteq U$. Per il passo 2, $T(U)$ contiene $T x + \varepsilon T(B_X) \supseteq B(T x, \varepsilon \delta / 2)$. Quindi $T(U)$ è aperto. Per la parte 2, sia $y \ne 0$ e $y' = \frac{\delta}{4 \lVert y \rVert} y$. Il passo 2 dà $x' \in B_X$ con $T x' = y'$, e $x = \frac{4 \lVert y \rVert}{\delta} x'$ soddisfa $T x = y$ e $\lVert x \rVert \le \frac{4}{\delta} \lVert y \rVert$.
:::

::: figure fig:omap-baire-step {fig=n7-omap-baire-step width=0.95}
Passo 1 della dimostrazione. A sinistra: gli insiemi chiusi e convessi $n K$ ricoprono $Y$, quindi uno di essi contiene una palla. A destra: la palla si sposta nell'origine per simmetria e convessità.
:::

::: figure fig:omap-approximation {fig=n7-omap-approximation width=0.95}
Passo 2 della dimostrazione, per $T(a, b) = (a, 0.8 \, b)$ su $\mathbb{R}^2$. Ogni correzione $x_k$ è lunga la metà della precedente, le somme parziali $s_k$ convergono a $x$, e $T s_k$ converge a $y$.
:::

Il passo 1 trova una palla solo nella chiusura di $T(B_X)$, poiché il teorema di Baire lavora con insiemi chiusi, e il passo 2 elimina la chiusura. L'immagine della palla unitaria chiusa può non essere chiusa. Per $T a = \sum_k (1 - \frac1k) a_k$ su $\ell^1$, ogni $a$ con $\lVert a \rVert_1 \le 1$ soddisfa $|T a| \le \sum_k (1 - \frac1k) |a_k| < 1$, mentre $T e_k = 1 - \frac1k \to 1$. Quindi l'immagine della palla unitaria chiusa è $(-1, 1)$.

Il passo 2 usa solo due fatti: la chiusura di $T(B_X)$ contiene una palla intorno a $0$, e $X$ è completo. La Sezione 5.4 usa il passo 2 ancora una volta, senza Baire.

Un'applicazione lineare $T$ con $T(B_X) \supseteq B(0, \delta)$ è suriettiva, poiché la sua immagine è un sottospazio che contiene una palla intorno a $0$. Quindi un'applicazione lineare aperta è suriettiva, e l'ipotesi del teorema è necessaria. Senza completezza il teorema non vale: l'identità di $C[0, 1]$ dalla norma del sup alla norma $\lVert f \rVert_1 = \int_0^1 |f|$ è limitata e suriettiva, e la Sezione 5.4 mostra che non è aperta.

## Soluzioni con controllo

La parte 2 dice che l'equazione $T x = y$ ha una soluzione la cui norma è controllata dalla norma di $y$. Il teorema dà una costante $c$, ma non una formula per calcolarla. In esempi semplici si può trovare la costante migliore. Sia $X = C^1[0, 1]$ con la norma $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$. Questo è uno spazio di Banach, come mostra la Sezione 5.5. L'operatore $D f = f'$ da $X$ a $C[0, 1]$ è limitato con $\lVert D \rVert \le 1$. È suriettivo, poiché $D(V g) = g$ per $(V g)(x) = \int_0^x g$.

Le soluzioni di $f' = g$ sono le funzioni $V g + C$ con $C$ costante. Siano $m$ e $M$ il valore minimo e il valore massimo di $V g$. Allora $M - m \le \lVert g \rVert_\infty$, poiché $|V g(x) - V g(t)| \le |x - t| \, \lVert g \rVert_\infty$. Con $C = -\frac12 (m + M)$ si ottiene $\lVert V g + C \rVert_\infty \le \frac12 \lVert g \rVert_\infty$. Quindi la parte 2 vale con $c = \frac32$. Nessuna costante più piccola va bene. Per $g = 1$ ogni soluzione è $f(x) = x + C$, e $\lVert x + C \rVert_\infty \ge \frac12$, quindi $\lVert f \rVert_{C^1} \ge \frac32 \lVert g \rVert_\infty$.

La parte 1 dice la stessa cosa vicino a ogni punto. Se $g$ è vicina a $f_0'$, allora $g = f'$ per una funzione $f$ vicina a $f_0$, per esempio $f = f_0 + V(g - f_0')$, con $\lVert f - f_0 \rVert_{C^1} \le 2 \lVert g - f_0' \rVert_\infty$.

::: check chk:omap-open-mapping
1. La proiezione $(x, y) \mapsto x$ di $\mathbb{R}^2$ è chiusa, cioè trasforma insiemi chiusi in insiemi chiusi? Considera l'insieme $x y = 1$.
2. Nel passo 2, perché $x$ appartiene a $2 B_X$ e non soltanto alla sua chiusura?
3. Sia $T(a, b) = (a, 0.5 \, b)$ su $\mathbb{R}^2$ con la norma euclidea. Trova il più grande $\delta$ tale che $B(0, \delta) \subseteq T(B_X)$. Confronta la costante $c = 4/\delta$ della dimostrazione con il più piccolo valore possibile di $c$.
:::
