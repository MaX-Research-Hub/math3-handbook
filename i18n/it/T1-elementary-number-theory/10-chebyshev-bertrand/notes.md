---
title: Note
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/notes.md
source_hash: "8b532f3f"
translator: agent
reviewed_by: ""
---

## Storia

Eulero dimostrò nel 1737 che $\sum 1/p$ diverge, con il prodotto di $(1 - p^{-s})^{-1}$ sui primi [@euler1737]. Legendre propose $x/(\log x - 1.08366)$ per $\pi(x)$ nel 1798 e 1808, e la seconda edizione del suo Essai contiene la formula per l'esponente di un primo in $n!$ [@legendre1798; @legendre1808]. Gauss, in una lettera del 1849, ricordò di aver ipotizzato la densità $1/\log x$ intorno al 1792. Bertrand enunciò il suo postulato nel 1845 e lo verificò fino a tre milioni [@bertrand1845]. Chebyshev lo dimostrò nel 1852, nella memoria che dà anche le stime $0.92129\,x$ e $1.10555\,x$ per $\psi(x)$ [@chebyshev1852]. La regola di Kummer per i coefficienti binomiali si trova nel suo articolo del 1852 [@kummer1852], e Mertens trovò il termine costante di $\sum 1/p$ nel 1874 [@mertens1874].

Dirichlet dimostrò il suo teorema sulle progressioni nel 1837 [@dirichlet1837]. Hadamard e de la Vallée Poussin dimostrarono il teorema dei numeri primi nel 1896 [@hadamard1896; @vallee1896]. Ramanujan diede una breve dimostrazione del postulato di Bertrand nel 1919 [@ramanujan1919]. La dimostrazione di Erdős del 1932, con la stima $4^n$ per il primoriale, è quella della @sec:cheb-bertrand [@erdos1932], e la sua dimostrazione combinatoria della divergenza di $\sum 1/p$ apparve nel 1938 [@erdos1938]. Il metodo della @sec:cheb-progressions per i primi $\equiv 1 \pmod n$ risale al XIX secolo. Green e Tao dimostrarono nel 2004 che i primi contengono progressioni arbitrariamente lunghe [@greentao2008].

## Dove porta

Il Capitolo 11 ha bisogno di primi di una data dimensione. Per il teorema dei numeri primi, un numero casuale vicino a $x$ è primo con probabilità circa $1/\log x$. Quindi una ricerca di un primo di 1024 bit prova poche centinaia di numeri dispari. T3 dimostra il teorema di Dirichlet con i caratteri e le funzioni L, e il teorema dei numeri primi con la funzione zeta di Riemann, i cui zeri controllano l'errore $\pi(x) - \operatorname{li}(x)$. La valutazione $v_p$ della @def:cheb-valuation diventa il valore assoluto $p$-adico in N3 e nei numeri $p$-adici. I polinomi ciclotomici ritornano in A3 e T2 come polinomi minimi delle radici dell'unità.

## Altri libri

[@hardy2008] dimostra le stime di Chebyshev, il postulato di Bertrand e i teoremi di Mertens, e dà una dimostrazione elementare del teorema dei numeri primi. [@apostol1974] tratta $\theta$, $\psi$ e le forme equivalenti del teorema dei numeri primi, e dimostra il teorema di Dirichlet. [@irelandrosen1990] dimostra l'infinitudine dei primi $\equiv 1 \pmod n$ con i polinomi ciclotomici.
