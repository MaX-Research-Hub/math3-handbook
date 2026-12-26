---
title: Sottospazi
source: content/G1-topology/03-subspaces-products-quotients/01-spq-subspaces.md
source_hash: "b68b940c"
translator: agent
reviewed_by: ""
---

N3 assegna a ogni sottoinsieme $Y$ di uno spazio metrico i suoi insiemi aperti, e dimostra che sono le tracce $Y \cap V$ degli insiemi aperti $V$ dell'intero spazio (@prop:mtop-relatively-open). Per prendere la traccia non serve una metrica, quindi la costruzione vale in ogni spazio topologico.

::: definition def:spq-subspace (Sottospazio)
Sia $X$ uno spazio topologico e sia $A \subseteq X$. La **topologia di sottospazio** su $A$ è la famiglia degli insiemi $U \cap A$ con $U$ aperto in $X$. Con questa topologia $A$ è un sottospazio di $X$.
:::

::: lean def:spq-subspace
:::

Questi insiemi formano una topologia su $A$. Gli insiemi $\varnothing \cap A$ e $X \cap A$ sono $\varnothing$ e $A$. Per le unioni e le intersezioni finite,
$$ \bigcup_i (U_i \cap A) = \Big( \bigcup_i U_i \Big) \cap A , \qquad (U_1 \cap A) \cap (U_2 \cap A) = (U_1 \cap U_2) \cap A . $$
La topologia dipende da $X$. In $Y = [0, 1]$ l'insieme $[0, \tfrac12)$ è aperto, come traccia di $(-\tfrac12, \tfrac12)$, ma non è aperto in $\mathbb{R}$ (@fig:spq-subspace). Gli insiemi aperti della topologia di sottospazio sono gli insiemi relativamente aperti di N3 quando $X$ è uno spazio metrico, quindi ogni sottoinsieme di $\mathbb{R}^n$ conserva la topologia che aveva in N3.

::: figure fig:spq-subspace {fig=g1-spq-subspace width=0.95}
(a) Un disco aperto $D$ del piano incontra la retta $A$ in un intervallo aperto, che è aperto in $A$. (b) Nel sottospazio $Y = [0, 1]$ di $\mathbb{R}$, l'insieme $[0, \tfrac12)$ è aperto, come traccia di $(-\tfrac12, \tfrac12)$.
:::

Gli insiemi chiusi di $A$ sono gli insiemi $F \cap A$ con $F$ chiuso in $X$, poiché $A \setminus (U \cap A) = (X \setminus U) \cap A$. Le chiusure si comportano allo stesso modo. Per $B \subseteq A$ indica con $\overline{B}$ la chiusura in $X$. L'insieme $\overline{B} \cap A$ è chiuso in $A$ e contiene $B$. Un insieme chiuso in $A$ che contiene $B$ ha la forma $F \cap A$ con $F$ chiuso in $X$ e $B \subseteq F$, quindi $\overline{B} \subseteq F$. Quindi la chiusura di $B$ in $A$ è $\overline{B} \cap A$. Se $\mathcal{B}$ è una base di $X$, gli insiemi $B \cap A$ con $B \in \mathcal{B}$ sono una base di $A$, poiché $U \cap A$ è l'unione degli insiemi $B \cap A$ con $B \subseteq U$.

Alcuni sottospazi non hanno insiemi aperti nuovi. Se $A$ è aperto in $X$, un insieme $U \cap A$ è l'intersezione di due insiemi aperti di $X$, quindi gli insiemi aperti di $A$ sono gli insiemi aperti di $X$ che stanno in $A$. Allo stesso modo, se $A$ è chiuso in $X$, gli insiemi chiusi di $A$ sono gli insiemi chiusi di $X$ che stanno in $A$.

L'inclusione $\iota \colon A \to X$ è continua, poiché $\iota^{-1}(U) = U \cap A$. La topologia di sottospazio è la topologia iniziale di $\iota$ (@def:tmap-initial), la topologia più grossolana su $A$ per cui $\iota$ è continua. Quindi il @thm:tmap-initial-universal dà la sua proprietà universale.

::: theorem thm:spq-subspace-universal (Applicazioni in un sottospazio)
Sia $A$ un sottospazio di $X$ con l'inclusione $\iota \colon A \to X$. Un'applicazione $g \colon Z \to A$ è continua esattamente quando $\iota \circ g \colon Z \to X$ è continua.
:::

::: lean thm:spq-subspace-universal
:::

Il teorema dà due regole che useremo di continuo. Se $f \colon X \to Y$ è continua e $A \subseteq X$, la restrizione $f|_A = f \circ \iota$ è continua. Se $f(X) \subseteq B \subseteq Y$, l'applicazione $f$ con immagine ristretta a $B$ è continua, poiché la sua composta con l'inclusione di $B$ è $f$. Per esempio, $x \mapsto (\cos x, \sin x)$ è continua da $\mathbb{R}$ nel sottospazio $S^1$ del piano, poiché le sue coordinate sono continue.

La topologia di sottospazio è l'unica topologia su $A$ con la proprietà universale. Se una topologia $\mathcal{T}$ su $A$ ha questa proprietà, usala per l'identità di $(A, \mathcal{T})$: allora $\iota$ è continua rispetto a $\mathcal{T}$, quindi $\mathcal{T}$ è più fine della topologia di sottospazio. Usala poi per l'identità da $A$ con la topologia di sottospazio: quell'applicazione è continua in $(A, \mathcal{T})$, quindi $\mathcal{T}$ è più grossolana.

Le immersioni ora sono facili da descrivere. Per la @def:tmap-embedding, un'applicazione iniettiva $f \colon X \to Y$ è un'immersione quando $f \colon X \to f(X)$ è un omeomorfismo sul sottospazio $f(X)$. Questo vale esattamente quando la topologia di $X$ è la topologia iniziale di $f$: gli insiemi aperti di $X$ sono gli insiemi $f^{-1}(V)$ con $V$ aperto in $Y$. L'applicazione $x \mapsto (x, 0)$ immerge $\mathbb{R}$ nel piano, e il grafico di ogni applicazione continua $\mathbb{R} \to \mathbb{R}$ è una copia di $\mathbb{R}$. L'applicazione $w$ dell'@ex:tmap-wrap è iniettiva e continua, ma l'insieme $[0, \tfrac14)$ è aperto in $[0, 1)$ e non è $w^{-1}(V)$ per nessun aperto $V$ del piano.

::: check chk:spq-subspaces
1. Trova la topologia di sottospazio su $A = \{ 0 \} \cup \{ 1/n : n \ge 1 \}$ come sottoinsieme di $\mathbb{R}$. Quali punti sono aperti?
2. Dai a $X$ la topologia indiscreta. Qual è la topologia di un sottospazio $A$?
3. Sia $A = (0, 2) \cap \mathbb{Q}$, un sottospazio di $\mathbb{R}$. È $(0, 1] \cap \mathbb{Q}$ aperto in $A$? È chiuso in $A$?
:::
