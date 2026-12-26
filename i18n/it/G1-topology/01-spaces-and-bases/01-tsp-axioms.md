---
title: Gli insiemi aperti come assiomi
source: content/G1-topology/01-spaces-and-bases/01-tsp-axioms.md
source_hash: "39aa6452"
translator: agent
reviewed_by: ""
---

::: definition def:tsp-topology (Topologia)
Sia $X$ un insieme. Una **topologia** su $X$ è una famiglia $\mathcal{T}$ di sottoinsiemi di $X$ con tre proprietà.

1. $\varnothing \in \mathcal{T}$ e $X \in \mathcal{T}$.
2. L'unione di qualsiasi famiglia di elementi di $\mathcal{T}$ appartiene a $\mathcal{T}$.
3. L'intersezione di due elementi di $\mathcal{T}$ appartiene a $\mathcal{T}$.

Uno **spazio topologico** è una coppia $(X, \mathcal{T})$, e gli elementi di $\mathcal{T}$ sono i suoi **insiemi aperti**.
:::

::: lean def:tsp-topology
:::

Per induzione, la proprietà 3 dà l'intersezione di un numero finito di insiemi aperti. Scrivi $X$ per lo spazio quando la topologia è chiara. Per il @thm:mtop-open-set-algebra gli insiemi aperti di uno spazio metrico formano una topologia, la topologia della metrica. In $\mathbb{R}$ questa è la topologia standard. La proprietà 3 non si estende a famiglie infinite: in $\mathbb{R}$ l'intersezione degli intervalli aperti $(-1/n, 1/n)$ è $\{0\}$, che non è aperto.

::: example ex:tsp-five (Cinque topologie)
Sia $X$ un insieme.

1. L'insieme delle parti di $X$ è una topologia, la **topologia discreta**. Ogni insieme è aperto.
2. La famiglia $\{\varnothing, X\}$ è una topologia, la **topologia indiscreta**.
3. La **topologia cofinita** ha come insiemi aperti $\varnothing$ e gli insiemi $U$ con $X \setminus U$ finito.
4. La **topologia conumerabile** ha come insiemi aperti $\varnothing$ e gli insiemi $U$ con $X \setminus U$ numerabile.
5. Su $X = \{0, 1\}$ la famiglia $\{\varnothing, \{1\}, X\}$ è una topologia. Questo spazio è lo **spazio di Sierpiński**.
:::

I punti 1, 2 e 5 sono verifiche dirette. Per il punto 3, siano $U_i$ aperti con complementari $F_i$. Per De Morgan (@prop:sets-de-morgan-families), il complementare dell'unione degli $U_i$ è l'intersezione degli $F_i$. Se qualche $U_i$ non è vuoto, questa intersezione è contenuta nel finito insieme $F_i$. Il complementare di $U_1 \cap U_2$ è $F_1 \cup F_2$, che è finito. Il punto 4 ha la stessa dimostrazione, poiché l'unione di due insiemi numerabili è numerabile.

Su un insieme finito la topologia cofinita è discreta. Su un insieme infinito due insiemi aperti non vuoti $U$ e $V$ della topologia cofinita si incontrano sempre: $U \cap V$ ha complementare finito, quindi è infinito.

Sull'insieme $\{a, b, c\}$ ci sono $2^8 = 256$ famiglie di sottoinsiemi, e 29 di esse sono topologie. La @fig:tsp-opening le mostra a meno di un cambio di nomi. La @sec:tsp-bases conta le topologie su insiemi finiti più grandi con un programma.

## Spazi metrizzabili

Uno spazio topologico $(X, \mathcal{T})$ è metrizzabile quando esiste una metrica su $X$ che ha $\mathcal{T}$ come famiglia di insiemi aperti. La topologia discreta è metrizzabile: nella metrica discreta ogni palla $B(x, 1)$ è $\{x\}$, quindi ogni insieme è unione di palle. Molte topologie non sono metrizzabili.

::: example ex:tsp-not-metrizable (Una topologia che non viene da nessuna metrica)
Sia $X = \{a, b\}$ con la topologia indiscreta. Sia $d$ una metrica su $X$ e $r = d(a, b) > 0$. Allora $B(a, r) = \{a\}$ è aperto rispetto a $d$, ma $\{a\}$ non è aperto nella topologia indiscreta. Quindi nessuna metrica dà questa topologia.
:::

Lo stesso ragionamento funziona ogni volta che due punti non si possono separare con insiemi aperti disgiunti. In uno spazio metrico le palle $B(x, r/2)$ e $B(y, r/2)$ con $r = d(x, y)$ sono disgiunte. Quindi lo spazio di Sierpiński e la topologia cofinita su un insieme infinito non sono metrizzabili. Il Capitolo 6 studia questa proprietà di separazione.

::: check chk:tsp-axioms
1. È $\{\varnothing, \{a\}, \{b\}, \{a, b, c\}\}$ una topologia su $\{a, b, c\}$?
2. Nella topologia cofinita su $\mathbb{N}$, l'insieme dei numeri pari è aperto?
3. Dimostra che lo spazio di Sierpiński non è metrizzabile.
:::
