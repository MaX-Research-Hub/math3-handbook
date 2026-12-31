---
title: O(3) e il gruppo di Lorentz
source: content/G4-manifolds/12-lie-groups/08-lgp-link-g2.md
source_hash: "cfd5d129"
translator: agent
reviewed_by: ""
---

G2 ha studiato tre piani attraverso i loro gruppi di isometrie, secondo il programma di Klein (@def:erl-klein-geometry). Due di quei gruppi sono gruppi di matrici di questo capitolo. In questa sezione li leggiamo come gruppi di Lie e confrontiamo le loro algebre di Lie.

## La sfera e il piano iperbolico {#sec:lgp-link-g2-groups link=G2}

Per il @thm:sph-isometries le isometrie della sfera $S^2$ sono le applicazioni $x \mapsto Ax$ con $A \in O(3)$. Per il @thm:hyb-isometries le isometrie del piano iperbolico $\mathbf{H}^2$ sono le applicazioni $x \mapsto Ax$ con $A \in O^+(2, 1)$, le matrici di Lorentz che conservano la falda superiore. I due gruppi sono sottogruppi chiusi di $\mathrm{GL}_3(\mathbb{R})$ e per la @prop:lgp-dimensions hanno dimensione $3$. Ognuno agisce in modo transitivo e, per il @thm:lgp-homogeneous e la @sec:lgp-actions,
$$ S^2 = O(3)/O(2) , \qquad \mathbf{H}^2 = O^+(2, 1)/O(2) , $$
con lo stesso stabilizzatore $O(2)$ del punto $e_3$ nei due casi. I due spazi sono diversi per il gruppo, non per lo stabilizzatore.

La geometria euclidea segue lo stesso schema. Le isometrie di $\mathbb{R}^2$ formano il gruppo $\mathrm{E}(2)$ delle applicazioni $x \mapsto Qx + b$, un gruppo di Lie di dimensione $3$, e $\mathbb{R}^2 = \mathrm{E}(2)/O(2)$. In G2 questi sono i tre piani di curvatura costante, e ognuno è uno spazio omogeneo di un gruppo di Lie di dimensione $3$ con stabilizzatore $O(2)$.

## Due algebre di Lie {#sec:lgp-link-g2-algebras link=G2}

L'algebra di Lie di $O(3)$ è $\mathfrak{so}(3)$, con base $A_1, A_2, A_3$ e le parentesi dell'@eq:lgp-so3-brackets. Il gruppo $O^+(2, 1)$ è definito da $A^{\mathsf{T}} J A = J$ con $J = \operatorname{diag}(1, 1, -1)$. Derivando lungo una curva $A(t)$ con $A(0) = I$ si ottiene la sua algebra di Lie
$$ \mathfrak{so}(2, 1) = \{ X : X^{\mathsf{T}} J + J X = 0 \} . $$
Una base è la rotazione $R$ nel piano $xy$ e i due boost $K_1$ e $K_2$, le derivate in $0$ dei boost nel piano $xz$ e nel piano $yz$:
$$ R = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix} , \quad K_1 = \begin{pmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 0 \end{pmatrix} , \quad K_2 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} . $$
Le parentesi sono
$$ [R, K_1] = K_2 , \qquad [R, K_2] = -K_1 , \qquad [K_1, K_2] = -R . $$ {#eq:lgp-so21-brackets}
Confronta con $\mathfrak{so}(3)$: con $A_3$ nel ruolo di $R$, le relazioni $[A_3, A_1] = A_2$ e $[A_3, A_2] = -A_1$ corrispondono alle prime due parentesi, mentre $[A_1, A_2] = +A_3$ ha segno opposto rispetto alla terza. Il segno è il segno della curvatura. Due moti che spostano $e_3$ in direzioni perpendicolari hanno per parentesi una rotazione attorno a $e_3$, con verso opposto sulla sfera e su $\mathbf{H}^2$.

Le due algebre non sono isomorfe. In $\mathfrak{so}(3)$ ogni $\operatorname{ad} X = [X, \cdot]$ con $X \ne 0$ ha autovalori $0$ e $\pm i\lVert \mathbf{x} \rVert$, per il prodotto vettoriale. In $\mathfrak{so}(2, 1)$, $\operatorname{ad} K_1$ manda $R \mapsto -K_2$, $K_2 \mapsto -R$ e $K_1 \mapsto 0$, quindi ha autovalore $1$ su $R - K_2$ e autovalore $-1$ su $R + K_2$. Un isomorfismo manderebbe $K_1$ in un elemento con autovalori reali non nulli. Quindi l'algebra di Lie distingue già la sfera dal piano iperbolico. L'algebra $\mathfrak{so}(2, 1)$ è isomorfa a $\mathfrak{sl}(2, \mathbb{R})$ dell'@eq:lgp-sl2-brackets: l'applicazione $H \mapsto 2K_1$, $E \mapsto K_2 - R$, $F \mapsto K_2 + R$ conserva le parentesi (@chk:lgp-link-g2).

## Il gruppo di Möbius {#sec:lgp-link-g2-mobius link=G2}

Per il @thm:pdh-half-plane-isometries le isometrie del semipiano superiore che conservano l'orientamento sono le applicazioni di Möbius $z \mapsto \frac{az + b}{cz + d}$ con coefficienti reali e $ad - bc = 1$. Le matrici $g$ e $-g$ danno la stessa applicazione, quindi questo gruppo è $PSL(2, \mathbb{R}) = SL(2, \mathbb{R})/\{\pm I\}$, un gruppo di Lie di dimensione $3$ con algebra di Lie $\mathfrak{sl}(2, \mathbb{R})$. È isomorfo alla componente dell'identità di $O^+(2, 1)$, una versione iperbolica del @thm:lgp-su2-so3 con $\{\pm I\}$ di nuovo come nucleo. Il gruppo affine della @sec:lgp-lie-groups è il sottogruppo delle matrici con $c = 0$ e $a > 0$, che agiscono con $z \mapsto a^2 z + ab$, e per la @sec:lgp-actions agisce in modo transitivo su $\mathbf{H}^2$ con stabilizzatori banali.

G12 prosegue con la struttura dei gruppi di Lie: la classificazione di quelli compatti con le loro algebre di Lie, le loro rappresentazioni e le metriche invarianti che li rendono varietà riemanniane. I tre piani di G2 tornano lì come gli spazi simmetrici più semplici.

::: check chk:lgp-link-g2
1. Verifica $[R, K_1] = K_2$ e $[K_1, K_2] = -R$ nell'@eq:lgp-so21-brackets.
2. Controlla che $H \mapsto 2K_1$, $E \mapsto K_2 - R$, $F \mapsto K_2 + R$ trasforma $[E, F] = H$ in un'uguaglianza vera in $\mathfrak{so}(2, 1)$.
3. Quali matrici di $O(3)$ danno le isometrie di $S^2$ che fissano $e_3$? Quali invertono l'orientamento di $S^2$?
:::
