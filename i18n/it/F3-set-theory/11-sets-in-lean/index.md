---
title: "Insiemi in Lean: tipi, Set, Cardinal, Ordinal e ZFSet"
source: content/F3-set-theory/11-sets-in-lean/index.md
source_hash: "075e2b7e"
translator: agent
reviewed_by: ""
---

Ogni capitolo di questo volume finiva con una sezione su Lean. Questo capitolo raccoglie quelle sezioni e spiega le basi su cui poggiano. Lean non è costruito su ZFC. I suoi oggetti sono termini e ogni termine ha un tipo. Perciò le domande di questo volume, sugli insiemi, le grandezze e i buoni ordinamenti, assumono quattro forme diverse in Lean, e la @fig:stl-opening le mostra.

::: figure fig:stl-opening {fig=f3-stl-opening width=0.95}
I quattro modi di parlare di insiemi in Lean, in questo capitolo. Un `Set α` è un predicato su un tipo. Un `Cardinal` è un tipo a meno di equivalenza, un `Ordinal` è un buon ordinamento a meno di isomorfismo e un `ZFSet` è un pre-insieme a meno di uguaglianza per estensione.
:::

La Sezione 11.1 spiega `Set α`, il tipo dei predicati su un tipo, e in che cosa differisce da un insieme di ZFC. Le Sezioni 11.2 e 11.3 costruiscono cardinali e ordinali come quozienti e incontrano gli universi di Lean. La Sezione 11.4 riguarda la scelta, che è un assioma di Lean. La Sezione 11.5 costruisce `ZFSet`, un modello di ZFC dentro Lean. La Sezione 11.6 dimostra di nuovo in Lean il traguardo di questo volume e la Sezione 11.7 confronta le classi di ZFC con gli universi di Lean.

Tutti i listati di questo capitolo sono stati verificati con Lean 4 e Mathlib. Ogni esercizio è un frammento di Lean da completare e ogni soluzione compila.

## Obiettivi

Dopo questo capitolo saprai:

- leggere `Set α` come il tipo dei predicati su `α` e dimostrare piccoli fatti sugli insiemi con `ext` e `simp`;
- spiegare come Mathlib costruisce `Cardinal` e `Ordinal` come quozienti e perché vivono un universo più in alto;
- leggere il paradosso di Burali-Forti come l'enunciato `not_small_ordinal` sugli universi;
- trovare i tre assiomi di Lean con `#print axioms` e individuare dove una dimostrazione usa la scelta;
- spiegare come i pre-insiemi e il loro quoziente `ZFSet` danno un modello di ZFC e trovare gli assiomi di ZFC come teoremi di Mathlib;
- seguire passo per passo la dimostrazione in Lean di $2^{\aleph_0} \ne \aleph_\omega$;
- confrontare le classi proprie di ZFC con gli universi di Lean.

## Prerequisiti

Ti servono gli assiomi del Capitolo 1, con le classi e il teorema che esclude l'insieme universo (@def:zfc-class, @thm:zfc-no-universal-set, @def:zfc-zfc). Ti servono i tipi d'ordine e il paradosso di Burali-Forti del Capitolo 3 (@def:wo-order-type, @thm:wo-burali-forti), i cardinali del Capitolo 6 (@def:crd-cardinal, @thm:crd-hessenberg) e il lemma di Zorn del Capitolo 7 (@thm:cho-zorn). La Sezione 11.6 usa il teorema di König e il suo corollario del Capitolo 8 (@thm:cof-konig, @cor:cof-continuum-not-aleph-omega). Devi saper leggere brevi dimostrazioni in Lean, come insegna il Capitolo 12 di F1.
