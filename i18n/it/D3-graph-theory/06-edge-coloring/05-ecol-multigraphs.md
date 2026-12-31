---
title: Multigrafi
source: content/D3-graph-theory/06-edge-coloring/05-ecol-multigraphs.md
source_hash: "1f6a5607"
translator: agent
reviewed_by: ""
---

In un [[multigraph|multigrafo]] due vertici possono essere uniti da più archi. Non ammettiamo lacci, poiché un laccio non può ricevere un colore diverso da se stesso. Una colorazione degli archi è definita come prima: archi con un estremo comune hanno colori diversi, e archi paralleli condividono entrambi gli estremi. La stima dal basso $\chi'(G) \ge \Delta(G)$ vale ancora, così come il teorema di Kőnig, la cui dimostrazione usava solo i colori in ciascun vertice. Il teorema di Vizing non vale.

## Il triangolo di Shannon

La @fig:ecol-shannon mostra tre vertici, con due archi paralleli fra ogni coppia. Ogni vertice ha grado 4, e due qualsiasi dei sei archi condividono un estremo. Quindi tutti e sei gli archi hanno bisogno di colori diversi, e $\chi' = 6 = 3\Delta/2$.

::: figure fig:ecol-shannon {fig=d3-ecol-shannon width=0.36}
Il triangolo di Shannon con $\Delta = 4$. Due qualsiasi dei sei archi condividono un estremo, quindi la colorazione richiede sei colori, numerati qui da 1 a 6.
:::

In generale, il triangolo di Shannon con grado massimo $\Delta$ ha $\lfloor \Delta/2 \rfloor$, $\lfloor \Delta/2 \rfloor$ e $\lceil \Delta/2 \rceil$ archi fra le tre coppie. I suoi gradi sono al più $\Delta$, ed esso ha $\lfloor 3\Delta/2 \rfloor$ archi, che a due a due condividono un estremo. C. E. Shannon dimostrò nel 1949 che nessun multigrafo richiede più colori [@shannon1949]. La sua domanda nacque dalla colorazione dei fili di una rete elettrica.

::: theorem thm:ecol-shannon (Teorema di Shannon) {lean="none: Mathlib has no edge colorings of multigraphs; the proof is long"}
Ogni multigrafo $G$ senza lacci ha $\chi'(G) \le \lfloor 3\Delta(G)/2 \rfloor$.
:::

::: proof
Sia $\Delta = \Delta(G)$ e $k = \lfloor 3\Delta/2 \rfloor$. Procediamo per induzione sul numero di archi. Sia $e = uv$ un arco. Per induzione, $G - e$ ha una colorazione propria degli archi con $k$ colori; il suo grado massimo è al più $\Delta$. Indichiamo con $F(x)$ l'insieme dei colori liberi in $x$ in questa colorazione. I vertici $u$ e $v$ hanno al più $\Delta - 1$ archi colorati, e ogni altro vertice al più $\Delta$. Quindi
$$ |F(u)| \ge k - \Delta + 1, \quad |F(v)| \ge k - \Delta + 1, \quad |F(x)| \ge k - \Delta \text{ per ogni } x . $$ {#eq:ecol-shannon-free}
Se un colore è libero sia in $u$ sia in $v$, assegniamolo a $e$. Supponi quindi che $F(u) \cap F(v) = \emptyset$. Scegli $\alpha \in F(u)$ e $\beta \in F(v)$. Il colore $\beta$ non è libero in $u$, quindi $u$ ha un arco $uw$ di colore $\beta$. Allora $w \ne v$, poiché $\beta$ è libero in $v$.

In primo luogo, $F(w) \cap F(u) = \emptyset$. Altrimenti assegna a $uw$ un colore $\gamma$ libero in $u$ e in $w$. Allora $\beta$ è libero in $u$ e in $v$, e $e$ riceve $\beta$.

In secondo luogo, $F(w) \cap F(v) = \emptyset$. Supponi che $\gamma$ sia libero in $w$ e in $v$. Il colore $\alpha$ non è libero in $w$ per la prima affermazione, quindi esiste il cammino $\alpha\gamma$ da $w$; chiamiamolo $P$. I suoi estremi sono $w$ e un altro vertice. Se $u$ non è un estremo di $P$, allora $u$ non appartiene a $P$, poiché $\alpha$ è libero in $u$. Scambia $\alpha$ e $\gamma$ lungo $P$. Allora $\alpha$ è libero in $w$ e ancora in $u$. Assegna all'arco $uw$ il colore $\alpha$. Ora $\beta$ è libero in $u$, e ancora in $v$, poiché $P$ non contiene archi di colore $\beta$. Assegna a $e$ il colore $\beta$. Se $u$ è l'altro estremo di $P$, allora $v$ non appartiene a $P$, poiché $v$ non è un estremo e $\gamma$ è libero in $v$. Quindi il cammino $\alpha\gamma$ da $v$ è un cammino diverso, e non termina in $u$. Scambia $\alpha$ e $\gamma$ lungo questo cammino. Allora $\alpha$ è libero in $u$ e in $v$, e $e$ riceve $\alpha$.

Quindi $F(u)$, $F(v)$ e $F(w)$ sono sottoinsiemi disgiunti dei $k$ colori, e per l'@eq:ecol-shannon-free
$$ 3k - 3\Delta + 2 \le |F(u)| + |F(v)| + |F(w)| \le k . $$
Questo dà $2k \le 3\Delta - 2$. Ma $k = \lfloor 3\Delta/2 \rfloor \ge (3\Delta - 1)/2$, quindi $2k \ge 3\Delta - 1$. Questa contraddizione mostra che vale uno dei casi precedenti, e $e$ riceve un colore.
:::

## La stima di Vizing per i multigrafi

La [molteplicità]{.idx} $\mu(G)$ di un multigrafo è il numero massimo di archi che uniscono due vertici. Vizing dimostrò una seconda stima nello stesso articolo del 1964 [@vizing1964]. La sua dimostrazione usa i ventagli come nella @sec:ecol-vizing, con attenzione agli archi paralleli.

::: theorem thm:ecol-vizing-multigraph (Teorema di Vizing per i multigrafi) {lean="none: Mathlib has no edge colorings of multigraphs; the proof is long"}
Ogni multigrafo $G$ senza lacci ha $\chi'(G) \le \Delta(G) + \mu(G)$.
:::

Per un grafo semplice, $\mu = 1$ e la stima è quella del @thm:ecol-vizing. Il triangolo di Shannon con $\Delta$ pari ha $\mu = \Delta/2$, ed entrambe le stime danno $3\Delta/2$, che è il valore esatto. Le due stime non sono confrontabili: quella di Vizing è migliore quando $\mu$ è piccolo, e quella di Shannon quando $\mu$ è grande. Entrambe sono ottimali.

::: check chk:ecol-multigraphs
1. Disegna il triangolo di Shannon con $\Delta = 5$ e colora i suoi archi con sette colori.
2. Un multigrafo ha $\Delta = 6$ e $\mu = 2$. Quale delle due stime è migliore?
3. Perché la dimostrazione di Kőnig del @thm:ecol-konig funziona per i multigrafi bipartiti, mentre il ventaglio della @def:ecol-fan richiede un grafo semplice?
:::
