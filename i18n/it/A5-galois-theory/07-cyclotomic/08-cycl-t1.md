---
title: Somme di Gauss e reciprocità in T1
source: content/A5-galois-theory/07-cyclotomic/08-cycl-t1.md
source_hash: "28b2a0bf"
translator: agent
reviewed_by: ""
---

## Somme di Gauss e reciprocità in T1 {#sec:cycl-link-t1 link=T1}

Questa sezione collega il capitolo al volume di teoria dei numeri, e il resto del libro non ne dipende. Il Capitolo 4 di T1 dimostra la [[quadratic-reciprocity|legge di reciprocità quadratica]] (@thm:rcp-reciprocity) con una [[gauss-sum|somma di Gauss]] (@def:rcp-gauss-sum). Visto da questo capitolo, quella dimostrazione è un calcolo nel campo $\mathbb{Q}(\zeta_p)$.

Per un primo dispari $p$ il [[legendre-symbol|simbolo di Legendre]] $\left(\frac{a}{p}\right)$ di T1 è l'omomorfismo $\chi$ della @sec:cycl-quadratic. Quindi la somma di Gauss $g = \sum_a \left(\frac{a}{p}\right)\zeta_p^a$ è il numero $\tau = \eta_0 - \eta_1$ della @prop:cycl-quadratic-subfield. T1 dimostra che $g^2 = \left(\frac{-1}{p}\right)p$ (@thm:rcp-gauss-sum-square) con polinomi modulo $x^p - 1$. Qui la stessa identità dice che $\mathbb{Q}(\sqrt{p^*})$ è il sottocampo quadratico di $\mathbb{Q}(\zeta_p)$.

La reciprocità confronta allora due modi di far agire un primo dispari $q \neq p$ su $\tau$. L'automorfismo $\sigma_q$ del @thm:cycl-galois-group dà
$$ \sigma_q(\tau) = \sum_a \chi(a)\zeta^{qa} = \chi(q)\sum_a \chi(qa)\zeta^{qa} = \chi(q)\tau . $$
Quindi $\sigma_q$ fissa $\sqrt{p^*}$ esattamente quando $q$ è un quadrato modulo $p$. D'altra parte, elevare alla potenza $q$ è l'applicazione di Frobenius modulo $q$. In T1 questo si scrive $G(x)^q \equiv G(x^q) \pmod q$ (@prop:rcp-frobenius-sum), cioè $\tau^q \equiv \sigma_q(\tau)$ modulo $q$ in $\mathbb{Z}[\zeta]$. Inoltre $\tau^q = \tau(p^*)^{(q-1)/2}$, e il criterio di Eulero (@thm:qres-euler-criterion) dà $(p^*)^{(q-1)/2} \equiv \left(\frac{p^*}{q}\right) \pmod q$. Confrontando e semplificando $\tau$, che è invertibile modulo $q$ poiché $\tau^2 = p^*$ è primo rispetto a $q$,
$$ \left(\frac{q}{p}\right) = \left(\frac{p^*}{q}\right) , $$
che è la reciprocità quadratica in una riga. Nel linguaggio di questo capitolo: l'automorfismo $\sigma_q$, elemento di Frobenius di $q$, fissa $\sqrt{p^*}$ esattamente quando $p^*$ è un quadrato modulo $q$, cioè quando $x^2 - p^*$ si spezza modulo $q$.

T1 definisce anche il [[cyclotomic-polynomial|polinomio ciclotomico]] (@def:cheb-cyclotomic) e dimostra che ci sono infiniti primi $\equiv 1 \pmod n$ (@thm:cheb-primes-one-mod-n). La dimostrazione è la stessa della @prop:cycl-primes-1-mod-n. In T1 l'ordine di $a$ modulo $q$ è l'[[multiplicative-order|ordine moltiplicativo]]. La dimostrazione del punto 1 della @prop:cycl-primes-1-mod-n mostra che $a$ ha ordine $n$ modulo un fattore primo $q \nmid n$ di $\Phi_n(a)$.
