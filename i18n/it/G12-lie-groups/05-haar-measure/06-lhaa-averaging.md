---
title: Medie su un gruppo compatto
source: content/G12-lie-groups/05-haar-measure/06-lhaa-averaging.md
source_hash: "d19c0875"
translator: agent
reviewed_by: ""
---

Un gruppo compatto ha una misura di Haar di massa totale $1$, e è invariante da tutte e due le parti. Possiamo quindi prendere la media di una funzione sul gruppo. Per un gruppo finito si tratta di una somma finita divisa per il numero di elementi.

Sia $V$ uno spazio vettoriale reale o complesso di dimensione finita, e sia $\rho \colon G \to GL(V)$ un omomorfismo continuo. Per il @thm:gexp-continuous-smooth è liscio. Lo chiamiamo una rappresentazione di $G$ su $V$. Un sottospazio $W$ è invariante se $\rho(g)W \subseteq W$ per ogni $g \in G$. L'integrale di una funzione continua a valori in $V$ si prende coordinata per coordinata. Nel caso complesso il prodotto scalare è hermitiano.

::: theorem thm:lhaa-averaging (Il prodotto scalare invariante) {lean="none: the proof is long and is left to a later pass"}
Sia $\rho$ una rappresentazione di un gruppo di Lie compatto $G$ su $V$. Allora esiste un [[inner-product|prodotto scalare]] su $V$ tale che
$$ \langle \rho(g)v, \rho(g)w \rangle = \langle v, w \rangle \qquad \text{per ogni } g \in G , \; v, w \in V . $$
:::

::: proof
Prendi un prodotto scalare $(\ ,\ )$ su $V$ e poni
$$ \langle v, w \rangle = \int_G \big( \rho(x)v, \rho(x)w \big) \, dx . $$ {#eq:lhaa-average}
La funzione integranda è continuo sul compatto $G$. L'integrale è lineare nelle stesse posizioni di $(\ ,\ )$, e per $v \ne 0$ la funzione integranda di $\langle v, v \rangle$ è positivo dappertutto, quindi $\langle v, v \rangle > 0$. Se sostituiamo $v, w$ con $\rho(g)v, \rho(g)w$, allora $\rho(x)$ diventa $\rho(xg)$. L'integrale non cambia, perché $\mu_G$ è invariante a destra.
:::

::: corollary cor:lhaa-complete-reducibility (Riducibilità completa) {lean="none: the proof needs the invariant scalar product, which this library has not stated yet"}
Sia $\rho$ una rappresentazione di un gruppo di Lie compatto su $V$. Ogni sottospazio invariante $W$ ammette un complementare invariante. Quindi $V$ è una somma diretta di sottospazi invarianti irriducibili, cioè sottospazi diversi da $0$ che non contengono sottospazi invarianti diversi da $0$ e da se stessi.
:::

::: proof
Sia $W^\perp$ il complementare ortogonale rispetto a un prodotto scalare invariante. Se $w' \in W^\perp$ e $w \in W$, allora $\langle \rho(g)w', w \rangle = \langle w', \rho(g^{-1})w \rangle = 0$. Quindi $W^\perp$ è invariante. La seconda affermazione segue per induzione su $\dim V$.
:::

Per il gruppo $\mathbb{R}$, che non è compatto, questo non è vero. Nella rappresentazione $t \mapsto \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ la retta $\mathbb{R}\mathbf{e}_1$ è invariante e non ha un complementare invariante.

::: proposition prop:lhaa-orthogonal (Gruppi compatti di matrici) {lean="none: the proof needs the invariant scalar product, which this library has not stated yet"}
Sia $K$ un sottogruppo compatto di $GL(n, \mathbb{R})$. Esiste $A \in GL(n, \mathbb{R})$ tale che $AKA^{-1} \subseteq O(n)$. Un sottogruppo compatto di $GL(n, \mathbb{C})$ è coniugato a un sottogruppo di $U(n)$.
:::

::: proof
$K$ è chiuso, quindi è un gruppo di Lie. Un prodotto scalare invariante su $\mathbb{R}^n$ ha la forma $\langle v, w \rangle = v^{\mathsf{T}}Sw$ con $S$ simmetrico e definito positivo. Scrivi $S = A^{\mathsf{T}}A$ con $A$ invertibile. Allora $|Av|^2 = \langle v, v \rangle$, quindi per $k \in K$ si ha $|AkA^{-1}v|^2 = \langle kA^{-1}v, kA^{-1}v \rangle = \langle A^{-1}v, A^{-1}v \rangle = |v|^2$. Quindi $AkA^{-1}$ è ortogonale. Il caso complesso è analogo con $A^*$.
:::

La @fig:lhaa-average mostra la media per un gruppo di tre rotazioni. Disegniamo un prodotto scalare con la sua ellisse unità $\langle v, v \rangle = 1$.

::: figure fig:lhaa-average {fig=g12-lhaa-average width=0.62}
L'ellisse unitaria del prodotto scalare $\frac14x_1y_1 + x_2y_2$ e le sue immagini con le rotazioni di $120^\circ$ e $240^\circ$. La media dei tre prodotti scalari è $\frac58(x_1y_1 + x_2y_2)$. La sua curva unitaria è la circonferenza di raggio $\sqrt{8/5} \approx 1.265$.
:::

Anche i vettori si possono mediare. Per $v \in V$ poni $Pv = \int_G \rho(x)v \, dx$. Allora $\rho(g)Pv = Pv$ per l'invarianza a sinistra, e $Pv = v$ se tutti i $\rho(g)$ fissano $v$. Quindi $P$ è una proiezione di $V$ sul sottospazio $V^G$ dei vettori fissati da $G$. La traccia di una proiezione è la dimensione della sua immagine, quindi
$$ \int_G \operatorname{tr}\rho(x) \, dx = \dim V^G . $$ {#eq:lhaa-trace}

::: example ex:lhaa-trace (La media del quadrato della traccia)
Sia $SO(3)$ che agisce sulle matrici reali $3 \times 3$ con $\rho(g)B = gBg^{-1}$. Nella base delle matrici elementari la traccia di $\rho(g)$ è $\sum_{i,j} g_{ii}(g^{-1})_{jj} = (\operatorname{tr} g)^2$, perché $\operatorname{tr} g^{-1} = \operatorname{tr} g$. Una matrice $B$ è fissata esattamente quando commuta con tutte le rotazioni. Allora commuta con le rotazioni di $180^\circ$ attorno agli assi, quindi è diagonale, e con le rotazioni di $90^\circ$, quindi è $cI$. Quindi la media di $(\operatorname{tr} g)^2$ è $1$.
:::

## L'algebra di Lie di un gruppo compatto

La rappresentazione aggiunta di un gruppo compatto ammette un prodotto scalare invariante.

::: definition def:lhaa-compact-algebra (Algebra di Lie compatta)
Un'algebra di Lie reale $\mathfrak{g}$ di dimensione finita è un'**algebra di Lie compatta** se ammette un prodotto scalare tale che
$$ \langle [X, Y], Z \rangle = -\langle Y, [X, Z] \rangle \qquad \text{per ogni } X, Y, Z \in \mathfrak{g} . $$ {#eq:lhaa-invariant}
:::

::: lean def:lhaa-compact-algebra
:::

Un tale prodotto scalare è detto invariante, come nella @def:kill-invariant. La condizione afferma che ogni $\operatorname{ad} X$ è antisimmetrico.

::: theorem thm:lhaa-compact-algebra (Algebre di Lie compatte) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $\mathfrak{g}$ un'algebra di Lie reale di dimensione finita. Sono equivalenti:

1. $\mathfrak{g}$ è un'algebra di Lie compatta.
2. $\mathfrak{g} = \mathfrak{z}(\mathfrak{g}) \oplus \mathfrak{s}$ con il centro $\mathfrak{z}(\mathfrak{g})$ e un [[lie-ideal|ideale]] $\mathfrak{s}$ la cui forma di Killing è definita negativa.
3. $\mathfrak{g}$ è l'algebra di Lie di un gruppo di Lie compatto.

In questo caso $\mathfrak{s} = [\mathfrak{g}, \mathfrak{g}]$.
:::

::: proof
*Dalla 3 alla 1.* Prendi un prodotto scalare invariante rispetto a $\operatorname{Ad}(G)$. Differenzia $\langle \operatorname{Ad}(\exp tX)Y, \operatorname{Ad}(\exp tX)Z \rangle = \langle Y, Z \rangle$ in $t = 0$. Per l'@eq:gliea-ad ottieni l'@eq:lhaa-invariant.

*Dalla 1 alla 2.* Sia $\mathfrak{s}$ il complementare ortogonale di $\mathfrak{z}(\mathfrak{g})$. È un ideale: per $Y \in \mathfrak{s}$ e $Z$ nel centro $\langle [X, Y], Z \rangle = -\langle Y, [X, Z] \rangle = 0$. Sia $X \in \mathfrak{g}$ e sia $e_1, \dots, e_n$ una base ortonormale di $\mathfrak{g}$. Poiché $\operatorname{ad} X$ è antisimmetrico,
$$ \kappa(X, X) = \operatorname{tr}(\operatorname{ad} X)^2 = -\sum_i |[X, e_i]|^2 \le 0 , $$ {#eq:lhaa-killing-negative}
e questa è $0$ solo se $X$ appartiene al centro. Quindi $\kappa$ è definita negativa su $\mathfrak{s}$. Per $X \in \mathfrak{s}$ l'applicazione $\operatorname{ad} X$ è $0$ sul centro e conserva $\mathfrak{s}$. Quindi $\kappa$ su $\mathfrak{s}$ è la forma di Killing di $\mathfrak{s}$.

*Dalla 2 alla 3.* Sia $k = \dim\mathfrak{z}(\mathfrak{g})$. Il toro $T^k$ è compatto con algebra di Lie $\mathbb{R}^k$. Sia $\kappa$ la forma di Killing di $\mathfrak{s}$ e sia $K = \operatorname{Aut}(\mathfrak{s})$ il gruppo degli automorfismi dell'algebra di Lie $\mathfrak{s}$. È un sottogruppo chiuso di $GL(\mathfrak{s})$. Per la @prop:kill-iso appartiene al gruppo ortogonale del prodotto scalare $-\kappa$, quindi è compatto. Per l'@eq:gsub-algebra la sua algebra di Lie è costituita dalle applicazioni lineari $D$ di $\mathfrak{s}$ tali che $e^{tD} \in K$ per ogni $t$. La derivata di $e^{tD}[Y, Z] = [e^{tD}Y, e^{tD}Z]$ in $t = 0$ mostra che una tale $D$ è una [[lie-derivation|derivazione]]. Se $\mathfrak{s} \ne 0$, allora è semisemplice per il @thm:kill-cartan-semisimple. Quindi $D = \operatorname{ad} X$ con $X \in \mathfrak{s}$ per il @thm:kill-derivations-inner. Viceversa, se $D$ è una derivazione, allora $e^{-tD}[e^{tD}Y, e^{tD}Z]$ ha derivata $0$, quindi è $[Y, Z]$ e $e^{tD} \in K$. Il centro di $\mathfrak{s}$ è $0$, quindi l'algebra di Lie di $K$ è $\operatorname{ad}\mathfrak{s} \cong \mathfrak{s}$. Quindi $T^k \times K$ è un gruppo compatto con algebra di Lie $\mathfrak{g}$.

*L'ultima affermazione.* $[\mathfrak{g}, \mathfrak{g}] = [\mathfrak{s}, \mathfrak{s}]$, e questo è $\mathfrak{s}$, perché $\mathfrak{s}$ è una somma di ideali semplici $L_i = [L_i, L_i]$ (@thm:kill-simple-ideals).
:::

Quindi $\mathfrak{u}(n)$ è compatta, con centro $i\mathbb{R}I$ e $\mathfrak{s} = \mathfrak{su}(n)$. L'algebra $\mathfrak{sl}(2, \mathbb{R})$ non è compatta, perché la sua forma di Killing assume tutti e due i segni.

::: pitfall pit:lhaa-compact-algebra
Un gruppo di Lie con algebra di Lie compatta non è necessariamente compatto. Il gruppo $\mathbb{R}$ ha la stessa algebra della circonferenza.
:::

::: check chk:lhaa-averaging
1. Dove nella dimostrazione del @thm:lhaa-averaging si usa che $G$ è compatto? Indica due punti.
2. Calcola la media di $gBg^{-1}$ su $g \in SO(3)$ per una matrice reale $3 \times 3$ $B$.
3. L'algebra di Lie del gruppo delle applicazioni $ax + b$ è compatta?
:::
