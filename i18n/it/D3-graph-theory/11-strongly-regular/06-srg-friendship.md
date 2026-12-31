---
title: Il teorema dell'amicizia
source: content/D3-graph-theory/11-strongly-regular/06-srg-friendship.md
source_hash: "461ca406"
translator: agent
reviewed_by: ""
---

Torniamo alla festa dell'introduzione. Un grafo con almeno due vertici in cui ogni coppia di vertici distinti ha esattamente un vicino comune è un **grafo dell'amicizia**.

::: definition def:srg-windmill (Grafo a mulino a vento)
Per $m \ge 1$, il **grafo a mulino a vento** con $m$ pale è formato da $m$ triangoli con un vertice comune, il suo centro, e nessun altro vertice comune. Ha $2m + 1$ vertici.
:::

::: lean def:srg-windmill
:::

Ogni mulino a vento è un grafo dell'amicizia (@fig:srg-windmill). Due vertici della stessa pala hanno come vicino comune il terzo vertice della pala. Due vertici di pale diverse hanno il centro come vicino comune. Il centro e un altro vertice $x$ hanno come vicino comune l'altro vertice della pala di $x$.

::: figure fig:srg-windmill {fig=d3-srg-windmill width=0.8}
(a) Il grafo a mulino a vento con 4 pale. I vertici $x$ e $y$ di pale diverse hanno il centro $w$ come unico vicino comune. (b) Lo stesso grafo senza $w$: gli altri 8 vertici formano un accoppiamento perfetto.
:::

::: theorem thm:srg-friendship (Il teorema dell'amicizia) {lean="none: proved only in the Archive of Mathlib as `Theorems100.friendship_theorem`, which math3-lean does not import; a copy is long"}
Ogni grafo dell'amicizia finito è un grafo a mulino a vento.
:::

La dimostrazione ha due passi. Il primo è un conteggio, e il secondo usa gli autovalori.

::: proposition prop:srg-friendship-regular (Grafi dell'amicizia senza un centro) {lean="none: proved only in the Archive of Mathlib, which math3-lean does not import; a copy is long"}
Sia $G$ un grafo dell'amicizia finito. Allora:

1. $G$ non ha un 4-ciclo;
2. due vertici non adiacenti hanno lo stesso grado;
3. se nessun vertice è adiacente a tutti gli altri, allora $G$ è regolare.
:::

::: proof
1. Due vertici opposti di un 4-ciclo avrebbero due vicini comuni.
2. Siano $u$ e $v$ non adiacenti. Per $x \in N(u)$, $x \ne v$, $x$ e $v$ hanno esattamente un vicino comune $\phi(x)$, e $\phi(x) \in N(v)$ (@fig:srg-friendship-proof). Allora $\phi(x) \ne u$, poiché $u \notin N(v)$. Se $\phi(x) = \phi(x') = y$ per $x \ne x'$, allora $u$ e $y$ avrebbero i due vicini comuni $x$ e $x'$, il che è falso. Quindi $\phi$ manda $N(u)$ in $N(v)$ in modo iniettivo, e $\deg u \le \deg v$. Per simmetria i gradi sono uguali.
3. Per la parte 2, il grado è costante lungo ogni arco del complemento $\bar G$. Supponi che $\bar G$ sia disconnesso, con una componente $X$ e il resto $Y$. In $G$ ogni vertice di $X$ è adiacente a ogni vertice di $Y$. Se entrambe le parti avessero due vertici, $G$ conterrebbe un 4-ciclo. Quindi una parte è un solo vertice, ed è adiacente a tutti gli altri. Così, se un vertice di questo tipo non esiste, $\bar G$ è connesso e $G$ è regolare.
:::

::: figure fig:srg-friendship-proof {fig=d3-srg-friendship-proof width=0.6}
L'applicazione $\phi$ nella dimostrazione della @prop:srg-friendship-regular. I vertici $u$ e $v$ non sono adiacenti. Ogni vicino $x$ di $u$ va al vicino comune $\phi(x)$ di $x$ e $v$, disegnato sotto di esso. Due vicini di $u$ con la stessa immagine formerebbero un 4-ciclo con $u$.
:::

::: proof (Dimostrazione del @thm:srg-friendship)
Supponi dapprima che un vertice $w$ sia adiacente a tutti gli altri. Sia $x \ne w$. I vertici $x$ e $w$ hanno esattamente un vicino comune, e ogni vertice diverso da $w$ è un vicino di $w$. Quindi $x$ ha esattamente un vicino diverso da $w$. Così gli archi del grafo $G - w$ formano un accoppiamento perfetto, e $G$ è un mulino a vento con $w$ come centro.

Supponi ora che nessun vertice sia adiacente a tutti gli altri. Per la @prop:srg-friendship-regular, $G$ è $k$-regolare per un certo $k$. $G$ non è completo, poiché $K_n$ con $n \ge 3$ ha un vertice adiacente a tutti gli altri e $K_2$ non è un grafo dell'amicizia. Ogni coppia di vertici ha un vicino comune, quindi $G$ è fortemente regolare con parametri $(n, k, 1, 1)$ ed è connesso. L'@eq:srg-relation dà $k(k - 2) = n - k - 1$, quindi $n = k^2 - k + 1$. Per $k \le 2$ questo dà $n \le 3$. L'unico grafo dell'amicizia con al più 3 vertici è $K_3$, che ha un vertice adiacente a tutti gli altri. Quindi $k \ge 3$.

Qui $a - c = 0$ e $\Delta = 4(k - 1)$. I parametri non sono quelli di un grafo di conference, che ha $a = c - 1$. Quindi per il @thm:srg-integrality, $m = \sqrt{k - 1}$ è un intero, e $r = m$, $s = -m$. Per l'@eq:srg-multiplicities, $g - f = 2k/(2m) = (m^2 + 1)/m$. Questo è un intero, quindi $m$ divide $m^2 + 1$ e quindi divide 1. Quindi $m = 1$ e $k = 2$, in contraddizione con $k \ge 3$. Quindi questo caso non si verifica.
:::

La funzione `Friendship` in `examples/D3/srg` verifica la proprietà dell'amicizia. I test la eseguono su tutti i grafi etichettati con al più 7 vertici, e 122 di essi la soddisfano. Uno è il grafo con un solo vertice, che la soddisfa perché non ha coppie. Gli altri sono i $1 + 15 + 105$ mulini a vento etichettati. Un mulino a vento con 5 vertici ha 15 etichettature: 5 scelte del centro e 3 accoppiamenti degli altri quattro vertici. Allo stesso modo, uno con 7 vertici ne ha $7 \cdot 15 = 105$.

Il teorema richiede che il grafo sia finito. Esiste un grafo dell'amicizia infinito che non è un mulino a vento (@exr:srg-infinite-friendship). Il secondo passo della dimostrazione conta gli autovalori con le loro molteplicità, e questo richiede un grafo finito.

::: check chk:srg-friendship
1. Verifica che il grafo a mulino a vento con 2 pale ha esattamente un vicino comune per ciascuna delle sue 10 coppie di vertici.
2. Un grafo dell'amicizia ha 9 vertici. Quanti archi ha?
3. Quale passo della dimostrazione non funziona per il grafo $C_4$, e perché $C_4$ non è un grafo dell'amicizia?
:::
