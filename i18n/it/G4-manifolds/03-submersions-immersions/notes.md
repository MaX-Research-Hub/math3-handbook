---
title: Note
source: content/G4-manifolds/03-submersions-immersions/notes.md
source_hash: "546446da"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Whitney del 1936 ha introdotto le nozioni di questo capitolo per le varietà definite con carte [@whitney1936]. Ha definito il rango di un'applicazione liscia, ha usato immersioni ed embedding e ha dimostrato che ogni varietà liscia di dimensione $n$ ha un embedding in $\mathbb{R}^{2n+1}$ e un'immersione in $\mathbb{R}^{2n}$. Le dimostrazioni usano forme normali locali, come nel @thm:sie-rank-theorem, incollate con una partizione dell'unità. Nel 1944 Whitney abbassò le dimensioni a $\mathbb{R}^{2n}$ per gli embedding [@whitney1944] e a $\mathbb{R}^{2n-1}$ per le immersioni quando $n \ge 2$ [@whitney1944b]. Il secondo articolo studia l'ombrello dell'@exr:sie-whitney, l'unico tipo di punto singolare che un'applicazione di una superficie in $\mathbb{R}^3$ non può perdere con piccole perturbazioni.

Il teorema del rango è più antico. Nel XIX secolo era un teorema sulla dipendenza funzionale: se la matrice jacobiana di $n$ funzioni ha rango $r$ vicino a un punto, allora $n - r$ di esse sono funzioni delle altre $r$. Il Passo 3 della dimostrazione del @thm:sie-rank-theorem è questo enunciato.

Hopf trovò l'applicazione $S^3 \to S^2$ nel 1931, per mostrare che un'applicazione tra sfere di dimensioni diverse può essere essenziale [@hopf1931]. Il suo invariante di questa applicazione è il numero di allacciamento di due fibre, e l'@exr:sie-hopf lo calcola per l'applicazione di Hopf. L'applicazione di Hopf rende $S^3$ un fibrato a circonferenze su $S^2$ che non è un prodotto: $S^3$ non è diffeomorfa a $S^2 \times S^1$.

## Dove porta

Il Capitolo 4 dimostra il teorema di Sard: i valori critici di un'applicazione liscia hanno misura nulla, quindi quasi ogni valore è regolare, e il @thm:sie-regular-level-set si applica a quasi ogni insieme di livello. Poi dimostra il teorema di embedding di Whitney nella forma semplice: ogni varietà è diffeomorfa a una sottovarietà regolare di un qualche $\mathbb{R}^N$. Il Capitolo 6 costruisce i fibrati vettoriali, le cui proiezioni sono submersioni con la forma locale del @cor:sie-local-forms. Il Capitolo 12 mostra che i gruppi matriciali della @sec:sie-level-sets sono gruppi di Lie, e usa lo spazio tangente in $I$, le matrici antisimmetriche per $O(n)$, come algebra di Lie.

## Altri libri

[@lee2013, Capitolo 4 e Capitolo 5] è la fonte più vicina a questo capitolo. Dimostra il teorema del rango nello stesso modo, tratta le sottovarietà regolari e immerse con carte adattate, e ha gli stessi esempi della figura a otto e della retta densa. [@tu2011, Capitolo 9 e Capitolo 11] dimostra prima il teorema dell'insieme di livello regolare e poi il teorema del rango, con molti gruppi matriciali come esempi. [@guillemin1974, Capitolo 1] lavora con varietà in $\mathbb{R}^N$ fin dall'inizio, quindi tutte le sue sottovarietà sono regolari, e arriva ai teoremi locali di immersione e submersione in poche pagine. Il suo capitolo seguente, sulla trasversalità, è una buona lettura dopo questo.

Mathlib ha `Manifold.IsImmersionAt` e `Manifold.IsImmersion`, e `Manifold.IsSubmersionAt` e `Manifold.IsSubmersion`, insieme a `Manifold.IsSmoothEmbedding` [@mathlib2026]. Le sue immersioni sono definite con la forma normale locale del @cor:sie-local-forms, attraverso carte in cui l'applicazione è l'inclusione di un complementare, non con un differenziale iniettivo. In dimensione finita le due definizioni coincidono, per il @thm:sie-rank-theorem. I gruppi ortogonali sono `Matrix.orthogonalGroup` e `Matrix.specialOrthogonalGroup`, e la struttura liscia della sfera arriva con il lemma `contMDiff_coe_sphere` dell'@exr:sie-lean. Al momento della scrittura Mathlib non ha l'applicazione di Hopf.
