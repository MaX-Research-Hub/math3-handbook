---
title: Due rette sghembe
source: content/G7-algebraic-varieties/11-cubic-surfaces/05-cubs-rational.md
source_hash: "5346229e"
translator: agent
reviewed_by: ""
---

## Cinque trasversali comuni

Siano $l$ e $m$ due rette sghembe su una superficie cubica liscia $S$. Esistono per il @cor:cubs-skew. Una retta che incontra tutte e due è detta una *trasversale* di $l$ e $m$.

::: proposition prop:cubs-transversals (Rette che incontrano due rette sghembe) {lean="none: the Lean files state the configuration of the 27 lines, but the lines of a smooth cubic surface that meet two skew lines need the five planes theorem, which is not there"}
Esattamente cinque rette di $S$ incontrano sia $l$ sia $m$. Queste cinque rette non si incontrano tra loro.
:::

::: proof
Siano $H_1, \dots, H_5$ i piani tritangenti per $l$, con le rette $l_i, l_i'$ del @thm:cubs-five-planes. La retta $m$ non sta in $H_i$, poiché non incontra $l$. Quindi incontra $H_i$ in un punto $p$, e $p$ appartiene a $l_i$ oppure a $l_i'$. Se $p$ appartiene a tutte e due, allora $m$, $l_i$, $l_i'$ sono tre rette di $S$ per $p$. Stanno in un piano per la @prop:cubs-three-lines, e questo piano è $H_i$. Questo dà una contraddizione. Quindi $m$ incontra esattamente una retta di ogni coppia. Tutte le rette di $S$ che incontrano $l$ sono in queste coppie, quindi ci sono cinque trasversali comuni. Le rette di coppie diverse non si incontrano.
:::

## Un'applicazione a una quadrica

Sia $p$ un punto di $S$ che non appartiene a $l$ né a $m$. Esattamente una retta per $p$ incontra sia $l$ sia $m$. Se questa retta non sta in $S$, incontra $S$ in un punto di $l$, in un punto di $m$ e in $p$. Quindi un punto di $S$ determina un punto di $l$ e un punto di $m$. Viceversa, due punti, uno su $l$ e uno su $m$, determinano una retta, e se questa retta non sta in $S$, il suo terzo punto su $S$ è $p$ (@fig:cubs-skew). Una coppia di punti di due rette è un punto di $\mathbb{P}^1 \times \mathbb{P}^1$. Ora scriviamo questo con le equazioni.

::: figure fig:cubs-skew {fig=g7-cubs-skew width=0.78}
Due rette sghembe $l$ e $m$ di una superficie cubica liscia con le loro cinque trasversali $n_1, \dots, n_5$ sulla superficie. La retta tratteggiata unisce un punto di $l$ a un punto di $m$, e $p$ è il suo terzo punto sulla superficie.
:::

Scegli le coordinate in modo che $l$ sia $z = w = 0$ e $m$ sia $x = y = 0$. Poiché $F$ vale $0$ su tutte e due le rette, ogni termine di $F$ contiene una delle due $x, y$ e una delle due $z, w$. Quindi
$$ F = P + R , $$ {#eq:cubs-pr}
dove $P$ ha grado $2$ in $x, y$ e grado $1$ in $z, w$, e $R$ ha grado $1$ in $x, y$ e grado $2$ in $z, w$. Scrivi
$$ P = zP_1(x, y) + wP_2(x, y) , \qquad R = xR_1(z, w) + yR_2(z, w) . $$ {#eq:cubs-pr-parts}
In un punto $[x : y : 0 : 0]$ di $l$ le derivate di $F$ sono $0, 0, P_1, P_2$. Poiché $F$ è liscia, $P_1$ e $P_2$ non hanno uno zero comune in $\mathbb{P}^1$. Allo stesso modo $R_1$ e $R_2$ non hanno uno zero comune.

Per un punto $q = ([x : y], [z : w])$ di $\mathbb{P}^1 \times \mathbb{P}^1$, i punti della retta che corrisponde a $q$ sono $[\sigma x : \sigma y : \tau z : \tau w]$, e
$$ F(\sigma x, \sigma y, \tau z, \tau w) = \sigma\tau \, \big( \sigma P(x, y, z, w) + \tau R(x, y, z, w) \big) . $$ {#eq:cubs-third-point}
Gli zeri $\tau = 0$ e $\sigma = 0$ sono i punti su $l$ e $m$. Il terzo zero è $[\sigma : \tau] = [R : -P]$.

::: theorem thm:cubs-rational (Le superfici cubiche lisce sono razionali) {lean="none: Mathlib has no morphisms of a cubic surface to P^1 x P^1 and no birational equivalence of varieties, so this theorem has no statement there"}
Sia $S$ una superficie cubica liscia con due rette sghembe $l$, $m$ nelle coordinate di prima.

1. Esiste un morfismo $\varphi : S \to \mathbb{P}^1 \times \mathbb{P}^1$ con $\varphi([x : y : z : w]) = ([x : y], [z : w])$ fuori da $l$ e $m$.
2. $\varphi$ è un'equivalenza birazionale con l'inversa
$$ \psi : \mathbb{P}^1 \times \mathbb{P}^1 \dashrightarrow S , \qquad ([x : y], [z : w]) \mapsto [xR : yR : -zP : -wP] . $$ {#eq:cubs-psi}
3. $S$ è una varietà razionale.
:::

::: proof
*Parte 1.* L'applicazione $[x : y : z : w] \mapsto [z : w]$ è un morfismo su $S \setminus l$. Serve un'altra formula vicino a $l$. Ogni termine di $R$ contiene $z$ o $w$ due volte, quindi $R = zU + wV$ con forme $U$, $V$ di grado $2$ i cui termini contengono $z$ o $w$. Su $S$ si ha
$$ 0 = P + R = z(P_1 + U) + w(P_2 + V) . $$
Quindi $[z : w] = [-(P_2 + V) : P_1 + U]$ in tutti i punti di $S$ dove tutti e due i membri sono definiti. Su $l$ si ha $U = V = 0$, e $P_1$, $P_2$ non sono tutti e due nulli. Quindi il secondo membro è definito in ogni punto di $l$, e le due formule insieme definiscono un morfismo $S \to \mathbb{P}^1$. Per simmetria $[x : y]$ si estende anche lei a un morfismo.

*Parte 2.* Le componenti di $\psi$ hanno grado $2$ in $x, y$ e grado $2$ in $z, w$. Per l'@eq:cubs-third-point i valori appartengono a $S$. Né $P$ né $R$ è $0$, perché $P_1, P_2$ non hanno uno zero comune, e lo stesso vale per $R_1, R_2$. Quindi $\psi$ è un'applicazione razionale, definita dove $P$ e $R$ non sono tutti e due $0$. Dove $P$ e $R$ sono tutti e due diversi da $0$, si ha $\varphi(\psi(q)) = q$. Ora sia $p = [x : y : z : w] \in S$ un punto fuori da $l$ e $m$ con $R(p) \ne 0$. Allora $P(p) = -R(p)$, quindi
$$ \psi(\varphi(p)) = [xR : yR : -zP : -wP] = [xR : yR : zR : wR] = p . $$
Questi punti esistono. $S$ è irriducibile e non sta in nessun piano, e $R$ non è $0$ su $S$, perché $R$ non è un multiplo di $F = P + R$. Quindi gli insiemi aperti che usiamo sono densi, e $\varphi$ e $\psi$ sono inverse l'una dell'altra come applicazioni razionali.

*Parte 3.* $\mathbb{P}^1 \times \mathbb{P}^1$ contiene l'insieme aperto $\mathbb{A}^1 \times \mathbb{A}^1 = \mathbb{A}^2$ (@prop:mrat-product). Quindi è birazionale a $\mathbb{P}^2$, e anche $S$ lo è.
:::

Nei punti di $l$ l'applicazione ha anche un significato geometrico. Per $p = [x : y : 0 : 0] \in l$ il piano tangente ha equazione $zP_1(x, y) + wP_2(x, y) = 0$. Contiene $l$, e incontra $m$ nel punto $[z : w] = [-P_2 : P_1]$. Quindi la seconda componente di $\varphi$ manda $p$ nel punto $\mathbb{T}_pS \cap m$.

::: example ex:cubs-fermat-map (La superficie di Fermat)
Supponi che $\operatorname{char} k \ne 3$ e sia $\zeta \ne 1$ una radice cubica di $1$, così che $1 + \zeta + \zeta^2 = 0$. Per la superficie di Fermat prendiamo $m$ come $x + y = z + w = 0$ e $l$ come $x + \zeta y = z + \zeta w = 0$. Le forme $u_1 = x + y$, $u_2 = z + w$, $v_1 = x + \zeta y$, $v_2 = z + \zeta w$ sono coordinate. Vale $x + \zeta^2y = -\zeta(u_1 + \zeta v_1)$ e analogamente per $z$ e $w$. Quindi
$$ x^3 + y^3 + z^3 + w^3 = -\zeta u_1v_1(u_1 + \zeta v_1) - \zeta u_2v_2(u_2 + \zeta v_2) = -\zeta(P + R) $$
con $P = u_1^2v_1 + u_2^2v_2$ e $R = \zeta(u_1v_1^2 + u_2v_2^2)$. Per l'@eq:cubs-psi il punto della superficie corrispondente alla coppia $([u_1 : u_2], [v_1 : v_2])$ ha le nuove coordinate $u_1R$, $u_2R$, $-v_1P$, $-v_2P$. Così i polinomi danno tutti i punti fuori dalle $27$ rette. Le trasversali corrispondono ai cinque zeri comuni di $P$ e $R$: le coppie con $u_1 = v_2 = 0$ e con $u_2 = v_1 = 0$, e le tre coppie con $[u_1 : u_2] = [v_1 : v_2]$ e $u_1^3 = -u_2^3$.
:::

::: check chk:cubs-rational
1. Quali curve di $S$ manda $\varphi$ in un punto?
2. Sia $q \in \mathbb{P}^1 \times \mathbb{P}^1$ con $P(q) = 0$ e $R(q) \ne 0$. Quanto vale $\psi(q)$?
3. Quante rette di $S$ non incontrano né $l$ né $m$?
:::
