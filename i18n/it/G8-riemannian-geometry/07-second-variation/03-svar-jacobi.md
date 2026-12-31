---
title: Punti coniugati e curve minime
source: content/G8-riemannian-geometry/07-second-variation/03-svar-jacobi.md
source_hash: "8d6b1cab"
translator: agent
reviewed_by: ""
---

D'ora in poi $\gamma \colon [0, b] \to M$ è una geodetica di velocità unitaria da $p = \gamma(0)$. Finché non compare un punto coniugato, i campi di Jacobi risolvono un problema di minimo.

## Il lemma dell'indice

::: lemma lem:svar-index-lemma (Lemma dell'indice)
Supponi che nessun punto $\gamma(t)$ con $0 < t \le b$ sia coniugato a $p$ lungo $\gamma$. Sia $V$ un campo liscio a tratti lungo $\gamma$ con $V \perp \gamma'$, e sia $J$ il campo di Jacobi con $J(0) = V(0)$ e $J(b) = V(b)$. Allora
$$ I(J, J) \le I(V, V) , $$ {#eq:svar-index-lemma}
con uguaglianza solo per $V = J$. In particolare $I(V, V) > 0$ per ogni $V \ne 0$ in $\mathcal{V}$.
:::

::: proof
*Idea: confronta $V$ con i campi di Jacobi che partono da $0$, con il metodo di variazione delle costanti. La funzione integranda diventa un quadrato più una derivata.*

Il campo $J$ esiste ed è unico per l'@exr:jac-boundary-values. Per l'@eq:jac-tangential $\langle J, \gamma' \rangle$ è lineare in $t$ e vale $0$ a tutti e due gli estremi, quindi $J \perp \gamma'$.

*Caso $V(0) = 0$.* In un riferimento ortonormale parallelo $E_1, \dots, E_{n-1}$ dello spazio ortogonale a $\gamma'$, vale $V = \sum_a v_a E_a$ con una funzione vettoriale $v$. Sia $r$ la matrice di $R_\gamma$ e $A$ la matrice dell'@eq:jac-matrix, così che $A'' + rA = 0$, $A(0) = 0$ e $A'(0) = 1$. Non essendoci punti coniugati, $A(t)$ è invertibile per $0 < t \le b$, e scriviamo $v = Aw$ con $w = A^{-1}v$. La funzione $w$ è liscia a tratti su $(0, b]$. È liscia anche in $0$: lì $A$ e $v$ sono lisce e si annullano, quindi $A(t) = tB(t)$ e $v(t) = tv_1(t)$ con $B$ e $v_1$ lisce, e $B(0) = A'(0) = 1$. Così $w = B^{-1} v_1$ in un intorno di $0$.

Si ha $v' = A'w + Aw'$. Per l'@eq:jac-lagrange $\langle Aw, A'w' \rangle = \langle A'^{\mathsf{T}} A w, w' \rangle = \langle A^{\mathsf{T}} A' w, w' \rangle = \langle A'w, Aw' \rangle$. Quindi $\langle Aw, A'w \rangle' = |A'w|^2 + 2 \langle A'w, Aw' \rangle - \langle rAw, Aw \rangle$, e
$$ |v'|^2 - \langle rv, v \rangle = |Aw'|^2 + \langle Aw, A'w \rangle' . $$ {#eq:svar-square}
La funzione $\langle Aw, A'w \rangle$ è continua e vale $0$ in $t = 0$. Quindi
$$ I(V, V) = \int_0^b |Aw'|^2 \, dt + \langle v(b), A'(b) w(b) \rangle . $$ {#eq:svar-index-square}
Il campo $J$ ha la funzione costante $w(b)$ al posto di $w$, poiché $Aw(b)$ dà un campo di Jacobi con i valori giusti in $0$ e in $b$. Così $I(V, V) - I(J, J) = \int_0^b |Aw'|^2 \, dt \ge 0$. Se vale $0$, allora $w' = 0$, quindi $w = w(b)$ e $V = J$. Se $V(b) = 0$ si ha $J = 0$, e l'ultima affermazione segue.

*Caso generale.* Il campo $W = V - J$ sta in $\mathcal{V}$. Per l'@eq:svar-parts $I(J, W) = 0$, quindi $I(V, V) = I(J, J) + I(W, W)$. Per il primo caso $I(W, W) \ge 0$, con uguaglianza solo per $W = 0$.
:::

I termini misti sono una derivata perché $A'^{\mathsf{T}} A$ è simmetrica. Il Capitolo 9 usa il lemma per $V(0) = 0$.

## Prima del primo punto coniugato

::: proposition prop:svar-near (Minima tra le curve vicine)
Supponi che nessun $\gamma(t)$ con $0 < t \le b$ sia coniugato a $p$ lungo $\gamma$. Allora esiste un $\varepsilon > 0$ tale che $L(c) \ge b$ per ogni curva liscia a tratti $c \colon [0, b] \to M$ da $\gamma(0)$ a $\gamma(b)$ con $d(c(t), \gamma(t)) < \varepsilon$ per ogni $t$.
:::

::: proof
*Idea: solleva le curve vicine allo spazio tangente e usa lì il lemma di Gauss.* Sia $\xi = \gamma'(0)$, e sia $\Phi(t, u) = (t, \exp_p u)$ per $u$ nel dominio di $\exp_p$. Per il @thm:jac-conjugate-critical la derivata di $\exp_p$ è invertibile in ogni $t\xi$ con $0 \le t \le b$. Quindi $\Phi$ è un diffeomorfismo locale in ogni punto del compatto $C = \{(t, t\xi) : 0 \le t \le b\}$, ed è iniettivo su $C$.

Allora $\Phi$ è iniettivo su un aperto che contiene $C$. In caso contrario esisterebbero punti $x_k \ne y_k$ con $\Phi(x_k) = \Phi(y_k)$ la cui distanza da $C$ tende a $0$. Per una sottosuccessione $x_k \to x \in C$ e $y_k \to y \in C$. Quindi $\Phi(x) = \Phi(y)$ e $x = y$. Ma $\Phi$ è iniettivo in un intorno di $x$, e questa è una contraddizione. Quindi $\Phi$ manda un aperto $U \supset C$ in modo diffeomorfo su un aperto $W$. L'insieme $W$ contiene il compatto dei punti $(t, \gamma(t))$. Quindi per un opportuno $\varepsilon > 0$ contiene tutti i $(t, q)$ con $0 \le t \le b$ e $d(q, \gamma(t)) < \varepsilon$.

Per una curva $c$ come nell'enunciato sia $(t, u(t)) = \Phi^{-1}(t, c(t))$. Allora $u$ è una curva liscia a tratti in $T_pM$ con $c = \exp_p \circ \, u$, $u(0) = 0$ e $u(b) = b\xi$. Dove $u \ne 0$, il lemma di Gauss dà $|c'| \ge \big| |u|' \big|$, come nella dimostrazione del @thm:rgeo-locally-shortest. Dopo l'ultimo zero di $u$ la funzione $|u|$ passa da $0$ a $b$, quindi $L(c) \ge b$.
:::

La vicinanza è necessaria. Sul cilindro $S^1 \times \mathbb{R}$ nessuna geodetica ha un punto coniugato. Ma una circonferenza che percorre più di metà giro è più lunga del percorso dall'altra parte.

## Dopo il primo punto coniugato

::: theorem thm:svar-jacobi (Jacobi)
Sia $\gamma(t_0)$ coniugato a $\gamma(0)$ lungo $\gamma$, con $0 < t_0 < b$. Allora per ogni $\varepsilon > 0$ esiste una curva $c$ da $\gamma(0)$ a $\gamma(b)$ più corta di $\gamma$ e tale che $d(c(t), \gamma(t)) < \varepsilon$ per ogni $t$. In particolare $d(\gamma(0), \gamma(b)) < b$.
:::

::: proof
*Idea: un campo che segue un campo di Jacobi fino a $t_0$ e poi è $0$ ha $I = 0$ e uno spigolo. Si guadagna tagliando lo spigolo.*

Sia $J \ne 0$ un campo di Jacobi con $J(0) = 0$ e $J(t_0) = 0$. È ortogonale a $\gamma'$, e $J'(t_0) \ne 0$, poiché $J \ne 0$. Sia $V = J$ su $[0, t_0]$ e $V = 0$ su $[t_0, b]$. Allora $V \in \mathcal{V}$, e il suo unico salto è $\Delta V'(t_0) = -J'(t_0)$. Per l'@eq:svar-parts $I(V, W) = \langle J'(t_0), W(t_0) \rangle$ per $W \in \mathcal{V}$, e quindi $I(V, V) = 0$. Scegli un $W \in \mathcal{V}$ con $W(t_0) = -J'(t_0)$. Allora $I(V + \eta W, V + \eta W) = -2\eta \, |J'(t_0)|^2 + \eta^2 I(W, W)$, che è negativo per $\eta > 0$ piccolo. Per il @cor:svar-minimum le curve $\exp(s(V + \eta W))$ sono più corte di $\gamma$ per $s \ne 0$ piccolo. Per $s \to 0$ convergono a $\gamma$ uniformemente in $t$.
:::

Sulla sfera l'argomento è visibile (@fig:svar-corner). Vai a $-p$ lungo un'altra semicirconferenza massima, poi continua lungo $\gamma$. Questa curva spezzata è lunga quanto $\gamma$, e si può tagliare lo spigolo in $-p$.

::: figure fig:svar-corner {fig=g8-svar-corner width=1.0}
(a) La geodetica $\gamma$ di lunghezza $4$ su $S^2$ passa per il punto coniugato $-p$. La curva tratteggiata va a $-p$ lungo un'altra semicirconferenza, con angolo $0.5$ rispetto a $\gamma$. Insieme al resto di $\gamma$ ha anch'essa lunghezza $4$. Il taglio breve la rende più corta. (b) Lo spigolo in coordinate lungo $\gamma$ e in direzione trasversale, con le lunghezze dei tre pezzi.
:::

Nel punto coniugato stesso, per $b = t_0$, nulla è deciso. Una semicirconferenza massima su $S^2$ è una curva minima. Ma prendi una superficie e una direzione $\alpha$ per cui la distanza $\rho(\alpha)$ dal primo punto coniugato $c(\alpha)$ ha $\rho'(\alpha) \ne 0$. Per l'@eq:jac-envelope una geodetica vicina, seguita da un pezzo del luogo coniugato, conduce a $c(\alpha)$ e ha la stessa lunghezza $\rho(\alpha)$. Lì il luogo coniugato non è una geodetica: altrimenti tutte le geodetiche che lo toccano sarebbero la stessa. Quindi questa curva si può rendere più corta, e $\gamma_\alpha$ non è minima tra le curve vicine fino a $c(\alpha)$.

::: check chk:svar-jacobi
1. Nel lemma dell'indice per $\mathbb{R}^n$, $A(t) = t$. Quanto vale $w$ per $V(t) = t^2 E$ su $[0, 1]$, e quanto valgono $I(V, V)$ e $I(J, J)$?
2. Una geodetica di velocità unitaria in $\mathbb{C}P^2$ ha lunghezza $1.6$. È una curva minima?
3. Una varietà completa ha $K \le 0$. Una geodetica può non essere minima tra i suoi estremi? Può non essere minima tra le curve vicine?
:::
