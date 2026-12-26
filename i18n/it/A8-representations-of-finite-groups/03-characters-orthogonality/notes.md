---
title: Note
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/notes.md
source_hash: "bf27d07d"
translator: agent
reviewed_by: ""
---

## Storia

I caratteri derivano dal determinante di gruppo di Dedekind, oggetto delle sue lettere a Frobenius nel 1896 [@hawkins1971] e dell'@exr:chor-group-determinant. Nello stesso anno Frobenius definì i caratteri di un gruppo finito tramite le costanti $a_{CDE}$ dei prodotti delle somme di classe, come nella @prop:chor-class-sums, e dimostrò le relazioni di ortogonalità [@frobenius1896b]. Solo in seguito interpretò i caratteri come tracce di matrici. Molien aveva scoperto nel 1893 che un'algebra semisemplice su $\mathbb{C}$ è un prodotto di algebre di matrici [@molien1893]. Applicato a $\mathbb{C}[G]$, ciò dà la conta del @thm:chor-basis. Schur diede nel 1905 la dimostrazione del @thm:chor-orthogonality con una media e il suo lemma [@schur1905]. La seconda edizione del libro di Burnside del 1911 [@burnside1911] fece dei caratteri uno strumento per i gruppi finiti.

## Dove porta questo capitolo

Il Capitolo 4 costruisce le tabelle dei caratteri di gruppi piccoli a partire dai risultati di questo capitolo, e completa la tabella di $A_5$ con la @prop:chor-virtual-irreducible. Il Capitolo 5 induce caratteri da sottogruppi e dimostra la reciprocità di Frobenius, con il prodotto scalare della @def:chor-inner-product. Il Capitolo 7 mostra che i valori $\omega_\chi(z_C)$ della @def:chor-central-character sono interi algebrici, e deduce che $\chi(1)$ divide $|G|$. Il Capitolo 11 mostra quanta parte della teoria viene meno quando la caratteristica divide $|G|$.

In Mathlib [@mathlib2026], il carattere di una rappresentazione è `Representation.character`, e per la categoria delle rappresentazioni di dimensione finita è `FDRep.character`. La @prop:chor-basic è `Representation.char_one`, `Representation.char_conj` e `Representation.char_mul_comm`. La @prop:chor-constructions è `Representation.char_tensor`, `Representation.char_dual` e `Representation.char_linHom`. Il @thm:chor-orthogonality è `Representation.char_orthonormal` e `FDRep.char_orthonormal`. La @prop:chor-hom-dim è `Representation.card_inv_mul_sum_char_mul_char_eq_finrank`, con `FDRep.finrank_hom_simple_simple` per il caso irriducibile, e la formula per $\dim V^G$ è `FDRep.average_char_eq_finrank_invariants`. Il @thm:chor-irreducibility è `FDRep.simple_iff_char_is_norm_one`. Il @thm:chor-basis, il @thm:chor-central-idempotents e il @thm:chor-fourier-inversion non sono ancora in Mathlib in questa forma.

## Altri libri

[@serre1977, Capitolo 2] dimostra le relazioni di ortogonalità, il teorema di base e la decomposizione della rappresentazione regolare in modo breve e chiaro, e la Sezione 2.6 contiene le proiezioni sulle componenti isotipiche. [@fultonharris1991, Lezione 2] sviluppa i caratteri con molti esempi, tra cui $S_4$ e i quadrati simmetrico ed esterno. [@jamesliebeck2001, Capitoli 13-16] tratta i caratteri, i prodotti scalari e il carattere regolare lentamente, con molti calcoli svolti. [@isaacs1976, Capitolo 2] costruisce la teoria su $\mathbb{C}$ a partire dall'algebra di gruppo, con le somme di classe e gli idempotenti centrali.
