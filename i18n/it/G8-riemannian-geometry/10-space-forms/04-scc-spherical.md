---
title: Forme spaziali sferiche
source: content/G8-riemannian-geometry/10-space-forms/04-scc-spherical.md
source_hash: "3cd6c146"
translator: agent
reviewed_by: ""
---

Una **forma spaziale sferica** è una forma spaziale di curvatura $1$. Per il @thm:scc-killing-hopf è $S^n/\Gamma$ con un gruppo finito $\Gamma \subset O(n+1)$ che agisce liberamente su $S^n$. Viceversa, un'azione libera di un gruppo finito è un'azione di rivestimento (@lem:covr-finite-free). Una matrice $g$ ha un punto fisso sulla sfera esattamente quando ha autovalore $1$. Cerchiamo quindi gruppi finiti di matrici ortogonali in cui nessun $g \ne 1$ abbia autovalore $1$. La proiezione ha $|\Gamma|$ fogli, quindi $\mathrm{vol}(S^n/\Gamma) = \mathrm{vol}(S^n)/|\Gamma|$.

::: theorem thm:scc-even (Dimensione pari)
Se $n$ è pari, allora le forme spaziali sferiche di dimensione $n$ sono $S^n$ e $\mathbb{R}P^n$.
:::

::: proof
Sia $A \in SO(n+1)$. Poiché $A A^{T} = 1$ e $n + 1$ è dispari,
$$ \det(A - 1) = \det A \cdot \det(1 - A^{T}) = \det(1 - A) = (-1)^{n+1}\det(A - 1) = -\det(A - 1) . $$
Quindi $\det(A - 1) = 0$ e $A$ ha autovalore $1$. Quindi $1$ è l'unico elemento di $\Gamma$ in $SO(n+1)$. Per $g \in \Gamma$ si ha $\det g^2 = 1$, quindi $g^2 = 1$. Allora $g$ è diagonalizzabile con autovalori $\pm 1$. Per $g \ne 1$ l'autovalore $1$ non è ammesso, quindi $g = -1$. Così $\Gamma$ è $\{1\}$ oppure $\{1, -1\}$.
:::

Questo concorda con il teorema di Synge (@cor:svar-even), che richiede solo $K > 0$ e determina il gruppo, ma non la metrica. In dimensione dispari ci sono molti gruppi. Due fatti li limitano.

::: theorem thm:scc-cyclic (Sottogruppi abeliani)
Sia $\Gamma \subset O(n+1)$ un gruppo finito che agisce liberamente su $S^n$, $n \ge 1$. Allora ogni sottogruppo abeliano di $\Gamma$ è ciclico. Se $\Gamma$ ha un elemento di ordine $2$, allora è $-1$, e non ce ne sono altri.
:::

::: proof
Sia $H \subseteq \Gamma$ abeliano. Le matrici di $H$ commutano tra loro e ognuna è unitaria su $\mathbb{C}^{n+1}$. Hanno quindi un autovettore comune $v \in \mathbb{C}^{n+1}$, $v \ne 0$, con $hv = \chi(h)v$. Qui $\chi \colon H \to \mathbb{C}^*$ è un omomorfismo. Sia $\chi(h) = 1$. Allora $hv = v$ e, poiché $h$ è reale, fissa $\operatorname{Re} v$ e $\operatorname{Im} v$. Uno dei due non è $0$, quindi $h$ ha autovalore $1$ e $h = 1$. Quindi $\chi$ è iniettivo e $H$ è isomorfo a un sottogruppo finito di $\mathbb{C}^*$. Se ha $m$ elementi, sono le $m$ radici di $z^m = 1$, un gruppo ciclico.

Un elemento $g$ di ordine $2$ ha autovalori $\pm 1$, e $1$ non è ammesso. Quindi $g = -1$.
:::

::: example ex:scc-excluded (Gruppi che non possono comparire)
$\mathbb{Z}/3 \times \mathbb{Z}/3$ è abeliano e non ciclico. Quindi non agisce liberamente per isometrie su nessuna sfera, di nessuna dimensione. Tutti i sottogruppi abeliani del gruppo simmetrico $S_3$ sono ciclici. Però ha tre elementi di ordine $2$, quindi nemmeno questo può comparire. Il gruppo $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ dei quaternioni unitari supera tutte e due le verifiche e agisce liberamente su $S^3$ per moltiplicazione.
:::

::: check chk:scc-spherical
1. Quali varietà con $K = 1$ e dimensione $4$ sono complete e orientabili?
2. La rotazione di $\mathbb{R}^4$ di $90°$ nel piano di $x_1$, $x_2$ e di $180°$ nel piano di $x_3$, $x_4$ non ha autovalore $1$. Il gruppo che genera agisce liberamente su $S^3$?
3. Un gruppo di ordine $4$ con tre elementi di ordine $2$ può essere il gruppo fondamentale di una forma spaziale sferica?
:::
