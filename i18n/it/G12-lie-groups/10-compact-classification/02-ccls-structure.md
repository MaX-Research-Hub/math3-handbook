---
title: La struttura dei gruppi compatti connessi
source: content/G12-lie-groups/10-compact-classification/02-ccls-structure.md
source_hash: "5842ab82"
translator: agent
reviewed_by: ""
---

Il gruppo $U(2)$ non è un prodotto di un toro e $SU(2)$, ma ci è quasi. Ogni matrice unitaria è $zk$ con uno scalare $z$ e $k \in SU(2)$, e solo le coppie $(z, k)$ e $(-z, -k)$ danno la stessa matrice. Quindi $U(2) = (U(1) \times SU(2))/\{\pm(1, I)\}$. Questa sezione dimostra che ogni gruppo compatto connesso ha una forma di questo tipo. Il passo centrale è il teorema di Weyl: se l'algebra di Lie di un gruppo compatto connesso ha centro $0$, allora il gruppo di rivestimento universale è compatto.

## Due lemmi

::: lemma lem:ccls-pi1-generated (Gruppi fondamentali finitamente generati) {lean="none: Mathlib has the fundamental group of a space, but not this result for compact manifolds"}
Sia $M$ una varietà compatta connessa. Allora il gruppo $\pi_1(M)$ è finitamente generato.
:::

::: proof
Sia $p \colon \widetilde M \to M$ il rivestimento universale e sia $\Gamma \cong \pi_1(M)$ il suo gruppo delle trasformazioni di deck. Permuta transitivamente i punti di ogni fibra (@thm:covr-deck-group). Ogni punto di $\widetilde M$ ha un intorno aperto di chiusura compatta. Le immagini di questi intorni sono aperti e coprono $M$, quindi un numero finito di essi lo fa. Sia $U$ l'unione di questi finiti intorni. Allora $\overline U$ è compatto, $p(U) = M$, e gli insiemi $\gamma U$ con $\gamma \in \Gamma$ coprono $\widetilde M$. Sia $S = \{\gamma \in \Gamma : \gamma U \cap U \ne \varnothing\}$.

*$S$ è finito.* Supponi che esistano infiniti $\gamma_n \in S$ distinti. Scegli $x_n \in U$ con $\gamma_nx_n \in U$. Dopo aver estratto una sottosuccessione, $x_n \to x$ e $\gamma_nx_n \to y$ in $\overline U$. Poiché $p(\gamma_nx_n) = p(x_n)$, ottieni $p(x) = p(y)$, quindi $y = \delta x$ con un $\delta \in \Gamma$. Sia $V$ un intorno aperto di $x$ su cui $p$ è iniettiva. Per $n$ abbastanza grande i punti $x_n$ e $\delta^{-1}\gamma_nx_n$ sono tutti e due in $V$, e $p$ assume su di essi lo stesso valore. Quindi $\delta^{-1}\gamma_nx_n = x_n$. Una trasformazione di deck con un punto fisso è l'identità, quindi $\gamma_n = \delta$ per ogni $n$ abbastanza grande. Questa è e questa è e questa è una contraddizione.

*$S$ genera $\Gamma$.* Sia $\Gamma'$ il sottogruppo generato da $S$. Gli insiemi aperti $\bigcup_{\gamma \in \Gamma'}\gamma U$ e $\bigcup_{\gamma \notin \Gamma'}\gamma U$ coprono $\widetilde M$. Se avessero un punto in comune, allora $\gamma'u = \gamma u'$ con $\gamma' \in \Gamma'$, $\gamma \notin \Gamma'$ e $u, u' \in U$. Allora $\gamma'^{-1}\gamma \in S$, quindi $\gamma \in \Gamma'$, e questa è e questa è una contraddizione. Quindi i due insiemi sono disgiunti. Poiché $\widetilde M$ è connesso e il primo insieme non è vuoto, il secondo è vuoto. Quindi $\Gamma' = \Gamma$.
:::

Per il secondo lemma sia $T$ un toro massimale di un gruppo compatto connesso $G$. Sia $\mathbb{Z}\Phi \subseteq X^*(T)$ il reticolo generato dalle radici, e
$$ P = \{ \lambda \in i\mathfrak{t}^* : \lambda(\alpha^\vee) \in \mathbb{Z} \text{ per ogni } \alpha \in \Phi \} . $$ {#eq:ccls-weight-lattice}
Se $\mathfrak{g}$ ha centro $0$, allora $\Phi$ è il sistema di radici di $\mathfrak{g}_{\mathbb{C}}$ (@prop:mtor-roots-a9), e $P$ è il suo reticolo dei pesi (@def:hwm-weight-lattice).

::: lemma lem:ccls-center-bound (Il centro e i reticoli) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $G$ un gruppo di Lie compatto connesso con un toro massimale $T$.

1. $Z(G)$ è isomorfo al gruppo $\operatorname{Hom}(X^*(T)/\mathbb{Z}\Phi, U(1))$.
2. $\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$. Se $\mathfrak{g}$ ha centro $0$, allora $\mathbb{Z}\Phi$ ha indice finito in $P$, e $|Z(G)|$ è l'indice di $\mathbb{Z}\Phi$ in $X^*(T)$. Quindi $|Z(G)| \le [P : \mathbb{Z}\Phi]$.
:::

::: proof
*Parte 1.* Un elemento $t \in T$ dà l'omomorfismo $\lambda \mapsto e^\lambda(t)$ da $X^*(T)$ a $U(1)$. Per $T = U(1)^r$ si ha $X^*(T) \cong \mathbb{Z}^r$, e $t = (t_1, \dots, t_r)$ va nell'omomorfismo che assume i valori $t_1, \dots, t_r$ sulla base. Si ottiene quindi un isomorfismo da $T$ a $\operatorname{Hom}(X^*(T), U(1))$. Per l'@eq:mtor-center-roots $t$ è centrale esattamente quando $e^\alpha(t) = 1$ per ogni $\alpha \in \Phi$. Questo significa che l'omomorfismo di $t$ vale $1$ su $\mathbb{Z}\Phi$. Questi omomorfismi sono gli omomorfismi del quoziente $X^*(T)/\mathbb{Z}\Phi$.

*Parte 2.* Per definizione le radici sono elementi di $X^*(T)$. Per il @thm:mtor-su2-root ogni $\alpha^\vee$ sta in $X_*(T)$, e gli elementi di $X^*(T)$ hanno valori interi su $X_*(T)$. Quindi $X^*(T) \subseteq P$. Se $\mathfrak{g}$ ha centro $0$, l'indice è finito per la @prop:hwm-index. Un gruppo abeliano finito $A$ è somma di gruppi ciclici, quindi $\operatorname{Hom}(A, U(1))$ ha $|A|$ elementi.
:::

## Il teorema di Weyl sui rivestimenti finiti

::: theorem thm:ccls-weyl-finite (Teorema di Weyl sul rivestimento universale) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie compatto connesso la cui algebra di Lie ha centro $0$. Allora $\pi_1(G)$ e $Z(G)$ sono finiti, e il gruppo di rivestimento universale $\widetilde G$ è compatto.
:::

::: proof
La limitazione nel @lem:ccls-center-bound vale per ogni gruppo compatto connesso con algebra $\mathfrak{g}$. Se $\pi_1(G)$ fosse infinito, esisterebbero gruppi di questo tipo con centri di dimensione arbitraria.

Sia $\Gamma \subseteq \widetilde G$ il nucleo del rivestimento $\widetilde G \to G$. È un sottogruppo centrale discreto e isomorfo a $\pi_1(G)$ (@thm:lcor-universal-cover-group). Per il @lem:ccls-pi1-generated il gruppo abeliano $\Gamma$ è finitamente generato. Quindi è somma finita di gruppi ciclici (@thm:snf-structure). Supponi che $\Gamma$ sia infinito. Allora uno dei gruppi ciclici è $\mathbb{Z}$, quindi per ogni $m \ge 1$ esiste un sottogruppo $\Gamma_m \subseteq \Gamma$ di indice $m$. Il gruppo $G_m = \widetilde G/\Gamma_m$ è un gruppo di Lie connesso con algebra di Lie $\mathfrak{g}$, e $G_m \to G$ è un rivestimento a $m$ falde. Uno spazio con un'applicazione di rivestimento a falde finite su uno spazio compatto è compatto. Quindi $G_m$ è compatto, e il suo centro contiene $\Gamma/\Gamma_m$ con $m$ elementi.

Fissa una sottoalgebra abeliana massimale $\mathfrak{t}$ di $\mathfrak{g}$. Per la @prop:mtor-maximal essa è l'algebra di Lie di un toro massimale in ogni $G_m$. Le radici,acoroot e $P$ dipendono solo da $\mathfrak{t} \subseteq \mathfrak{g}$, quindi il numero $[P : \mathbb{Z}\Phi]$ è lo stesso per ogni $m$. Per il @lem:ccls-center-bound ottieni $m \le [P : \mathbb{Z}\Phi]$ per ogni $m$. Questa è e questa è e questa è una contraddizione. Quindi $\Gamma$ è finito, e $\widetilde G$ è compatto perché riveste $G$ con $|\Gamma|$ falde. Il centro di $G$ è finito per il @lem:ccls-center-bound.
:::

Per $U(1)$ il teorema non vale: il suo gruppo di rivestimento universale è $\mathbb{R}$. Quindi il centro deve essere $0$.

## Il teorema strutturale

::: theorem thm:ccls-structure (Struttura dei gruppi compatti connessi) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie compatto connesso, con $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$ come nell'@eq:mtor-split. Sia $A$ la componente dell'identità di $Z(G)$ e $\widetilde S$ il gruppo di Lie semplicemente connesso con algebra di Lie $\mathfrak{s}$.

1. $A$ è un toro con algebra di Lie $\mathfrak{z}$, e $\widetilde S$ è compatto.
2. Sia $p \colon \widetilde S \to G$ l'omomorfismo con derivata $\mathfrak{s} \subseteq \mathfrak{g}$. L'applicazione $m \colon A \times \widetilde S \to G$, $m(a, k) = a\,p(k)$, è un'omomorfismo suriettivo e un'applicazione di rivestimento. Il suo nucleo $\Gamma$ è finito e centrale. Quindi
$$ G \cong (A \times \widetilde S)/\Gamma . $$ {#eq:ccls-structure}
3. $p(\widetilde S)$ è il sottogruppo dei commutatori $[G, G]$. Quindi $[G, G]$ è un sottogruppo chiuso connesso con algebra di Lie $\mathfrak{s}$, e $G = A \cdot [G, G]$.
:::

::: proof
*Parte 1.* $Z(G)$ è chiuso in $G$ e ha algebra di Lie $\mathfrak{z}$ (@cor:gliea-center). Quindi $A$ è un gruppo di Lie abeliano compatto connesso, cioè un toro. La forma di Killing di $\mathfrak{s}$ è definita negativa. Per il @thm:lhaa-compact-algebra esiste un gruppo di Lie compatto con algebra $\mathfrak{s}$, e si prende la sua componente dell'identità. La sua algebra di Lie ha centro $0$. Quindi il suo gruppo di rivestimento universale $\widetilde S$ è compatto per il @thm:ccls-weyl-finite.

*Parte 2.* L'omomorfismo $p$ esiste per il @thm:lcor-integrate. Poiché $A$ è centrale, $m$ è un omomorfismo. La sua derivata è l'applicazione $(Z, X) \mapsto Z + X$ da $\mathfrak{z} \oplus \mathfrak{s}$ a $\mathfrak{g}$, che è biiettiva. Per il @lem:lcor-covering-hom $m$ è suriettiva e un'applicazione di rivestimento con nucleo centrale discreto. Un sottogruppo discreto chiuso del gruppo compatto $A \times \widetilde S$ è finito.

*Parte 3.* Sia $K = p(\widetilde S)$. È compatto, quindi chiuso, e la sua algebra di Lie è $\mathfrak{s}$. Per la parte 2 si ha $G = AK$ con $A$ centrale, quindi $[G, G] = [K, K] \subseteq K$. Per l'altra inclusione si dimostra che $K$ è generato dai commutatori. Le immagini $\varphi_\alpha(SU(2))$ con $\alpha \in \Phi$ (@thm:mtor-su2-root) stanno in $K$. Le loro algebre di Lie generano $\mathfrak{s}$, perché gli elementi $i\alpha^\vee$ generano $\mathfrak{t}_{\mathfrak{s}}$ su $\mathbb{R}$, e gli spazi delle radici completano il resto. Sia $X_1, \dots, X_d$ una base di $\mathfrak{s}$ formata da questi elementi. L'applicazione $(t_1, \dots, t_d) \mapsto \exp(t_1X_1) \cdots \exp(t_dX_d)$ ha derivata biiettiva in $0$, quindi la sua immagine contiene un intorno di $e$ in $K$. Poiché $K$ è connesso, i sottogruppi $\varphi_\alpha(SU(2))$ generano $K$. Un elemento di $SU(2)$ è coniugato a un $d(2t)$. Con la matrice $J$ dell'@eq:mtor-j si ha $Jd(t)^{-1}J^{-1} = d(t)$, quindi $d(2t) = d(t)Jd(t)^{-1}J^{-1}$ è un commutatore. Quindi $K \subseteq [G, G]$.
:::

::: corollary cor:ccls-semisimple (Gruppi semisempici compatti) {lean="none: the proof needs the theorem of Weyl on the universal covering, which this library has not stated yet"}
Per un gruppo di Lie compatto connesso $G$ le seguenti condizioni sono equivalenti: $\mathfrak{g}$ ha centro $0$; $Z(G)$ è finito; $\pi_1(G)$ è finito; $G = [G, G]$. Un tale gruppo è detto semisemplice.
:::

::: proof
Se $\mathfrak{z} = 0$, allora il centro e $\pi_1(G)$ sono finiti per il @thm:ccls-weyl-finite, e $G = [G, G]$ per il @thm:ccls-structure. Ora sia $\mathfrak{z} \ne 0$. Allora $Z(G)$ contiene il toro $A \ne \{e\}$. Il gruppo $[G, G]$ ha dimensione minore di $G$. Inoltre $\mathfrak{z} \times \widetilde S$ è un gruppo semplicemente connesso che riveste $G$ e non è compatto. Quindi il rivestimento ha infinite falde, e $\pi_1(G)$ è infinito.
:::

Con questa convenzione il gruppo banale è semisemplice.

::: example ex:ccls-unitary-structure (I gruppi unitari)
Per $G = U(n)$ si ha $\mathfrak{z} = i\mathbb{R}I$ e $\mathfrak{s} = \mathfrak{su}(n)$. Quindi $A$ è il gruppo degli scalari, e $\widetilde S = SU(n)$. Il nucleo di $m(z, k) = zk$ è formato dalle coppie $(\zeta^{-1}, \zeta I)$ con $\zeta^n = 1$. Quindi $U(n) \cong (U(1) \times SU(n))/(\mathbb{Z}/n)$. Per $n = 2$ si vede il rivestimento nei reticoli della @fig:ccls-structure. In $i\mathfrak{t}$ si scrive $(x, y)$ per $\operatorname{diag}(x, y)$. I coratteri di $U(2)$ sono i punti di $\mathbb{Z}^2$. I coratteri di $U(1) \times SU(2)$ sono le combinazioni intere di $(1, 1)$ e $(1, -1)$. Formano un sottoreticolo di indice $2$, e $2$ è l'ordine del nucleo.
:::

::: figure fig:ccls-structure {fig=g12-ccls-structure width=1.0}
Coratteri nel piano $i\mathfrak{t}$ di $U(2)$. A sinistra: il gruppo di rivestimento universale $\mathbb{R} \times SU(2)$ ha solo i multipli della coroot $(1, -1)$, che sono i punti pieni. Al centro: $U(1) \times SU(2)$. A destra: $U(2)$, con tutti i punti di $\mathbb{Z}^2$. Più punti ci sono, più piccolo è il gruppo.
:::

::: check chk:ccls-structure
1. Scrivi $SO(4)$ nella forma dell'@eq:ccls-structure. Cosa sono $A$, $\widetilde S$ e $\Gamma$?
2. Perché @lem:ccls-pi1-generated richiede che $M$ sia compatto? Dai un esempio di superficie connessa il cui gruppo fondamentale non è finitamente generato.
3. Che cosa è $[G, G]$ per $G = U(n)$?
:::
