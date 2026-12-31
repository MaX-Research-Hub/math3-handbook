---
title: "Le stime di Chebyshev e il postulato di Bertrand"
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/index.md
source_hash: "d5923bc5"
translator: agent
reviewed_by: ""
---

Ci sono 168 primi sotto 1000 e 9592 sotto 100000. Euclide dimostrò che i primi non finiscono mai, ma la sua dimostrazione non dà nessuna idea di quanti ce ne sono fino a un dato limite. La @fig:cheb-opening rappresenta il conteggio $\pi(x)$ fino a 1000. Cresce un po' più lentamente di $x$ e resta compreso tra $x/\log x$ e $1.26\, x/\log x$.

::: figure fig:cheb-opening {fig=t1-cheb-opening width=0.85}
Il numero $\pi(x)$ di primi fino a $x$, per $x \leq 1000$. Da $x = 17$ in poi, il grafico a gradini sta tra $x/\log x$ (curva inferiore) e $1.26\, x/\log x$ (curva superiore).
:::

Questo capitolo dimostra che $\pi(x)$ è dell'ordine di $x/\log x$, a meno di fattori costanti. Gli strumenti sono elementari: l'esponente di un primo in $n!$ e il coefficiente binomiale centrale $\binom{2n}{n}$, che è vicino a $4^n$ ed è costruito con i primi fino a $2n$. Gli stessi strumenti dimostrano il postulato di Bertrand, secondo cui esiste sempre un primo tra $n$ e $2n$. Il capitolo mostra poi che la somma di $1/p$ sui primi non è limitata e trova infiniti primi $\equiv 1 \pmod n$. Si conclude con i teoremi di Dirichlet e di Hadamard e de la Vallée Poussin, le cui dimostrazioni sono in T3.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare $\pi(x)$, $\theta(x)$ e $\psi(x)$ per $x$ piccoli e spiegare l'ipotesi $x/\log x$ di Gauss e Legendre;
- calcolare l'esponente di un primo in $n!$ con la formula di Legendre e in un coefficiente binomiale con il teorema di Kummer;
- stimare $\binom{2n}{n}$ e il prodotto dei primi fino a $n$ e dedurne le stime di Chebyshev per $\pi(x)$;
- dimostrare il postulato di Bertrand con il metodo di Erdős;
- dimostrare che $\sum 1/p$ diverge e che ci sono infiniti primi $\equiv 1 \pmod n$;
- enunciare il teorema di Dirichlet e il teorema dei numeri primi.

## Prerequisiti

Da F1 ti servono il teorema di Euclide sui primi (@thm:infinitely-many-primes), i [[binomial-coefficient|coefficienti binomiali]] e la formula del binomio (@thm:binomial-theorem), e il [[sieve-of-eratosthenes|crivello di Eratostene]]. Da questo volume ti servono l'ordine di un elemento invertibile (@def:ord-order, @prop:ord-divides), i primi $\equiv 1 \pmod 4$ della @prop:qres-primes-4k1 e dal Capitolo 5 la funzione di von Mangoldt $\Lambda$, l'inversione di Möbius e la somma armonica (@lem:arf-harmonic). Il logaritmo è quello naturale in tutto il libro.
