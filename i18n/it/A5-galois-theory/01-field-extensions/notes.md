---
title: Note
source: content/A5-galois-theory/01-field-extensions/notes.md
source_hash: "0774ba21"
translator: agent
reviewed_by: ""
---

## Storia

I campi di numeri vennero prima della nozione astratta di campo. Dedekind li chiamava Körper, «corpo»: un insieme di numeri complessi chiuso rispetto alle quattro operazioni. La sua memoria del 1877, ora disponibile in inglese come [@dedekind1996], studia i campi di grado finito su $\mathbb{Q}$ e i numeri interi algebrici in essi. Dedekind dimostrò che le somme e i prodotti di numeri interi algebrici sono ancora numeri interi algebrici. Il ragionamento è quello dell'@exr:fext-sum-module: un modulo finitamente generato chiuso rispetto alla moltiplicazione per un elemento costringe quell'elemento a essere radice di un polinomio monico.

Kronecker adottò la visione opposta nel 1887 [@kronecker1887]. Non voleva supporre che una radice di un polinomio esistesse come numero complesso. Calcolò invece con i polinomi modulo il polinomio irriducibile: è la costruzione $K[x]/(m)$ del @thm:fext-simple-structure e dell'@exr:fext-kronecker. In questo modo una radice è una classe di resti, e le stesse regole valgono per qualunque radice complessa si abbia in mente.

Steinitz costruì la teoria astratta nel 1910 [@steinitz1910]. I suoi campi non devono stare in $\mathbb{C}$ e possono avere caratteristica prima. Definì il grado di un'estensione come la dimensione di uno spazio vettoriale e dimostrò la legge della torre in quella forma. Divise gli elementi in algebrici e trascendenti, e dimostrò che algebrico su algebrico è algebrico. Caratterizzò inoltre le estensioni finite che sono semplici, il risultato dell'@exr:fext-steinitz.

Hermite dimostrò nel 1873 che $e$ è trascendente [@hermite1873]. Fu il primo numero già noto in altre parti della matematica di cui si dimostrò la trascendenza. Lindemann adattò il metodo di Hermite a $\pi$ nel 1882 [@lindemann1882]. Poiché un numero che si può costruire con riga e compasso è algebrico, il suo teorema chiuse l'antico problema della quadratura del cerchio.

## Dove porta questo capitolo

Il Capitolo 2 aggiunge tutte insieme le radici di un polinomio e costruisce i campi di spezzamento, con la costruzione di Kronecker di questo capitolo come passaggio. Il Capitolo 3 applica la legge della torre alle costruzioni con riga e compasso: ogni numero costruibile ha grado una potenza di 2 su $\mathbb{Q}$, quindi $\sqrt[3]{2}$ non è costruibile. Il Capitolo 5 costruisce ogni campo finito come $\mathbb{F}_p[x]/(m)$, come $\mathbb{F}_4$ è stato costruito qui. Il Capitolo 6 mostra che i campi intermedi di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ e $\mathbb{Q}(\sqrt[3]{2}, \omega)$ trovati in questo capitolo sono tutti. Il Capitolo 11 ritorna agli elementi trascendenti e a $\overline{\mathbb{Q}}$. La norma e la traccia tornano nel Capitolo 10, dove aiutano a calcolare i gruppi di Galois, e nella teoria algebrica dei numeri, dove la norma di un ideale generalizza la norma di un elemento.

Il pacchetto `numfield` è usato in ogni capitolo successivo di questo volume. In Mathlib [@mathlib2026], un'estensione è una coppia di campi con `Algebra K L`, un campo intermedio è `IntermediateField K L`, il campo $K(S)$ è `IntermediateField.adjoin K S`, il polinomio minimo è `minpoly K α` e il grado è `Module.finrank K L`. Il teorema che un'estensione finita è algebrica è `Algebra.IsAlgebraic.of_finite`, e la norma e la traccia sono `Algebra.norm K` e `Algebra.trace K L`.

## Altri libri

[@dummitfoote2004, Capitolo 13] tratta gli stessi argomenti nelle sue prime due sezioni: estensioni di campi, $K(\alpha) \cong K[x]/(m_\alpha)$, la legge della torre, estensioni algebriche e composti, con le costruzioni con riga e compasso subito dopo. La sua Sezione 14.2 tratta la norma e la traccia in esercizi. [@dedekind1996] è ancora una buona prima lettura sui campi di numeri algebrici, con l'introduzione di Stillwell alla storia.
