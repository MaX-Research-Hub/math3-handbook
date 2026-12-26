---
title: L'algebra delle classi
source: content/A8-representations-of-finite-groups/04-character-tables/06-ctab-class-algebra.md
source_hash: "9e5a87ef"
translator: agent
reviewed_by: ""
---

## Costanti di classe

Per una classe $C$ sia $z_C = \sum_{x \in C} x$ la sua somma di classe in $\mathbb{C}[G]$. Per la @prop:chor-class-sums le somme di classe costituiscono una base del centro di $\mathbb{C}[G]$, e i loro prodotti sono combinazioni a coefficienti interi di somme di classe. Numeriamo le classi $C_1, \dots, C_r$, con $g_k \in C_k$, e scriviamo $z_i$ per $z_{C_i}$.

::: definition def:ctab-class-constants (Costanti dell'algebra delle classi)
La **costante dell'algebra delle classi** $a_{ijk}$ è il numero di coppie $(x, y) \in C_i \times C_j$ tali che $xy = g_k$.
:::

::: lean def:ctab-class-constants
:::

Il numero non dipende dalla scelta di $g_k$ in $C_k$. Se $g_k' = hg_kh^{-1}$, allora $(x, y) \mapsto (hxh^{-1}, hyh^{-1})$ è una biiezione tra i due insiemi di coppie. Il coefficiente di $g_k$ in $z_iz_j$ è $a_{ijk}$, e quindi
$$ z_iz_j = \sum_{k=1}^{r} a_{ijk}z_k . $$
Queste sono le costanti $a_{CDE}$ della @prop:chor-class-sums. Frobenius iniziò la sua teoria da esse nel 1896. La tabella le fornisce.

::: theorem thm:ctab-class-constants (Costanti di classe dalla tabella) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
Per tutte le classi $C_i, C_j, C_k$,
$$ a_{ijk} = \frac{|C_i|\,|C_j|}{|G|}\sum_{\chi \in \operatorname{Irr}(G)}\frac{\chi(g_i)\chi(g_j)\overline{\chi(g_k)}}{\chi(1)} . $$
:::

::: proof
Sia $\omega_\chi$ il carattere centrale di $\chi$ (@def:chor-central-character). È un omomorfismo di algebre con $\omega_\chi(z_i) = |C_i|\chi(g_i)/\chi(1)$. Applichiamolo a $z_iz_j = \sum_l a_{ijl}z_l$:
$$ \frac{|C_i||C_j|\chi(g_i)\chi(g_j)}{\chi(1)^2} = \sum_{l} a_{ijl}\frac{|C_l|\chi(g_l)}{\chi(1)} . $$
Moltiplichiamo per $\chi(1)\overline{\chi(g_k)}$ e sommiamo su $\chi \in \operatorname{Irr}(G)$. A destra, il @thm:ctab-column-orthogonality dà $\sum_\chi \chi(g_l)\overline{\chi(g_k)} = \delta_{lk}|G|/|C_k|$. Quindi il secondo membro diventa $a_{ijk}|G|$, e dividendo per $|G|$ si ottiene la formula.
:::

La @fig:ctab-class-algebra mostra i prodotti delle somme di classe per $S_3$, con le classi $1$, $t$ delle tre trasposizioni e $c$ dei due $3$-cicli.

::: figure fig:ctab-class-algebra {fig=a8-ctab-class-algebra width=0.95}
A sinistra: i prodotti delle somme di classe di $S_3$. È indicato il prodotto $z_tz_t = 3z_1 + 3z_c$. A destra: i nove prodotti $xy$ di due trasposizioni. I tre sulla diagonale sono $1$, e ogni $3$-ciclo compare tre volte.
:::

La formula conferma questi prodotti. La tabella di $S_3$ ha le righe $1, 1, 1$, poi $1, -1, 1$, poi $2, 0, -1$. Per $a_{ttc}$ la somma è $1 + 1 + 0 = 2$, e $\frac{3 \cdot 3}{6} \cdot 2 = 3$. Per $a_{ccc}$ la somma è $1 + 1 + \frac{(-1)^3}{2} = \frac{3}{2}$, e $\frac{2 \cdot 2}{6} \cdot \frac{3}{2} = 1$. Quindi $z_cz_c = 2z_1 + z_c$, poiché $(1\ 2\ 3)^2 = (1\ 3\ 2)$ e $(1\ 2\ 3)(1\ 3\ 2) = 1$.

In $A_5$, sia $C_i = C_j$ la classe delle $15$ involuzioni e $C_k$ la classe $K$ di $(1\ 2\ 3\ 4\ 5)$. La somma sulle cinque righe è $1 + \frac{\varphi}{3} + \frac{1 - \varphi}{3} + 0 + 0 = \frac{4}{3}$, quindi
$$ a_{ijk} = \frac{15 \cdot 15}{60} \cdot \frac{4}{3} = 5 . $$
Quindi un $5$-ciclo è prodotto di due involuzioni di $A_5$ in esattamente cinque modi. Possiamo vedere le cinque coppie. Se $s$ è un'involuzione con $sgs^{-1} = g^{-1}$, allora $(sg)^2 = 1$ e $g = s \cdot (sg)$. Per $g = (1\ 2\ 3\ 4\ 5)$, le cinque riflessioni di un pentagono con vertici $1, \dots, 5$ in ordine sono involuzioni $s$ di questo tipo, e sono pari.

## Coppie che commutano

Le costanti contano soluzioni di equazioni in $G$. Il conteggio più semplice è quello delle coppie che commutano.

::: proposition prop:ctab-commuting-pairs (Coppie che commutano)
Sia $G$ un gruppo con $k$ classi. Il numero di coppie $(x, y) \in G \times G$ tali che $xy = yx$ è $k|G|$.
:::

::: proof
Per un $x$ fissato, il numero di $y$ è $|C_G(x)|$. La classe $C$ di $x$ ha $|G|/|C_G(x)|$ elementi per la @prop:act-class-size, quindi ogni classe contribuisce con $|C| \cdot |G|/|C| = |G|$. Le classi sono $k$.
:::

::: lean prop:ctab-commuting-pairs
:::

La tabella fornisce una seconda dimostrazione. Per il @thm:ctab-column-orthogonality, $|C_G(x)| = \sum_\chi |\chi(x)|^2$. Sommando su $x$ si ottiene $\sum_\chi |G|\langle \chi, \chi \rangle = k|G|$. L'@exr:ctab-commuting-proof fornisce una terza dimostrazione tramite il lemma di Burnside. Quindi $S_3$ ha $18$ coppie che commutano, $D_4$ e $Q_8$ ne hanno $40$ ciascuna, $S_4$ ne ha $120$ e $A_5$ ne ha $300$.

Il quoziente $k/|G|$ è la probabilità che due elementi scelti a caso commutino. Per $A_5$ è $5/60 = 1/12$. Per un gruppo non abeliano è al più $5/8$, e $D_4$ raggiunge questo limite.

::: check chk:ctab-class-algebra
1. Usa la formula per calcolare $a_{tt1}$ in $S_3$, e verifica il risultato contando.
2. In $S_4$, perché $(1\ 2\ 3\ 4)$ non è prodotto di due trasposizioni?
3. Quante coppie che commutano ha $A_4$?
:::
