---
title: Integrazione di un omomorfismo
source: content/G12-lie-groups/04-lie-correspondence/04-lcor-integrate.md
source_hash: "e96481fb"
translator: agent
reviewed_by: ""
---

Siano $G$ e $H$ gruppi di Lie e sia $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ un omomorfismo delle loro algebre di Lie. Cerchiamo un omomorfismo $F \colon G \to H$ tale che $dF_e = \varphi$. L'idea è di cercare il grafico di $F$. Il [[graph-of-function|grafico]] di un omomorfismo è un sottogruppo di $G \times H$, e la Sezione 4.2 costruisce sottogruppi a partire da sottoalgebre. La @fig:lcor-graph mostra due esempi.

::: figure fig:lcor-graph {fig=g12-lcor-graph width=1.0}
Grafici in $\mathbb{R} \times U(1)$ e in $U(1) \times U(1)$, disegnati come angoli in unità di un giro completo. (a) Il grafico di $t \mapsto e^{2\pi ict}$ con $c = 3/2$ è un sottogruppo $K$ che ha esattamente un punto sopra ogni $t \in \mathbb{R}$. (b) Sopra la circonferenza la stessa sottoalgebra dà una curva chiusa con due punti sopra ogni $e^{2\pi it}$. Quindi non è il grafico di un'applicazione dalla circonferenza.
:::

::: theorem thm:lcor-integrate (Integrazione di omomorfismi) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
Sia $G$ un gruppo di Lie semplicemente connesso e $H$ un gruppo di Lie, con algebre di Lie $\mathfrak{g}$ e $\mathfrak{h}$. Per ogni omomorfismo $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ di algebre di Lie esiste esattamente un omomorfismo $F \colon G \to H$ di gruppi di Lie tale che $dF_e = \varphi$.
:::

Il passaggio da $\varphi$ a $F$ è l'**integrazione di un omomorfismo di algebre di Lie**. Diciamo che $\varphi$ si integra in $F$, e che $F$ è l'integrale di $\varphi$.

::: proof
Il gruppo $G$ è connesso, quindi esiste al più un $F$ (@thm:lgp-homomorphism).

L'algebra di Lie di $G \times H$ è $\mathfrak{g} \oplus \mathfrak{h}$ con la parentesi @eq:gliea-product. Il grafico $\mathfrak{k} = \{ (X, \varphi(X)) : X \in \mathfrak{g} \}$ è una sottoalgebra, perché
$$ [(X, \varphi(X)), (Y, \varphi(Y))] = ([X, Y], [\varphi(X), \varphi(Y)]) = ([X, Y], \varphi([X, Y])) . $$
Sia $K$ il sottogruppo di Lie connesso di $G \times H$ con algebra $\mathfrak{k}$ (@thm:lcor-subgroup). Le due proiezioni si restringono a omomorfismi di gruppi di Lie $\pi_G \colon K \to G$ e $\pi_H \colon K \to H$, poiché l'inclusione di $K$ è liscia. Il differenziale di $\pi_G$ è $(X, \varphi(X)) \mapsto X$, che è biiettivo da $\mathfrak{k}$ a $\mathfrak{g}$. Poiché $K$ è connesso e $G$ è semplicemente connesso, $\pi_G$ è un isomorfismo (@lem:lcor-covering-hom). Poni $F = \pi_H \circ \pi_G^{-1}$. Questo è un omomorfismo di gruppi di Lie, e il suo differenziale è $X \mapsto (X, \varphi(X)) \mapsto \varphi(X)$.
:::

La @fig:lcor-graph mostra il passaggio che richiede un $G$ semplicemente connesso. Il rivestimento $\pi_G$ esiste sempre, ma sopra una circonferenza può avere più di un foglio.

::: corollary cor:lcor-simply-connected-iso (Gruppi semplicemente connessi con la stessa algebra) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
Siano $G$ e $H$ gruppi di Lie semplicemente connessi. Ogni isomorfismo $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ si integra in un isomorfismo $F \colon G \to H$.
:::

::: proof
Sia $\varphi$ l'integrale di $F$, e $\varphi^{-1}$ l'integrale di $F' \colon H \to G$. Allora $F' \circ F$ ha differenziale $\varphi^{-1} \circ \varphi = \mathrm{id}$, quindi per l'unicità è l'identità di $G$. Allo stesso modo $F \circ F'$ è l'identità di $H$.
:::

::: example ex:lcor-integrate (Due integrali)
1\. Sia $\lambda \colon \mathfrak{g} \to \mathbb{R}$ lineare e nulla su tutte le parentesi. Se $G$ è semplicemente connesso, esiste esattamente un omomorfismo $F \colon G \to \mathbb{R}$ con differenziale $\lambda$. Il gruppo $SO(2)$ mostra che ciò può fallire per altri gruppi: un omomorfismo da un gruppo compatto a $\mathbb{R}$ ha come immagine un sottogruppo compatto, e $\{0\}$ è l'unico.

2\. Per il @thm:sltw-classification l'algebra $\mathfrak{sl}(2, \mathbb{C})$ ha una rappresentazione irriducibile di ogni dimensione $m + 1 \ge 1$. Il gruppo $SL(2, \mathbb{C})$ è semplicemente connesso: per il @thm:gsub-polar è diffeomorfo a $SU(2) \times \mathbb{R}^3$. Ognuna di queste rappresentazioni è quindi il differenziale di una rappresentazione di $SL(2, \mathbb{C})$. La Sezione 4.8 le riprende.
:::

## Gruppi non semplicemente connessi

Sia $G$ connesso, con gruppo di rivestimento universale $p \colon \widetilde G \to G$. Identifichiamo l'algebra di $\widetilde G$ con $\mathfrak{g}$ con $dp$. Allora ogni $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ si integra in un omomorfismo $\widetilde F \colon \widetilde G \to H$, e la domanda è se $\widetilde F$ provenga da $G$.

::: corollary cor:lcor-descend (Quando un omomorfismo scende) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
Sia $G$ un gruppo di Lie connesso, $H$ un gruppo di Lie e $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ un omomorfismo di algebre di Lie. Sia $\widetilde F \colon \widetilde G \to H$ il suo integrale. Esiste un omomorfismo $F \colon G \to H$ con $dF_e = \varphi$ esattamente quando $\widetilde F(z) = e$ per ogni $z$ in un insieme di generatori di $\ker p \cong \pi_1(G, e)$. Allora $F$ è unico, e $F \circ p = \widetilde F$.
:::

::: proof
Se $F$ esiste, allora $F \circ p$ ha anch'esso differenziale $\varphi$, quindi $F \circ p = \widetilde F$, e $\widetilde F$ vale $e$ su $\ker p$. Viceversa, supponi che $\widetilde F$ valga $e$ sui generatori di $\ker p$. Allora vale $e$ su tutto $\ker p$, e $F(p(x)) = \widetilde F(x)$ definisce un omomorfismo su $p(\widetilde G) = G$. È liscio, perché vicino a ogni punto è l'inversa locale di $p$ seguito da $\widetilde F$. Il differenziale di $F \circ p$ dà $dF_e = \varphi$. L'unicità segue dal @thm:lgp-homomorphism.
:::

To use the corollary we need the value of $\widetilde F$ at the end of a lifted loop. We can find it without $\widetilde G$. Let $\gamma \colon [0, 1] \to G$ be a smooth path with $\gamma(0) = e$, and let $\tilde\gamma$ be its sollevamento from $\tilde e$. Then $h(t) = \widetilde F(\tilde\gamma(t))$ is the solution of
$$ h^{-1}h' = \varphi(\gamma^{-1}\gamma') , \qquad h(0) = e . $$ {#eq:lcor-development}
Indeed a homomorphism takes the left velocity of a curve to the left velocity of its image, and $\tilde\gamma$ and $\gamma$ have the same left velocity in $\mathfrak{g}$. By @lem:gexp-left-velocity there is only one solution. So $\varphi$ integrates to $G$ exactly if @eq:lcor-development has a closed solution for each loop in a set of generators of $\pi_1(G, e)$.

::: example ex:lcor-descend-so3 (Due verifiche su $SO(3)$)
Per il @thm:gsub-pi1-classical il gruppo $\pi_1(SO(3))$ ha due elementi, e il laccio $\gamma(t) = R(\mathbf{n}, 2\pi t)$ di un giro completo è il generatore. La sua velocità a sinistra è la costante $2\pi\hat{\mathbf{n}}$, dove $\hat{\mathbf{n}}$ è la matrice dell'applicazione $v \mapsto \mathbf{n} \times v$. Quindi la soluzione dell'@eq:lcor-development è $h(t) = \exp(2\pi t\varphi(\hat{\mathbf{n}}))$, e $\varphi$ si integra in $SO(3)$ esattamente quando $\exp(2\pi\varphi(\hat{\mathbf{n}})) = e$.

1\. Sia $\varphi = (d\rho_1)^{-1}$. Per il @thm:lgp-su2-so3 esso manda $\hat{\mathbf{n}}$ in $\mathbf{n}/2$, e $\exp(\pi\mathbf{n}) = \cos\pi + \sin\pi \, \mathbf{n} = -1$. Quindi $\varphi$ non si integra. Questo è di nuovo l'@ex:lcor-no-inverse.

2\. Sia $\varphi \colon \mathfrak{so}(3) \to \mathfrak{gl}(V)$ una rappresentazione su uno spazio complesso $V$ di dimensione finita. Per $\mathbf{n} = \mathbf{e}_3$ l'operatore $\varphi(\hat{\mathbf{e}}_3)$ è diagonalizzabile con autovalori $-is$, dove $2s$ è un intero: in $\mathfrak{sl}(2, \mathbb{C})$ l'elemento $2i\varphi(\hat{\mathbf{e}}_3)$ gioca il ruolo di $h$ nel @cor:ssla-integer-eigenvalues. Quindi $\varphi$ si integra in $SO(3)$ esattamente quando tutti gli $s$ sono interi.
:::

::: pitfall pit:lcor-connected (Due ipotesi su $G$)
Il @thm:lcor-integrate richiede che $G$ sia connesso e che i lacci in $G$ possano essere ristretti. Senza la seconda ipotesi, $F$ potrebbe non esistere. Senza la prima, $F$ potrebbe non essere unico. I due omomorfismi $A \mapsto 1$ e $A \mapsto \det A$ da $O(3)$ a $\{1, -1\}$ hanno lo stesso differenziale $0$.
:::

::: check chk:lcor-integrate
1. Sia $G$ semplicemente connesso e $H$ abeliano e connesso. Sia $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$. Trova tutti gli omomorfismi $G \to H$.
2. Perché il gruppo $K$ nella dimostrazione del @thm:lcor-integrate non è sempre chiuso in $G \times H$ se $G$ è un toro?
3. Per quali valori di $c$ l'applicazione lineare $\varphi(ix) = icx$ su $i\mathbb{R}$ si integra in un omomorfismo $U(1) \to U(1)$? Usa l'@eq:lcor-development con il laccio $\gamma(t) = e^{2\pi it}$.
:::
