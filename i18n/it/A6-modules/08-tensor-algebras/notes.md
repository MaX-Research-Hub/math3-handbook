---
title: Note
source: content/A6-modules/08-tensor-algebras/notes.md
source_hash: "1024fc1f"
translator: agent
reviewed_by: ""
---

## Storia

La teoria dell'estensione di Grassmann, del 1844, costruiva i prodotti di vettori che anticommutano e con essi l'algebra esterna di uno spazio [@grassmann1844]. Hamilton trovò i quaternioni nel 1843 e li pubblicò nel 1844, con $i^2 = j^2 = k^2 = ijk = -1$ [@hamilton1844]. Clifford unì le due idee nel 1878 [@clifford1878]. Le sue algebre $\operatorname{Cl}(\mathbb{R}^n, -x_1^2 - \dots - x_n^2)$ sono costruite a partire da $\mathbb{R}$, $\mathbb{C}$ e $\mathbb{H}$, come nell'@exr:talg-clifford1878.

Fitting introdusse gli ideali dei minori nel 1936, per gli anelli dove la forma di Smith non funziona [@fitting1936]. Bourbaki diede alle algebre tensoriale, simmetrica ed esterna di un modulo su un anello commutativo la forma di questo capitolo, con proprietà universali al posto delle basi [@bourbaki1989].

## Dove porta questo capitolo

A9 costruisce l'algebra inviluppante universale di un'algebra di Lie $\mathfrak{g}$ come quoziente di $T(\mathfrak{g})$, come nella @def:talg-symmetric-algebra con la parentesi di Lie al posto di $0$. A10 usa le potenze esterne nel complesso di Koszul, che il Capitolo 3 ha incontrato per $k[x, y]$. A18 studia le algebre libere della @def:talg-free-algebra e i loro quozienti, le algebre date da generatori e relazioni. Gli ideali di Fitting tornano in A7, dove $\operatorname{Fitt}_j$ verifica se un modulo è generato da $j$ elementi in un intorno di un primo.

In Mathlib [@mathlib2026], `TensorAlgebra` è la @def:talg-tensor-algebra e `TensorAlgebra.lift` è il @thm:talg-universal. `FreeAlgebra` è la @def:talg-free-algebra, con `TensorAlgebra.equivFreeAlgebra`. `SymmetricAlgebra` è la @def:talg-symmetric-algebra e `SymmetricAlgebra.equivMvPolynomial` è il punto 2 del @thm:talg-polynomials. `ExteriorAlgebra` è la @def:talg-exterior-algebra, con `ExteriorAlgebra.ι_sq_zero` per $x \wedge x = 0$ e `ExteriorAlgebra.ι_add_mul_swap` per l'@eq:talg-anticommute, e `Module.Basis.exteriorPower` è la base del @thm:talg-exterior-basis. `Matrix.mul_adjugate` e `Matrix.adjugate_mul` sono la @prop:talg-adjugate, `Matrix.isUnit_iff_isUnit_det` è la @prop:talg-det-unit e `Matrix.aeval_self_charpoly` è il @thm:talg-cayley-hamilton. `OrzechProperty.injective_of_surjective_endomorphism` dà la @prop:talg-surjective-injective per gli anelli commutativi. `CliffordAlgebra` è la @def:talg-clifford-algebra, con `CliffordAlgebra.ι_sq_scalar` per $v^2 = q(v)$. `CliffordAlgebraComplex.equiv` è $\operatorname{Cl}(\mathbb{R}, -x^2) \cong \mathbb{C}$ e `CliffordAlgebraQuaternion.equiv`, con $c_1 = c_2 = -1$, è la @prop:talg-clifford-quaternions. Non abbiamo trovato ideali di Fitting in questa versione di Mathlib, quindi lì la @def:talg-fitting-ideal è nuova.

## Altri libri

[@bourbaki1989, Capitolo III] tratta le tre algebre e il determinante su un anello. [@eisenbud1995, Capitolo 20] tratta gli ideali di Fitting. [@lang2002, Capitoli XVI e XIX] e [@dummitfoote2004, Sezione 11.5] presentano le tre algebre con molti esempi.
