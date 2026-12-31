---
title: "Tagli"
source: content/G17-geometric-group-theory/05-ends-of-groups/05-gend-cuts.md
source_hash: "32d02eea"
translator: agent
reviewed_by: ""
---

Un gruppo con più di un'estremità ha un grafo di Cayley con un punto sottile. Cerchiamo i punti più sottili. Per un insieme $A \subseteq V$ sia $A^* = V \setminus A$, e sia $\partial A$ l'insieme dei lati con un estremo in $A$ e l'altro in $A^*$. Quindi $\partial A^* = \partial A$. Per $V = G$ questa è la notazione del @thm:gend-two.

::: definition def:gend-cut (Taglio)
Un *taglio* di un grafo $X$ è un insieme $A \subseteq V$ tale che $A$ e $A^*$ sono infiniti e $\partial A$ è finito.
:::

Gli insiemi $A$ e $A^*$ sono le *sponde* del taglio. Nella maggior parte delle figure disegniamo un taglio come una linea che attraversa i lati di $\partial A$.

::: proposition prop:gend-cuts-ends (Tagli ed estremità)
Un grafo localmente finito $X$ ha un taglio esattamente quando ha almeno due estremità.
:::

::: proof
Se $X \setminus K$ ha due componenti infinite per un $K$ finito, allora ognuna di esse è un taglio, poiché i suoi lati di bordo terminano in $K$. Viceversa, sia $A$ un taglio e sia $K$ l'insieme finito degli estremi dei lati di $\partial A$. Ogni componente di $X \setminus K$ sta in $A$ oppure in $A^*$. Ci sono solo un numero finito di componenti, quindi c'è una infinita su ogni sponda.
:::

::: definition def:gend-narrow (Taglio stretto)
Sia $X$ un grafo che ha un taglio, e sia $k$ il numero minimo di lati in $\partial A$ su tutti i tagli $A$ di $X$. Un **taglio stretto** è un taglio $A$ con $|\partial A| = k$.
:::

Se $A$ è stretto, allora anche $A^*$ lo è, e anche $gA$ per ogni automorfismo $g$ di $X$. Il numero $k$ dipende dal grafo e non solo dal gruppo. La @fig:gend-narrow mostra un taglio stretto e uno più largo.

::: figure fig:gend-narrow {fig=g17-gend-narrow width=0.9}
Il grafo di Cayley di $\mathbb{Z}$ con generatori $1$ e $2$. I vertici pieni formano $A$, e i lati spessi formano $\partial A$. Il taglio stretto ha tre lati. Il taglio largo separa le stesse due estremità, ma ha cinque lati.
:::

::: example ex:gend-narrow (Tagli stretti di alcuni gruppi)
**Gli interi.** Per il generatore $1$ i tagli stretti sono gli insiemi $\{ x \geq n \}$ e i loro complementi, con $k = 1$. Per i generatori $1$ e $2$ l'insieme $A = \{ x \geq n \}$ ha i lati di bordo da $n - 1$ a $n$, da $n - 2$ a $n$ e da $n - 1$ a $n + 1$. Mostriamo che $k = 3$. Ci sono tre cammini infiniti in tutte e due le direzioni senza lati in comune: tutti gli interi con passi di $1$, i numeri pari e i numeri dispari con passi di $2$. Sia $A$ un taglio. Il grafo ha due estremità, uno in $A$ e uno in $A^*$, quindi ognuno dei tre cammini ha un lato in $\partial A$. Se $|\partial A| = 3$, allora il cammino con passi di $1$ ha esattamente un lato in $\partial A$. Quindi $A$ è $\{ x \geq n \}$ o il suo complementare per qualche $n$, e non ci sono altri tagli stretti.

**La scala.** Per $\mathbb{Z} \times \mathbb{Z}/2$ con generatori $(1, 0)$ e $(0, 1)$ il grafo di Cayley è una scala. I pioli sono lati singoli, poiché $(0, 1)$ ha ordine $2$. Le due guide sono cammini senza lati in comune, quindi $k = 2$, e $\{ (x, i) : x \geq n \}$ è un taglio stretto. Per l'@exr:gend-ladder tutti gli altri sono complementari di questi insiemi.

**Un prodotto libero.** Per $\mathbb{Z}/2 * \mathbb{Z}/3$ con generatori $c$ e $u$ il grafo è formato da triangoli uniti da singoli lati $c$ (@exr:wmet-triangle-tree). Se togli un lato $c$ restano due componenti infinite, se togli un altro lato ne resta una. Quindi $k = 1$, e i tagli stretti sono le due sponde di ogni lato $c$.

**Il gruppo libero.** Il grafo di $F_2$ è un albero, e ogni lato lo separa in due sponde infinite. Quindi $k = 1$, e ogni lato dà due tagli stretti.
:::

Un taglio stretto non ha pezzi superflui.

::: proposition prop:gend-connected-sides (Lati connessi)
Sia $A$ un taglio stretto di un grafo $X$. Allora due qualsiasi vertici di $A$ sono uniti da un cammino interno ad $A$, e lo stesso vale per $A^*$.
:::

::: proof
Rimuovi i lati di $\partial A$. Allora $A$ si spezza in componenti $D_1, D_2, \dots$, e $\partial A$ è unione disgiunta degli insiemi $\partial D_i$. Ogni $\partial D_i$ contiene almeno un lato, poiché $X$ è connesso. Quindi ci sono solo un numero finito di componenti, e una di esse, diciamo $D_1$, è infinita. Il complementare di $D_1$ contiene $A^*$, quindi è infinito, e $D_1$ è un taglio. Se ci fosse una seconda componente, allora $|\partial D_1| < |\partial A|$, e $A$ non sarebbe stretto. Anche $A^*$ è stretto, quindi anche $A^*$ è connesso.
:::

Quindi un taglio stretto è determinato dal suo bordo a meno della scelta della sponda: senza i lati di $\partial A$ il grafo ha esattamente le due componenti $A$ e $A^*$. La prossima dimostrazione non usa che i tagli siano stretti, ma richiede che tutte e due le sponde siano connessi.

::: lemma lem:gend-finitely-many (Un numero finito di tagli per un lato)
Sia $X$ un grafo, $e$ un lato di $X$ e $k \geq 1$. Esistono solo un numero finito di insiemi $A \subseteq V$ con $e \in \partial A$ e $|\partial A| = k$ per i quali $A$ e $A^*$ sono connessi. Quindi ogni lato di $X$ appartiene a $\partial A$ solo per un numero finito di tagli stretti $A$.
:::

::: proof
Usiamo l'induzione su $k$, per tutti i grafi insieme. Per $k = 1$ abbiamo $\partial A = \{ e \}$, e questo determina $A$ a meno della scelta della sponda. Sia $k \geq 2$, e sia $A$ un insieme come nel lemma. Oltre ad $e$ c'è un altro lato tra gli insiemi connessi $A$ e $A^*$. Quindi il grafo $X'$ che si ottiene da $X$ rimuovendo il lato $e$ è connesso. Se per $X$ ed $e$ questo non vale, allora un $A$ così non esiste.

Scegli un cammino $\pi$ in $X'$ tra i due estremi di $e$. Uno di essi sta in $A$ e l'altro in $A^*$, quindi $\pi$ contiene un lato $e'$ di $\partial A$, e $e' \neq e$. Nel grafo $X'$ l'insieme $A$ ha bordo $\partial A \setminus \{ e \}$ con $k - 1$ lati, contiene $e'$, e tutte e due le sponde sono ancora connessi, poiché $e$ non è interno a una sponda. Per induzione esistono solo un numero finito di questi insiemi $A$ per ogni lato $e'$ di $X'$. Il cammino $\pi$ è stato scelto prima di $A$, e ha solo un numero finito di lati. Quindi esistono solo un numero finito di insiemi $A$.
:::

La dimostrazione è anche un programma: segui il cammino e prova ognuno dei suoi lati. La usiamo nella Sezione 5.8. Senza la condizione sulla connessione delle sponde il lemma è falso. Nella scala prendi $A_n = \{ (x, i) : x \geq 0 \} \cup \{ (n, 0) \}$ con $n \leq -2$. Tutti questi insiemi hanno $5$ lati di bordo, e due di essi sono i lati tra $x = -1$ e $x = 0$.

::: check chk:gend-cuts
1. $\{ x \geq 0 \} \cup \{ -2 \}$ è un taglio di $\mathbb{Z}$ con generatori $1$ e $2$? Quanti lati di bordo ha?
2. Qual è $k$ per $\mathbb{Z} \times \mathbb{Z}/5$ con generatori $(1, 0)$ e $(0, 1)$?
3. Quali tagli stretti di $F_2$ contengono il lato da $1$ ad $a$ nel bordo?
:::
