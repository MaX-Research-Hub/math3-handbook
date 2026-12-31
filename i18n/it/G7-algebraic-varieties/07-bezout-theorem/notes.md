---
title: Note
source: content/G7-algebraic-varieties/07-bezout-theorem/notes.md
source_hash: "3394669f"
translator: agent
reviewed_by: ""
---

## Storia

Nella prima metà del Settecento il numero $de$ era già in uso, e portò a un rompicapo. Due cubiche hanno nove punti in comune, ma nove punti dovrebbero determinare un'unica cubica. Gabriel Cramer lo descrisse nel suo libro del 1750 [@cramer1750]. Leonhard Euler gli dedicò un articolo stampato nello stesso anno [@euler1750]. Étienne Bézout studiò l'eliminazione delle incognite da sistemi con un numero qualsiasi di equazioni. Nel suo libro del 1779 l'ultima equazione ha in generale come grado il prodotto dei gradi [@bezout1779].

Max Noether pubblicò il suo teorema sulle forme $AF + BG$ nel 1873 [@noether1873]. Il teorema sul nono punto di due cubiche è dovuto a Michel Chasles [@eisenbudgreenharris1996]. Arthur Cayley enunciò una formula per tutti i gradi nel 1843, ma senza la condizione necessaria. Isaak Bacharach corresse l'errore nella sua dissertazione del 1881 [@eisenbudgreenharris1996]. Il suo articolo del 1886 porta il nome di Cayley nel titolo [@bacharach1886]. Pascal enunciò il suo teorema sull'esagono nel 1640, su un singolo foglio stampato [@pascal1640].

## Dove porta

Il Capitolo 8 usa il @cor:bzt-noether-smooth per trovare tutte le funzioni su una curva piana liscia con poli assegnati, e quindi il genere della curva. Il Capitolo 9 scoppia i punti di una curva, e i numeri della @prop:bzt-singular-bound diventano la differenza tra due generi.

Il Volume T4 usa il @thm:bzt-cayley-bacharach per la legge di gruppo su una cubica liscia: i nove punti di due terne di rette mostrano che l'addizione è associativa. Il Volume G2 dimostra di nuovo il teorema di Pascal con la geometria proiettiva, senza un conteggio.

Per varietà di dimensione superiore la lunghezza dell'anello locale non è sempre il numero giusto. Se $X$ e $Y$ hanno dimensioni complementari in $\mathbb{P}^n$, la formula di Serre corregge la lunghezza di $\mathcal{O}_p/(I(X) + I(Y))$ con ulteriori termini. Nel @thm:bzt-hypersurface questi termini sono $0$, perché la forma non è uno zero divisore. Nel linguaggio degli schemi, $\mathcal{O}_p/(F, G)_p$ è l'anello dello schema $F \cap G$ in $p$, e l'@exr:bzt-cayley-bacharach ha una versione per questi schemi di dimensione $0$.

In Mathlib [@mathlib2026] il risultante è `Polynomial.resultant`, e `Polynomial.resultant_eq_zero_iff` dice quando è $0$. Il polinomio che coincide con i coefficienti di $p/(1 - X)^d$ per esponenti grandi è `Polynomial.hilbertPoly p d`. Al momento della scrittura non abbiamo trovato lì un teorema di Bézout per curve piane.

## Altri libri

Fulton presenta le sette regole nel Capitolo 3, e il teorema di Bézout con il teorema di Noether nel Capitolo 5 [@fulton1969]. Harris tratta i polinomi di Hilbert nella Lezione 13 e il grado nella Lezione 18, con molti esempi [@harris1992]. Eisenbud, Green e Harris raccontano la storia del nono punto da Pappo all'algebra moderna [@eisenbudgreenharris1996]. Brieskorn e Knörrer dimostrano il teorema di Bézout nel Capitolo 6 e trattano le formule di Plücker nel Capitolo 9 [@brieskornknorrer1986].
