---
title: Note
source: content/A6-modules/13-central-simple-algebras/notes.md
source_hash: "713fcb38"
translator: agent
reviewed_by: ""
---

## Storia

Hamilton trovò i quaternioni nel 1843 e li descrisse nel 1844 [@hamilton1844]. Frobenius dimostrò nel 1878 che $\mathbb{R}$, $\mathbb{C}$ e $\mathbb{H}$ sono le uniche algebre a divisione reali [@frobenius1878], e questo è il @thm:csa-frobenius. Wedderburn dimostrò il @thm:csa-little-wedderburn nel 1905 [@wedderburn1905]. Dickson diede una dimostrazione nello stesso anno. La dimostrazione con l'equazione delle classi nella @sec:csa-little-wedderburn è di Witt del 1931 [@witt1931].

Skolem dimostrò il @thm:csa-skolem-noether nel 1927 [@skolem1927], e Noether lo trovò di nuovo nel 1933, nel suo studio delle algebre per mezzo dei moduli [@noether1933]. Brauer definì il gruppo delle classi di algebre nel 1929 [@brauer1929] e ne studiò i campi di spezzamento, come nell'@exr:csa-brauer1929. Nel 1932 Brauer, Hasse e Noether dimostrarono che ogni algebra a divisione centrale su un campo numerico è ciclica [@brauerhassenoether1932], e Albert trovò lo stesso risultato in un lavoro con Hasse.

## Dove porta questo capitolo

A10 calcola $\operatorname{Br}(L/k) \cong H^2(G, L^\times)$ con la coomologia di Galois, e T6 trova i gruppi di Brauer dei campi locali e globali. A8 usa il @thm:csa-little-wedderburn e il @thm:csa-skolem-noether per le rappresentazioni su campi non algebricamente chiusi. Il Capitolo 14 mostra che l'equivalenza di Brauer è l'equivalenza di Morita: $A$ e $M_n(A)$ hanno gli stessi moduli.

In Mathlib [@mathlib2026], `QuaternionAlgebra R a b c` ha $i^2 = a + bi$ e $j^2 = c$, quindi $(a, b)_k$ è `ℍ[k, a, 0, b]`, scritto `ℍ[k, a, b]`. `Quaternion.normSq` è la norma di `ℍ[R]`, il caso $a = b = -1$ dell'@eq:csa-norm, e `Quaternion.instDivisionRing` fa di `ℍ[R]` un anello a divisione su un campo ordinato. `Algebra.IsCentral` e `IsSimpleRing` danno la @def:csa-central-simple, e `Subalgebra.centralizer` è la @def:csa-centralizer. `IsBrauerEquivalent` è la @def:csa-brauer-equivalence, e `BrauerGroup K` è l'insieme delle classi, ancora senza la legge di gruppo del @thm:csa-brauer-group. L'istanza `littleWedderburn` è il @thm:csa-little-wedderburn. In Mathlib non si trovano il teorema di Skolem-Noether, il teorema del doppio centralizzatore né il teorema di Frobenius.

## Altri libri

[@lam2001] tratta gli anelli a divisione nel Capitolo 5: il piccolo teorema di Wedderburn, le algebre di quaternioni e quelle cicliche, e i sottocampi massimali con i teoremi di Skolem-Noether e del doppio centralizzatore.
