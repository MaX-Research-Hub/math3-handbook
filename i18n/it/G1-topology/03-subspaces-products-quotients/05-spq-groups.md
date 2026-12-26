---
title: Gruppi topologici e spazi delle orbite
source: content/G1-topology/03-subspaces-products-quotients/05-spq-groups.md
source_hash: "761708cd"
translator: agent
reviewed_by: ""
---

Molti spazi hanno un'operazione di gruppo, e l'operazione è continua. La retta somma numeri, la circonferenza dei numeri complessi di modulo unitario li moltiplica, e le matrici invertibili $n \times n$ si moltiplicano. Con i prodotti possiamo dire che cosa significa continuità dell'operazione.

::: definition def:spq-topological-group (Gruppo topologico)
Un **gruppo topologico** è un gruppo $G$ con una topologia tale che la moltiplicazione $G \times G \to G$, $(g, h) \mapsto g h$, sia continua rispetto alla topologia prodotto, e l'inversione $G \to G$, $g \mapsto g^{-1}$, sia continua.
:::

::: lean def:spq-topological-group
:::

Esempi sono $(\mathbb{R}^n, +)$, i reali non nulli con la moltiplicazione, la circonferenza $S^1 = \{ z \in \mathbb{C} : |z| = 1 \}$ con la moltiplicazione e il gruppo $GL_n(\mathbb{R})$ delle matrici invertibili come sottospazio di $\mathbb{R}^{n^2}$. In $GL_n(\mathbb{R})$ gli elementi di un prodotto sono polinomi negli elementi dei fattori, e gli elementi dell'inversa sono polinomi divisi per il determinante, che non è nullo. Ogni gruppo è un gruppo topologico con la topologia discreta. Un sottogruppo di un gruppo topologico, con la topologia di sottospazio, è a sua volta un gruppo topologico, per il @thm:spq-subspace-universal.

Per $g \in G$ la traslazione a sinistra $x \mapsto g x$ è continua, come composta di $x \mapsto (g, x)$ con la moltiplicazione. La sua inversa è la traslazione per $g^{-1}$, quindi è un omeomorfismo di $G$. Manda l'elemento neutro $e$ in $g$. Quindi un gruppo topologico ha lo stesso aspetto intorno a ogni punto: gli intorni di $g$ sono gli insiemi $g N$ con $N$ intorno di $e$.

Un gruppo $G$ agisce su uno spazio $X$ per omeomorfismi quando ogni $g \in G$ dà un omeomorfismo $x \mapsto g \cdot x$ di $X$, con $e \cdot x = x$ e $(g h) \cdot x = g \cdot (h \cdot x)$. Le orbite $G \cdot x = \{ g \cdot x : g \in G \}$ sono le classi della relazione $x \sim g \cdot x$.

::: definition def:spq-orbit-space (Spazio delle orbite)
Sia $G$ un gruppo che agisce su uno spazio $X$ per omeomorfismi. Lo **spazio delle orbite** $X/G$ è l'insieme delle orbite con la topologia quoziente.
:::

::: lean def:spq-orbit-space
:::

L'applicazione quoziente di uno spazio delle orbite ha una proprietà che un'applicazione quoziente qualsiasi non ha.

::: proposition prop:spq-orbit-open (Il quoziente per un'azione è un'applicazione aperta)
Sia $G$ un gruppo che agisce su $X$ per omeomorfismi. L'applicazione quoziente $q \colon X \to X/G$ è aperta.
:::

::: proof
Sia $U$ aperto in $X$. L'unione delle orbite che incontrano $U$ è $q^{-1}(q(U)) = \bigcup_{g \in G} g \cdot U$, unione di insiemi aperti, poiché ogni $x \mapsto g \cdot x$ è un omeomorfismo. Quindi $q(U)$ è aperto in $X/G$.
:::

::: lean prop:spq-orbit-open
:::

Il primo esempio è di nuovo la circonferenza. Il gruppo $\mathbb{Z}$ agisce su $\mathbb{R}$ con le traslazioni $x \mapsto x + n$, e lo spazio delle orbite è $\mathbb{R}/\mathbb{Z}$.

::: example ex:spq-r-mod-z (La circonferenza come R/Z)
L'applicazione $e(t) = (\cos 2\pi t, \sin 2\pi t)$ da $\mathbb{R}$ su $S^1$ è continua, e $e(t) = e(t')$ esattamente quando $t - t' \in \mathbb{Z}$. È aperta: manda ogni intervallo aperto di lunghezza minore di $1$ su un arco aperto, e ogni insieme aperto di $\mathbb{R}$ è unione di intervalli di questo tipo. Quindi $e$ è un'applicazione quoziente per la @prop:spq-closed-surjection, e $\mathbb{R}/\mathbb{Z} \cong S^1$ per il @thm:spq-quotient-universal. Il gruppo $\mathbb{Z}^2$ agisce su $\mathbb{R}^2$ per traslazioni e nello stesso modo $\mathbb{R}^2/\mathbb{Z}^2 \cong S^1 \times S^1$, il toro.
:::

Gli spazi proiettivi vengono dal gruppo $\{ 1, -1 \}$, che agisce sulla sfera $S^n \subseteq \mathbb{R}^{n+1}$ con $x \mapsto -x$. Lo spazio delle orbite $\mathbb{R}P^n = S^n/\{ \pm 1 \}$ è lo spazio proiettivo reale di dimensione $n$. Ogni orbita $\{ x, -x \}$ è la coppia di punti in cui una retta per l'origine incontra la sfera, quindi $\mathbb{R}P^n$ è lo spazio delle rette per l'origine di $\mathbb{R}^{n+1}$. Per $n = 1$, l'applicazione $z \mapsto z^2$ dei numeri complessi di modulo unitario incolla esattamente $z$ e $-z$, e dà $\mathbb{R}P^1 \cong S^1$. Per $n = 2$ otteniamo il piano proiettivo della @fig:spq-gluing-words, per l'@exr:spq-projective-plane.

Un sottogruppo $H$ di un gruppo topologico $G$ agisce su $G$ con $h \cdot x = x h^{-1}$, una traslazione a destra. Le orbite sono le classi laterali sinistre $x H$, e lo spazio delle orbite è lo spazio quoziente $G/H$. La sua applicazione quoziente è aperta per la @prop:spq-orbit-open. Lo spazio $G/H$ può essere poco gradevole: $\mathbb{R}/\mathbb{Q}$ ha la topologia indiscreta (@exr:spq-r-mod-q). Quando $H$ è chiuso, due punti di $G/H$ hanno intorni disgiunti (@exr:spq-closed-subgroup).

::: check chk:spq-groups
1. Dimostra che $(\mathbb{Z}, +)$ con la topologia cofinita non è un gruppo topologico. Usa l'applicazione $(m, n) \mapsto m + n$ e l'insieme aperto $\mathbb{Z} \setminus \{ 0 \}$.
2. Il gruppo $\{ 1, -1 \}$ agisce su $\mathbb{R}$ con $x \mapsto -x$. Dimostra che $\mathbb{R}/\{ \pm 1 \}$ è omeomorfo a $[0, \infty)$.
3. Sia $G$ un gruppo topologico e $U$ un insieme aperto in $G$. Dimostra che $U A = \{ u a : u \in U, a \in A \}$ è aperto per ogni $A \subseteq G$.
:::
