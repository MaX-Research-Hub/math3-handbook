---
title: G-insiemi indotti
source: content/F6-category-theory/11-kan-extensions/01-kan-induced.md
source_hash: "cbf737bf"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce l'aggiunto sinistro e l'aggiunto destro della restrizione di $G$-insiemi a un sottogruppo. Sono i primi esempi di estensione di Kan.

## Restrizione a un sottogruppo

Sia $G$ un gruppo. Un $G$-insieme è un insieme con un'azione sinistra di $G$ (@def:act-action). Per la @prop:fnt-actions, un $G$-insieme è un funtore $\mathsf{B}G \to \mathsf{Set}$, e un'applicazione equivariante è una trasformazione naturale, quindi i $G$-insiemi formano la categoria di funtori $[\mathsf{B}G, \mathsf{Set}]$. Scriviamo $\operatorname{Hom}_G(Y, Y')$ per l'insieme delle applicazioni equivarianti.

Sia $H$ un sottogruppo di $G$. L'inclusione di $H$ in $G$ è un funtore $i \colon \mathsf{B}H \to \mathsf{B}G$. La composizione con $i$ è un funtore
$$ i^\ast \colon [\mathsf{B}G, \mathsf{Set}] \to [\mathsf{B}H, \mathsf{Set}] , \qquad i^\ast Y = Y \circ i . $$
Manda un $G$-insieme $Y$ nello stesso insieme, sul quale agiscono solo gli elementi di $H$, e mantiene le applicazioni equivarianti. Chiamiamo $i^\ast Y$ la restrizione di $Y$ a $H$, e cerchiamo i suoi due aggiunti.

## Il G-insieme indotto e coindotto

Un aggiunto sinistro deve costruire un $G$-insieme da un $H$-insieme $X$ nel modo più libero possibile. Prendiamo una copia di $X$ per ogni elemento di $G$, e incolliamo le copie lungo l'azione di $H$.

Sia $X$ un $H$-insieme. Su $G \times X$, sia $\sim$ la relazione di equivalenza generata da
$$ (g h, x) \sim (g, h \cdot x) \qquad \text{per } g \in G, \ h \in H, \ x \in X . $$ {#eq:kan-induced}
Il $G$-insieme indotto $G \times_H X$ è l'insieme delle classi $[g, x]$, con l'azione $g' \cdot [g, x] = [g' g, x]$. L'azione è ben definita, poiché la moltiplicazione a sinistra per $g'$ manda i due membri dell'@eq:kan-induced in $(g' g h, x)$ e $(g' g, h \cdot x)$, che sono di nuovo in relazione.

Il $G$-insieme coindotto è l'insieme di applicazioni
$$ \operatorname{Hom}_H(G, X) = \{ \varphi \colon G \to X : \varphi(h g) = h \cdot \varphi(g) \text{ per ogni } h \in H, \ g \in G \} , $$
con azione $(g' \cdot \varphi)(g) = \varphi(g g')$. L'applicazione $g' \cdot \varphi$ appartiene di nuovo all'insieme, poiché $(g' \cdot \varphi)(h g) = \varphi(h g g') = h \cdot (g' \cdot \varphi)(g)$. La regola è un'azione a sinistra, poiché $(g_1 \cdot (g_2 \cdot \varphi))(g) = \varphi(g g_1 g_2) = ((g_1 g_2) \cdot \varphi)(g)$.

::: theorem thm:kan-induced (G-insiemi indotti e coindotti) {lean="none: Mathlib has induced and coinduced linear representations but not induced and coinduced G-sets, and building the quotient set with its action, the coinduced set and the two natural bijections is long"}
Sia $H$ un sottogruppo di un gruppo $G$. Per ogni $H$-insieme $X$ e ogni $G$-insieme $Y$ esistono biiezioni
$$ \operatorname{Hom}_G(G \times_H X, Y) \cong \operatorname{Hom}_H(X, i^\ast Y) , \qquad \operatorname{Hom}_H(i^\ast Y, X) \cong \operatorname{Hom}_G(Y, \operatorname{Hom}_H(G, X)) , $$ {#eq:kan-frobenius}
naturali in $X$ e $Y$. Quindi $G \times_H -$ è aggiunto sinistro di $i^\ast$, e $\operatorname{Hom}_H(G, -)$ è aggiunto destro di $i^\ast$.
:::

::: proof
La prima biiezione manda un'applicazione equivariante $f \colon G \times_H X \to Y$ in $u(x) = f([e, x])$. L'applicazione $u$ è $H$-equivariante, poiché $f([e, h \cdot x]) = f([h, x]) = h \cdot f([e, x])$. L'inversa manda $u$ nell'applicazione $f([g, x]) = g \cdot u(x)$. Questa applicazione è ben definita, poiché $g h \cdot u(x) = g \cdot u(h \cdot x)$, ed è $G$-equivariante.

La seconda biiezione manda un'applicazione $H$-equivariante $u \colon Y \to X$ nell'applicazione $f$ con $f(y)(g) = u(g \cdot y)$. Qui $f(y)(h g) = h \cdot f(y)(g)$, quindi $f(y)$ appartiene a $\operatorname{Hom}_H(G, X)$. Inoltre $f(g' \cdot y)(g) = u(g g' \cdot y) = (g' \cdot f(y))(g)$, quindi $f$ è equivariante. L'inversa manda $f$ nell'applicazione $y \mapsto f(y)(e)$. Entrambe le biiezioni agiscono sulle applicazioni per composizione, quindi sono naturali in $X$ e in $Y$.
:::

Le aggiunzioni del @thm:kan-induced sono una forma di reciprocità di Frobenius. Per le rappresentazioni lineari, l'induzione da $H$ a $G$ è aggiunto sinistro della restrizione, e ciò dà la legge di reciprocità per i caratteri.

## Conteggio

::: proposition prop:kan-counts (Cardinalità di $G$-insiemi indotti e coindotti) {lean="none: the sets it counts are the induced and coinduced G-sets of the theorem before it, which have no Lean form yet"}
Sia $G$ un gruppo finito, sia $H$ un sottogruppo di indice $[G : H]$ (@def:cos-index), e sia $X$ un $H$-insieme finito. Allora
$$ |G \times_H X| = [G : H] \, |X| , \qquad |\operatorname{Hom}_H(G, X)| = |X|^{[G : H]} . $$ {#eq:kan-counts}
:::

::: proof
Dimostriamo il secondo conteggio, e l'@exr:kan-induced-orbits dà il primo. Sia $n = [G : H]$, e scegliamo un elemento $g_j$ di ogni classe laterale destra $H g_j$. Un'applicazione $\varphi$ in $\operatorname{Hom}_H(G, X)$ è determinata dai suoi $n$ valori $\varphi(g_j)$, poiché $\varphi(h g_j) = h \cdot \varphi(g_j)$. Viceversa, ogni scelta di $n$ valori $x_j$ dà un'applicazione di questo tipo tramite $\varphi(h g_j) = h \cdot x_j$, poiché ogni elemento di $G$ è $h g_j$ per esattamente una coppia $(h, j)$.
:::

La @fig:kan-induced mostra un esempio in $S_3$, dove $X$ è $H$ che agisce su sé stesso tramite $s^k \mapsto s^k \cdot 0$. Quindi $G \times_H X$ è $G$ che agisce su sé stesso, tramite $[g, h] \mapsto g h$.

Altri tre esempi mostrano l'ampiezza della costruzione.

1. *Un punto.* Per l'$H$-insieme $X = \{\ast\}$, la classe $[g, \ast]$ è la classe laterale $g H$, quindi $G \times_H \{\ast\}$ è il $G$-insieme $G / H$ delle classi laterali sinistre.
2. *Il sottogruppo banale.* Per $H = \{e\}$, la relazione dell'@eq:kan-induced è l'uguaglianza, quindi $G \times_{\{e\}} X = G \times X$, con $G$ che agisce sul primo fattore. Questo è il $G$-insieme libero sull'insieme $X$.
3. *Il gruppo intero.* Per $H = G$, l'applicazione $[g, x] \mapsto g \cdot x$ è un isomorfismo $G \times_G X \cong X$, ed entrambi gli aggiunti di $i^\ast = 1$ sono l'identità.

La @sec:kan-definition definisce gli aggiunti di una composizione con un funtore qualsiasi, e la @sec:kan-pointwise ritrova l'@eq:kan-induced come colimite.

::: check chk:kan-induced
1. Sia $G = \mathbb{Z}/4$ e $H = \{0, 2\}$, e sia $2$ che agisce su $X = \{0, 1\}$ come lo scambio. Quanti elementi e quante orbite ha $G \times_H X$?
2. Siano $X$ e $X'$ degli $H$-insiemi. Dimostra che $G \times_H (X \sqcup X')$ è isomorfo a $(G \times_H X) \sqcup (G \times_H X')$ come $G$-insieme.
3. Per $H = \{e\}$, dimostra che $\operatorname{Hom}_H(G, X)$ è l'insieme di tutte le applicazioni $G \to X$, e trova la sua cardinalità per $|G| = 3$ e $|X| = 2$.
:::
