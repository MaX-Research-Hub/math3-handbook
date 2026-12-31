---
title: Riepilogo
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/summary.md
source_hash: "d921e737"
translator: agent
reviewed_by: ""
---

- La funzione di conteggio dei primi $\pi(x)$ conta i primi fino a $x$ (@def:cheb-prime-counting). Le funzioni di Chebyshev $\theta(x)$ e $\psi(x)$ pesano ogni primo, o ogni potenza di un primo, con $\log p$ (@def:cheb-theta-psi). Gauss e Legendre intuirono che $\pi(x)$ è vicino a $x/\log x$.
- L'esponente di un primo in $n!$ è $\sum_k \lfloor n/p^k \rfloor = (n - s_p(n))/(p - 1)$ (@def:cheb-valuation, @thm:cheb-legendre-formula). L'esponente in $\binom{m + n}{m}$ è il numero di riporti in $m + n$ in base $p$ (@prop:cheb-kummer).
- $\binom{2n}{n}$ è compreso tra $4^n/(2n)$ e $4^n$ (@prop:cheb-central-bounds). Le sue potenze di primi sono al più $2n$, contiene una volta ogni primo in $(n, 2n]$ e nessun primo in $(2n/3, n]$ (@prop:cheb-central-primes).
- Il prodotto dei primi fino a $n$ è minore di $4^n$ (@prop:cheb-primorial). Con il coefficiente centrale ottieni $\frac12 \log 2 \cdot n/\log n \leq \pi(n) < 4n/\log n$ (@thm:cheb-bounds). Il teorema dei numeri primi, $\pi(x) \log x/x \to 1$, fu dimostrato nel 1896 (@rem:cheb-pnt).
- Per ogni $n \geq 1$ esiste un primo in $(n, 2n]$ (@thm:cheb-bertrand), quindi $p_{k + 1} < 2p_k$ (@prop:cheb-gaps).
- $\sum_{p \leq x} 1/p > \log \log x - 1$, quindi la somma degli $1/p$ diverge (@prop:cheb-reciprocals).
- Un primo $q \nmid n$ che divide $\Phi_n(a)$ è $\equiv 1 \pmod n$ (@def:cheb-cyclotomic, @prop:cheb-cyclotomic-divisors), quindi esistono infiniti primi $\equiv 1 \pmod n$ (@thm:cheb-primes-one-mod-n). Il teorema di Dirichlet dà infiniti primi in ogni classe $a$ con $\gcd(a, n) = 1$ (@thm:cheb-dirichlet).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\pi(x)$ | il numero di primi $p$ con $p$ al più $x$ | @sec:cheb-counting |
| $\theta(x)$ | funzione di Chebyshev, la somma di $\log p$ sui primi $p$ al più $x$ | @sec:cheb-counting |
| $\psi(x)$ | funzione di Chebyshev, la somma di $\Lambda(n)$ su $n$ al più $x$ | @sec:cheb-counting |
| $v_p(n)$ | la valutazione $p$-adica di un intero non nullo $n$, il più grande $k$ tale che $p^k$ divida $n$ | @sec:cheb-legendre-formula |
| $s_p(n)$ | la somma delle cifre di $n$ in base $p$ | @sec:cheb-legendre-formula |
| $n\#$ | il primoriale, il prodotto dei primi $p$ al più $n$ | @sec:cheb-bounds |
| $\Phi_n(x)$ | l'$n$-esimo polinomio ciclotomico, il prodotto di $x - \zeta$ sulle radici $n$-esime primitive $\zeta$ dell'unità | @sec:cheb-progressions |
| $\operatorname{li}(x)$ | l'integrale logaritmico, l'integrale di $1/\log t$ da 2 a $x$ | @sec:cheb-bounds |
