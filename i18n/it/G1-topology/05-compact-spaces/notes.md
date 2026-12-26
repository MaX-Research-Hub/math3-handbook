---
title: Note
source: content/G1-topology/05-compact-spaces/notes.md
source_hash: "a1413c06"
translator: agent
reviewed_by: ""
---

## Storia

N3 racconta come la proprietà di ricoprimento degli intervalli chiusi e limitati sia nata dal lavoro di Heine e Borel. Maurice Fréchet coniò la parola «compatto» nella sua tesi del 1906, per la proprietà che ogni insieme infinito abbia un punto di accumulazione [@frechet1906], che è la compattezza per punti di accumulazione nel linguaggio della @sec:tcpt-variants. Negli spazi metrici questa proprietà coincide con la forma per ricoprimenti, così per alcuni anni i due significati convissero.

Pavel Aleksandrov e Pavel Urysohn scrissero nel 1924 un articolo sulla teoria degli spazi topologici [@alexandroffurysohn1924]. Lì chiamarono bicompatto uno spazio quando ogni ricoprimento aperto ha un sottoricoprimento finito. Questa è la nostra compattezza, e l'@exr:tcpt-bicompact la confronta con la forma di Fréchet. La parola bicompatto durò decenni, soprattutto nei testi russi, e in seguito la parola «compatto» ne prese il significato. Nello stesso volume della Mathematische Annalen, Aleksandrov studiò la metrizzazione degli spazi localmente compatti [@alexandroff1924]. La compattificazione a un punto porta il suo nome a partire da questo articolo, ed è spesso chiamata compattificazione di Aleksandrov.

Felix Hausdorff inserì la proprietà di separazione della @def:tcpt-hausdorff tra i suoi assiomi per uno spazio nel 1914 [@hausdorff1914]. Quindi gli spazi che portano il suo nome erano, per lui, tutti gli spazi.

## Dove porta questo capitolo

Il Capitolo 6 dimostra che ogni spazio di Hausdorff compatto è normale, e il Capitolo 7 vi costruisce funzioni continue con il lemma di Urysohn. Il Capitolo 8 caratterizza la compattezza con le reti e gli ultrafiltri, e il Capitolo 9 dimostra che ogni prodotto di spazi compatti è compatto. Le applicazioni proprie tornano in G4, dove sono le applicazioni tra varietà che si comportano bene all'infinito, e la compattificazione a un punto del piano è la sfera di Riemann di N5.

## Altri libri

[@munkres2000, Capitolo 3] tratta gli spazi compatti, la compattezza per punti di accumulazione e la compattezza locale con la compattificazione a un punto. [@engelking1989, Capitolo 3] tratta in profondità gli spazi compatti, con le applicazioni proprie sotto il nome di applicazioni perfette, e la compattezza numerabile. In Mathlib uno spazio compatto è `CompactSpace` e un insieme compatto è `IsCompact`, con la forma dei ricoprimenti `isCompact_iff_finite_subcover` e la forma degli insiemi chiusi `isCompact_iff_finite_subfamily_closed`. Gli spazi di Hausdorff sono `T2Space`. I fatti della @sec:tcpt-hausdorff sono `IsClosed.isCompact`, `IsCompact.isClosed`, `IsCompact.image` e `Continuous.homeoOfEquivCompactToT2`, e i prodotti finiti usano `IsCompact.prod`. Mathlib ha `SeqCompactSpace` e `LocallyCompactSpace`, e la compattificazione a un punto è `OnePoint`. Le sue applicazioni proprie sono `IsProperMap`. Mathlib le definisce come applicazioni continue che restano chiuse dopo il prodotto con ogni spazio, e `isProperMap_iff_isClosedMap_and_compact_fibers` e `isProperMap_iff_isCompact_preimage` collegano questa definizione con la nostra [@mathlib2026].
