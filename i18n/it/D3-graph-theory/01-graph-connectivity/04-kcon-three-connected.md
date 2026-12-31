---
title: Contrazione e grafi 3-connessi
source: content/D3-graph-theory/01-graph-connectivity/04-kcon-three-connected.md
source_hash: "0404ab6d"
translator: agent
reviewed_by: ""
---

Una decomposizione in orecchie costruisce un grafo 2-connesso a partire da un ciclo. Per i grafi 3-connessi c'è un modo simile di scendere: contrarre un arco in modo che il grafo resti 3-connesso. Il Capitolo 12 lo usa per dimostrare il teorema di Kuratowski per induzione.

## Contrazione

::: definition def:kcon-contraction (Contrazione di un arco)
Sia $e = xy$ un arco di un grafo $G$. La **contrazione** di $e$ dà il grafo $G/e$. Togli $x$ e $y$, aggiungi un nuovo vertice $v_e$ e unisci $v_e$ a ogni altro vertice che è adiacente a $x$ o a $y$ in $G$.
:::

::: lean def:kcon-contraction
:::

Quindi $G/e$ ha $n - 1$ vertici e $m - 1 - t$ archi, dove $t$ è il numero di triangoli di $G$ che contengono $e$. Una contrazione non unisce due componenti, quindi $G/e$ è connesso quando lo è $G$. Un insieme $S$ di vertici di $G/e$ privo di $v_e$ è anche un insieme di vertici di $G$, e $(G - S)/e = G/e - S$.

La contrazione può far perdere la connettività. La @fig:kcon-contraction mostra il [prisma]{.idx}, due triangoli $abc$ e $a'b'c'$ uniti dagli archi $aa'$, $bb'$ e $cc'$. È 3-connesso, e lo è anche la contrazione di $aa'$, ma la contrazione di $ab$ no.

::: figure fig:kcon-contraction {fig=d3-kcon-contraction width=1.0}
Primo riquadro: il prisma, che è 3-connesso. Secondo: la contrazione di $aa'$ dà la ruota con mozzo $w$ e bordo $b\,c\,c'\,b'$, con $\kappa = 3$. Terzo: la contrazione di $ab$ lascia $c$ con grado 2, quindi $\kappa = 2$.
:::

Il primo passo dice come si presenta una cattiva contrazione.

::: lemma lem:kcon-bad-contraction (Una cattiva contrazione dà una terna separante) {lean="none: Mathlib has no edge contraction and no vertex connectivity; to move separating sets through a contraction is long"}
Sia $G$ 3-connesso con almeno cinque vertici e sia $e = xy$ un arco per cui $G/e$ non è 3-connesso. Allora $G$ ha un vertice $z \notin \{x, y\}$ tale che $\{x, y, z\}$ è un insieme separante di $G$.
:::

::: proof
Il grafo $G/e$ ha $n - 1 \ge 4$ vertici, quindi ha un insieme separante $S$ con al più due vertici. Se $v_e \notin S$, allora $G - S$ si contrae nel grafo disconnesso $G/e - S$, quindi $G - S$ è disconnesso, il che è impossibile. Quindi $v_e \in S$. Se $S = \{v_e\}$, allora $G - \{x, y\} = G/e - v_e$ è disconnesso, di nuovo impossibile. Quindi $S = \{v_e, z\}$ e $G - \{x, y, z\} = G/e - S$ è disconnesso.
:::

## Lemma di Thomassen

Un grafo 3-connesso con al più quattro vertici è $K_4$, e ogni contrazione di $K_4$ dà $K_3$, che non è 3-connesso. Ogni altro grafo 3-connesso ha un arco buono [@thomassen1980].

::: theorem thm:kcon-contractible-edge (Lemma di Thomassen) {lean="none: needs edge contraction and 3-connectivity, which Mathlib does not have; the proof is long"}
Ogni grafo 3-connesso $G$ diverso da $K_4$ ha un arco $e$ per cui $G/e$ è 3-connesso.
:::

::: proof
Il grafo ha almeno cinque vertici. Usiamo un'osservazione: se $T$ è un insieme separante di cardinalità 3 in un grafo 3-connesso, ogni vertice $t \in T$ ha un vicino in ogni componente di $G - T$. Infatti se $t$ non ha vicini nella componente $C$, allora $T \setminus \{t\}$ separa $C$ dalle altre componenti, dando un insieme separante di cardinalità 2.

Supponi che nessun arco sia buono. Per il @lem:kcon-bad-contraction, ogni arco $xy$ ha un vertice $z$ tale che $\{x, y, z\}$ separa $G$. Tra tutti gli archi $xy$ e i relativi vertici $z$, scegli quelli per cui $G - \{x, y, z\}$ ha una componente $C$ con il minor numero possibile di vertici. Per l'osservazione, $z$ ha un vicino $v \in C$. L'arco $zv$ è anch'esso cattivo, quindi esiste un vertice $w$ tale che $\{z, v, w\}$ separa $G$.

I vertici $x$ e $y$ che non sono $w$ appartengono a una stessa componente di $G - \{z, v, w\}$, poiché $xy$ è un arco. Quindi $G - \{z, v, w\}$ ha una componente $D$ che non contiene né $x$ né $y$. Per l'osservazione, $v$ ha un vicino $u \in D$. Questo $u$ non è $x$, $y$ né $z$, quindi appartiene a $G - \{x, y, z\}$ ed è adiacente a $v \in C$; quindi $u \in C$. Ora $D$ è un sottografo connesso di $G - \{x, y, z\}$ che interseca $C$, quindi $D \subseteq C$. Inoltre $v \in C$ non appartiene a $D$. Quindi $D$ ha meno vertici di $C$, il che contraddice la scelta di $C$.
:::

Quindi, contraendo archi buoni, si scende da un grafo 3-connesso a $K_4$. Il passo per risalire è lo [sdoppiamento di un vertice]{.idx}, l'inverso di una contrazione, e mantiene il grafo 3-connesso.

::: corollary cor:kcon-from-k4 (Ogni grafo 3-connesso nasce da $K_4$) {lean="none: rests on thm:kcon-contractible-edge"}
Un grafo $G$ è 3-connesso se e solo se esiste una successione di grafi $G_0 = K_4, G_1, \dots, G_k = G$ tale che ogni $G_{i+1}$ ha un arco $xy$, con entrambi gli estremi di grado almeno 3, per cui $G_{i+1}/xy = G_i$.
:::

::: proof
Se $G$ è 3-connesso, il @thm:kcon-contractible-edge dà la successione discendente. Un arco buono $xy$ di un grafo 3-connesso ha entrambi gli estremi di grado almeno 3, come ogni vertice.

Per il viceversa, sia $G_i$ 3-connesso e $H = G_{i+1}$, con $H/xy = G_i$. Sia $S$ un insieme di al più due vertici di $H$; mostriamo che $H - S$ è connesso. Se $S$ evita $x$ e $y$, allora $(H - S)/xy = G_i - S$ è connesso, quindi $H - S$ è connesso. Se $S = \{x, y\}$, allora $H - S = G_i - v_{xy}$, che è connesso. Se $S$ contiene $x$ ma non $y$, sia $S'$ l'insieme $S$ con $x$ sostituito da $v_{xy}$. Allora $H - S$ è $G_i - S'$ insieme a $y$. La prima parte è connessa e $y$ ha un vicino in essa, poiché $y$ ha grado almeno 3. Il caso con $y$ al posto di $x$ è analogo.
:::

## Ruote

::: definition def:kcon-wheel (Ruota)
Per $n \ge 3$ la **ruota** $W_n$ è il ciclo $C_n$, il [bordo]{.idx}, con un vertice in più, il [mozzo]{.idx}, adiacente a tutti i vertici del bordo. Gli archi che escono dal mozzo sono i [raggi]{.idx}.
:::

::: lean def:kcon-wheel
:::

La ruota $W_3$ è $K_4$, e il secondo grafo della @fig:kcon-contraction è $W_4$. Ogni ruota è 3-connessa: senza il mozzo resta un ciclo, e il mozzo è unito a tutti gli altri vertici. La contrazione di un arco del bordo di $W_n$, per $n \ge 4$, dà $W_{n-1}$. La contrazione di un raggio dà un grafo che non è 3-connesso.

Tutte chiese di più: una contrazione che non fonde archi, cioè tale che $e$ non appartenga a nessun triangolo. Le ruote sono i grafi in cui questo non è possibile. In $W_n$ con $n \ge 4$, togliere un arco lascia un vertice di grado 2, e ogni arco del bordo appartiene a un triangolo con il mozzo.

::: theorem thm:kcon-tutte-wheel (Teorema delle ruote di Tutte) {lean="none: needs wheels, edge contraction and 3-connectivity, which Mathlib does not have; the proof is long"}
Sia $G$ un grafo 3-connesso che non è una ruota. Allora $G$ ha un arco $e$ tale che $G - e$ è 3-connesso, oppure $e$ non appartiene a nessun triangolo e $G/e$ è 3-connesso.
:::

La dimostrazione di Tutte si trova in [@tutte1961]. Quindi ogni grafo 3-connesso si ottiene da una ruota aggiungendo archi e sdoppiando vertici. Il @cor:kcon-from-k4 parte da $K_4 = W_3$ e usa solo sdoppiamenti, ma i suoi sdoppiamenti possono aggiungere più archi in una volta.

::: check chk:kcon-three-connected
1. Contrai un arco di $K_{3,3}$. Il risultato è 3-connesso?
2. Quali archi del cubo $Q_3$ sono buoni, nel senso del @thm:kcon-contractible-edge?
3. Perché la contrazione di un raggio di $W_n$, per $n \ge 4$, lascia due vertici di grado 2?
:::
