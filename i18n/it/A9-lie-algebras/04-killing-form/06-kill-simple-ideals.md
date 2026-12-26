---
title: Ideali semplici
source: content/A9-lie-algebras/04-killing-form/06-kill-simple-ideals.md
source_hash: "297f05d1"
translator: agent
reviewed_by: ""
---

Un'algebra di Lie è semplice quando non è abeliana e non ha ideali diversi da $0$ e da sé stessa (@def:lalg-simple). Ogni algebra semplice è semisemplice (@ex:nsol-semisimple-examples). Manteniamo $k \subseteq \mathbb{C}$.

## Staccare un ideale

::: lemma lem:kill-split (Un ideale e il suo spazio ortogonale)
Sia $L$ un'algebra di Lie semisemplice e $I$ un ideale di $L$. Rispetto alla forma di Killing, $L = I \oplus I^{\perp}$, e $[I, I^{\perp}] = 0$. Ogni ideale di $I$ è un ideale di $L$, e ciascuno tra $I$ e $I^{\perp}$ è $0$ o semisemplice.
:::

::: proof
Per la @prop:kill-perp-ideal, $I^{\perp}$ è un ideale, e anche $J = I \cap I^{\perp}$ lo è. Per $x, y \in J$ si ha $\kappa(x, y) = 0$, poiché $x \in I^{\perp}$ e $y \in I$. Per la @prop:kill-ideal-restriction, $\kappa_J = 0$, quindi $J$ è risolubile per il @cor:kill-solvable-killing. Poiché $\operatorname{Rad} L = 0$, si ha $J = 0$. La forma $\kappa$ è non degenere per il @thm:kill-cartan-semisimple, quindi $\dim I + \dim I^{\perp} = \dim L$ (@exr:form-perp-dim). Dunque $L = I \oplus I^{\perp}$. Inoltre $[I, I^{\perp}] \subseteq I \cap I^{\perp} = 0$.

Sia $U$ un ideale di $I$. Allora $[L, U] \subseteq [I, U] + [I^{\perp}, U] \subseteq U$, poiché $[I^{\perp}, U] \subseteq [I^{\perp}, I] = 0$. Quindi $U$ è un ideale di $L$. In particolare un ideale abeliano di $I$ è un ideale abeliano di $L$, e allora è $0$. Per la @prop:nsol-no-abelian, $I$ è $0$ o semisemplice. Lo stesso vale per $I^{\perp}$, poiché $(I^{\perp})^{\perp} = I$ (@exr:form-perp-dim).
:::

::: lean lem:kill-split
:::

::: theorem thm:kill-simple-ideals (Gli ideali semplici di un'algebra semisemplice)
Sia $L$ un'algebra di Lie semisemplice su $k \subseteq \mathbb{C}$. Esistono ideali $L_1, \dots, L_m$ di $L$, ciascuno dei quali un'algebra di Lie semplice, tali che
$$ L = L_1 \oplus \dots \oplus L_m . $$
Ogni ideale semplice di $L$ è uno degli $L_i$. Per $i \neq j$ si ha $[L_i, L_j] = 0$ e $\kappa(L_i, L_j) = 0$.
:::

::: proof
*Esistenza.* Procediamo per induzione su $\dim L$. Sia $L_1$ un ideale non nullo di $L$ di dimensione minima. Per il @lem:kill-split ogni ideale di $L_1$ è un ideale di $L$, quindi $L_1$ non ha ideali diversi da $0$ e $L_1$. Non è abeliano, poiché $L$ non ha ideali abeliani non nulli. Dunque $L_1$ è semplice. Se $L_1 = L$, abbiamo finito. Altrimenti $L = L_1 \oplus L_1^{\perp}$ con $L_1^{\perp}$ semisemplice e di dimensione minore. Per induzione $L_1^{\perp} = L_2 \oplus \dots \oplus L_m$ con ideali semplici $L_i$ di $L_1^{\perp}$. Sono ideali di $L$, per il @lem:kill-split applicato all'ideale $L_1^{\perp}$.

*Unicità.* Sia $S$ un ideale semplice di $L$. Allora $[S, L]$ è un ideale di $L$ contenuto in $S$, e contiene $[S, S] \neq 0$. Quindi $[S, L] = S$. Ora $[S, L] = [S, L_1] + \dots + [S, L_m]$, dunque $[S, L_i] \neq 0$ per un certo $i$. L'ideale $S \cap L_i$ contiene $[S, L_i]$, quindi non è $0$. È un ideale in $S$ e in $L_i$, ed entrambi sono semplici. Dunque $S = S \cap L_i = L_i$.

*L'ultima affermazione.* Per $i \neq j$ si ha $[L_i, L_j] \subseteq L_i \cap L_j = 0$. Quindi per $x \in L_i$ e $y \in L_j$ l'applicazione $\operatorname{ad} y$ manda $L$ in $L_j$, e $\operatorname{ad} x$ manda $L_j$ in $0$. Così $\operatorname{ad} x \operatorname{ad} y = 0$, e $\kappa(x, y) = 0$.
:::

::: lean thm:kill-simple-ideals
:::

Viceversa, sia $L = L_1 \oplus \dots \oplus L_m$ con $m \ge 1$ e ideali semplici $L_i$. Come nell'ultima parte della dimostrazione, $\kappa(L_i, L_j) = 0$ per $i \neq j$. Su $L_i$, $\kappa$ è la forma di Killing di $L_i$, che è non degenere. Quindi $\kappa$ è non degenere, e $L$ è semisemplice.

## Tutti gli ideali e tutti i quozienti

::: corollary cor:kill-ideals (Ideali, algebra derivata e quozienti) {lean="none: needs Cartan's criterion for ideals and quotients, which Mathlib does not have"}
Sia $L = L_1 \oplus \dots \oplus L_m$ semisemplice, con ideali semplici $L_i$.

1. Ogni ideale di $L$ è la somma degli $L_i$ che contiene. Quindi $L$ ha esattamente $2^m$ ideali.
2. $L = [L, L]$.
3. Per ogni ideale $I \neq L$, il quoziente $L/I$ è semisemplice, ed è isomorfo a $I^{\perp}$.
:::

::: proof
Per il punto 1, un ideale $I$ è $0$ o semisemplice per il @lem:kill-split. Se è semisemplice, è la somma diretta dei suoi ideali semplici per il @thm:kill-simple-ideals. Questi sono ideali di $L$ per il @lem:kill-split, quindi ciascuno è uno degli $L_i$. Dunque $I$ è la somma degli $L_i$ che contiene. Ogni tale somma è un ideale. Sottoinsiemi diversi di $\{1, \dots, m\}$ danno somme diverse, poiché la somma degli $L_i$ è diretta.

Per il punto 2, $[L_i, L_i]$ è un ideale non nullo dell'algebra semplice $L_i$, quindi $[L_i, L_i] = L_i$. Così $[L, L]$ contiene ogni $L_i$.

Per il punto 3, $L = I \oplus I^{\perp}$ per il @lem:kill-split, quindi l'applicazione quoziente $L \to L/I$ si restringe a un omomorfismo biettivo $I^{\perp} \to L/I$. Poiché $I \neq L$, si ha $I^{\perp} \neq 0$ ed è semisemplice.
:::

Il viceversa del punto 2 non vale: l'algebra $L$ dell'@exr:kill-affine ha $[L, L] = L$ e non è semisemplice.

::: example ex:kill-so4 (I due ideali di $\mathfrak{so}_4$)
Sia $k = \mathbb{C}$. Per $a \neq b$ poniamo $M_{ab} = E_{ba} - E_{ab}$ in $\mathfrak{so}_4$, e
$$ P_1 = M_{23}, \quad P_2 = M_{31}, \quad P_3 = M_{12}, \qquad Q_1 = M_{14}, \quad Q_2 = M_{24}, \quad Q_3 = M_{34} . $$
Per $(i, j, l)$ uguale a $(1, 2, 3)$, $(2, 3, 1)$ oppure $(3, 1, 2)$, il prodotto delle matrici dà
$$ [P_i, P_j] = P_l, \qquad [P_i, Q_j] = [Q_i, P_j] = Q_l, \qquad [Q_i, Q_j] = P_l, \qquad [P_i, Q_i] = 0 . $$
Poniamo $X_i = \tfrac12(P_i + Q_i)$. Allora $[P_i, X_j] = \tfrac12(P_l + Q_l) = X_l$ e $[Q_i, X_j] = \tfrac12(Q_l + P_l) = X_l$. Allo stesso modo $[P_j, X_i] = [Q_j, X_i] = -X_l$. Inoltre $[P_i, X_i] = [Q_i, X_i] = 0$. Quindi il sottospazio generato $I$ da $X_1, X_2, X_3$ è un ideale, con $[X_1, X_2] = X_3$, $[X_2, X_3] = X_1$ e $[X_3, X_1] = X_2$. Questa è la tabella di $\mathfrak{so}_3$, e su $\mathbb{C}$ è $\mathfrak{sl}_2$ (@prop:lalg-so4, e di nuovo nell'@ex:kill-same-complexification).

Lo spazio ortogonale fornisce l'altro ideale senza indovinare. Per la @prop:kill-classical, $\kappa = 2\operatorname{tr}(xy)$, e le sei matrici $P_i$, $Q_i$ sono ortogonali tra loro con $\kappa = -4$ su ciascuna. Per $x = \sum_i (p_iP_i + q_iQ_i)$ si ottiene $\kappa(x, X_i) = -2(p_i + q_i)$. Quindi $x \in I^{\perp}$ esattamente quando $q_i = -p_i$ per ogni $i$, e $I^{\perp}$ è il sottospazio generato dalle $Y_i = \tfrac12(P_i - Q_i)$ (@fig:kill-simple-ideals). Le parentesi sopra danno $[Y_1, Y_2] = \tfrac14(P_3 - Q_3 - Q_3 + P_3) = Y_3$, e le relazioni cicliche si ottengono nello stesso modo. Quindi $I^{\perp}$ è una seconda copia di $\mathfrak{sl}_2$, e
$$ \mathfrak{so}_4 = I \oplus I^{\perp} \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2 . $$
Per il @cor:kill-ideals gli ideali di $\mathfrak{so}_4$ sono $0$, $I$, $I^{\perp}$ e $\mathfrak{so}_4$.
:::

::: figure fig:kill-simple-ideals {fig=a9-kill-simple-ideals width=0.9}
La matrice di $\kappa$ su $\mathfrak{so}_4$ nella base $X_1, X_2, X_3, Y_1, Y_2, Y_3$. È diagonale con i sei elementi $-2$. I due blocchi $3 \times 3$ ombreggiati sono gli ideali $I$ e $I^{\perp}$, due copie di $\mathfrak{sl}_2$. A destra sono le matrici di $2X_1$ e $2Y_1$.
:::

L'algebra $\mathfrak{gl}_n$ non è semisemplice, ma anch'essa si spezza. In caratteristica $0$, $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$, una somma di due ideali. Il secondo è il centro e il radicale di $\kappa$.

::: check chk:kill-simple-ideals
1. Un'algebra semisemplice $L$ ha dimensione $6$ e un ideale di dimensione $3$. Quanti ideali semplici ha, e quanti ideali? Usa il fatto che nessun'algebra semisemplice ha dimensione $1$ o $2$.
2. Dimostra che un'algebra semisemplice $L$ è semplice quando ogni suo ideale non nullo è $L$.
3. Sia $\varphi \colon L \to K$ un omomorfismo da un'algebra di Lie semplice $L$ a un'algebra di Lie risolubile $K$. Dimostra che $\varphi = 0$.
:::
