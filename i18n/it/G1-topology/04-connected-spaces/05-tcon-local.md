---
title: Connessa localmente
source: content/G1-topology/04-connected-spaces/05-tcon-local.md
source_hash: "ca64f049"
translator: agent
reviewed_by: ""
---

La connessione è una proprietà dell'intero spazio. Una seconda proprietà richiede che intorno a ogni punto ci siano insiemi connessi, piccoli quanto si vuole.

::: definition def:tcon-locally-connected (Spazio localmente connesso)
Uno spazio topologico $X$ è **localmente connesso** quando per ogni $x \in X$ e ogni intorno $N$ di $x$ esiste un insieme aperto connesso $V$ con $x \in V \subseteq N$.
:::

::: lean def:tcon-locally-connected
:::

::: definition def:tcon-locally-path-connected (Spazio localmente connesso per archi)
Uno spazio topologico $X$ è **localmente connesso per archi** quando per ogni $x \in X$ e ogni intorno $N$ di $x$ esiste un insieme aperto connesso per archi $V$ con $x \in V \subseteq N$.
:::

::: lean def:tcon-locally-path-connected
:::

Per il @thm:tcon-paths, uno spazio localmente connesso per archi è localmente connesso. Lo spazio $\mathbb{R}^n$ è localmente connesso per archi, poiché le sue palle aperte sono convesse, e lo è anche ogni sottoinsieme aperto di $\mathbb{R}^n$. Uno spazio discreto è localmente connesso per archi, poiché ogni punto è un insieme aperto, ma non è connesso quando ha due punti o più. Quindi la proprietà locale non dà quella globale.

La proprietà globale non dà nemmeno quella locale. Lo spazio pettine $K$ della @prop:tcon-comb è connesso per archi, ma non è localmente connesso nel punto $x = (0, \tfrac12)$. Sia $N$ l'insieme dei punti di $K$ a distanza minore di $\tfrac14$ da $x$, e sia $V \subseteq N$ aperto con $x \in V$. Allora $V$ contiene un punto $(1/n, \tfrac12)$ per qualche $n$. Scegli $c$ con $1/(n + 1) < c < 1/n$. Nessun punto di $N$ ha prima coordinata $c$, quindi $V$ è l'unione dei suoi punti con prima coordinata minore di $c$ e di quelli con prima coordinata maggiore di $c$. Tutti e due gli insiemi sono aperti in $V$ e non vuoti, quindi $V$ non è connesso. La @fig:tcon-local mostra l'insieme $N$.

::: figure fig:tcon-local {fig=g1-tcon-local width=0.75}
Lo spazio pettine vicino a $x = (0, \tfrac12)$. Il disco di raggio $\tfrac14$ centrato in $x$ incontra il pettine in un insieme $N$ di segmenti verticali. Un intorno aperto di $x$ in $N$ contiene parti di due segmenti, e una retta verticale in $c$, tra i due, lo separa.
:::

::: theorem thm:tcon-open-path-connected (Componenti degli insiemi aperti)
Sia $X$ uno spazio topologico.

1. Lo spazio $X$ è localmente connesso esattamente quando, per ogni insieme aperto $U$ di $X$, ogni componente di $U$ è aperta.
2. Sia $X$ localmente connesso per archi e sia $U$ aperto in $X$. Allora le componenti per archi di $U$ sono aperte, e coincidono con le componenti di $U$. In particolare, ogni sottoinsieme aperto e connesso di $X$ è connesso per archi.
:::

::: proof
*Parte 1.* Sia $X$ localmente connesso, sia $C$ una componente di $U$ e sia $x \in C$. Esiste un aperto connesso $V$ con $x \in V \subseteq U$, e $V \subseteq C$ poiché $C$ è il più grande sottoinsieme connesso di $U$ che contiene $x$. Quindi $C$ è aperto. Viceversa, sia $N$ un intorno di $x$ e sia $U \subseteq N$ aperto con $x \in U$. La componente di $x$ in $U$ è aperta e connessa, contiene $x$ ed è contenuta in $N$.

*Parte 2.* Sia $P$ una componente per archi di $U$ e sia $x \in P$. Esiste un aperto connesso per archi $V$ con $x \in V \subseteq U$, e ogni punto di $V$ è unito a $x$ in $V$, quindi $V \subseteq P$. Quindi $P$ è aperto. Le altre componenti per archi di $U$ sono anche loro aperte, quindi $P$ è anche chiusa in $U$. Sia $C$ la componente di $x$ in $U$. Allora $P \subseteq C$ per il @thm:tcon-paths. L'insieme $P \cap C = P$ è aperto e chiuso in $C$ e non è vuoto, quindi coincide con $C$.
:::

::: lean thm:tcon-open-path-connected
:::

Per $X = \mathbb{R}^n$, la parte 2 dà di nuovo il @thm:mcon-open-path-connected. Un insieme aperto del piano è formato da componenti aperte, e dentro ognuna due punti qualsiasi sono uniti da un cammino, come nella @fig:tcon-open-set.

::: figure fig:tcon-open-set {fig=g1-tcon-open-set width=0.8}
Un insieme aperto $U$ del piano con tre componenti $C_1$, $C_2$ e $C_3$. Un cammino in $C_1$ unisce due suoi punti. Nessun cammino in $U$ unisce $C_1$ a $C_2$.
:::

::: check chk:tcon-local
1. Il sottospazio $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ di $\mathbb{R}$ è localmente connesso?
2. Dimostra che $\mathbb{Q}$ non è localmente connesso.
3. Sia $X$ connesso e localmente connesso per archi. Dimostra che $X$ è connesso per archi.
:::
