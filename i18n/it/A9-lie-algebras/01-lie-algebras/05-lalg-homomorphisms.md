---
title: Omomorfismi
source: content/A9-lie-algebras/01-lie-algebras/05-lalg-homomorphisms.md
source_hash: "d814ad98"
translator: agent
reviewed_by: ""
---

## Omomorfismi e nuclei

::: definition def:lalg-homomorphism (Omomorfismo di algebre di Lie)
Siano $L$ e $L'$ algebre di Lie su $k$. Un **omomorfismo di algebre di Lie** è un'applicazione lineare $\varphi : L \to L'$ tale che $\varphi([x, y]) = [\varphi(x), \varphi(y)]$ per ogni $x, y \in L$. Un isomorfismo di algebre di Lie è un omomorfismo biettivo.
:::

::: lean def:lalg-homomorphism
:::

Scriviamo $L \cong L'$ quando esiste un isomorfismo. Le inclusioni di sottoalgebra e le applicazioni quoziente sono omomorfismi. Lo è anche la traccia $\mathfrak{gl}_n \to k$, con $k$ abeliana, poiché $\operatorname{tr}[x, y] = 0$. Per la @prop:lalg-so3-cross, l'applicazione $\mathbf{v} \mapsto \hat{\mathbf{v}}$ è un isomorfismo da $\mathbb{R}^3$ con il prodotto vettoriale su $\mathfrak{so}_3$.

Il nucleo di un omomorfismo è un ideale, poiché $\varphi(y) = 0$ implica $\varphi([x, y]) = [\varphi(x), 0] = 0$. L'immagine è una sottoalgebra di Lie.

Per due algebre di Lie $L$ e $M$, il prodotto $L \times M$ è lo spazio delle coppie con il prodotto di Lie $[(x, y), (x', y')] = ([x, x'], [y, y'])$. Le copie $L \times 0$ e $0 \times M$ sono ideali e commutano tra loro. Viceversa, se $L = I \oplus J$ con $I$ e $J$ ideali, allora $[I, J] \subseteq I \cap J = 0$, quindi $L \cong I \times J$.

## I teoremi di isomorfismo

::: theorem thm:lalg-isomorphism (Teoremi di isomorfismo)
Sia $L$ un'algebra di Lie.

1. Se $\varphi : L \to L'$ è un omomorfismo, allora $x + \ker \varphi \mapsto \varphi(x)$ è un isomorfismo $L / \ker \varphi \cong \operatorname{im} \varphi$.
2. Se $I \subseteq J$ sono ideali di $L$, allora $J/I$ è un ideale di $L/I$ e $(L/I)/(J/I) \cong L/J$.
3. Se $I$ è un ideale e $K$ una sottoalgebra di Lie di $L$, allora $I + K$ è una sottoalgebra di Lie, $I \cap K$ è un ideale di $K$ e $(I + K)/I \cong K/(I \cap K)$.
4. Se $I$ è un ideale di $L$, allora $J \mapsto J/I$ è una biiezione dagli ideali di $L$ che contengono $I$ agli ideali di $L/I$, e conserva l'inclusione.
:::

::: proof
Per il punto 1, il @thm:quo-first-isomorphism afferma che $\bar{\varphi}(x + \ker \varphi) = \varphi(x)$ è una biiezione lineare su $\operatorname{im} \varphi$. Conserva il prodotto di Lie, poiché $\bar{\varphi}([x, y] + \ker \varphi) = \varphi([x, y]) = [\varphi(x), \varphi(y)]$.

Per il punto 2, $x + I \mapsto x + J$ è un omomorfismo ben definito $L/I \to L/J$ suriettivo, con nucleo $J/I$. Il punto 1 fornisce l'isomorfismo.

Per il punto 3, prendiamo $a, b \in I$ e $x, y \in K$. Allora $[a + x, b + y] = ([a, b] + [a, y] + [x, b]) + [x, y]$, dove i primi tre termini appartengono a $I$ e l'ultimo a $K$. Quindi $I + K$ è una sottoalgebra di Lie. L'omomorfismo $K \to (I + K)/I$, $x \mapsto x + I$, è suriettivo con nucleo $I \cap K$, e il punto 1 completa la dimostrazione.

Per il punto 4, sia $q : L \to L/I$ l'applicazione quoziente. Per il @thm:quo-correspondence, le applicazioni $J \mapsto q(J) = J/I$ e $S \mapsto q^{-1}(S)$ sono biiezioni inverse tra i sottospazi di $L$ che contengono $I$ e i sottospazi di $L/I$, e conservano l'inclusione. Poiché $q([x, y]) = [q(x), q(y)]$ e $q$ è suriettiva, esse mandano ideali in ideali.
:::

::: lean thm:lalg-isomorphism
:::

::: example ex:lalg-gl-mod-sl
La traccia è suriettiva su $k$ con nucleo $\mathfrak{sl}_n$, quindi il punto 1 dà $\mathfrak{gl}_n / \mathfrak{sl}_n \cong k$. Per il punto 4, i soli ideali di $\mathfrak{gl}_n$ che contengono $\mathfrak{sl}_n$ sono $\mathfrak{sl}_n$ e $\mathfrak{gl}_n$, poiché $k$ ha come unici ideali $0$ e $k$.
:::

## Piccole algebre ortogonali sui numeri complessi

Su $\mathbb{C}$, $\mathfrak{so}_3$ ha ancora la base $L_1$, $L_2$, $L_3$ con $[L_1, L_2] = L_3$, $[L_2, L_3] = L_1$ e $[L_3, L_1] = L_2$.

Per $a \ne b$ poni $M_{ab} = E_{ba} - E_{ab} = -M_{ba}$. Per $a$, $b$, $c$ distinti, l'@eq:lalg-matrix-units lascia solo i termini $[E_{ba}, E_{cb}] = -E_{ca}$ e $[E_{ab}, E_{bc}] = E_{ac}$ di $[M_{ab}, M_{bc}]$. Quindi
$$ [M_{ab}, M_{bc}] = M_{ca} \quad (a, b, c \text{ distinti}), \qquad [M_{ab}, M_{cd}] = 0 \quad (\{a, b\} \cap \{c, d\} = \emptyset) . $$ {#eq:lalg-so-rule}
Le $M_{ab}$ con $a < b$ formano una base di $\mathfrak{so}_n$ in caratteristica diversa da $2$.

::: proposition prop:lalg-so4 ($\mathfrak{so}_3$ e $\mathfrak{so}_4$ sui numeri complessi) {lean="none: isomorphisms of matrix Lie algebras over ℂ that Mathlib does not have; the proof is a long computation"}
Su $\mathbb{C}$, $\mathfrak{so}_3 \cong \mathfrak{sl}_2$ e $\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$.
:::

::: proof
In $\mathfrak{so}_3$ poniamo $h' = 2iL_3$, $e' = L_1 + iL_2$ e $f' = -L_1 + iL_2$. Queste sono linearmente indipendenti, poiché $L_1 = (e' - f')/2$, $L_2 = -i(e' + f')/2$ e $L_3 = -ih'/2$. Con $[L_3, L_1] = L_2$ e $[L_3, L_2] = -L_1$,
$$ \begin{aligned} [h', e'] &= 2i(L_2 - iL_1) = 2(L_1 + iL_2) = 2e', \\ [h', f'] &= 2i(-L_2 - iL_1) = 2L_1 - 2iL_2 = -2f', \\ [e', f'] &= i[L_1, L_2] - i[L_2, L_1] = 2iL_3 = h'. \end{aligned} $$
Quindi l'applicazione $e \mapsto e'$, $h \mapsto h'$, $f \mapsto f'$ conserva la tabella dell'@eq:lalg-sl2-table ed è un isomorfismo $\mathfrak{sl}_2 \to \mathfrak{so}_3$.

In $\mathfrak{so}_4$ poniamo $P_1 = M_{23}$, $P_2 = M_{31}$, $P_3 = M_{12}$, le matrici $L_i$ nell'angolo in alto a sinistra, e $Q_i = M_{i4}$. Per $(i, j, k)$ un ordine ciclico di $(1, 2, 3)$, la regola dell'@eq:lalg-so-rule dà
$$ [P_i, P_j] = P_k, \qquad [P_i, Q_j] = [Q_i, P_j] = Q_k, \qquad [Q_i, Q_j] = P_k, \qquad [P_i, Q_i] = 0 . $$
Per esempio $[P_1, Q_2] = [M_{23}, M_{24}] = -[M_{32}, M_{24}] = -M_{43} = Q_3$, e $[Q_1, Q_2] = -[M_{14}, M_{42}] = -M_{21} = P_3$. Inoltre $[P_1, Q_1] = [M_{23}, M_{14}] = 0$.

Ora poniamo $X_i = \tfrac12 (P_i + Q_i)$ e $Y_i = \tfrac12 (P_i - Q_i)$. Per $(i, j, k)$ ciclico,
$$ [X_i, X_j] = \tfrac14 (P_k + Q_k + Q_k + P_k) = X_k, \qquad [Y_i, Y_j] = \tfrac14 (P_k - Q_k - Q_k + P_k) = Y_k . $$
Per ogni $i$ e $j$, $[X_i, Y_j] = \tfrac14 ([P_i, P_j] - [P_i, Q_j] + [Q_i, P_j] - [Q_i, Q_j]) = 0$, poiché il primo e l'ultimo termine si cancellano e così pure i due termini centrali. Quindi i sottospazi generati dalle $X_i$ e dalle $Y_i$ sono ideali con la tabella delle $L_i$, e $\mathfrak{so}_4$ è la loro somma diretta. Dunque $\mathfrak{so}_4 \cong \mathfrak{so}_3 \times \mathfrak{so}_3 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$.
:::

La seconda metà della dimostrazione vale anche su $\mathbb{R}$, quindi anche lì $\mathfrak{so}_4 \cong \mathfrak{so}_3 \times \mathfrak{so}_3$ (@fig:lalg-so4). L'@exr:lalg-so4 fornisce una seconda dimostrazione facendo agire $\mathfrak{sl}_2 \times \mathfrak{sl}_2$ sulle matrici $2 \times 2$.

::: figure fig:lalg-so4 {fig=a9-lalg-so4 width=0.95}
Le sei matrici di base di $\mathfrak{so}_4$: $P_1$, $P_2$, $P_3$ in alto e $Q_1$, $Q_2$, $Q_3$ in basso. Le terne $X_i = \frac12(P_i + Q_i)$ e $Y_i = \frac12(P_i - Q_i)$ hanno ciascuna la tabella di $\mathfrak{so}_3$, e commutano tra loro.
:::

La complessificazione della @def:tp-complexification trasforma un'algebra di Lie reale $L$ in $L_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} L$, con le stesse costanti di struttura. Quindi le algebre reali $\mathfrak{so}_3$ e $\mathfrak{sl}_2(\mathbb{R})$ hanno complessificazioni isomorfe per la @prop:lalg-so4. Non sono isomorfe. In $\mathfrak{sl}_2(\mathbb{R})$ l'applicazione $y \mapsto [h, y]$ ha gli autovalori reali $2$, $0$ e $-2$, mentre in $\mathfrak{so}_3$ nessuna tale applicazione ha un autovalore reale diverso da $0$. L'@exr:lalg-so3-sl2r lo dimostra, e il Capitolo 4 lo spiega tramite la forma di Killing.

::: check chk:lalg-homomorphisms
1. Il determinante $\mathfrak{gl}_2 \to k$ è un omomorfismo di algebre di Lie?
2. Trova il nucleo dell'applicazione $\mathfrak{b}_2 \to k \times k$ che manda una matrice nelle sue due elementi diagonali.
3. Nella dimostrazione della @prop:lalg-so4, verifica $[L_3, L_2] = -L_1$ dalle regole cicliche.
:::
