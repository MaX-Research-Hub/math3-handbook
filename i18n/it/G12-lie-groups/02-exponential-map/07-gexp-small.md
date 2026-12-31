---
title: Nessun sottogruppo piccolo
source: content/G12-lie-groups/02-exponential-map/07-gexp-small.md
source_hash: "2e143cc5"
translator: agent
reviewed_by: ""
---

La circonferenza ha molti sottogruppi finiti, ma solo $\{1\}$ resta vicino a $1$. Se $z = e^{i\theta}$ con $0 < |\theta| < 120^\circ$, raddoppiamo l'angolo finché è almeno $120^\circ$. A quel punto è minore di $240^\circ$, quindi una potenza di $z$ cade fuori dall'arco $|\theta| < 120^\circ$. Questo ragionamento funziona in ogni gruppo di Lie. Un gruppo topologico è un **gruppo senza sottogruppi piccoli** se qualche intorno di $e$ non contiene sottogruppi diversi da $\{e\}$.

::: proposition prop:gexp-no-small-subgroups (I gruppi di Lie non hanno sottogruppi piccoli) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Ogni gruppo di Lie è un gruppo senza sottogruppi piccoli.
:::

::: proof
Sia $\exp$ iniettiva sulla palla aperta $B_{2\rho}$ di $\mathfrak{g}$, e sia un omeomorfismo da essa su un insieme aperto. Sia $U = \exp B_\rho$, e sia $g = \exp X \in U$ con $X \ne 0$. Prendi il più grande intero $m \ge 0$ tale che $2^m |X| < \rho$. Allora $\rho \le 2^{m + 1} |X| < 2\rho$. Quindi $g^{2^{m + 1}} = \exp(2^{m + 1} X)$ è l'immagine di un punto di $B_{2\rho}$ fuori da $B_\rho$ (@fig:gexp-small), e non appartiene a $U$. Nessun sottogruppo contenuto in $U$ contiene $g$.
:::

::: figure fig:gexp-small {fig=g12-gexp-small width=0.75}
Un intorno $U = \exp B_\rho$ nelle coordinate di primo tipo. Il raddoppio porta ogni elemento eccetto $e$ fuori da $U$, e cade nell'anello tra $B_\rho$ e $B_{2\rho}$, dove $\exp$ è ancora iniettiva.
:::

::: example ex:gexp-small-subgroups (Due gruppi compatti con sottogruppi piccoli)
1. Sia $G = \prod_{k \ge 1} S^1$ con la [[product-topology|topologia prodotto]], un gruppo compatto. Un intorno di $e$ impone una condizione su solo un numero finito di fattori. Quindi contiene il sottogruppo di tutti gli $(z_k)$ con $z_1 = \dots = z_N = 1$ per un qualche $N$.
2. Sia $G = \mathbb{Z}_p$ il gruppo additivo degli [[p-adic-number|interi p-adici]] (@def:cmpl-p-adic-numbers). Le palle $p^m \mathbb{Z}_p$ sono sottogruppi, e formano una base degli intorni di $0$.

Quindi nessuno di questi gruppi è un gruppo di Lie. I quozienti per questi sottogruppi piccoli sono gruppi di Lie: $T^N$ e il gruppo finito $\mathbb{Z}_p/p^m\mathbb{Z}_p$.
:::

## Il quinto problema di Hilbert

Nel 1900 Hilbert chiese fino a che punto si può costruire la teoria di Lie dei gruppi di trasformazioni senza l'ipotesi che le funzioni siano lisce [@hilbert1902b]. Per un gruppo che agisce su se stesso la domanda è: quali gruppi topologici sono gruppi di Lie?

::: theorem thm:gexp-gleason-yamabe (Gleason e Yamabe) {lean="none: the proof needs the structure theory of locally compact groups, which Mathlib does not have"}
Sia $G$ un gruppo topologico di Hausdorff localmente compatto.

1. Per ogni intorno $U$ di $e$ esistono un sottogruppo aperto $G'$ di $G$ e un sottogruppo normale compatto $K \subseteq U$ di $G'$ tali che $G'/K$ sia un gruppo di Lie.
2. Se $G$ ha una base numerabile per la sua topologia e non ha sottogruppi piccoli, allora $G$ è un gruppo di Lie.
3. Se $G$ è una varietà topologica, allora $G$ è un gruppo di Lie.
:::

Enunciamo questo teorema senza dimostrazione. La dimostrazione si trova in [@tao2014, Capitolo 5], e nessuna dimostrazione successiva di questo volume usa il teorema. La parte 2 segue dalla parte 1 e dal @thm:gexp-continuous-smooth. Scegli $U$ senza sottogruppi eccetto $\{e\}$. Allora $K = \{e\}$, e il sottogruppo aperto $G'$ è un gruppo di Lie. Per $g \in G$ il coniugio per $g$ è un omomorfismo continuo dal sottogruppo aperto $G' \cap g^{-1} G' g$ a $G'$, quindi è liscia. Così le carte di $G'$, trasportate sulle classes laterali $gG'$, fanno di $G$ un gruppo di Lie.

Due risultati successivi usano idee di questo tipo, e li enunciamo a parole. Un insieme finito $A$ in un gruppo, con $e \in A$ e $A = A^{-1}$, è un gruppo approssimato se i prodotti $ab$ con $a, b \in A$ sono coperti da un numero limitato di traslazioni di $A$. Breuillard, Green e Tao hanno dimostrato che questi insiemi sono, a meno di un fattore limitato, costruiti a partire da gruppi finiti e gruppi nilpotenti [@breuillardgreentao2012]. La loro dimostrazione passa a un limite che è un gruppo localmente compatto, e lì usa il teorema di Gleason e Yamabe. In secondo luogo, sia un gruppo localmente compatto che agisce fedelmente su una varietà connessa di dimensione $3$. Pardon ha dimostrato che il gruppo è un gruppo di Lie [@pardon2013]. Per ogni dimensione questa è la congettura di Hilbert e Smith. Un preprint di OpenAI, datato 23 settembre 2026, ne rivendica una dimostrazione [@openai2026ab]. Non è stato sottoposto a revisione paritaria al momento della scrittura, e questo capitolo non lo usa.

::: check chk:gexp-small
1. L'arco chiuso $|\theta| \le 120^\circ$ di $S^1$ contiene un sottogruppo diverso da $\{1\}$?
2. È $\mathbb{Q}$ con la topologia di $\mathbb{R}$ un gruppo senza sottogruppi piccoli? È localmente compatto?
3. Trova per $G = \mathbb{Z}_p$ e l'intorno $U = p^m \mathbb{Z}_p$ i gruppi $G'$ e $K$ della parte 1 del @thm:gexp-gleason-yamabe.
:::
