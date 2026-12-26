---
title: Componenti e quasi-componenti
source: content/G1-topology/04-connected-spaces/03-tcon-components.md
source_hash: "5317ddd1"
translator: agent
reviewed_by: ""
---

Uno spazio che non è connesso si spezza in pezzi. Ci sono due modi naturali di dividerlo. Uno usa gli insiemi connessi, come in N3 (@def:mcon-component). L'altro usa gli insiemi clopen.

::: definition def:tcon-component (Componente)
Sia $X$ uno spazio topologico e sia $x \in X$. La **componente** di $x$ è l'unione $C(x)$ di tutti i sottoinsiemi connessi di $X$ che contengono $x$.
:::

::: lean def:tcon-component
:::

::: proposition prop:tcon-components-partition (Componenti)
Sia $X$ uno spazio topologico.

1. Ogni componente $C(x)$ è connessa e chiusa, ed è il più grande sottoinsieme connesso di $X$ che contiene $x$.
2. Due componenti sono uguali o disgiunte, quindi le componenti formano una partizione di $X$.
3. Se $X$ ha un numero finito di componenti, ognuna è aperta.
:::

::: proof
L'insieme $C(x)$ è un'unione di insiemi connessi che contengono $x$, quindi è connesso per il @thm:tcon-union, e li contiene tutti. La sua chiusura è connessa per il @thm:tcon-closure e contiene $x$, quindi $\overline{C(x)} \subseteq C(x)$ e $C(x)$ è chiusa. Se $C(x)$ e $C(y)$ hanno un punto in comune, allora $C(x) \cup C(y)$ è connessa e contiene $x$ e $y$. Quindi è contenuta sia in $C(x)$ sia in $C(y)$, e $C(x) = C(y)$. Nella parte 3 il complementare di una componente è un'unione finita di insiemi chiusi, quindi è chiuso.
:::

::: lean prop:tcon-components-partition
:::

Uno spazio è totalmente disconnesso quando ogni componente è un singolo punto (@def:mcon-totally-disconnected). I razionali, l'insieme di Cantor e la retta di Sorgenfrey ne sono esempi (@exr:tcon-q-cantor, @exr:tcon-sorgenfrey).

::: definition def:tcon-quasi-component (Quasi-componente)
Sia $X$ uno spazio topologico e sia $x \in X$. La **quasi-componente** di $x$ è l'intersezione $Q(x)$ di tutti i sottoinsiemi clopen di $X$ che contengono $x$.
:::

::: lean def:tcon-quasi-component
:::

Un punto $y$ appartiene a $Q(x)$ quando nessun insieme clopen contiene uno tra $x$ e $y$ senza contenere l'altro. Se un insieme clopen contiene $y$ ma non $x$, il suo complementare contiene $x$ ma non $y$. Quindi questa è una relazione di equivalenza, e le quasi-componenti sono le sue classi.

::: proposition prop:tcon-quasi (Componenti e quasi-componenti)
Sia $X$ uno spazio topologico.

1. Le quasi-componenti formano una partizione di $X$, e ognuna è chiusa.
2. Per ogni $x$, la componente $C(x)$ è contenuta nella quasi-componente $Q(x)$.
3. Le due possono essere diverse. Nel sottospazio $X = \{ p, q \} \cup \bigcup_{n \ge 1} S_n$ del piano, con $S_n = \{ 1/n \} \times [0, 1]$, $p = (0, 0)$ e $q = (0, 1)$, la componente di $p$ è $\{ p \}$, e la sua quasi-componente è $\{ p, q \}$.
:::

::: proof
Le parti 1 e 2 sono l'@exr:tcon-quasi-proof. Per la parte 3, ogni segmento $S_n$ è chiuso in $X$. È anche aperto, come traccia di una striscia verticale che non incontra nessun altro segmento. Quindi $X \setminus S_n$ è un insieme clopen contenente $p$ per ogni $n$, e $Q(p) \subseteq \{ p, q \}$.

Sia $W$ un insieme clopen contenente $p$. Poiché $W$ è aperto, contiene i punti di $X$ in un intorno di $p$, e quindi incontra $S_n$ per ogni $n$ abbastanza grande. L'insieme $W \cap S_n$ è clopen nel connesso $S_n$, quindi è $S_n$. Quindi $W$ contiene i punti $(1/n, 1)$ per ogni $n$ abbastanza grande, e il loro limite $q$, poiché $W$ è chiuso. Quindi $Q(p) = \{ p, q \}$.

La componente $C(p)$ è contenuta in $\{ p, q \}$ per la parte 2. I due punti hanno intorni disgiunti, quindi $\{ p, q \}$ non è connesso, e $C(p) = \{ p \}$.
:::

::: lean prop:tcon-quasi
:::

La @fig:tcon-quasi mostra lo spazio. Il punto $q$ è il limite degli estremi superiori dei segmenti, e $p$ di quelli inferiori, quindi nessun insieme clopen li separa. Eppure appartengono a componenti diverse.

::: figure fig:tcon-quasi {fig=g1-tcon-quasi width=0.7}
I segmenti $S_n = \{ 1/n \} \times [0, 1]$ e i due punti $p$ e $q$. Ogni insieme clopen che contiene $p$ contiene tutti i segmenti tranne un numero finito, e quindi contiene $q$. La componente di $p$ è $\{ p \}$, e la sua quasi-componente è $\{ p, q \}$.
:::

Lo spazio della dimostrazione non è compatto. In uno spazio compatto di Hausdorff le componenti e le quasi-componenti coincidono (@exr:tcon-compact-quasi).

::: check chk:tcon-components
1. Trova le componenti di $[0, 1] \cup (2, 3) \cup \{ 4 \}$, un sottospazio di $\mathbb{R}$.
2. Trova le componenti dello spazio $\{ 1, 2, 3 \}$ con gli insiemi aperti $\varnothing$, $\{ 1 \}$, $\{ 1, 2 \}$, $\{ 3 \}$, $\{ 1, 3 \}$, $\{ 1, 2, 3 \}$.
3. Dimostra che un omeomorfismo manda ogni componente su una componente.
:::
