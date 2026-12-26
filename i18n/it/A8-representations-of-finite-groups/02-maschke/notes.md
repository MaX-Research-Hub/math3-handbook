---
title: Note
source: content/A8-representations-of-finite-groups/02-maschke/notes.md
source_hash: "a99398e9"
translator: agent
reviewed_by: ""
---

## Storia

Maschke dimostrò un caso particolare di riducibilità completa in un articolo del 1898 sui coefficienti dei gruppi finiti di sostituzioni lineari [@maschke1898], e il caso generale sui numeri complessi nel 1899 [@maschke1899]. Il titolo afferma che un gruppo finito le cui matrici condividono un blocco di coefficienti nulli è intransitivo, cioè si spezza, come nell'@exr:msk-maschke1899. Nel 1898 Moore, e in modo indipendente Loewy, mostrarono che un gruppo finito di sostituzioni lineari conserva una forma hermitiana definita positiva [@moore1898], che è il @thm:msk-invariant-inner-product. Un anno prima, Hurwitz aveva generato invarianti mediante integrazione sui gruppi $SO(n)$ e $U(n)$ [@hurwitz1897]. Schur utilizzò l'integrale di Hurwitz nel 1924 per dimostrare la riducibilità completa per i gruppi di rotazione. Nel 1925 Weyl estese ciò ai gruppi di Lie compatti semisemplici e, mediante il suo trucco unitario, ai gruppi complessi semisemplici [@weyl1925]. Schur ricostruì la teoria dei caratteri nel 1905 a partire dal suo lemma, usando come strumento principale le somme sul gruppo [@schur1905].

## Dove porta questo capitolo

Il Capitolo 3 applica la media della @sec:msk-averaging a $\operatorname{Hom}(V, W)$ e dimostra l'ortogonalità dei caratteri. La sua Sezione 3.5 inverte la trasformata di Fourier della @def:msk-fourier, e la sua Sezione 3.6 fornisce le proiezioni sulle componenti isotipiche mediante i caratteri. Il Capitolo 10 classifica le rappresentazioni reali, e il Capitolo 11 studia il caso in cui la caratteristica divide $|G|$. Gli anelli semisemplici di A6, Capitoli 10 e 11, costituiscono il contesto del @cor:msk-semisimple. I prodotti scalari, gli operatori unitari e il teorema spettrale di A2, Capitoli 8 e 9, sono gli strumenti della @sec:msk-unitary.

In Mathlib [@mathlib2026], il @thm:msk-maschke è `MonoidAlgebra.Submodule.exists_isCompl`, e fornisce l'istanza `IsSemisimpleModule` per ogni modulo su `MonoidAlgebra k G`. Il @cor:msk-semisimple è l'istanza `IsSemisimpleRing`. L'elemento di media è `GroupAlgebra.average`, l'operatore di media è `Representation.averageMap`, e `Representation.isProj_averageMap` afferma che si tratta di una proiezione sugli invarianti. La @prop:msk-invariants-dim è `FDRep.average_char_eq_finrank_invariants`. Il @thm:msk-invariant-inner-product, il @thm:msk-regular e la @prop:msk-converse non sono ancora in Mathlib in questa forma.

## Altri libri

[@serre1977, Capitolo 1] dimostra il teorema di Maschke mediante entrambe le medie, di una proiezione e di un prodotto scalare, e [@serre1977, Capitolo 2] trova la rappresentazione regolare. [@fultonharris1991, Lezione 1] dimostra la riducibilità completa in poche righe e passa subito ai caratteri. [@jamesliebeck2001, Capitolo 8] dimostra il teorema di Maschke con molti esempi, e mostra dove non vale quando la caratteristica divide $|G|$.
