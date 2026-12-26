---
title: Note
source: content/N9-partial-differential-equations/03-laplace-equation/notes.md
source_hash: "d23e1b58"
translator: agent
reviewed_by: ""
---

## Storia

Laplace studiò l'attrazione degli sferoidi in una memoria apparsa nel 1785 [@laplace1785]. Lì usò un'equazione per il potenziale in coordinate sferiche e successivamente la scrisse come $V_{xx} + V_{yy} + V_{zz} = 0$. Newton aveva trovato l'attrazione dei gusci un secolo prima [@newton1687].

Gauss dimostrò nel 1840 che la media di un potenziale su una sfera priva di masse al suo interno è il valore nel centro. Concluse che un potenziale non può avere un massimo o un minimo in uno spazio privo di masse [@gauss1840]. Il libro di Harnack del 1887 sul potenziale logaritmico contiene la disuguaglianza per funzioni positive e il principio per successioni monotone, nel piano [@harnack1887].

Eberhard Hopf trovò il principio del massimo forte per equazioni a coefficienti variabili nel 1927. Nel 1952 pubblicò il lemma sul punto di bordo, in un articolo di tre pagine [@hopf1952]. Olga Oleinik lo dimostrò indipendentemente nello stesso anno. L'articolo di Weyl del 1940 contiene il lemma della @sec:plp-weyl [@weyl1940].

## Dove porta

Il Capitolo 4 risolve il problema di Dirichlet, con la formula di Poisson per le palle e poi con il metodo di Perron per insiemi generali. Il Capitolo 5 dimostra valori medi e un principio del massimo per l'equazione del calore. Il Capitolo 7 trova le autofunzioni del laplaciano in uno spazio di funzioni integrabili, e il @thm:plp-weyl mostra che sono regolari. Il Capitolo 8 trova soluzioni con energia minima.

## Altri libri

[@evans2010, Sezione 2.2] contiene la proprietà del valor medio, le stime e la disuguaglianza di Harnack nello stesso ordine, e la Sezione 6.4.2 contiene il lemma di Hopf per equazioni ellittiche generali. [@john1982, Capitolo 4] è breve e usa la soluzione fondamentale fin dall'inizio. [@gilbargtrudinger2001, Capitoli 2 e 3] è il riferimento standard per il principio del massimo, il metodo di Perron e il lemma di Hopf.

Mathlib definisce `InnerProductSpace.HarmonicOnNhd`. Contiene la proprietà del valor medio nel piano come `HarmonicOnNhd.circleAverage_eq`, e il teorema di Liouville nel piano come `InnerProductSpace.bounded_harmonic_on_complex_plane_is_constant` [@mathlib2026]. La proprietà del valor medio in $\mathbb{R}^n$, il principio del massimo forte per funzioni armoniche in $\mathbb{R}^n$ e il lemma di Weyl non sono in Mathlib.
