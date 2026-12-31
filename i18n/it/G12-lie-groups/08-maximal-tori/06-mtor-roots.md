---
title: Radici
source: content/G12-lie-groups/08-maximal-tori/06-mtor-roots.md
source_hash: "40c3ef3a"
translator: agent
reviewed_by: ""
---

Un toro massimale $T$ agisce sull'algebra di Lie di $G$ con $\operatorname{Ad}$. I pesi di questa azione sono le radici. A9 le trova con l'algebra, e qui esse vengono dal gruppo.

::: definition def:mtor-roots (Radici) {lean="none: the definition uses the adjoint representation of a Lie group, which Mathlib does not have"}
Sia $T$ un toro massimale di un gruppo di Lie compatto connesso $G$. Per $\lambda \in X^*(T)$ sia $\mathfrak{g}_\lambda$ lo spazio dei $Z \in \mathfrak{g}_{\mathbb{C}}$ tali che $\operatorname{Ad}(t)Z = e^\lambda(t)Z$ per ogni $t \in T$. Una **radice di un gruppo di Lie compatto** $G$ rispetto a $T$ è un peso $\alpha \ne 0$ con $\mathfrak{g}_\alpha \ne 0$. L'insieme delle radici è $\Phi$.
:::

Gli operatori $\operatorname{Ad}(t)$ sono unitari rispetto a un prodotto scalare hermitiano su $\mathfrak{g}_{\mathbb{C}}$ (per il @thm:lhaa-averaging) e commutano tra loro. Per il @thm:spec-commuting esiste una base di autovettori comuni. Per ognuno di essi l'autovalore è un omomorfismo continuo $T \to U(1)$, quindi è del tipo $e^\lambda$. Lo spazio relativo a $\lambda = 0$ è costituito dagli elementi $Z$ con $[\mathfrak{t}, Z] = 0$. Le loro parti reale e immaginaria commutano con $\mathfrak{t}$ e $\mathfrak{t}$ è abeliana massimale. Quindi questo spazio è $\mathfrak{t}_{\mathbb{C}}$ e
$$ \mathfrak{g}_{\mathbb{C}} = \mathfrak{t}_{\mathbb{C}} \oplus \bigoplus_{\alpha \in \Phi} \mathfrak{g}_\alpha , \qquad [H, Z] = \alpha(H)Z \;\; \text{per } H \in \mathfrak{t}_{\mathbb{C}} , \; Z \in \mathfrak{g}_\alpha . $$ {#eq:mtor-root-spaces}
Le radici assumono valori reali su $i\mathfrak{t}$. Sia $\sigma(X + iY) = X - iY$ per $X, Y \in \mathfrak{g}$. L'applicazione $\operatorname{Ad}(t)$ commuta con $\sigma$ e $\overline{e^\alpha(t)} = e^{-\alpha}(t)$. Quindi $\sigma\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$ e, insieme a $\alpha$, anche $-\alpha$ è una radice.

Un elemento $t \in T$ è centrale esattamente quando $\operatorname{Ad}(t) = 1$ (@cor:gliea-center). Poiché $Z(G) \subseteq T$ per il @cor:mtor-center, le radici determinano il centro:
$$ Z(G) = \{ t \in T : e^\alpha(t) = 1 \text{ per ogni } \alpha \in \Phi \} . $$ {#eq:mtor-center-roots}

::: example ex:mtor-su3-roots (Gruppi unitari)
Sia $G = U(n)$, quindi $\mathfrak{g}_{\mathbb{C}} = M(n, \mathbb{C})$ (@eq:gliea-skew-hermitian). Sia $E_{jk}$ la matrice con uno $1$ in posizione $(j, k)$ e zeri altrove. Per $t = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$ si ha $tE_{jk}t^{-1} = e^{i(\theta_j - \theta_k)}E_{jk}$. Quindi le radici sono le differenze $\theta_j - \theta_k$ con $j \ne k$. Sono $n(n - 1)$. Lo stesso vale per $SU(n)$, dove $\mathfrak{g}_{\mathbb{C}}$ è costituito dalle matrici di traccia $0$. Per $SU(3)$ ci sono sei radici (@fig:mtor-roots), e $\dim SU(3) = 2 + 6$.
:::

::: figure fig:mtor-roots {fig=g12-mtor-roots width=1.0}
Le radici di $SU(3)$, $Sp(2)$ e $SO(4)$. Ognuna coppia $\pm\alpha$ appartiene a un sottogruppo che è un'immagine di $SU(2)$. Ci sono quindi tre, quattro e due questi sottogruppi. Le due coppie di $SO(4)$ sono ortogonali, e i loro sottogruppi commutano tra loro.
:::

## Le radici di A9

A9 studia algebre di Lie complesse semisemplici. Un gruppo compatto può avere un centro di dimensione positiva, come $U(n)$. Quindi lo separiamo. Per il @thm:lhaa-compact-algebra
$$ \mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s} , \qquad \mathfrak{s} = [\mathfrak{g}, \mathfrak{g}] , $$ {#eq:mtor-split}
dove $\mathfrak{z}$ è il centro di $\mathfrak{g}$, e la forma di Killing dell'ideale $\mathfrak{s}$ è definita negativa.

::: proposition prop:mtor-roots-a9 (Confronto con le radici di A9) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $G$ un gruppo di Lie compatto connesso con $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$ come nell'@eq:mtor-split.

1. $G$ è un toro esattamente quando $\mathfrak{s} = 0$, e esattamente quando $\Phi$ è vuoto.
2. Sia $\mathfrak{s} \ne 0$. Allora $\mathfrak{s}_{\mathbb{C}}$ è semisemplice, $\mathfrak{t} = \mathfrak{z} \oplus \mathfrak{t}_{\mathfrak{s}}$ con $\mathfrak{t}_{\mathfrak{s}} = \mathfrak{t} \cap \mathfrak{s}$, e $(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$ è una [[toral-subalgebra|sottoalgebra torale]] massimale di $\mathfrak{s}_{\mathbb{C}}$. Ognuna radice di $G$ è $0$ su $\mathfrak{z}$. La restrizione a $(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$ è una biiezione da $\Phi$ alle radici di $\mathfrak{s}_{\mathbb{C}}$ nel senso della @def:rtsp-root, e gli spazi delle radici coincidono.
3. Ognuno $\mathfrak{g}_\alpha$ ha dimensione $1$, i soli multipli di $\alpha$ in $\Phi$ sono $\pm\alpha$, e $\dim G = \dim T + |\Phi|$.
:::

::: proof
*Parte 1.* Se $\mathfrak{s} = 0$, allora $\mathfrak{g}$ è abeliana, quindi $G$ è abeliana per il @cor:gliea-center e è un toro. Se $G$ è un toro, allora $T = G$ e $\Phi$ è vuoto per l'@eq:mtor-root-spaces. Se $\Phi$ è vuoto, allora $\mathfrak{g} = \mathfrak{t}$ è abeliana e $\mathfrak{s} = 0$.

*Parte 2.* La forma di Killing di $\mathfrak{s}_{\mathbb{C}}$ è l'estensione bilineare complessa di quella di $\mathfrak{s}$, quindi è non degenere. Per il @thm:kill-cartan-semisimple $\mathfrak{s}_{\mathbb{C}}$ è semisemplice. La sottoalgebra $\mathfrak{t} + \mathfrak{z}$ è abeliana, quindi $\mathfrak{z} \subseteq \mathfrak{t}$. Se $H = Z + S \in \mathfrak{t}$ con $Z \in \mathfrak{z}$ e $S \in \mathfrak{s}$, allora $S = H - Z \in \mathfrak{t}$. Quindi $\mathfrak{t} = \mathfrak{z} \oplus \mathfrak{t}_{\mathfrak{s}}$.

Per l'@eq:mtor-root-spaces gli elementi di $\mathfrak{t}_{\mathfrak{s}}$ agiscono su $\mathfrak{s}_{\mathbb{C}}$ con operatori diagonalizzabili, e commutano tra loro. Quindi $(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$ è torale (@prop:rtsp-commuting-toral). Una sottoalgebra torale più grande è abeliana (@prop:rtsp-toral-abelian), quindi commuta con $\mathfrak{t}_{\mathfrak{s}}$ e anche con $\mathfrak{z}$. Per l'@eq:mtor-root-spaces essa è contenuta in $\mathfrak{t}_{\mathbb{C}} \cap \mathfrak{s}_{\mathbb{C}} = (\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$. Quindi questa è massimale.

Sia $Z \in \mathfrak{g}_\alpha$ con $\alpha \in \Phi$. Poiché $[\mathfrak{z}, Z] = 0$, la radice $\alpha$ è $0$ su $\mathfrak{z}$. Quindi non è $0$ su $\mathfrak{t}_{\mathfrak{s}}$, e radici diverse hanno restrizioni diverse. Scegli $H \in \mathfrak{t}$ con $\alpha(H) \ne 0$. Allora $Z = \alpha(H)^{-1}[H, Z] \in \mathfrak{s}_{\mathbb{C}}$. Quindi la decomposizione @eq:mtor-root-spaces, ristretta a $\mathfrak{s}_{\mathbb{C}}$, è la decomposizione della @prop:rtsp-decomposition.

*Parte 3.* Questo segue dal @thm:rtsp-dim-one e dal conteggio delle dimensioni nell'@eq:mtor-root-spaces.
:::

## Il gruppo $SU(2)$ di una radice

Fissa un prodotto scalare su $\mathfrak{g}$ invariante rispetto ad $\operatorname{Ad}(G)$, e sia $B$ la sua estensione bilineare complessa a $\mathfrak{g}_{\mathbb{C}}$. Quindi $B([X, Y], Z) = -B(Y, [X, Z])$. Su $i\mathfrak{t}$ la forma $B$ è definita negativa. Quindi lì usiamo
$$ (H, H') = -B(H, H') , $$ {#eq:mtor-form}
che è un prodotto scalare, e $W$ lo conserva. Per $\alpha \in \Phi$ sia $H_\alpha \in i\mathfrak{t}$ l'elemento tale che $(H_\alpha, H) = \alpha(H)$ per ogni $H \in i\mathfrak{t}$. La [coradice]{.idx} di $\alpha$ e il riflesso di $\alpha$ sono
$$ \alpha^\vee = \frac{2H_\alpha}{(H_\alpha, H_\alpha)} , \qquad s_\alpha(H) = H - \alpha(H)\alpha^\vee . $$ {#eq:mtor-coroot}
Quindi $\alpha(\alpha^\vee) = 2$, e $s_\alpha$ è il riflesso ortogonale nell'iperpiano $\alpha = 0$.

::: theorem thm:mtor-su2-root (L'omomorfismo $SU(2) \to G$ di una radice) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $\alpha \in \Phi$.

1. Esiste un $E \in \mathfrak{g}_\alpha$ tale che $F = -\sigma E$ soddisfa $[E, F] = \alpha^\vee$. Quindi $[\alpha^\vee, E] = 2E$ e $[\alpha^\vee, F] = -2F$.
2. Esiste un omomorfismo di gruppi di Lie $\varphi_\alpha \colon SU(2) \to G$ la cui derivata, estesa a $\mathfrak{sl}(2, \mathbb{C})$, manda le matrici $H, E, F$ dell'@eq:lgp-sl2-brackets in $\alpha^\vee, E, F$. soddisfa
$$ \varphi_\alpha(d(t)) = \exp(it\alpha^\vee) . $$ {#eq:mtor-phi-torus}
   Quindi $\alpha^\vee \in X_*(T)$.
3. Per $J$ come nell'@eq:mtor-j l'elemento $n_\alpha = \varphi_\alpha(J)$ appartiene a $N(T)$, e la sua classe in $W$ agisce su $i\mathfrak{t}$ come $s_\alpha$.
4. Per $\beta \in \Phi$ il numero $\beta(\alpha^\vee)$ è un intero, e $s_\alpha\beta = \beta - \beta(\alpha^\vee)\alpha$ è una radice.
:::

::: proof
*Parte 1.* Sia $E = Y + iZ \ne 0$ un elemento di $\mathfrak{g}_\alpha$ con $Y, Z \in \mathfrak{g}$. Allora $\sigma E = Y - iZ \in \mathfrak{g}_{-\alpha}$ e $c = B(E, \sigma E) = \langle Y, Y \rangle + \langle Z, Z \rangle > 0$. L'elemento $D = [E, \sigma E]$ commuta con $\mathfrak{t}$, quindi appartiene a $\mathfrak{t}_{\mathbb{C}}$. Inoltre $\sigma D = [\sigma E, E] = -D$, quindi $D \in i\mathfrak{t}$. Per $H \in i\mathfrak{t}$
$$ B(H, [E, \sigma E]) = -B([E, H], \sigma E) = \alpha(H)B(E, \sigma E) = c\,\alpha(H) . $$
Quindi $(H, D) = -c\,\alpha(H)$, il che significa che $D = -cH_\alpha$. Ponendo $F = -\sigma E$ ottieni $[E, F] = cH_\alpha$ con $c > 0$. Moltiplicando $E$ per un numero reale $r$, anche $c$ viene moltiplicato per $r^2$. Così si può raggiungere il valore $c = 2/(H_\alpha, H_\alpha)$. Le altre due parentesi valgono perché $\pm\alpha(\alpha^\vee) = \pm2$.

*Parte 2.* Per la parte 1 esiste un omomorfismo $\psi \colon \mathfrak{sl}(2, \mathbb{C}) \to \mathfrak{g}_{\mathbb{C}}$ di algebre di Lie complesse con questi valori. Una base di $\mathfrak{su}(2)$ è $iH$, $E - F$, $i(E + F)$, con le matrici standard. Le loro immagini sono
$$ i\alpha^\vee \in \mathfrak{t} , \qquad E + \sigma E = 2Y \in \mathfrak{g} , \qquad i(E - \sigma E) = -2Z \in \mathfrak{g} . $$
Quindi $\psi$ applicazione $\mathfrak{su}(2)$ in $\mathfrak{g}$. Poiché $SU(2) \cong S^3$ è semplicemente connesso, il @thm:lcor-integrate fornisce $\varphi_\alpha$. Ora $d(t) = \exp(itH)$ viene mandato in $\exp(it\alpha^\vee)$. Per $t = 2\pi$ ottieni $\varphi_\alpha(I) = e$, quindi $\alpha^\vee \in X_*(T)$.

*Parte 3.* Le potenze della matrice $J$ sono $J^2 = -I$, $J^3 = -J$, quindi $\exp(sJ) = \cos s\,I + \sin s\,J$ e $J = \exp(\frac\pi2J)$. Inoltre $J = E - F$. Quindi $n_\alpha = \exp\big( \frac\pi2(E - F) \big)$ in $G$. Sia $H \in i\mathfrak{t}$ con $\alpha(H) = 0$. Allora $H$ commuta con $E$ e $F$, quindi $\operatorname{Ad}(n_\alpha)H = H$. In $SU(2)$ si ha $J\operatorname{diag}(1, -1)J^{-1} = -\operatorname{diag}(1, -1)$, quindi $\operatorname{Ad}(n_\alpha)\alpha^\vee = -\alpha^\vee$. Questi $H$ e $\alpha^\vee$ generano $i\mathfrak{t}$, e $s_\alpha$ assume gli stessi valori su di essi. Quindi $\operatorname{Ad}(n_\alpha) = s_\alpha$ su $i\mathfrak{t}$. In particolare $\operatorname{Ad}(n_\alpha)\mathfrak{t} = \mathfrak{t}$ e $n_\alpha \in N(T)$.

*Parte 4.* Si ha $\beta \in X^*(T)$ e $\alpha^\vee \in X_*(T)$, quindi $\beta(\alpha^\vee)$ è un intero. Per $n \in N(T)$ con classe $w$, l'applicazione $\operatorname{Ad}(n)$ manda $\mathfrak{g}_\beta$ in $\mathfrak{g}_{w\beta}$. Quindi $W$ permuta le radici. Infine $(s_\alpha\beta)(H) = \beta(s_\alpha H) = \beta(H) - \alpha(H)\beta(\alpha^\vee)$.
:::

La coradice non dipende dal prodotto scalare: appartiene alla retta $[\mathfrak{g}_\alpha, \mathfrak{g}_{-\alpha}]$, e $\alpha(\alpha^\vee) = 2$. Quindi è l'elemento $h_\alpha$ di A9.

Esiste un secondo modo per vedere la parte 4. Il gruppo $SU(2)$ agisce su $\mathfrak{g}_{\mathbb{C}}$ con $\operatorname{Ad} \circ \varphi_\alpha$, e $d(t)$ agisce su $\mathfrak{g}_\beta$ con $e^{i\beta(\alpha^\vee)t}$. Quindi $\beta(\alpha^\vee)$ è un peso di qualche $V_m$ (@thm:sutw-irreducible). I pesi di $V_m$ sono interi e sono simmetrici rispetto a $0$. Ciò fornisce le stringhe di radici di A9.

::: example ex:mtor-coroots (Due verifiche del fattore)
*$U(n)$.* Per $\alpha = \theta_j - \theta_k$ prendi $E = E_{jk}$. Allora $\sigma E = -E_{kj}$, poiché $\sigma Z = -Z^*$. Quindi $F = E_{kj}$ e $\alpha^\vee = E_{jj} - E_{kk}$. L'applicazione $\varphi_\alpha$ inserisce una matrice di $SU(2)$ nelle righe e colonne $j, k$. È iniettiva, e $n_\alpha$ scambia le componenti $j$ e $k$ degli elementi di $T$.

*$SO(3)$.* Siano $X_1, X_2, X_3$ la base di $\mathfrak{so}(3)$ con $[X_1, X_2] = X_3$ e le sue immagini cicliche, quindi $\exp(sX_3)$ è la rotazione di angolo $s$ attorno all'asse $z$. Allora $H_1 = -iX_3$ è un elemento di base di $X_*(T)$, poiché $\exp(2\pi iH_1) = \exp(2\pi X_3) = e$. L'elemento $E = X_1 - iX_2$ soddisfa $[X_3, E] = X_2 + iX_1 = iE$, quindi $[H_1, E] = E$. Quindi la radice $\alpha$ ha $\alpha(H_1) = 1$, e $\alpha^\vee = 2H_1$. Quindi $\varphi_\alpha(d(t)) = \exp(2tX_3)$ è la rotazione di angolo $2t$. L'applicazione $\varphi_\alpha$ è il rivestimento doppio del @thm:lgp-su2-so3, con nucleo $\{\pm I\}$. La coradice non è un elemento di base di $X_*(T)$, ma è il doppio di un elemento di base.
:::

::: check chk:mtor-roots
1. Dimostra che $\Phi$ genera $i\mathfrak{t}^*$ esattamente quando il centro di $G$ è finito.
2. I gruppi $SU(2)$ e $SO(3)$ hanno la stessa algebra di Lie. Confronta la radice $\alpha$ con un elemento di base di $X^*(T)$ in tutti e due i casi.
3. Calcola $n_\alpha^2$ per $U(2)$ e per $SO(3)$.
:::
