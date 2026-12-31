---
title: Grafi privi di artigli
source: content/D3-graph-theory/03-factors/04-fctr-claw-free.md
source_hash: "698cc1c0"
translator: agent
reviewed_by: ""
---

Il teorema di Petersen richiede la regolarità. Sumner trovò una condizione di un altro tipo: un sottografo indotto vietato.

## L'artiglio

L'*artiglio* è la stella $K_{1,3}$: un centro $s$ con tre vicini $a$, $b$ e $c$, e nessun altro arco. Ha quattro vertici e nessun accoppiamento perfetto, ed è il più piccolo grafo connesso con questa proprietà.

::: definition def:fctr-claw-free (Grafo privo di artigli)
Un grafo $G$ è un **grafo privo di artigli** quando nessun sottografo indotto di $G$ è un artiglio. Equivalentemente, nessun vertice di $G$ ha tre vicini a due a due non adiacenti.
:::

::: lean def:fctr-claw-free
:::

La @fig:fctr-claw mostra un artiglio e un grafo privo di artigli. Un sottografo indotto di un grafo privo di artigli è privo di artigli, poiché un artiglio indotto del sottografo è anche un artiglio indotto di $G$.

::: figure fig:fctr-claw {fig=d3-fctr-claw width=0.6}
Primo riquadro: l'artiglio $K_{1,3}$. Secondo riquadro: l'8-ciclo con le corde $02$, $24$, $46$ e $60$. I vicini di ogni vertice si dividono in al più due coppie di vertici adiacenti, quindi il grafo è privo di artigli. Gli archi spessi formano un accoppiamento perfetto.
:::

## Teorema di Sumner

::: theorem thm:fctr-sumner (Sumner, Las Vergnas) {lean="none: Mathlib has no claw-free graphs; the proof is long"}
Ogni grafo connesso privo di artigli con un numero pari di vertici ha un accoppiamento perfetto.
:::

::: proof
Supponi che $G$ non abbia un accoppiamento perfetto. Per il teorema di Tutte (@thm:gmat-tutte) esiste un insieme $S$ tale che $\operatorname{odd}(G - S) > \lvert S \rvert$. Prendi un $S$ di questo tipo di cardinalità minima. Poiché $G$ è connesso con un numero pari di vertici, $\operatorname{odd}(G - \emptyset) = 0$, quindi $S \ne \emptyset$. Poiché $n$ è pari, $\operatorname{odd}(G - S) \equiv \lvert S \rvert \pmod 2$ per la @prop:gmat-deficiency-parity, quindi $\operatorname{odd}(G - S) \ge \lvert S \rvert + 2$.

Prendi $s \in S$ e sia $S' = S - s$. Sia $s$ un vicino di $a$ componenti dispari di $G - S$. In $G - S'$ il vertice $s$ unisce queste componenti, insieme alle componenti pari in cui $s$ ha vicini, in un'unica componente. Le altre componenti di $G - S$ non cambiano. Quindi $G - S'$ ha almeno $\operatorname{odd}(G - S) - a$ componenti dispari, e almeno una in più quando $a$ è pari, poiché allora la nuova componente ha un numero dispari di vertici. Per la scelta di $S$, $\operatorname{odd}(G - S') \le \lvert S' \rvert = \lvert S \rvert - 1$. Quindi
$$ \lvert S \rvert + 2 - a \le \operatorname{odd}(G - S') \le \lvert S \rvert - 1 , $$
e $a \ge 3$. Quindi $s$ ha i vicini $x$, $y$ e $z$ in tre componenti diverse di $G - S$. Non sono adiacenti a due a due, quindi $s, x, y, z$ inducono un artiglio, una contraddizione.
:::

La dimostrazione dice di più: ogni vertice di un insieme $S$ minimo che viola la condizione è il centro di un artiglio. Nella @fig:tutte-odd di D1 il centro $s$ ha vicini in tre componenti dispari, ed è il centro di un artiglio.

Entrambe le condizioni sono necessarie. Due triangoli disgiunti formano un grafo privo di artigli con sei vertici e nessun accoppiamento perfetto. L'artiglio stesso è connesso con quattro vertici.

## Grafi delle linee

Il *grafo delle linee* di un grafo $H$ ha per vertici gli archi di $H$. Due di essi sono adiacenti nel grafo delle linee quando condividono un estremo in $H$. I grafi delle linee sono privi di artigli. Sia $e = uv$ un arco di $H$ con tre vicini nel grafo delle linee. Ognuno di essi contiene $u$ oppure $v$, quindi due di essi contengono lo stesso estremo, e questi due sono adiacenti.

Quindi il teorema di Sumner si applica ai grafi delle linee. Un accoppiamento perfetto del grafo delle linee accoppia gli archi di $H$ in coppie con un estremo comune, cioè in cammini di lunghezza 2. L'@exr:fctr-paths-two usa questo fatto per dividere gli archi di un grafo connesso con un numero pari di archi in cammini di lunghezza 2.

::: check chk:fctr-claw-free
1. $K_{2,3}$ è privo di artigli? L'ottaedro della @fig:fctr-euler-split è privo di artigli?
2. Nella dimostrazione del @thm:fctr-sumner, perché la nuova componente è dispari quando $a$ è pari?
3. Dimostra che il grafo di Petersen non è privo di artigli, benché abbia un accoppiamento perfetto.
:::
