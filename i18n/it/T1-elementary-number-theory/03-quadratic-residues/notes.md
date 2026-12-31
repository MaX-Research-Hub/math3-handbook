---
title: Note
source: content/T1-elementary-number-theory/03-quadratic-residues/notes.md
source_hash: "19b53689"
translator: agent
reviewed_by: ""
---

## Storia

Fermat sapeva quali primi dividono i numeri della forma $x^2 + 1$ e $x^2 - 2$, ed Eulero dedicò molti anni a capire quali primi dividono $x^2 - a$. Trovò il criterio del @thm:qres-euler-criterion negli anni Quaranta del Settecento e lo dimostrò in un articolo scritto nel 1755 e pubblicato nel 1761 [@euler1761]. Nella stessa opera studiò i residui di potenze superiori, oggetto del @thm:ord-power-residue.

Adrien-Marie Legendre introdusse il simbolo $\left(\frac{a}{p}\right)$ nel suo *Essai sur la théorie des nombres* del 1798 [@legendre1798]. Con esso enunciò la reciprocità quadratica nella forma dimostrata nel Capitolo 4, ma la sua dimostrazione aveva delle lacune. Gauss dedicò la Sezione 4 delle *Disquisitiones Arithmeticae* del 1801 ai residui quadratici [@gauss1801]. Trovò i casi $-1$, $\pm 2$, $\pm 3$, $\pm 5$ e $\pm 7$ uno alla volta, e poi diede la prima dimostrazione completa della reciprocità. Il lemma del @thm:qres-gauss-lemma deriva dalla sua terza dimostrazione, pubblicata nel 1808.

Alberto Tonelli pubblicò il suo algoritmo per la radice quadrata nel 1891 [@tonelli1891], e Michele Cipolla diede il suo metodo nel 1903. Daniel Shanks riscoprì il metodo dell'@alg:qres-sqrt e lo descrisse nel 1973 [@shanks1973]. Da allora è il metodo standard per moduli primi.

Il minimo non residuo ha una lunga storia per conto suo. Ivan Vinogradov dimostrò nel 1919 che $n_p < p^{c}$ per ogni $c > 1/(2\sqrt{e})$ e per $p$ sufficientemente grande. David Burgess migliorò l'esponente portandolo a $1/(4\sqrt{e})$ nel 1957 [@burgess1957], con una nuova stima per le somme di simboli di Legendre su intervalli brevi. Eric Bach dimostrò la stima $n_p < 2 (\ln p)^2$ sotto l'ipotesi di Riemann generalizzata nel 1990 [@bach1990]. Con essa, l'algoritmo di Tonelli-Shanks diventa deterministico.

## Dove porta

Il Capitolo 4 dimostra la reciprocità quadratica, che calcola $\left(\frac{q}{p}\right)$ a partire da $\left(\frac{p}{q}\right)$, ed estende il simbolo ai moduli dispari come simbolo di Jacobi. Il Capitolo 6 parte da una radice quadrata di $-1$ modulo un primo $p \equiv 1 \pmod 4$, trovata come nella @sec:qres-minus-one-two, e scrive $p$ come somma di due quadrati. Il Capitolo 11 trasforma il criterio di Eulero nel test di Solovay-Strassen per i numeri primi. Al di fuori di questo volume, i conteggi della @sec:qres-sums sono i primi casi di conteggio di punti su curve su campi finiti, un argomento di T2.

## Altri libri

[@irelandrosen1990, Capitolo 5] tratta i residui, il lemma di Gauss e la reciprocità in poche pagine, con più algebra. [@nivenzuckerman1991, Sezione 3.1] contiene il materiale di questo capitolo con molti esercizi, comprese congruenze modulo $2^k$.
