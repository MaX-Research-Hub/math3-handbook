---
title: La formula di Tutte-Berge
source: content/D3-graph-theory/02-general-matchings/03-gmat-tutte-berge.md
source_hash: "a7d95bd7"
translator: agent
reviewed_by: ""
---

La stima della @prop:gmat-deficiency-parity è esatta. Il teorema di Tutte, applicato a un grafo più grande, dà una formula per $\nu(G)$, e gli insiemi che la raggiungono dimostrano che un accoppiamento è massimo.

## La formula

::: theorem thm:gmat-tutte-berge (La formula di Tutte-Berge) {lean="none: Mathlib has Tutte's theorem only for perfect matchings; the form with the deficiency is a long proof"}
Per ogni grafo $G$ con $n$ vertici,
$$ \nu(G) = \frac{n - \operatorname{def}(G)}{2} = \min_{S \subseteq V(G)} \frac{n + \lvert S \rvert - \operatorname{odd}(G - S)}{2} . $$ {#eq:gmat-tutte-berge}
:::

::: proof
Le due espressioni di destra sono uguali per la definizione di $\operatorname{def}(G)$, e la @prop:gmat-deficiency-parity dà $\nu(G) \le (n - \operatorname{def}(G))/2$. Per la disuguaglianza inversa sia $d = \operatorname{def}(G)$. Sia $G'$ il grafo $G$ con $d$ vertici in più, ciascuno adiacente a tutti gli altri vertici, vecchi e nuovi. Allora $G'$ soddisfa la condizione del @thm:gmat-tutte (@exr:gmat-tutte-berge-from-tutte), quindi ha un accoppiamento perfetto $M'$. Gli archi di $M'$ nei nuovi vertici sono al più $d$. Gli altri archi formano un accoppiamento di $G$ con almeno $(n + d)/2 - d = (n - d)/2$ archi.
:::

La **formula di Tutte-Berge** @eq:gmat-tutte-berge contiene il teorema di Tutte: $G$ ha un accoppiamento perfetto esattamente quando $\nu(G) = n/2$, cioè quando $\operatorname{def}(G) = 0$. Serve anche come certificato: un accoppiamento e un insieme $S$ che danno valori uguali nella formula dimostrano a vicenda di essere ottimali.

## Barriere

::: definition def:gmat-barrier (Barriera)
Una **barriera** di un grafo $G$ è un insieme $S$ di vertici tale che $\operatorname{odd}(G - S) - \lvert S \rvert = \operatorname{def}(G)$.
:::

::: lean def:gmat-barrier
:::

Un grafo può avere molte barriere. Se $G$ ha un accoppiamento perfetto, l'insieme vuoto è una barriera. Anche per un ciclo dispari l'insieme vuoto è una barriera, poiché lascia una componente dispari e $\nu = (n - 1)/2$. La @fig:gmat-barrier mostra una barriera con tre vertici.

::: figure fig:gmat-barrier {fig=d3-gmat-barrier width=0.75}
L'insieme $S = \{s_1, s_2, s_3\}$ dei cerchietti vuoti è una barriera. Il grafo $G - S$ ha le componenti dispari $u_1$, $u_2$, $u_3$, $abc$ e $def$ e la componente pari $gh$, quindi $\operatorname{def}(G) = 5 - 3 = 2$ e $\nu(G) = (14 - 2)/2 = 6$.
:::

::: corollary cor:gmat-barrier-maximum (Barriere e accoppiamenti massimi) {lean="none: rests on the Tutte-Berge formula"}
1. Sia $M$ un accoppiamento di $G$ e $S$ un insieme di vertici tale che $2\lvert M \rvert = n - \operatorname{odd}(G - S) + \lvert S \rvert$. Allora $M$ è un accoppiamento massimo e $S$ è una barriera.
2. Sia $S$ una barriera e $M$ un accoppiamento massimo. Allora $M$ accoppia ogni vertice di $S$ con un vertice di una componente dispari di $G - S$, con componenti diverse per vertici diversi di $S$. In ogni componente dispari $K$ di $G - S$, esattamente un vertice non è accoppiato con un vertice di $K$. Ogni componente pari di $G - S$ è coperta da archi di $M$ interni a essa.
:::

::: proof
Per la prima parte, la @prop:gmat-deficiency-parity dà $2\lvert M' \rvert \le n - \operatorname{def}_G(S) = 2\lvert M \rvert$ per ogni accoppiamento $M'$, quindi $M$ è massimo. Allora $\operatorname{def}(G) = n - 2\lvert M \rvert = \operatorname{def}_G(S)$ per il @thm:gmat-tutte-berge.

Per la seconda parte, riprendiamo la dimostrazione della @prop:gmat-deficiency-parity. Sia $k$ il numero delle componenti dispari che hanno un vertice accoppiato da $M$ con un vertice di $S$. Ogni altra componente dispari contiene un vertice libero, quindi $M$ lascia liberi almeno $\operatorname{odd}(G - S) - k$ vertici. Lascia esattamente $\operatorname{def}(G) = \operatorname{odd}(G - S) - \lvert S \rvert$ vertici liberi, quindi $k = \lvert S \rvert$. Allora c'è esattamente un vertice libero in ogni componente dispari senza compagno in $S$, e nessun altro. Quindi in ogni componente dispari un vertice è libero o accoppiato con un vertice di $S$, e gli altri sono accoppiati al suo interno. Tutto $S$ è usato, quindi i vertici delle componenti pari sono accoppiati al loro interno.
:::

::: example
Nella @fig:gmat-barrier l'accoppiamento $\{s_1 u_1, s_2 u_2, s_3 u_3, bc, de, gh\}$ ha sei archi e lascia liberi $a$ e $f$. Con $S$ soddisfa la prima parte del corollario, quindi è massimo. Come afferma la seconda parte, i vertici di $S$ vanno in tre componenti dispari diverse, in ogni triangolo un vertice resta fuori dagli archi interni, e $gh$ è accoppiato al suo interno.
:::

La @prop:gmat-hall-from-tutte ha dedotto il teorema di Hall dal teorema di Tutte. Per un grafo bipartito, la barriera della @sec:gmat-gallai-edmonds dà anche il teorema di Kőnig (@thm:konig), con una copertura di vertici ricavata da essa (@exr:gmat-dulmage-mendelsohn).

::: check chk:gmat-tutte-berge
1. Trova $\nu$ e una barriera della stella $K_{1,k}$ per $k \ge 2$.
2. Trova un accoppiamento massimo del grafo della @fig:gmat-barrier in cui $u_1$ sia libero.
3. Sia $S$ una barriera di $G$ e $M$ un accoppiamento massimo. Dimostra che $M$ copre ogni vertice di $S$.
:::
