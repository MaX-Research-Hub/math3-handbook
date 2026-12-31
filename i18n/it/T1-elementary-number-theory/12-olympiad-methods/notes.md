---
title: Note
source: content/T1-elementary-number-theory/12-olympiad-methods/notes.md
source_hash: "ca2cedfd"
translator: agent
reviewed_by: ""
---

## Storia

Le Olimpiadi Internazionali di Matematica nacquero in Romania nel 1959 con sette paesi, e la teoria dei numeri c'è stata in quasi ogni edizione da allora. I testi dei problemi di questo capitolo sono quelli delle gare ufficiali [@imo1964; @imo1978; @imo1981; @imo1986; @imo1988; @imo1990; @imo1999; @imo2000; @imo2003; @imo2005; @imo2006; @imo2007]. Il testo ufficiale inglese del 1981 chiede il massimo di $m^3 + n^3$; molte fonti più recenti riportano $m^2 + n^2$, e in tutti e due i casi il valore massimo si ottiene per la stessa coppia.

Il lemma del sollevamento dell'esponente è antico. La memoria di Lucas del 1878 sulle successioni di Fibonacci e di Lucas espone come cresce la potenza di $p$ in un termine quando l'indice viene moltiplicato per $p$ [@lucas1878]. Questo è il lemma per queste successioni. Il nome e la forma del @thm:oly-lte vengono dalla preparazione alle Olimpiadi.

Bang dimostrò nel 1886 che $a^n - 1$ ha un divisore primo primitivo, tranne che per $2^6 - 1$ e del caso $n = 2$ [@bang1886], e Zsigmondy dimostrò il teorema per $a^n - b^n$ nel 1892 [@zsigmondy1892]. Birkhoff e Vandiver ritrovarono il caso $b = 1$ nel 1904, e il teorema portò spesso il loro nome prima che si notasse l'articolo di Zsigmondy.

Markov trovò l'equazione $x^2 + y^2 + z^2 = 3xyz$ nel 1879 e 1880, nel suo lavoro sui minimi delle forme quadratiche binarie indefinite [@markov1879; @markov1880]. Frobenius chiese nel 1913 se l'elemento massimo determina la terna di Markov, e la questione è ancora aperta [@aigner2013]. Il salto di Viète divenne noto grazie al Problema 6 del 1988, proposto dalla Germania Occidentale [@engel1998].

## Dove porta

D11 «Combinatoria per le olimpiadi» usa la stessa discesa nel capitolo sul principio dell'estremo, e tratta il Problema 6 dell'IMO 1988 e il Problema 5 dell'IMO 2007 da quel punto di vista. G24 «Geometria per le olimpiadi» è il terzo volume per la preparazione alle Olimpiadi. Il teorema di Markov lega i numeri di Markov alle costanti che seguono $\sqrt 5$ nel teorema di Hurwitz (@prop:cfr-hurwitz), e tutta la storia è in [@aigner2013]. Il teorema di Zsigmondy ha versioni per le successioni di Lucas e per altre ricorrenze, ed è usato in teoria dei gruppi per trovare elementi di ordine primo nei gruppi di matrici su campi finiti. L'equazione di Catalan, che chiude la @sec:oly-moduli, fu risolta con i campi ciclotomici, oggetto di T2 [@mihailescu2004].

## Altri libri

[@engel1998] è un libro di preparazione organizzato per metodo, con un capitolo sulla teoria dei numeri e la storia del Problema 6 del 1988. [@djukic2006] contiene tutti i problemi delle Olimpiadi Internazionali e quelli proposti fino al 2004, con le soluzioni, ed è il posto giusto per esercitarsi con i metodi di questo capitolo. [@aigner2013] è un libro sui numeri di Markov, dall'equazione alla congettura di unicità.
