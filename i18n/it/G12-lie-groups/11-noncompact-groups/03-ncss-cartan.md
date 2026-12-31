---
title: La decomposizione di Cartan
source: content/G12-lie-groups/11-noncompact-groups/03-ncss-cartan.md
source_hash: "3a615432"
translator: agent
reviewed_by: ""
---

Fissa un'involution di Cartan $\theta$ con i suoi spazi $\mathfrak{k}$ e $\mathfrak{p}$. Sia $K$ il sottogruppo di Lie connesso di $G$ con algebra di Lie $\mathfrak{k}$ (@thm:lcor-subgroup).

::: theorem thm:ncss-cartan (Decomposizione di Cartan di un gruppo) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie connesso la cui algebra di Lie $\mathfrak{g} \ne 0$ è semisemplice.

1. $K$ è chiuso, contiene il centro $Z(G)$, e l'applicazione $K \times \mathfrak{p} \to G$, $(k, X) \mapsto k\exp X$, è un diffeomorfismo.
2. Esiste esattamente un automorfismo $\Theta$ di $G$ con differenziale $\theta$. Soddisfa $\Theta(k\exp X) = k\exp(-X)$, e $K = \{g : \Theta(g) = g\}$.
3. $K$ è compatto esattamente quando $Z(G)$ è finito.
:::

La formula $g = k\exp X$, e anche la decomposizione $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$, è chiamata **decomposizione di Cartan**. Per $SL(n, \mathbb{R})$ è la decomposizione polare.

*Piano:* il gruppo $\operatorname{Ad}(G)$ è formato da matrici, e per esse vale il @thm:gsub-polar. Il centro è il nucleo di $\operatorname{Ad}$, quindi possiamo sollevare il risultato.

::: proof
*Il gruppo aggiunto.* Prendi una base di $\mathfrak{g}$ ortonormale rispetto a $\kappa_\theta$. Allora $\operatorname{Aut}(\mathfrak{g})$ è il gruppo delle matrici reali invertibili che soddisfano le equazioni polinomiali $\varphi[X, Y] = [\varphi X, \varphi Y]$ per i vettori della base. Per $\varphi \in \operatorname{Aut}(\mathfrak{g})$ si ha $\kappa_\theta(\varphi X, Y) = -\kappa(X, \varphi^{-1}\theta Y) = \kappa_\theta(X, \theta\varphi^{-1}\theta Y)$, quindi la trasposta $\varphi^T = \theta\varphi^{-1}\theta$ appartiene a $\operatorname{Aut}(\mathfrak{g})$. L'algebra di Lie di $\operatorname{Aut}(\mathfrak{g})$ è formata dalle derivazioni, quindi è $\operatorname{ad}\mathfrak{g}$ (@thm:kill-derivations-inner). Per il @lem:ncss-brackets i suoi elementi simmetrici sono $\operatorname{ad}\mathfrak{p}$ e quelli antisimmetrici $\operatorname{ad}\mathfrak{k}$. Ora il @thm:gsub-polar dà un diffeomorfismo $\widehat K \times \operatorname{ad}\mathfrak{p} \to \operatorname{Aut}(\mathfrak{g})$, $(k, x) \mapsto ke^x$, dove $\widehat K$ è il gruppo compatto degli automorfismi ortogonali.

Il gruppo connesso $\operatorname{Ad}(G)$ ha algebra di Lie $\operatorname{ad}\mathfrak{g}$, quindi è la componente dell'identità di $\operatorname{Aut}(\mathfrak{g})$. Sia $K_1$ la componente dell'identità di $\widehat K$. Allora $K_1$ è compatto e connesso, la sua algebra di Lie è $\operatorname{ad}\mathfrak{k}$, e $K_1 \times \operatorname{ad}\mathfrak{p} \to \operatorname{Ad}(G)$ è un diffeomorfismo. Inoltre $K_1 = \operatorname{Ad}(G) \cap \widehat K$.

*Parte 1.* Sia $K' = \operatorname{Ad}^{-1}(K_1)$. È un sottogruppo chiuso che contiene $\ker\operatorname{Ad} = Z(G)$, e la sua algebra di Lie è $\mathfrak{k}$. Sia $g \in G$ e $\operatorname{Ad}(g) = k_1e^{\operatorname{ad} X}$ con $X \in \mathfrak{p}$. Allora $k = g\exp(-X)$ soddisfa $\operatorname{Ad}(k) = k_1$, quindi $k \in K'$ e $g = k\exp X$. Se $g = k'\exp X'$ è un'altra formula di questo tipo, allora $\operatorname{Ad}(k')e^{\operatorname{ad} X'} = k_1e^{\operatorname{ad} X}$. Quindi $X' = X$ e $k' = k$. Qui $X$ è una funzione liscia di $\operatorname{Ad}(g)$, e anche $k = g\exp(-X)$ è liscia. Quindi $K' \times \mathfrak{p} \to G$ è un diffeomorfismo. Poiché $G$ è connesso, $K'$ è connesso, quindi $K' = K$.

*Parte 2.* Due automorfismi di questo tipo coincidono su $\exp\mathfrak{g}$, e questo insieme genera $G$. Per l'esistenza sia $p \colon \widetilde G \to G$ il gruppo di rivestimento universale, $D = \ker p$ e $\widetilde K$ il gruppo $K$ di $\widetilde G$. Per il @thm:lcor-integrate $\theta$ è il differenziale di un automorfismo $\widetilde\Theta$ di $\widetilde G$. Su $\widetilde K$, che è generato da $\exp\mathfrak{k}$, è l'identità. Per il @thm:lcor-universal-cover-group e la parte 1, $D \subseteq Z(\widetilde G) \subseteq \widetilde K$. Quindi $\widetilde\Theta$ è l'identità su $D$, e definisce un automorfismo $\Theta$ di $G = \widetilde G/D$. Soddisfa $\Theta(k\exp X) = k\exp(-X)$, e questo è $k\exp X$ solo per $X = 0$.

*Parte 3.* L'applicazione $\operatorname{Ad} \colon K \to K_1$ è suriettiva con nucleo discreto $Z(G)$, quindi è un rivestimento (@lem:lcor-covering-hom). Se $Z(G)$ è finito, allora $K$ è un rivestimento di uno spazio compatto con un numero finito di fogli, quindi è compatto. Se $K$ è compatto, allora il suo sottoinsieme chiuso discreto $Z(G)$ è finito.
:::

Quindi $G$ è diffeomorfo a $K \times \mathbb{R}^{\dim\mathfrak{p}}$, e tutta la topologia di $G$ è in $K$.

::: example ex:ncss-groups (I casi di prova)
1. Per $SL(2, \mathbb{R})$ si ha $K = SO(2)$ e $\dim\mathfrak{p} = 2$, quindi il gruppo è un toro solido aperto.
2. In $\widetilde{SL}(2, \mathbb{R})$ il gruppo $K$ è il rivestimento universale $\mathbb{R}$ di $SO(2)$. Il centro sta in $K$ e è ciclico infinito (@exr:lcor-center-sl2). Per la parte 3 questo è coerente con il fatto che $K$ non è compatto. Il gruppo è diffeomorfo a $\mathbb{R}^3$.
3. Se $\mathfrak{g}$ è compatta, allora $\mathfrak{p} = 0$ e $K = G$.
4. Per $SL(n, \mathbb{C})$ si ha $K = SU(n)$, quindi $SL(n, \mathbb{C})$ è semplicemente connesso, come $SU(n)$.
:::

## Sottogruppi compatti {#sec:ncss-compact-subgroups}

Un gruppo compatto $C$ di matrici lascia invariante la media di un prodotto scalare. Questo coniuga $C$ nel gruppo ortogonale, ma la matrice di coniugio non deve appartenere a $G$. Ci serve una media che resti dentro il gruppo.

::: theorem thm:ncss-maximal-compact (Sottogruppi compatti) {lean="none: the proof needs the Cartan decomposition of a group, which this library has not stated yet"}
Sia $C$ un sottogruppo compatto di $G$. Esiste un $g \in G$ tale che $g^{-1}Cg \subseteq K$. Se $Z(G)$ è finito, allora i sottogruppi compatti massimali di $G$ sono esattamente i gruppi $gKg^{-1}$.
:::

*Piano:* i punti di $P = \{AA^T : A \in \operatorname{Ad}(G)\}$ corrispondono alle coniugate di $K$. Troviamo una funzione su $P$ che $C$ lascia invariante e che ha esattamente un minimo. Allora $C$ fissa questo punto.

::: proof
*L'insieme $P$.* Usiamo le matrici nella base della dimostrazione precedente. Sia $G_1 = \operatorname{Ad}(G)$. L'applicazione $A \mapsto A^T = \theta A^{-1}\theta$ lascia invariante la componente dell'identità $G_1$. Ogni $A \in G_1$ è della forma $e^{\operatorname{ad} Y}k$ con $k \in K_1$ e $Y \in \mathfrak{p}$, perché $ke^{\operatorname{ad} X} = e^{\operatorname{ad} kX}k$. Quindi $AA^T = e^{2\operatorname{ad} Y}$, e $P = \{e^{\operatorname{ad} Y} : Y \in \mathfrak{p}\}$. L'insieme $P$ è chiuso nello spazio delle matrici definite positive. Infatti il logaritmo è continuo lì, e $\operatorname{ad}\mathfrak{p}$ è un sottospazio lineare chiuso. Il gruppo $G_1$ agisce su $P$ con $p \mapsto BpB^T$, e questa azione è transitiva. Poiché $\theta Y = -Y$ per $Y \in \mathfrak{p}$, si ha $\theta p\theta = p^{-1}$ per $p \in P$.

*La funzione.* Sia $C_1 = \operatorname{Ad}(C)$, un sottogruppo compatto di $G_1$, con la misura di Haar $\mu$ di massa totale $1$. La matrice $S = \int_{C_1} cc^T \, d\mu(c)$ è simmetrica e definita positiva, e $bSb^T = S$ per $b \in C_1$, per l'invarianza di $\mu$. Sia $f(p) = \operatorname{tr}(Sp^{-1})$ per $p \in P$. Per $c \in C_1$ ottieni $f(cpc^T) = \operatorname{tr}(c^{-1}S(c^{-1})^Tp^{-1}) = f(p)$.

*Esiste un minimo.* Sia $s > 0$ il più piccolo autovalore di $S$. Allora $f(p) \ge s\operatorname{tr}(p^{-1})$. Se $f(p) \le r$, allora gli autovalori di $p^{-1}$ sono al più $r/s$. Poiché $\theta p\theta = p^{-1}$, la matrice $p$ ha gli stessi autovalori. Quindi gli autovalori di $p$ appartengono a $[s/r, r/s]$. L'insieme $\{f \le r\}$ è chiuso e limitato, e sta lontano dalle matrici singolari. Quindi è compatto, e $f$ ha un minimo.

*Il minimo è unico.* Sia $p = AA^T$ e $q \ne p$ un punto di $P$. Il punto $A^{-1}q(A^{-1})^T$ di $P$ è $e^{\operatorname{ad} Y}$ con $Y \in \mathfrak{p}$ e $Y \ne 0$. La curva $p_t = Ae^{t\operatorname{ad} Y}A^T$ sta in $P$ e conduce da $p$ a $q$. Sia $S' = A^{-1}S(A^{-1})^T$, che è definita positiva. Prendi una base ortonormale di autovettori dell'applicazione simmetrica $\operatorname{ad} Y$, con autovalori $y_j$. Allora
$$ f(p_t) = \operatorname{tr}(S'e^{-t\operatorname{ad} Y}) = \sum_j S'_{jj}e^{-ty_j} , \qquad S'_{jj} > 0 . $$ {#eq:ncss-convex}
La derivata seconda $\sum_j S'_{jj}y_j^2e^{-ty_j}$ è positiva, perché $\operatorname{ad} Y \ne 0$. Quindi $t \mapsto f(p_t)$ è strettamente convessa, e $f(p_{1/2}) < \max(f(p), f(q))$. Quindi $p$ e $q$ non possono essere tutti e due minimi.

*Il punto fisso.* Sia $p_0 = AA^T$ il minimo, con $A = \operatorname{Ad}(g)$. Per $c \in C_1$ il punto $cp_0c^T$ è pure un minimo, quindi è $p_0$. Questo significa che $A^{-1}cA$ è ortogonale, quindi appartiene a $G_1 \cap \widehat K = K_1$. Quindi $\operatorname{Ad}(g^{-1}Cg) \subseteq K_1$, e $g^{-1}Cg \subseteq \operatorname{Ad}^{-1}(K_1) = K$.

*Sottogruppi massimali.* Sia $Z(G)$ finito, quindi $K$ è compatto. Se $C \supseteq K$ è compatto, allora $K \subseteq C \subseteq gKg^{-1}$ per qualche $g$. I gruppi connessi $K$ e $gKg^{-1}$ hanno la stessa dimensione, quindi sono uguali, e $C = K$. Quindi $K$ e le sue coniugate sono massimali. Viceversa, un sottogruppo compatto massimale $C$ sta in qualche $gKg^{-1}$, che è compatto, quindi gli è uguale.
:::

Per un gruppo finito la @fig:ncss-convex mostra la funzione (@exr:ncss-order-three). In $\widetilde{SL}(2, \mathbb{R})$ il teorema afferma che un sottogruppo compatto è coniugato a un sottogruppo compatto di $\mathbb{R}$. Quindi è banale.

::: figure fig:ncss-convex {fig=g12-ncss-convex width=0.66}
La funzione $p \mapsto \operatorname{tr}(Sp^{-1})$ sulle matrici definite positive di determinante $1$ per un gruppo di ordine $3$ in $SL(2, \mathbb{R})$, disegnata su un disco. I punti sono le matrici $cc^T$. Le curve sono insiemi di livello, e la croce indica il minimo.
:::

::: remark rem:ncss-stay-in-p (Perché la funzione vive su $P$)
Sullo spazio di tutte le matrici $m \times m$ definite positive di determinante $1$, la funzione $\operatorname{tr}(Sp^{-1})$ raggiunge il suo minimo in $S/(\det S)^{1/m}$. Questa matrice può stare fuori da $P$, e allora non ci dice nulla su $G$.
:::

::: check chk:ncss-cartan
1. Scrivi $\begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix}$ come $k\exp X$.
2. Quali gruppi semisemplici connessi hanno $K = G$?
3. Perché un sottogruppo finito di $SL(2, \mathbb{R})$ deve essere ciclico?
:::
