---
title: Note
source: content/A5-galois-theory/02-splitting-fields/notes.md
source_hash: "dbb3c411"
translator: agent
reviewed_by: ""
---

## Storia

L'*Arithmetica Universalis* di Newton del 1707 [@newton1707] diede la regola che calcola le somme di potenze delle radici di un'equazione a partire dai suoi coefficienti, le identità della @prop:splf-newton-identities. Non ne diede una dimostrazione. La regola era in uso molto prima che il teorema fondamentale sui polinomi simmetrici (@thm:splf-symmetric-fundamental) avesse una dimostrazione generale. L'@exr:splf-newton-arithmetica dà una dimostrazione nello spirito della regola.

Nel 1770 e nel 1771 due memorie cambiarono lo studio delle equazioni. Nelle *Réflexions* [@lagrange1771] Lagrange si chiese perché funzionano le formule note per le equazioni di terzo e quarto grado. La sua risposta fu che ogni formula si fonda su un'espressione nelle radici che assume pochi valori quando le radici vengono permutate, come il cubo $t^3$ dell'@exr:splf-lagrange, che ne assume due. Un'espressione di questo tipo è radice di un polinomio di basso grado i cui coefficienti sono simmetrici, e quindi noti. Per l'equazione di quinto grado non trovò un'espressione di questo genere, e dubitò che ne esistesse una. La memoria di Vandermonde [@vandermonde1771], letta all'Accademia di Parigi nel 1770, studiò anch'essa le funzioni simmetriche delle radici e risolse $x^{11} - 1 = 0$ per radicali. Entrambi trattarono le radici come quantità astratte, permutate per simmetria, molto prima che i gruppi avessero un nome.

Restava da dire in quale campo stanno le radici. Per Lagrange e Gauss erano numeri complessi. Kronecker [@kronecker1887] voleva calcolare con una radice senza sceglierne una, e costruì il campo $K[x]/(p)$ del @thm:splf-existence, una radice alla volta. La sua costruzione funziona su qualsiasi campo, e con essa il campo di spezzamento divenne un oggetto dell'algebra e non dell'analisi. Nella teoria astratta dei campi di Steinitz [@steinitz1910], il campo di spezzamento è un oggetto a sé, definito a meno di isomorfismo come nel @thm:splf-uniqueness.

## Dove porta questo capitolo

Il Capitolo 3 usa i gradi e la legge della torre per dimostrare che il cubo non si può raddoppiare con riga e compasso. Il Capitolo 4 si chiede quando un polinomio ha radici distinte, in modo che la disuguaglianza del @thm:splf-aut-bound sia un'uguaglianza, e quando un'estensione è un campo di spezzamento: sono le estensioni separabili e normali. Il Capitolo 5 mostra che il campo di spezzamento di $x^{p^n} - x$ su $\mathbb{F}_p$ è l'unico campo con $p^n$ elementi. Il Capitolo 6 mostra che per un campo di spezzamento a radici distinte, i sottogruppi di $\operatorname{Aut}(L/K)$ corrispondono ai campi intermedi, così come i sottogruppi di $V_4$ corrispondono ai cinque campi di $\mathbb{Q}(\sqrt 2, \sqrt 3)$. Il Capitolo 10 usa le funzioni simmetriche di questo capitolo per calcolare discriminanti e risolventi, e con esse i gruppi di Galois.

Il pacchetto `symmetric` viene usato di nuovo nel Capitolo 10. In Mathlib [@mathlib2026], un polinomio che si spezza è `Polynomial.Splits`, il campo di spezzamento è `Polynomial.SplittingField`, e la proprietà di essere un campo di spezzamento è `Polynomial.IsSplittingField`. Il teorema di unicità è `Polynomial.IsSplittingField.algEquiv`. I $K$-automorfismi di $L$ formano il gruppo `L ≃ₐ[K] L`. I polinomi simmetrici sono `MvPolynomial.IsSymmetric`, i polinomi simmetrici elementari sono `MvPolynomial.esymm` e le somme di potenze sono `MvPolynomial.psum`. Il risultante è `Polynomial.resultant`.

## Altri libri

[@dummitfoote2004, Sezione 13.4] tratta i campi di spezzamento e la loro unicità, con $x^3 - 2$, $x^4 - 2$ e $x^p - 1$ come esempi, e la sua Sezione 14.6 tratta le funzioni simmetriche e i discriminanti.
