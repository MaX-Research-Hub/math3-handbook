---
title: Omomorfismi e sottogruppi chiusi
source: content/G4-manifolds/12-lie-groups/05-lgp-closed-subgroups.md
source_hash: "4072ef4b"
translator: agent
reviewed_by: ""
---

Il determinante $\det \colon \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$ è liscio e moltiplicativo, e la sua derivata in $I$ è la traccia (@sec:sie-level-sets). L'applicazione $e^{i\theta} \mapsto R_\theta$ da $S^1$ a $SO(2)$ è anch'essa liscia e moltiplicativa. Applicazioni di questo tipo trasportano tutta la struttura di questo capitolo, e questa sezione mostra come. Risponde poi a una domanda lasciata aperta nella @sec:lgp-matrix-groups: quali sottogruppi di $\mathrm{GL}_n(\mathbb{R})$ sono varietà.

::: definition def:lgp-homomorphism (Omomorfismo di gruppi di Lie)
Un **omomorfismo di gruppi di Lie** è un'applicazione liscia $F \colon G \to H$ tra gruppi di Lie tale che $F(gh) = F(g) F(h)$ per ogni $g, h \in G$. Se $F$ è inoltre un diffeomorfismo, è un isomorfismo di gruppi di Lie.
:::

::: lean def:lgp-homomorphism
:::

Un sottogruppo a un parametro è un omomorfismo di gruppi di Lie $\mathbb{R} \to G$. L'applicazione $\mathbb{R} \to S^1$, $t \mapsto e^{it}$, è un omomorfismo su $S^1$ con nucleo $2\pi\mathbb{Z}$. Per ogni $g \in G$ la coniugazione $C_g(h) = g h g^{-1}$ è un isomorfismo di $G$ in sé.

::: theorem thm:lgp-homomorphism (Omomorfismi e loro derivate) {lean="none: the statement uses the exponential map of a Lie group, which this library has not defined yet"}
Sia $F \colon G \to H$ un omomorfismo di gruppi di Lie e sia $\varphi = dF_e \colon \mathfrak{g} \to \mathfrak{h}$.

1. $F(\exp v) = \exp\big( \varphi(v) \big)$ per ogni $v \in \mathfrak{g}$.
2. $\varphi$ è un omomorfismo di algebre di Lie: $\varphi([v, w]) = [\varphi(v), \varphi(w)]$.
3. Se $G$ è connesso, $F$ è determinato da $\varphi$.
:::

::: proof
1. La curva $t \mapsto F(\exp tv)$ è un sottogruppo a un parametro di $H$, come composizione di due omomorfismi. La sua velocità in $0$ è $dF_e(v) = \varphi(v)$. Per il @thm:lgp-exponential è $t \mapsto \exp\big( t\varphi(v) \big)$. Poni $t = 1$.
2. Poiché $F$ è un omomorfismo, $F \circ L_g = L_{F(g)} \circ F$. Differenziamo in $e$ e applichiamo a $v$:
$$ dF_g \big( v^L(g) \big) = d(L_{F(g)})_e \, \varphi(v) = \varphi(v)^L\big( F(g) \big) . $$
Quindi $v^L$ è $F$-correlato a $\varphi(v)^L$, e $w^L$ a $\varphi(w)^L$. Per la parte 4 del @thm:vff-bracket-jacobi, $[v^L, w^L] = [v, w]^L$ è $F$-correlata a $[\varphi(v)^L, \varphi(w)^L] = [\varphi(v), \varphi(w)]^L$. Valutiamo in $e$: $\varphi([v, w]) = [\varphi(v), \varphi(w)]$.
3. Siano $F_1$ e $F_2$ omomorfismi con la stessa derivata in $e$. Per la parte 1 coincidono su $\exp(\mathfrak{g})$, e quindi sul sottogruppo che questo insieme genera. Quel sottogruppo è $G$ per il @lem:lgp-generated.
:::

La parte 3 non dice che ogni omomorfismo di algebre di Lie venga da un omomorfismo di gruppi. L'identità di $\mathbb{R}$ è la derivata di $\mathbb{R} \to S^1$, $t \mapsto e^{it}$, ma nessun omomorfismo $S^1 \to \mathbb{R}$ ha l'identità come derivata. L'immagine di un gruppo compatto in $\mathbb{R}$ sarebbe un sottogruppo compatto, quindi $\{0\}$. La @sec:lgp-su2-so3 incontra lo stesso ostacolo per $SO(3)$.

La prima conseguenza è una formula che il teorema sugli omomorfismi dà subito.

::: proposition prop:lgp-det-exp (Determinante e traccia) {lean="none: Mathlib has the matrix exponential, but not this formula"}
Per ogni $A \in M(n, \mathbb{R})$,
$$ \det e^A = e^{\operatorname{tr} A} . $$ {#eq:lgp-det-exp}
:::

::: proof
L'applicazione $\det \colon \mathrm{GL}_n(\mathbb{R}) \to \mathrm{GL}_1(\mathbb{R}) = \mathbb{R}^{\times}$ è un omomorfismo di gruppi di Lie con $d\det_I = \operatorname{tr}$ (@sec:sie-level-sets). L'applicazione esponenziale di $\mathbb{R}^{\times}$ è la solita $e^x$, per la @prop:lgp-exp-local applicata alle matrici $1 \times 1$. La parte 1 del @thm:lgp-homomorphism dà $\det e^A = e^{\operatorname{tr} A}$.
:::

Per una matrice diagonale $A$ la formula è $\prod e^{a_{ii}} = e^{\sum a_{ii}}$, e per una matrice triangolare $A$ la diagonale di $e^A$ è $e^{a_{ii}}$. La dimostrazione qui sopra non ha bisogno di nessuno di questi fatti. Mostra di nuovo che $\exp$ manda le matrici di traccia $0$ in $SL(n, \mathbb{R})$, e che $\det e^A > 0$, quindi $e^A$ appartiene sempre alla componente dell'identità di $\mathrm{GL}_n(\mathbb{R})$.

Applichiamo la parte 1 alla coniugazione $C_g$ di un gruppo di matrici. La sua derivata in $I$ è $X \mapsto gXg^{-1}$, detta $\operatorname{Ad}(g)$, e la parte 1 diventa $g e^X g^{-1} = e^{gXg^{-1}}$, che segue anche dalla serie. In $SO(3)$, $\operatorname{Ad}(R) \hat{\mathbf{w}} = R \hat{\mathbf{w}} R^{\mathsf{T}} = \widehat{R\mathbf{w}}$ (@chk:lgp-closed-subgroups). Quindi $R \, R(\mathbf{n}, \theta) R^{\mathsf{T}} = R(R\mathbf{n}, \theta)$: coniugare una rotazione ne sposta l'asse e conserva l'angolo.

## Il teorema dei sottogruppi chiusi

Ogni gruppo di matrici nella @prop:lgp-dimensions è un sottoinsieme chiuso di $\mathrm{GL}_n(\mathbb{R})$, definito da equazioni, e ognuno è una varietà. Il teorema seguente dice che la prima proprietà basta per avere la seconda, senza equazioni da differenziare. È dovuto a von Neumann per i gruppi di matrici [@vonneumann1929] e a Cartan in generale [@cartan1930].

::: theorem thm:lgp-closed-subgroup (Sottogruppi chiusi di gruppi di matrici) {lean="none: Mathlib has no closed subgroup theorem"}
Sia $H$ un sottogruppo di $\mathrm{GL}_n(\mathbb{R})$ che è un sottoinsieme chiuso. Allora $H$ è una sottovarietà regolare, quindi un gruppo di Lie di matrici, e la sua algebra di Lie è
$$ \mathfrak{h} = \{ X \in M(n, \mathbb{R}) : e^{tX} \in H \text{ per ogni } t \in \mathbb{R} \} . $$ {#eq:lgp-closed-algebra}
:::

L'enunciato si chiama **teorema dei sottogruppi chiusi**. La sua versione per un sottogruppo chiuso di un gruppo di Lie ha la stessa dimostrazione, con l'applicazione esponenziale della @def:lgp-exponential al posto di $e^X$. Nella dimostrazione $\lVert \cdot \rVert$ è una norma su $M(n, \mathbb{R})$, e $\log$ è l'inversa di $\exp$ vicino a $I$ in $\mathrm{GL}_n(\mathbb{R})$ data dalla @prop:lgp-exp-local.

::: proof
*Passo 1: $\mathfrak{h}$ è una sottoalgebra di Lie di $M(n, \mathbb{R})$.* Se $X \in \mathfrak{h}$, allora $sX \in \mathfrak{h}$ per ogni $s$. Siano $X, Y \in \mathfrak{h}$. Per $k$ grande,
$$ e^{X/k} e^{Y/k} = \Big( I + \frac{X}{k} + O(k^{-2}) \Big) \Big( I + \frac{Y}{k} + O(k^{-2}) \Big) = I + \frac{X + Y}{k} + O(k^{-2}) , $$
che appartiene al dominio di $\log$, e $\log(e^{X/k} e^{Y/k}) = (X + Y)/k + O(k^{-2})$. Quindi
$$ \big( e^{X/k} e^{Y/k} \big)^k = \exp\big( k \log(e^{X/k} e^{Y/k}) \big) = \exp\big( X + Y + O(k^{-1}) \big) \longrightarrow e^{X + Y} . $$ {#eq:lgp-lie-product}
Il primo membro appartiene a $H$ per ogni $k$, e $H$ è chiuso, quindi $e^{X + Y} \in H$. Lo stesso con $tX$ e $tY$ dà $X + Y \in \mathfrak{h}$. Quindi $\mathfrak{h}$ è un sottospazio lineare, e un sottoinsieme chiuso di $M(n, \mathbb{R})$. Per la parentesi, $e^{tX} e^{sY} e^{-tX} = e^{s \, e^{tX} Y e^{-tX}}$ appartiene a $H$ per ogni $s$, quindi $e^{tX} Y e^{-tX} \in \mathfrak{h}$. Allora i rapporti incrementali $\frac{1}{t}\big( e^{tX} Y e^{-tX} - Y \big)$ appartengono a $\mathfrak{h}$, e anche il loro limite $XY - YX$ per $t \to 0$.

*Passo 2: gli esponenziali piccoli fuori da $\mathfrak{h}$ evitano $H$.* Scegli un complementare $\mathfrak{m}$ con $M(n, \mathbb{R}) = \mathfrak{h} \oplus \mathfrak{m}$. Dimostriamo che esiste un $\varepsilon > 0$ tale che $e^Y \notin H$ per $Y \in \mathfrak{m}$ con $0 < \lVert Y \rVert < \varepsilon$. In caso contrario esistono $Y_k \in \mathfrak{m}$, $Y_k \ne 0$, $Y_k \to 0$ e $e^{Y_k} \in H$. Passiamo a una sottosuccessione con $Y_k / \lVert Y_k \rVert \to Y$, quindi $Y \in \mathfrak{m}$ e $\lVert Y \rVert = 1$. Fissa $t$ e sia $m_k$ la parte intera di $t / \lVert Y_k \rVert$. Allora $e^{m_k Y_k} = (e^{Y_k})^{m_k} \in H$, e $m_k Y_k \to tY$, poiché $\big| m_k \lVert Y_k \rVert - t \big| \le \lVert Y_k \rVert$. Essendo $H$ chiuso, $e^{tY} \in H$. Questo vale per ogni $t$, quindi $Y \in \mathfrak{h} \cap \mathfrak{m} = \{0\}$, contro $\lVert Y \rVert = 1$.

*Passo 3: una carta adattata.* Sia $\Phi \colon \mathfrak{h} \times \mathfrak{m} \to \mathrm{GL}_n(\mathbb{R})$, $\Phi(X, Y) = e^X e^Y$. La sua derivata in $(0, 0)$ è $(X, Y) \mapsto X + Y$, un isomorfismo su $M(n, \mathbb{R})$. Per il teorema della funzione inversa $\Phi$ manda un intorno $U_{\mathfrak{h}} \times U_{\mathfrak{m}}$ di $(0, 0)$ in modo diffeomorfo su un aperto $W \ni I$; scegli $U_{\mathfrak{m}}$ dentro la palla di raggio $\varepsilon$ del Passo 2. Sia $g = e^X e^Y \in W$ con $X \in U_{\mathfrak{h}}$, $Y \in U_{\mathfrak{m}}$. Se $g \in H$, allora $e^Y = e^{-X} g \in H$, quindi $Y = 0$ per il Passo 2. Viceversa $e^X \in H$. Quindi
$$ H \cap W = \Phi(U_{\mathfrak{h}} \times \{0\}) . $$
Scegliendo basi di $\mathfrak{h}$ e $\mathfrak{m}$, $\Phi^{-1}$ è una carta adattata per $H$ in $I$ (@def:sie-slice-chart). Per $h \in H$, la traslazione a sinistra $L_h$ è un diffeomorfismo di $\mathrm{GL}_n(\mathbb{R})$ che manda $H$ su $H$, quindi $L_h \circ \Phi$ dà una carta adattata in $h$. Per il @thm:sie-slice-chart, $H$ è una sottovarietà regolare, e il suo spazio tangente in $I$ è l'immagine di $d\Phi_{(0, 0)}$ su $\mathfrak{h} \times \{0\}$, che è $\mathfrak{h}$.
:::

Il limite dell'@eq:lgp-lie-product è la **formula del prodotto di Lie**. Dice che un flusso lungo $X + Y$ è il limite di brevi flussi alternati lungo $X$ e $Y$, la stessa idea del quadrilatero di flussi nella @prop:vff-bracket-gap.

Vale la pena di enunciare alcune conseguenze. Il centro di $SU(2)$, lo stabilizzatore di un vettore in $SO(3)$ e il gruppo delle matrici che commutano con una data matrice sono sottogruppi chiusi, e quindi gruppi di Lie.

L'ipotesi che il sottogruppo sia chiuso non si può togliere. Nel toro $T^2 = S^1 \times S^1$, visto come le matrici diagonali $\operatorname{diag}(e^{it}, e^{is})$ in $\mathrm{GL}_2(\mathbb{C})$, l'insieme $\{ (e^{it}, e^{i\sqrt{2}t}) : t \in \mathbb{R} \}$ è un sottogruppo. È la retta densa della @prop:sie-dense-line, una sottovarietà immersa che non è regolare. La sua chiusura è tutto $T^2$, un sottogruppo chiuso di dimensione maggiore. La retta di pendenza $2/3$, invece, si chiude in una circonferenza (@fig:lgp-dense-subgroup).

::: figure fig:lgp-dense-subgroup {fig=g4-lgp-dense-subgroup width=1.0}
Due sottogruppi a un parametro del toro $T^2$. (a) Pendenza $2/3$: la curva $(e^{3it}, e^{2it})$ si chiude dopo $t = 2\pi$, un sottogruppo chiuso, quindi una circonferenza regolare in $T^2$. (b) Pendenza $\sqrt{2}$: la curva $(e^{it}, e^{i\sqrt{2}t})$ per $0 \le t \le 40$ non si chiude mai, e se continua si avvicina a ogni punto di $T^2$.
:::

## Sottogruppi da sottoalgebre

A un sottogruppo chiuso corrisponde una sottoalgebra di Lie, e la parte 2 del @thm:lgp-homomorphism dice che l'inclusione trasporta le parentesi in parentesi. Il viceversa passa per il teorema di Frobenius del Capitolo 11, come avevamo annunciato.

::: proposition prop:lgp-subalgebra (Le sottoalgebre danno sottogruppi) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
Sia $G$ un gruppo di Lie e sia $\mathfrak{h} \subseteq \mathfrak{g}$ una sottoalgebra di Lie. Allora la foglia per $e$ della distribuzione $D_g = \{ v^L(g) : v \in \mathfrak{h} \}$ è un sottogruppo $H$, ed è una sottovarietà immersa che è un gruppo di Lie con algebra di Lie $\mathfrak{h}$.
:::

Diamo un'idea della dimostrazione. La distribuzione $D$ è generata dai campi $v^L$ per $v$ in una base di $\mathfrak{h}$, e $[v^L, w^L] = [v, w]^L$ con $[v, w] \in \mathfrak{h}$, quindi $D$ è involutiva. Il @thm:frb-global-frobenius dà le foglie. Ogni $L_g$ manda $D$ in se stessa, quindi manda foglie in foglie. Per $h \in H$, $L_{h^{-1}}$ manda la foglia $H$ in una foglia per $h^{-1}h = e$, che è di nuovo $H$. Quindi $h^{-1}H = H$ per ogni $h \in H$, e $H$ è un sottogruppo. La liscezza delle operazioni di gruppo sulla foglia richiede una proprietà delle foglie che il Capitolo 11 non ha dimostrato [@lee2013]. In $T^2$ con $\mathfrak{h}$ generata da $(1, \sqrt{2})$, le foglie sono le rette della @prop:frb-kronecker-leaves, e $H$ è la retta densa.

::: check chk:lgp-closed-subgroups
1. Dimostra che $R \hat{\mathbf{w}} R^{\mathsf{T}} = \widehat{R\mathbf{w}}$ per $R \in SO(3)$, a partire da $R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b}$.
2. Usa l'@eq:lgp-closed-algebra per trovare l'algebra di Lie del sottogruppo chiuso di $\mathrm{GL}_2(\mathbb{R})$ delle matrici triangolari superiori con $1$ sulla diagonale.
3. L'applicazione $e^{i\theta} \mapsto R_{2\theta}$ è un omomorfismo di gruppi di Lie da $S^1$ a $SO(2)$? Qual è la sua derivata in $1$, e qual è il suo nucleo?
:::
