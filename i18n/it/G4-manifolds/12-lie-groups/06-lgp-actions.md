---
title: Azioni e spazi omogenei
source: content/G4-manifolds/12-lie-groups/06-lgp-actions.md
source_hash: "98e35a65"
translator: agent
reviewed_by: ""
---

Il gruppo $SO(3)$ muove i punti di $S^2$, e può portare ogni punto in ogni altro punto. Le rotazioni che fissano il polo nord $N = e_3$ sono le rotazioni attorno all'asse $z$, una copia di $SO(2)$. Le rotazioni $A$ e $B$ portano $N$ nello stesso punto esattamente quando $A^{-1}B$ fissa $N$, cioè quando $B \in A \, SO(2)$. Quindi i punti di $S^2$ corrispondono alle classi laterali sinistre di $SO(2)$ in $SO(3)$, come nel @thm:erl-homogeneous. Questa sezione rende la corrispondenza liscia.

::: definition def:lgp-smooth-action (Azione liscia)
Un'**azione liscia** di un gruppo di Lie $G$ su una varietà $M$ è un'applicazione liscia $G \times M \to M$, $(g, x) \mapsto g \cdot x$, con $e \cdot x = x$ e $g \cdot (h \cdot x) = (gh) \cdot x$ per ogni $g, h \in G$ e $x \in M$.
:::

::: lean def:lgp-smooth-action
:::

L'orbita $G \cdot x$ e lo stabilizzatore $G_x$ sono quelli dell'azione di gruppo sottostante (@def:act-stabilizer), e l'azione è transitiva se c'è un'unica orbita. Per ogni $g$ l'applicazione $\theta_g(x) = g \cdot x$ è un diffeomorfismo con inversa $\theta_{g^{-1}}$. Alcuni esempi:

1. $\mathrm{GL}_n(\mathbb{R})$ agisce su $\mathbb{R}^n$ con $A \cdot x = Ax$, con le due orbite $\{0\}$ e $\mathbb{R}^n \setminus \{0\}$. Il suo sottogruppo $SO(n)$ agisce su ogni sfera $\lVert x \rVert = r$.
2. Il gruppo affine agisce su $\mathbb{R}$ con $(a, b) \cdot x = ax + b$. Lo stabilizzatore di $0$ è il sottogruppo $b = 0$, una copia di $\mathbb{R}_{>0}$.
3. Lo stesso gruppo agisce sul semipiano superiore $\{ z \in \mathbb{C} : \operatorname{Im} z > 0 \}$ con $(a, b) \cdot z = az + b$. Ogni $z = x + iy$ è $(y, x) \cdot i$ per esattamente un elemento del gruppo, quindi l'azione è transitiva con stabilizzatori banali, e l'applicazione orbita $(a, b) \mapsto (a, b) \cdot i$ identifica il gruppo con il semipiano.
4. Un gruppo di Lie agisce su se stesso con le traslazioni a sinistra, e con le coniugazioni $C_g$.
5. $S^1$ agisce su $S^3 \subset \mathbb{C}^2$ con $\lambda \cdot (z_1, z_2) = (\lambda z_1, \lambda z_2)$. Le orbite sono le circonferenze dell'applicazione di Hopf della @prop:sie-hopf-map, e tutti gli stabilizzatori sono banali.

::: proposition prop:lgp-sphere-quotient (La sfera come quoziente) {lean="none: this library has not stated it yet"}
L'applicazione $\pi \colon SO(3) \to S^2$, $\pi(A) = A e_3$, è una submersione suriettiva, e la sua fibra per $A$ è la classe laterale $A \, SO(2)$, dove $SO(2)$ è il gruppo delle rotazioni attorno all'asse $z$.
:::

::: proof
L'applicazione $\pi$ è la restrizione di un'applicazione lineare, quindi è liscia. Ogni versore $u$ è la terza colonna di qualche $A \in SO(3)$: completa $u$ a una base ortonormale $(v, w, u)$ e scambia $v$ e $w$ se il determinante è $-1$. Quindi $\pi$ è suriettiva. Per la @prop:lgp-exp-local, $d\pi_I(\hat{\mathbf{w}}) = \hat{\mathbf{w}} e_3 = \mathbf{w} \times e_3$, e al variare di $\mathbf{w}$ in $\mathbb{R}^3$ questi vettori riempiono il piano $e_3^{\perp} = T_{e_3} S^2$. Quindi $d\pi_I$ è suriettiva. Per $B \in SO(3)$, $\pi \circ L_B = B \circ \pi$, dove $B$ agisce su $S^2$ come diffeomorfismo. Differenziando in $I$: $d\pi_B \circ d(L_B)_I = B \circ d\pi_I$, che è suriettiva, quindi $d\pi_B$ è suriettiva. Infine $\pi(A) = \pi(B)$ significa $A^{-1} B e_3 = e_3$, che significa $A^{-1}B \in SO(2)$ (@lem:smf-axis).
:::

Le fibre di $\pi$ sono circonferenze, una per ogni punto di $S^2$. Una rotazione $A$ è un triedro ortonormale positivo $(Ae_1, Ae_2, Ae_3)$, e $\pi$ manda il triedro nel suo terzo vettore. La fibra sopra $u$ è la circonferenza dei triedri in $u$ che differiscono per una rotazione attorno a $u$ (@fig:lgp-sphere-quotient). La stessa applicazione identifica $SO(3)$ con il fibrato tangente unitario di $S^2$. Infatti $Ae_1$ è un versore tangente a $S^2$ in $Ae_3$, e $Ae_2 = Ae_3 \times Ae_1$ è quindi determinato.

::: figure fig:lgp-sphere-quotient {fig=g4-lgp-sphere-quotient width=1.0}
La submersione $\pi(A) = Ae_3$ da $SO(3)$ su $S^2$, con una rotazione disegnata come il triedro $(Ae_1, Ae_2, Ae_3)$. (a) Triedri sopra quattro punti: ogni triedro è collocato nel punto $Ae_3$, che è la sua immagine. (b) La fibra sopra un punto $u$, sei triedri della classe laterale $A \, SO(2)$ che differiscono per rotazioni attorno a $u$.
:::

Lo schema vale per ogni azione transitiva.

::: definition def:lgp-homogeneous-space (Spazio omogeneo liscio)
Uno **spazio omogeneo liscio** di un gruppo di Lie $G$ è una varietà $M$ con un'azione liscia transitiva di $G$. È uno spazio omogeneo nel senso della @def:erl-homogeneous-space in cui anche l'azione è liscia.
:::

::: lean def:lgp-homogeneous-space
:::

::: theorem thm:lgp-homogeneous (Gli spazi omogenei sono quozienti) {lean="none: the proof needs the closed subgroup theorem, which Mathlib does not have"}
Supponi che $G$ agisca su $M$ in modo liscio e transitivo. Siano $x \in M$ e $H = G_x$.

1. $H$ è un sottogruppo chiuso di $G$, quindi un gruppo di Lie.
2. L'applicazione orbita $\pi_x \colon G \to M$, $\pi_x(g) = g \cdot x$, è una submersione suriettiva, e le sue fibre sono le classi laterali $gH$. Quindi $\dim M = \dim G - \dim H$.
3. Una funzione $f$ su $M$ è liscia esattamente quando $f \circ \pi_x$ è liscia su $G$.
:::

Diamo un'idea della dimostrazione. La parte 1 vale perché $H = \pi_x^{-1}(x)$ è chiuso, e il teorema dei sottogruppi chiusi si applica, nella sua versione per un gruppo di Lie. Per la parte 2, le fibre sono le classi laterali per il @thm:erl-homogeneous. La relazione $\pi_x \circ L_g = \theta_g \circ \pi_x$ mostra, come nella dimostrazione della @prop:lgp-sphere-quotient, che $d\pi_x$ ha lo stesso rango $r$ in ogni punto. Se $r < \dim M$, il teorema del rango (@thm:sie-rank-theorem) mostra che $\pi_x$ manda ogni aperto sufficientemente piccolo su un insieme di misura nulla. Poiché $G$ è un'unione numerabile di questi insiemi, l'immagine avrebbe misura nulla, e $\pi_x$ non sarebbe suriettiva. I dettagli sono in @lee2013. La parte 3 segue dalla parte 2 per il @cor:sie-characteristic. Quindi $M$ è l'insieme $G/H$ del @thm:erl-homogeneous, con la struttura liscia che rende $G \to G/H$ una submersione.

Il teorema ricostruisce molte varietà di questo volume a partire da gruppi.

1. $S^n = SO(n+1)/SO(n)$, con l'argomento della @prop:lgp-sphere-quotient con $e_{n+1}$ al posto di $e_3$. Le dimensioni coincidono: $\frac{(n+1)n}{2} - \frac{n(n-1)}{2} = n$.
2. $\mathbb{R}P^n = SO(n+1)/H$, dove $SO(n+1)$ agisce sulle rette per l'origine e $H$ è lo stabilizzatore della retta di $e_{n+1}$. Una matrice di $H$ è $\operatorname{diag}(B, \pm 1)$ con $\det B = \pm 1$, quindi $B \mapsto \operatorname{diag}(B, \det B)$ è un isomorfismo $O(n) \cong H$.
3. La grassmanniana $G(k, n)$ della @def:smf-grassmannian è $O(n) / \big( O(k) \times O(n - k) \big)$, dove $O(n)$ agisce sui piani di dimensione $k$ in $\mathbb{R}^n$ e lo stabilizzatore del piano generato da $e_1, \dots, e_k$ è il gruppo diagonale a blocchi. La dimensione è $\frac{n(n-1)}{2} - \frac{k(k-1)}{2} - \frac{(n-k)(n-k-1)}{2} = k(n - k)$, come nella @prop:smf-grassmannian-dimension.
4. Il piano iperbolico $\mathbf{H}^2$ della @def:hyb-hyperboloid è $O^+(2, 1) / O(2)$. Per il @lem:hyb-transitive il gruppo $O^+(2, 1)$ agisce in modo transitivo sulla falda superiore, e lo stabilizzatore di $e_3$ è il gruppo delle matrici $\operatorname{diag}(Q, 1)$ con $Q \in O(2)$ (@fig:lgp-hyperboloid).

::: figure fig:lgp-hyperboloid {fig=g4-lgp-hyperboloid width=1.0}
Il piano iperbolico come spazio omogeneo. (a) La falda superiore di $x^2 + y^2 - z^2 = -1$. Lo stabilizzatore $O(2)$ di $e_3$ muove i punti lungo le circonferenze orizzontali, e i boost $B_r$ nel piano $xz$ portano $e_3$ lungo un'iperbole. Una rotazione dopo un boost raggiunge ogni punto. (b) Il gruppo affine che agisce sul semipiano superiore: il sottogruppo $b = 0$ porta $i$ lungo l'asse immaginario, e il sottogruppo $a = 1$ muove i punti lungo le rette orizzontali. La griglia mostra le immagini di $i$ con $(a, b)$.
:::

Il semipiano superiore è anch'esso un modello di $\mathbf{H}^2$ (@thm:pdh-half-plane-isometries). L'esempio 3 mostra che il gruppo affine vi agisce in modo transitivo con stabilizzatori banali. Le applicazioni $z \mapsto az + b$ con $a > 0$ sono isometrie del semipiano, quindi il gruppo affine è un gruppo di isometrie di dimensione $2$ che agisce su $\mathbf{H}^2$ come agisce su se stesso.

## Campi vettoriali di un'azione

Un'azione liscia trasforma ogni $v \in \mathfrak{g}$ in un campo vettoriale su $M$, il **generatore infinitesimale** di $v$:
$$ V_v(x) = \frac{d}{dt} \Big|_{t = 0} \exp(tv) \cdot x . $$ {#eq:lgp-generator}
Il suo flusso è $\theta_t(x) = \exp(tv) \cdot x$, per il @thm:lgp-exponential. Per $SO(3)$ che agisce su $\mathbb{R}^3$ e $v = \hat{\mathbf{a}}$, la @prop:lgp-rodrigues dà $V_v(\mathbf{x}) = \hat{\mathbf{a}} \mathbf{x} = \mathbf{a} \times \mathbf{x}$, il campo di rotazione $V_{\mathbf{a}}$ del Capitolo 5.

Ora si può spiegare il segno della @sec:lgp-lie-algebra. Prendi un gruppo di matrici che agisce su $\mathbb{R}^n$ con $A \cdot x = Ax$, quindi $V_A(x) = Ax$. Con $[X, Y] = DY \, X - DX \, Y$ dalla @prop:vff-bracket-coordinates,
$$ [V_A, V_B](x) = BAx - ABx = -[A, B] x = -V_{[A, B]}(x) . $$
Quindi $A \mapsto V_A$ inverte la parentesi, e $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$ è questa regola per $SO(3)$. Il motivo è che il flusso $\exp(tA) \cdot x$ moltiplica a sinistra, mentre un campo invariante a sinistra ha flusso $g \exp(tA)$, che moltiplica a destra (@thm:lgp-exponential). I generatori infinitesimali di un'azione a sinistra sono i campi invarianti a destra trasportati su $M$, e i campi invarianti a destra hanno la parentesi opposta. Infatti l'inversione $\iota$ ha $d\iota_e = -\mathrm{id}$ e trasforma ogni campo invariante a sinistra $v^L$ nel campo invariante a destra $-v^R$, quindi $[v^R, w^R] = -[v, w]^R$ (@exr:lgp-right-invariant). Alcuni testi evitano il segno definendo la parentesi di $\mathfrak{g}$ a partire dai campi invarianti a destra.

::: check chk:lgp-actions
1. Trova le orbite e gli stabilizzatori dell'azione di $SO(2)$ su $\mathbb{R}^2$ per rotazioni. Quali orbite sono spazi omogenei della forma $SO(2)/H$?
2. Dimostra che $SL(2, \mathbb{R})$ agisce sul semipiano superiore con $z \mapsto \frac{az + b}{cz + d}$ e che lo stabilizzatore di $i$ è $SO(2)$. Quanto vale $\dim SL(2, \mathbb{R}) - \dim SO(2)$?
3. Calcola i generatori infinitesimali del gruppo affine che agisce su $\mathbb{R}$ con $x \mapsto ax + b$, per $v_1 = \partial/\partial a$ e $v_2 = \partial/\partial b$ in $(1, 0)$, e la loro parentesi.
:::
