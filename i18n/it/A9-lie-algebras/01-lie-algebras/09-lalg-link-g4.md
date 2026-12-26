---
title: "Collegamento: gruppi di Lie"
source: content/A9-lie-algebras/01-lie-algebras/09-lalg-link-g4.md
source_hash: "33d7e5d4"
translator: agent
reviewed_by: ""
---

La Sezione 1.8 ha trovato le algebre classiche come vettori tangenti dei gruppi di matrici, con le curve e l'esponenziale di matrice. G4 fa lo stesso per ogni gruppo di Lie, con gli strumenti delle varietà differenziabili. Chi arriva da G4 può leggere questo volume come l'algebra sottostante ai gruppi di Lie di G4.

## L'algebra di Lie di un gruppo di Lie {#sec:lalg-link-g4-groups link=G4}

G4 definisce un [[lie-group|gruppo di Lie]] come una varietà differenziabile con una legge di gruppo tale che il prodotto e l'inverso sono applicazioni differenziabili (@def:lgp-lie-group). Un [[left-invariant-vector-field|campo vettoriale invariante a sinistra]] è un campo vettoriale che ogni traslazione a sinistra manda in sé (@def:lgp-left-invariant). Il [[lie-bracket-vector-fields|commutatore]] di due campi di questo tipo è ancora invariante a sinistra. Così lo spazio tangente $T_eG$ nell'identità viene dotato di un commutatore, e il @thm:lgp-lie-algebra dimostra che esso soddisfa gli assiomi. Con questo commutatore $T_eG$ è l'[[lie-algebra-of-group|algebra di Lie del gruppo di Lie]] $G$.

G4 enuncia gli assiomi per spazi vettoriali reali, con l'antisimmetria al posto di $[x, x] = 0$ (@def:lgp-lie-algebra). Su $\mathbb{R}$ le due regole sono equivalenti, per la Sezione 1.2. Quindi un'algebra di Lie nel senso di G4 è un'algebra di Lie reale nel senso della @def:lalg-lie-algebra.

Per i [[matrix-lie-group|gruppi di Lie di matrici]] la @prop:lgp-commutator mostra che il commutatore dei campi invarianti a sinistra è il commutatore $AB - BA$ nell'identità. Quindi le algebre della Sezione 1.8 sono le algebre di Lie dei loro gruppi nel senso di G4. La @prop:lgp-so3-cross è la @prop:lalg-so3-cross, e la @prop:lgp-det-exp è la @prop:lalg-det-exp. Il gruppo affine delle applicazioni $x \mapsto ax + b$ con $a > 0$ ha l'algebra di Lie con $[v_1, v_2] = v_2$ della @prop:lalg-dim-two.

## Omomorfismi e sottogruppi {#sec:lalg-link-g4-subgroups link=G4}

Un omomorfismo differenziabile tra gruppi di Lie ha una derivata nell'identità, e il @thm:lgp-homomorphism mostra che questa derivata è un omomorfismo di algebre di Lie. Nella direzione opposta, la @prop:lgp-subalgebra costruisce da ogni sottoalgebra di Lie dell'algebra di Lie di $G$ un sottogruppo connesso di $G$ con quella algebra di Lie. Quindi le sottoalgebre della Sezione 1.4 corrispondono ai sottogruppi connessi.

La corrispondenza non è perfetta, poiché gruppi diversi possono avere la stessa algebra di Lie. G4 costruisce un omomorfismo da $SU(2)$, i quaternioni unitari, su $SO(3)$ con nucleo $\{\pm 1\}$ (@thm:lgp-su2-so3). La sua derivata è un isomorfismo di algebre di Lie, e l'@exr:lalg-su2 lo trova per mezzo di matrici. I due gruppi differiscono nei loro centri e nei loro gruppi fondamentali, ma non nelle loro algebre di Lie.

## Il terzo teorema di Lie {#sec:lalg-link-g4-third link=G4}

Il terzo teorema di Lie afferma che ogni algebra di Lie proviene da un gruppo. Lo enunciamo senza dimostrazione.

Ogni algebra di Lie reale $L$ di dimensione finita è l'algebra di Lie di un gruppo di Lie connesso $G$ con gruppo fondamentale banale. Un tale $G$ è unico a meno di isomorfismo [@hall2015, Sezione 5.10].

Una dimostrazione usa il teorema di Ado per immergere $L$ in un $\mathfrak{gl}_n(\mathbb{R})$. Poi la @prop:lgp-subalgebra dà un sottogruppo connesso di $GL_n(\mathbb{R})$ con algebra di Lie $L$, e si prende il suo rivestimento universale. I gruppi $SU(2)$ e $SO(3)$ condividono l'algebra di Lie $\mathfrak{so}_3$, e $SU(2)$, la sfera $S^3$, è quello con gruppo fondamentale banale.
