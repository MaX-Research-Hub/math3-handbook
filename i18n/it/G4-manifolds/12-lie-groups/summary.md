---
title: Riepilogo
source: content/G4-manifolds/12-lie-groups/summary.md
source_hash: "4a139644"
translator: agent
reviewed_by: ""
---

- Un gruppo di Lie è una varietà liscia con una struttura di gruppo in cui moltiplicazione e inversione sono lisce (@def:lgp-lie-group). Esempi sono $\mathbb{R}^n$, $S^1$, $T^n$, $\mathrm{GL}_n(\mathbb{R})$, il gruppo affine della retta e i quaternioni unitari $S^3$. Le traslazioni a sinistra danno un riferimento globale, quindi ogni gruppo di Lie è orientabile (@prop:lgp-orientable).
- I sottogruppi chiusi di $\mathrm{GL}_n(\mathbb{R})$ definiti da equazioni sono i gruppi di Lie di matrici (@def:lgp-matrix-lie-group), con le dimensioni della @prop:lgp-dimensions. $SU(2)$ è $S^3$ per l'@eq:lgp-quaternion-matrix, e $O(3)$ ha due componenti. Un intorno dell'identità genera un gruppo connesso (@lem:lgp-generated).
- I campi invarianti a sinistra sono determinati dal loro valore in $e$, e le loro parentesi sono invarianti a sinistra (@def:lgp-left-invariant, @thm:lgp-lie-algebra). Quindi $\mathfrak{g} = T_eG$ è un'algebra di Lie (@def:lgp-lie-algebra). Per un gruppo di matrici la parentesi è il commutatore $AB - BA$ (@prop:lgp-commutator), e $\mathfrak{so}(3)$ è $\mathbb{R}^3$ con il prodotto vettoriale (@prop:lgp-so3-cross).
- Le curve integrali dei campi invarianti a sinistra per $e$ sono i sottogruppi a un parametro, e i campi sono completi (@thm:lgp-exponential). L'applicazione esponenziale $\exp(v) = \gamma_v(1)$ è liscia e un diffeomorfismo locale in $0$, ed è $e^A$ per i gruppi di matrici (@def:lgp-exponential, @prop:lgp-exp-local).
- In $SO(3)$, $\exp(\theta\hat{\mathbf{n}})$ è la formula di Rodrigues, l'@eq:lgp-rodrigues, e $\exp$ è suriettiva (@prop:lgp-rodrigues). In $SL(2, \mathbb{R})$ ogni esponenziale ha traccia almeno $-2$, quindi $\operatorname{diag}(-2, -\frac{1}{2})$ non lo è (@prop:lgp-sl2-not-onto).
- Un omomorfismo di gruppi di Lie soddisfa $F \circ \exp = \exp \circ dF_e$, la sua derivata conserva le parentesi, e su un gruppo connesso è determinato dalla sua derivata (@thm:lgp-homomorphism). Quindi $\det e^A = e^{\operatorname{tr} A}$ (@prop:lgp-det-exp).
- Un sottogruppo chiuso di $\mathrm{GL}_n(\mathbb{R})$ è una sottovarietà regolare, con algebra di Lie data dall'@eq:lgp-closed-algebra (@thm:lgp-closed-subgroup). La dimostrazione usa la formula del prodotto di Lie, l'@eq:lgp-lie-product. La retta densa in $T^2$ è un sottogruppo non chiuso, e ogni sottoalgebra di Lie dà un sottogruppo immerso per il teorema di Frobenius (@prop:lgp-subalgebra).
- Un'azione liscia transitiva identifica $M$ con $G/G_x$, e l'applicazione orbita è una submersione (@def:lgp-smooth-action, @thm:lgp-homogeneous). Esempi: $S^2 = SO(3)/SO(2)$ (@prop:lgp-sphere-quotient), $S^n$, $\mathbb{R}P^n$, le grassmanniane e $\mathbf{H}^2 = O^+(2, 1)/O(2)$. I generatori di un'azione a sinistra invertono la parentesi.
- $q \mapsto (v \mapsto q v \bar{q})$ è un omomorfismo di $S^3$ su $SO(3)$ con nucleo $\{\pm 1\}$, e $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ dà $R(\mathbf{n}, \theta)$ (@thm:lgp-su2-so3). Con il sollevamento (@lem:lgp-lifting) si vede che il laccio delle rotazioni di $2\pi$ non si contrae a un punto, mentre il laccio percorso due volte sì (@prop:lgp-loop).
- $\mathfrak{so}(3)$ e $\mathfrak{so}(2, 1) \cong \mathfrak{sl}(2, \mathbb{R})$ differiscono per il segno di una parentesi, nell'@eq:lgp-so21-brackets: è il segno della curvatura di $S^2$ e $\mathbf{H}^2$.
- Al computer, $e^A$ si calcola dividendo per una potenza di $2$ ed elevando al quadrato (@alg:lgp-exp), e la rotazione di un quaternione si ottiene da due prodotti di Hamilton per colonna (@alg:lgp-su2-so3).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L_g$ | la traslazione a sinistra $h \mapsto gh$ | @sec:lgp-lie-groups |
| $\mathbb{H}$ | i quaternioni, con $i^2 = j^2 = k^2 = ijk = -1$ | @sec:lgp-lie-groups |
| $U(n)$ | il gruppo unitario | @sec:lgp-matrix-groups |
| $SU(n)$ | il gruppo unitario speciale | @sec:lgp-matrix-groups |
| $v^L$ | il campo invariante a sinistra con valore $v$ in $e$ | @sec:lgp-lie-algebra |
| $\mathfrak{g}$ | l'algebra di Lie di $G$ | @sec:lgp-lie-algebra |
| $\mathfrak{so}(n)$, $\mathfrak{su}(n)$, $\mathfrak{sl}(n, \mathbb{R})$ | le algebre di Lie di $SO(n)$, $SU(n)$, $SL(n, \mathbb{R})$ | @sec:lgp-lie-algebra |
| $\exp X$ | l'applicazione esponenziale $\mathfrak{g} \to G$ in $X$ | @sec:lgp-exponential |
| $\operatorname{Ad}(g)$ | la derivata in $e$ della coniugazione con $g$ | @sec:lgp-closed-subgroups |
| $G_x$ | lo stabilizzatore di $x$ per un'azione | @sec:lgp-actions |
| $V_v$ | il generatore infinitesimale di $v$ per un'azione | @sec:lgp-actions |
| $\rho(q)$ | la rotazione $v \mapsto q v \bar{q}$ di un quaternione unitario | @sec:lgp-su2-so3 |
