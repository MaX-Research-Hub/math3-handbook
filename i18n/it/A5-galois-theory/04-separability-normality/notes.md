---
title: Note
source: content/A5-galois-theory/04-separability-normality/notes.md
source_hash: "16089b72"
translator: agent
reviewed_by: ""
---

## Storia

L'elemento primitivo è più antico della parola campo. Galois [@galois1846] iniziò la sua memoria del 1830 con esso. Data un'equazione con radici distinte $a, b, c, \dots$, egli formò una funzione $V = Aa + Bb + Cc + \dots$ con coefficienti interi scelti in modo che i suoi valori, al permutare delle radici, siano tutti distinti. Ogni radice è allora una funzione razionale di $V$. Questo è il @thm:sepn-primitive-element per il campo di spezzamento, con la stessa scelta di coefficienti che evita un numero finito di coincidenze come nella @fig:sepn-primitive. Galois suppone le radici distinte, e su $\mathbb{Q}$ questo non costa nulla.

Steinitz [@steinitz1910] scrisse la prima teoria astratta dei campi nel 1910. Incontrò campi di caratteristica $p$ che non sono perfetti, come $\mathbb{F}_p(t)$, e introdusse le estensioni separabili e inseparabili che questo capitolo studia. Dimostrò inoltre che un'estensione finita è semplice esattamente quando ha un numero finito di campi intermedi (@exr:sepn-steinitz).

Artin [@artin1944] ricostruì la teoria di Galois sull'algebra lineare nelle sue lezioni a Notre Dame. Le estensioni normali nel suo senso sono i campi di spezzamento di polinomi separabili. La sua dimostrazione del teorema dell'elemento primitivo conta i campi intermedi, come nell'@exr:sepn-artin, e il conteggio delle immersioni nella @sec:sepn-embeddings segue il suo approccio.

## Dove porta questo capitolo

Il Capitolo 5 costruisce i campi finiti, che sono perfetti e normali su $\mathbb{F}_p$, e mostra che le loro estensioni sono semplici, con un generatore del gruppo ciclico come elemento primitivo. Il Capitolo 6 chiama un'estensione finita normale e separabile un'estensione di Galois, e per la @prop:sepn-aut-equality queste sono le estensioni con esattamente $[L : K]$ automorfismi. Il teorema fondamentale mette in corrispondenza i loro campi intermedi con i sottogruppi del gruppo di Galois, e la @fig:sepn-primitive-lattice è una prima occhiata a tale reticolo. Il Capitolo 10 usa il massimo comune divisore con la derivata per verificare che un polinomio abbia radici distinte prima di calcolare il suo gruppo di Galois.

Il pacchetto `separable` importa `numfield` dal Capitolo 1. In Mathlib [@mathlib2026], `Polynomial.derivative` è la derivata formale, e `Polynomial.Separable f` afferma che $f$ e $f'$ sono coprimi, come in `Polynomial.separable_def`. `Polynomial.nodup_roots` trasforma la separabilità in radici distinte, e `Irreducible.separable` è il @thm:sepn-char-zero in caratteristica 0. I campi perfetti sono `PerfectField`, con `PerfectField.ofFinite` per i campi finiti. Le estensioni normali sono `Normal`, con `Normal.of_isSplittingField` per un verso del @thm:sepn-normal-splitting. Le immersioni sono `Field.Emb`, contate da `Field.finSepDegree`, e il teorema dell'ultima sezione di questo capitolo è `Field.exists_primitive_element`.

## Altri libri

[@dummitfoote2004, Sezione 13.5] tratta i polinomi separabili e inseparabili, con $x^p - t$ su $\mathbb{F}_p(t)$ e i campi perfetti. Le estensioni normali e il teorema dell'elemento primitivo compaiono nelle Sezioni 14.2 e 14.4, dove la dimostrazione usa il teorema fondamentale per contare i campi intermedi.
