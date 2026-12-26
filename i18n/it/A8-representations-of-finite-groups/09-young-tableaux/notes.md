---
title: Note
source: content/A8-representations-of-finite-groups/09-young-tableaux/notes.md
source_hash: "9d333b66"
translator: agent
reviewed_by: ""
---

## Storia

Young inserì i numeri $1, \dots, n$ in diagrammi nei suoi articoli sull'analisi delle sostituzioni a partire dal 1900 [@young1901]. Frobenius calcolò i caratteri nello stesso anno [@frobenius1900]. Specht costruì i moduli $S^\lambda$ nel 1935 come spazi di polinomi [@specht1935]. I politabloidi sono la forma di James [@james1978]. Garnir trovò nel 1950 le relazioni che portano il suo nome [@garnir1950]. James dimostrò il teorema del sottomodulo e scrisse la teoria su un campo qualsiasi nelle sue note [@james1978]. Frame, Robinson e Thrall trovarono la formula degli uncini nel 1954 [@frame1954], e Greene, Nijenhuis e Wilf diedero la dimostrazione con la passeggiata sugli uncini nel 1979 [@greenenijenhuiswilf1979]. Murnaghan [@murnaghan1937] e Nakayama [@nakayama1940] trovarono la regola della @sec:ytab-mn. Vershik e Kerov [@vershik1977], e Logan e Shepp [@logan1977], trovarono la forma limite della sezione Link. Okounkov e Vershik ricostruirono la teoria a partire dagli elementi di Jucys-Murphy dell'@exr:ytab-jucys-murphy [@okounkovvershik1996].

## Dove porta questo capitolo

Il Capitolo 10 usa le matrici razionali del @cor:ytab-rational per mostrare che ogni $\chi^\lambda$ ha indicatore di Frobenius-Schur $1$, e conta quindi le permutazioni di quadrato $1$ come $\sum_\lambda f^\lambda$. Il Capitolo 11 studia le rappresentazioni su un campo di caratteristica $p$ che divide $|G|$, tra cui quelle di $S_3$ e $S_4$, dove le dimostrazioni della @sec:ytab-submodule non valgono, come nell'@exr:ytab-submodule-field. I numeri di Kostka e i caratteri $\chi^\lambda$ riappaiono in D6 come coefficienti delle funzioni di Schur, e le rappresentazioni di $\mathrm{GL}_n$ in A11 sono indicizzate dagli stessi diagrammi.

In Mathlib [@mathlib2026], i diagrammi sono `YoungDiagram`, con la coniugata `YoungDiagram.transpose` e il lemma `YoungDiagram.transpose_transpose` dell'@exr:ytab-lean-transpose. I riempimenti della @def:ytab-kostka sono `SemistandardYoungTableau`. I tableaux standard, i moduli di Specht, la formula degli uncini e la regola di Murnaghan-Nakayama non sono ancora in Mathlib.

## Altri libri

[@sagan2001, Capitolo 2] costruisce i moduli di Specht dai politabloidi. Dimostra il teorema del sottomodulo, la base standard, la regola di ramificazione e la regola di Young. [@sagan2001, Capitolo 3] dimostra la formula degli uncini e la corrispondenza di Robinson-Schensted. [@james1978] tratta gli stessi oggetti su un campo qualsiasi. [@fultonharris1991, Lezione 4] lavora con i simmetrizzatori di Young nell'algebra di gruppo e deriva la formula degli uncini dalla formula di Frobenius.
