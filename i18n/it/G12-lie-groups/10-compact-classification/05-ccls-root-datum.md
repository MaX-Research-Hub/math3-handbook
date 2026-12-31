---
title: Il datum delle radici
source: content/G12-lie-groups/10-compact-classification/05-ccls-root-datum.md
source_hash: "8820fc17"
translator: agent
reviewed_by: ""
---

Nella Sezione 10.1 le coradici di $SO(4)$ e di $SO(3) \times SU(2)$ erano gli stessi vettori, ma avevano posizioni diverse nel reticolo. Ora raccogliamo i reticoli, le radici e le coradici in un unico oggetto. È definito usando solo interi e insiemi finiti.

::: definition def:ccls-root-datum (Datum delle radici)
Siano $X$ e $X^\vee$ gruppi abeliani liberi di rango finito. Sia $\langle\ , \ \rangle \colon X \times X^\vee \to \mathbb{Z}$ un'applicazione bilineare che rende ognuno di essi il duello dell'altro. Siano $\Phi \subseteq X$ e $\Phi^\vee \subseteq X^\vee$ insiemi finiti con una biiezione $\alpha \mapsto \alpha^\vee$. Allora $(X, \Phi, X^\vee, \Phi^\vee)$ è un datum delle radici se per ogni $\alpha \in \Phi$:

1. $\langle\alpha, \alpha^\vee\rangle = 2$;
2. $x \mapsto x - \langle x, \alpha^\vee\rangle\alpha$ manda $\Phi$ in $\Phi$, e $y \mapsto y - \langle\alpha, y\rangle\alpha^\vee$ manda $\Phi^\vee$ in $\Phi^\vee$;
3. gli unici multipli razionali di $\alpha$ in $\Phi$ sono $\pm\alpha$.

Sia $T$ un toro massimale di un gruppo di Lie compatto connesso $G$. Il **datum delle radici di un gruppo compatto** $G$ rispetto a $T$ è $(X^*(T), \Phi, X_*(T), \Phi^\vee)$, dove $\Phi^\vee$ è l'insieme delle coradici.
:::

::: lean def:ccls-root-datum
:::

Un isomorfismo da $(X, \Phi, X^\vee, \Phi^\vee)$ a $(X_1, \Phi_1, X_1^\vee, \Phi_1^\vee)$ è un isomorfismo di gruppi $f \colon X^\vee \to X_1^\vee$ con la seguente proprietà. Sia $f_* \colon X \to X_1$ l'applicazione tale che $\langle f_*\lambda, f(y)\rangle = \langle\lambda, y\rangle$. Allora $f_*\Phi = \Phi_1$, e $f(\alpha^\vee) = (f_*\alpha)^\vee$ per ogni $\alpha \in \Phi$.

::: proposition prop:ccls-datum-of-group (Il datum di un gruppo) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Siano $G$ e $G_1$ gruppi di Lie compatti connessi con tori massimali $T$ e $T_1$.

1. $(X^*(T), \Phi, X_*(T), \Phi^\vee)$ è un datum delle radici.
2. Sia $\phi \colon G \to G_1$ un isomorfismo con $\phi(T) = T_1$. Allora la sua derivata su $i\mathfrak{t}$ induce un isomorfismo tra i datum delle radici. In particolare il datum non dipende da $T$, a meno di isomorfismo.
:::

::: proof
*Parte 1.* I due reticoli sono duali tra loro per l'@eq:mtor-lattices. Le coradici sono cocomeritteri, $\alpha(\alpha^\vee) = 2$, e le riflessioni della condizione 2 sono le azioni di $s_\alpha \in W$ su $i\mathfrak{t}^*$ e su $i\mathfrak{t}$ (@thm:mtor-su2-root). Un elemento di $W$ permuta le radici, e quindi anche le coradici. La condizione 3 è la @prop:mtor-roots-a9, e dà $\alpha^\vee \ne \beta^\vee$ per $\alpha \ne \beta$.

*Parte 2.* L'applicazione $d\phi$ porta il nucleo di $H \mapsto \exp(2\pi iH)$ in quello di $T_1$, e gli spazi delle radici negli spazi delle radici. La coradice $\alpha^\vee$ è l'elemento di $[\mathfrak{g}_\alpha, \mathfrak{g}_{-\alpha}]$ con $\alpha(\alpha^\vee) = 2$. Quindi $d\phi$ conserva anche le coradici. Due tori massimali di $G$ sono coniugati (@thm:mtor-conjugacy), e una coniugazione è un isomorfismo.
:::

Ci serve un fatto sui datum delle radici astratti.

::: lemma lem:ccls-datum-space (Radici in un datum di radici) {lean="none: the proof is long and is left to a later pass"}
Sia $(X, \Phi, X^\vee, \Phi^\vee)$ un datum di radici con $\Phi \ne \emptyset$. Allora $\Phi$ è un sistema di radici nel suo span reale $E$, e i $\langle\beta, \alpha^\vee\rangle$ sono i suoi interi. Lo spazio $V = X^\vee \otimes \mathbb{R}$ è la somma diretta di $V_0 = \{v : \langle\alpha, v\rangle = 0 \text{ per ogni } \alpha \in \Phi\}$ e dello span $V_1$ di $\Phi^\vee$.
:::

::: proof
Le riflessioni $s_\alpha$ mandano $E$ in sé e permutano l'insieme finito $\Phi$, che genera $E$. Quindi generano un gruppo finito. La media di un prodotto scalare su questo gruppo è un prodotto scalare su $E$ preservato da tutte le $s_\alpha$. Poiché $s_\alpha\alpha = -\alpha$ e $s_\alpha$ è l'identità su un iperpiano, è la riflessione ortogonale. Quindi $\langle\beta, \alpha^\vee\rangle = 2(\beta, \alpha)/(\alpha, \alpha)$, e $\Phi$ è un sistema di radici (@def:rsys-root-system).

Per una base $\{\alpha_1, \dots, \alpha_\ell\}$ la matrice $(\langle\alpha_i, \alpha_j^\vee\rangle)$ ha determinante $\ne 0$ (@prop:dynk-det). Quindi $\dim V_1 \ge \dim E$. Su $E$ la funzione $\langle\,\cdot\,, \alpha^\vee\rangle$ determina $\alpha$, quindi anche $\Phi^\vee$ soddisfa la condizione 3. Quindi possiamo scambiare $\Phi$ e $\Phi^\vee$, e ottenere $\dim V_1 = \dim E$. Quindi $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ è una base di $V_1$. Un elemento di $V_0 \cap V_1$ è $0$ per lo stesso determinante. E $\dim V_0 = \dim V - \dim E$.
:::

::: pitfall pit:ccls-coroots-needed (Le radici non determinano le coradici)
Per un gruppo semisemplice il reticolo $X$ con le radici determina il datum. In generale non è così. La radice di $U(2)$ è $\alpha = (1, -1) \in \mathbb{Z}^2$, e la radice di $SO(3) \times U(1)$ è $(1, 0) \in \mathbb{Z}^2$. In tutti e due i casi $\alpha$ fa parte di una base di $X$, quindi un isomorfismo di reticoli porta una coppia $(X, \Phi)$ nell'altra. Ma la coradice di $U(2)$ è $(1, -1)$, che fa parte di una base di $X^\vee$. La coradice di $SO(3) \times U(1)$ è $(2, 0)$, che non lo fa.
:::

## I gruppi classici e la dualità

Per i gruppi classici i reticoli sono $\mathbb{Z}^n$, tranne per $SU(n)$. La tabella segue dalla @prop:mtor-classical e dall'@ex:ccls-classical-pi1, con $j < k$.

| Gruppo | $X$ | Radici | $X^\vee$ | Coradici |
|---|---|---|---|---|
| $U(n)$ | $\mathbb{Z}^n$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ | $\mathbb{Z}^n$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ |
| $SU(n)$ | $\mathbb{Z}^n/\mathbb{Z}(1, \dots, 1)$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ | $\{m \in \mathbb{Z}^n : \sum m_j = 0\}$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ |
| $SO(2n + 1)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm\mathbf{e}_j$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm2\mathbf{e}_j$ |
| $Sp(n)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm2\mathbf{e}_j$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm\mathbf{e}_j$ |
| $SO(2n)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$ |

Le righe di $SO(2n + 1)$ e $Sp(n)$ differiscono per uno scambio delle due metà. La definizione di un datum delle radici consente questo scambio in generale.

::: definition def:ccls-dual-datum (Datum delle radici duale)
Il **datum duale di un gruppo compatto** con datum delle radici $(X, \Phi, X^\vee, \Phi^\vee)$ è $(X^\vee, \Phi^\vee, X, \Phi)$.
:::

::: lean def:ccls-dual-datum
:::

Quindi il datum di $Sp(n)$ è il duale del datum di $SO(2n + 1)$. I datum di $U(n)$ e $SO(2n)$ sono duali di se stessi. La @fig:ccls-dual mostra il caso $n = 2$.

::: figure fig:ccls-dual {fig=g12-ccls-dual width=1.0}
Datum delle radici nel piano, con tutti i punti del reticolo $\mathbb{Z}^2$. A sinistra: radici e coradici di $SO(5)$. A destra: radici e coradici di $Sp(2)$. Le radici di un gruppo sono le coradici dell'altro.
:::

::: proposition prop:ccls-dual-invariants (La dualità scambia il centro e il gruppo fondamentale) {lean="none: the proof needs the center and the fundamental group from the roots, which this library has not stated yet"}
Siano $G$ e $G^\vee$ gruppi di Lie compatti connessi i cui datum delle radici sono duali tra loro. Allora $Z(G^\vee) \cong \operatorname{Hom}(\pi_1(G), U(1))$ e $Z(G) \cong \operatorname{Hom}(\pi_1(G^\vee), U(1))$. Quindi $G$ è semplicemente connesso esattamente quando $G^\vee$ ha centro banale.
:::

::: proof
Per il @thm:ccls-center si ha $Z(G^\vee) \cong \operatorname{Hom}(X^\vee/\mathbb{Z}\Phi^\vee, U(1))$, e $X^\vee/\mathbb{Z}\Phi^\vee \cong \pi_1(G)$ per il @thm:ccls-fundamental-group. La seconda affermazione è la prima applicata a $G^\vee$. Un gruppo abeliano finitamente generato $A \ne 0$ ammette un omomorfismo non banale in $U(1)$, perché è somma di gruppi ciclici.
:::

Ad esempio $Sp(n)$ è semplicemente connesso, e il suo partner duale $SO(2n + 1)$ ha centro banale. Il gruppo $Sp(2) \cong \mathrm{Spin}(5)$ e il suo partner $SO(5)$ hanno la stessa algebra di Lie. Per $n \ge 3$ i partner hanno algebre di Lie diverse.

::: check chk:ccls-root-datum
1. Scrivi il datum delle radici di $SU(2)$ e di $SO(3)$, con $X = X^\vee = \mathbb{Z}$. Sono duali tra loro?
2. Qual è il datum delle radici di un toro di dimensione $r$?
3. Quale condizione della @def:ccls-root-datum esclude l'insieme $\{\pm1, \pm2\} \subset \mathbb{Z}$ come insieme di radici?
4. Quale gruppo compatto ha un datum delle radici duale a quello di $SO(3) \times SO(3)$?
:::
