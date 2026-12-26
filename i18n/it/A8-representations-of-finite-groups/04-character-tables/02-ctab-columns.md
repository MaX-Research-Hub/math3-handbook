---
title: Ortogonalità delle colonne
source: content/A8-representations-of-finite-groups/04-character-tables/02-ctab-columns.md
source_hash: "54992695"
translator: agent
reviewed_by: ""
---

## La seconda relazione di ortogonalità

Le righe della tabella sono ortonormali rispetto al prodotto scalare del Capitolo 3, che pesa ogni classe con la sua dimensione. Scritto esplicitamente con le classi $C_1, \dots, C_r$ e $g_k \in C_k$, il @thm:chor-orthogonality dice
$$ \sum_{k=1}^{r} |C_k|\,\chi_i(g_k)\overline{\chi_j(g_k)} = |G|\,\delta_{ij} . $$
Le colonne soddisfano una relazione dello stesso tipo senza alcun peso, la **relazione di ortogonalità delle colonne**.

::: theorem thm:ctab-column-orthogonality (Ortogonalità delle colonne) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
Siano $g, h \in G$. Allora
$$ \sum_{\chi \in \operatorname{Irr}(G)} \chi(g)\overline{\chi(h)} = \begin{cases} |C_G(g)| & \text{se } h \text{ è coniugato a } g, \\ 0 & \text{altrimenti.} \end{cases} $$
:::

::: proof
Sia $X$ la tabella, sia $D$ la matrice diagonale con gli elementi $|C_1|, \dots, |C_r|$, e sia $X^*$ la trasposta coniugata di $X$. La relazione tra le righe qui sopra dice $XDX^* = |G|I$. Quindi $X$ è invertibile e $|G|^{-1}DX^*$ è un'inversa destra di $X$. Un'inversa destra di una matrice quadrata è anche un'inversa sinistra, quindi $DX^*X = |G|I$. L'elemento $(k, l)$ di questa equazione dà
$$ |C_k|\sum_{i=1}^{r}\overline{\chi_i(g_k)}\chi_i(g_l) = |G|\,\delta_{kl} . $$
Per la @prop:act-class-size, $|G|/|C_k| = |C_G(g_k)|$. Poniamo $g = g_l$ e $h = g_k$. Poiché entrambi i membri dipendono solo dalle classi di $g$ e $h$, questo dimostra il teorema.
:::

La dimostrazione può essere più breve. Sia $U$ la matrice $r \times r$ con gli elementi
$$ U_{\chi C} = \chi(g_C)\sqrt{|C|/|G|} , $$
con una riga per ogni $\chi \in \operatorname{Irr}(G)$ e una colonna per ogni classe $C$. La relazione tra le righe dice $UU^* = I$, e la relazione tra le colonne dice $U^*U = I$. Per una matrice quadrata, ciascuna di queste implica l'altra. Quindi la tabella pesata $U$ è una matrice unitaria. L'@exr:ctab-column-proof fornisce una seconda dimostrazione, tramite la base delle funzioni di classe.

## Centralizzatori dalle colonne

Poniamo $h = g$. Allora il teorema dice che i quadrati $|\chi(g)|^2$ lungo la colonna di $g$ sommano a $|C_G(g)|$. Quindi la tabella dà l'ordine di ogni centralizzatore e con esso la dimensione $|G|/|C_G(g)|$ di ogni classe. La prima colonna dà $|C_G(1)| = |G| = \sum_\chi \chi(1)^2$, la formula del @cor:chor-sum-squares. La @fig:ctab-columns fa questo per $S_4$.

::: figure fig:ctab-columns {fig=a8-ctab-columns width=0.95}
Ortogonalità delle colonne per $S_4$. Le somme dei quadrati lungo le cinque colonne sono $24, 4, 8, 3, 4$, e sono uguali a $24/|C|$, gli ordini dei centralizzatori. Le due colonne unite dalla parentesi graffa hanno somma dei prodotti $0$. A destra, la tabella pesata $U$ è unitaria.
:::

La colonna di $(1\ 2)$ dà $1 + 1 + 0 + 1 + 1 = 4$. Il centralizzatore di $(1\ 2)$ è $\{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$, e la sua classe ha $24/4 = 6$ elementi. La colonna di $(1\ 2)(3\ 4)$ dà $1 + 1 + 4 + 1 + 1 = 8$, e il suo centralizzatore è un gruppo diedrale di ordine $8$. La colonna di $(1\ 2\ 3)$ dà $3$, e il centralizzatore è $\langle (1\ 2\ 3) \rangle$.

Colonne diverse sono ortogonali. Per $(1\ 2)$ e $(1\ 2\ 3\ 4)$ la somma è $1 \cdot 1 + (-1)(-1) + 0 \cdot 0 + 1 \cdot (-1) + (-1) \cdot 1 = 0$. Vale la pena di enunciare due conseguenze.

- Classi diverse hanno colonne diverse, poiché le colonne sono ortogonali e diverse da $0$. Quindi la tabella distingue le classi tra loro.
- La colonna di $g^{-1}$ è il complesso coniugato della colonna di $g$, per la @prop:chor-basic. Dunque $g$ è coniugato a $g^{-1}$ esattamente quando la sua colonna è reale.

Il secondo punto mostra che ogni elemento di $S_4$ è coniugato al suo inverso, come avevamo visto direttamente nella Sezione 4.1. In $A_4$ la colonna di $(1\ 2\ 3)$ non è reale, quindi $(1\ 2\ 3)$ non è coniugato a $(1\ 3\ 2)$ in $A_4$.

## Completare una tabella

Supponiamo che tutte le righe siano note tranne una. Chiamiamo $\psi$ il carattere mancante. Il suo grado si ricava dalla prima colonna, poiché $\psi(1)^2 = |G| - \sum_{\chi \ne \psi}\chi(1)^2$. Per $g \ne 1$, le colonne di $1$ e $g$ sono ortogonali, il che dà
$$ \psi(g) = -\frac{1}{\psi(1)}\sum_{\chi \ne \psi}\chi(1)\chi(g) . $$
Questo è il passaggio che ha dato $\chi_2$ nella Sezione 4.1. Quando mancano due o più righe, le colonne danno comunque i valori $\sum \chi(g)\overline{\chi(h)}$ sulle righe mancanti, e spesso questi lasciano solo poche possibilità. L'@exr:ctab-s3-last-row chiede l'ultima riga di $S_3$ in questo modo.

La formula non dimostra che la riga mancante sia un carattere. Dice solo che se le altre righe sono caratteri irriducibili e la tabella ha un'altra riga, allora quella riga è $\psi$. Il numero di righe è il numero di classi, quindi sappiamo sempre quante righe mancano.

::: check chk:ctab-columns
1. Usa la colonna di $(1\ 2\ 3\ 4)$ per trovare l'ordine del suo centralizzatore in $S_4$ e identifica il centralizzatore.
2. Dimostra che un gruppo finito è abeliano esattamente quando ogni carattere irriducibile ha grado $1$, usando la prima colonna.
3. Un gruppo di ordine $8$ ha cinque classi. Quali sono i gradi dei suoi caratteri irriducibili?
:::
