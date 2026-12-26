---
title: Forme bilineari invarianti
source: content/A8-representations-of-finite-groups/10-frobenius-schur/02-fsi-forms.md
source_hash: "430c716a"
translator: agent
reviewed_by: ""
---

## Forme che il gruppo conserva

Una forma bilineare $B$ su una rappresentazione $V$ (@def:form-bilinear) è **invariante** se $B(gu, gv) = B(u, v)$ per ogni $g \in G$ e $u, v \in V$. Se $B(u, v) = u^{\mathsf T} M v$ in una base, ciò significa $\rho(g)^{\mathsf T} M \rho(g) = M$ per ogni $g$.

Ecco due esempi, rappresentati nella @fig:fsi-forms. Supponiamo che $D_3$ agisca su $\mathbb{C}^2$ tramite le matrici intere
$$ \rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
Allora $q(x, y) = x^2 - xy + y^2$ soddisfa $q(-y, x - y) = q(x, y) = q(y, x)$. Quindi la forma simmetrica $B$ con $B(u, u) = q(u)$ è invariante, e il gruppo conserva l'ellisse $q = 1$. Per $Q_8$ con le matrici $\sigma$ della @sec:fsi-opening, prendiamo la forma determinante $\delta(u, v) = u_1 v_2 - u_2 v_1$. Poiché $\delta(Au, Av) = \det(A)\,\delta(u, v)$ e ogni $\sigma(g)$ ha determinante $1$, $\delta$ è invariante, ed è alternante.

::: figure fig:fsi-forms (Formi invarianti) {fig=a8-fsi-forms width=0.95}
A sinistra: le matrici di $D_3$ conservano l'ellisse $x^2 - xy + y^2 = 1$ e permutano i sei punti $\pm(1, 0)$, $\pm(0, 1)$, $\pm(1, 1)$. A destra: $\sigma(j)$ conserva l'area orientata $u_1 v_2 - u_2 v_1$ del parallelogramma di $u$ e $v$.
:::

## Rappresentazioni autoduali

Una forma invariante non nulla mette in relazione $V$ con il suo duale $V^*$ (@def:rgal-dual).

::: proposition prop:fsi-self-dual (Caratteri reali e autodualità) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
Sia $V$ una rappresentazione irriducibile di $G$ su $\mathbb{C}$ con carattere $\chi$. Le seguenti condizioni sono equivalenti:

1. $\chi$ è a valori reali;
2. $V \cong V^*$;
3. $V$ ammette una forma bilineare invariante non nulla.
:::

::: proof
Per la @prop:chor-constructions, $V^*$ ha carattere $\overline{\chi}$. Se $\chi$ è reale, allora $V$ e $V^*$ hanno lo stesso carattere, quindi $V \cong V^*$ per il @cor:chor-determines. Se $V \cong V^*$, allora $\chi = \overline{\chi}$. Quindi i punti 1 e 2 sono equivalenti.

Una forma $B$ equivale a un'applicazione lineare $\beta : V \to V^*$, con $\beta(v)(w) = B(v, w)$. Per la @def:rgal-dual, $(g\beta(v))(w) = B(v, g^{-1}w)$. Quindi $\beta(gv) = g\beta(v)$ per ogni $g$ esattamente quando $B(gv, w) = B(v, g^{-1}w)$, che con $w = gw'$ dà l'invarianza di $B$. Quindi le forme invarianti corrispondono alle applicazioni equivarianti $V \to V^*$. Il carattere $\overline{\chi}$ di $V^*$ ha norma $1$, quindi $V^*$ è irriducibile (@thm:chor-irreducibility). Per il lemma di Schur (@thm:ssm-schur), un'applicazione equivariante non nulla $V \to V^*$ è un'equivalenza. Quindi i punti 2 e 3 sono equivalenti.
:::

La dimostrazione dà qualcosa in più: le forme invarianti su $V$ formano uno spazio isomorfo a $\operatorname{Hom}_G(V, V^*)$.

::: proposition prop:fsi-form-type (La forma invariante è simmetrica o alternante) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
Sia $V$ una rappresentazione irriducibile di $G$ su $\mathbb{C}$. Le forme bilineari invarianti su $V$ formano uno spazio di dimensione $0$ o $1$. Una forma invariante non nulla è non degenere, ed è simmetrica oppure alternante.
:::

::: proof
Lo spazio è isomorfo a $\operatorname{Hom}_G(V, V^*)$. Per la @prop:chor-hom-dim la sua dimensione è $\langle \chi, \overline{\chi} \rangle$. Il carattere $\overline{\chi}$ ha norma $1$, quindi è irriducibile (@thm:chor-irreducibility), e per il @thm:chor-orthogonality la dimensione è $1$ se $\overline{\chi} = \chi$ e $0$ altrimenti. Per $B \ne 0$ invariante, i $v$ tali che $B(v, \cdot) = 0$ formano una sottorappresentazione diversa da $V$, quindi $B$ è non degenere.

Poniamo $B^{\mathsf t}(u, v) = B(v, u)$. Allora anche $B^{\mathsf t}$ è invariante, quindi $B^{\mathsf t} = cB$ per uno scalare $c$. Applicando due volte questa relazione si ottiene $B = c^2 B$, quindi $c = \pm 1$. Se $c = 1$, allora $B$ è simmetrica. Se $c = -1$, allora $B(v, v) = -B(v, v)$, quindi $B(v, v) = 0$, e $B$ è alternante (@def:form-alternating).
:::

Il teorema seguente mostra che il segno della forma determina il tipo.

## Le forme simmetriche danno matrici reali

Per il @thm:msk-invariant-inner-product, $V$ ammette un prodotto scalare hermitiano invariante $\langle \cdot , \cdot \rangle$, lineare nel secondo argomento. Un'applicazione $J : V \to V$ è **antilineare** se $J(u + v) = Ju + Jv$ e $J(cv) = \overline{c}\,Jv$.

::: theorem thm:fsi-real-realizable (Forme reali e strutture quaternioniche) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
Sia $V$ una rappresentazione irriducibile di $G$ su $\mathbb{C}$ con carattere a valori reali, e sia $B$ una forma bilineare invariante non nulla su $V$.

1. $V$ ha tipo reale esattamente quando $B$ è simmetrica.
2. Se $B$ è alternante, esiste un'applicazione antilineare $J : V \to V$ che commuta con tutti i $\rho(g)$ e tale che $J^2 = -1$. Con $i$, $j$ e $k$ che agiscono come $i$, $J$ e $iJ$, $V$ è un modulo sinistro su $\mathbb{H}$, e ogni $\rho(g)$ è $\mathbb{H}$-lineare.
:::

::: proof
Per $v \in V$, l'applicazione $w \mapsto B(v, w)$ è lineare. Quindi esiste un unico vettore $Jv$ tale che $\langle Jv, w \rangle = B(v, w)$ per ogni $w$. Poiché il prodotto scalare è semilineare nel primo argomento, $J$ è antilineare. Poiché entrambe le forme sono invarianti,
$$ \langle J(gv), w \rangle = B(v, g^{-1}w) = \langle Jv, g^{-1}w \rangle = \langle gJv, w \rangle , $$
quindi $J$ commuta con $G$. Poiché $B$ è non degenere, $J$ è iniettiva. L'applicazione $J^2$ è lineare e commuta con $G$, quindi $J^2 = \lambda$ è uno scalare per la @prop:ssm-schur-closed.

Sia $B$ simmetrica. Allora $\langle Jv, Jv \rangle = B(v, Jv) = B(Jv, v) = \langle J^2 v, v \rangle = \overline{\lambda}\langle v, v \rangle$, quindi $\lambda > 0$. Sostituendo $B$ con $\lambda^{-1/2}B$ si ottiene $J^2 = 1$. Il sottospazio reale $W = \{v : Jv = v\}$ è conservato da $G$. Ogni $v$ è della forma $u + iu'$ con $u = \frac{1}{2}(v + Jv)$ e $u' = \frac{1}{2i}(v - Jv)$, ed entrambi appartengono a $W$. Se $v \in W \cap iW$, allora $Jv = v$ e $Jv = -v$, quindi $v = 0$. Quindi una base reale di $W$ è una base complessa di $V$, e in essa ogni $\rho(g)$ è una matrice reale. Quindi $V$ ha tipo reale.

Viceversa, sia $V$ di tipo reale, con matrici reali $\rho(g)$. Allora $M = \frac{1}{|G|}\sum_g \rho(g)^{\mathsf T}\rho(g)$ è reale, simmetrica e definita positiva, e $u^{\mathsf T} M v$ è una forma simmetrica invariante non nulla. Per la @prop:fsi-form-type è un multiplo di $B$, quindi $B$ è simmetrica. Questo dimostra il punto 1.

Sia $B$ alternante. Ora $\langle Jv, Jv \rangle = B(v, Jv) = -B(Jv, v) = -\overline{\lambda}\langle v, v \rangle$, quindi $\lambda < 0$. Dopo un cambio di scala si ha $J^2 = -1$. L'antilinearità dà $Ji = -iJ$, quindi $(iJ)^2 = i(Ji)J = -i^2 J^2 = -1$. Queste sono le relazioni $i^2 = j^2 = k^2 = ijk = -1$ di $\mathbb{H}$. Ogni $\rho(g)$ commuta con $i$ e con $J$, quindi è $\mathbb{H}$-lineare.
:::

Quindi $\psi$ di $Q_8$, che ha tipo quaternionico, ammette una forma invariante alternante. È la forma $\delta$ qui sopra. Per le matrici $\sigma$, l'applicazione $J(z_1, z_2) = (-\overline{z_2}, \overline{z_1})$ soddisfa $J^2 = -1$ e commuta con $\sigma(i)$, $\sigma(j)$ e $\sigma(k)$.

::: check chk:fsi-forms
1. Dimostra che la matrice identità è la matrice di una forma invariante per la rappresentazione $\rho$ di $D_4$ nella @sec:fsi-opening.
2. Dimostra che una rappresentazione di grado $1$ con carattere reale ha la forma invariante $B(u, v) = uv$.
3. Perché una rappresentazione irriducibile di tipo complesso non ammette forme bilineari invarianti non nulle?
:::
