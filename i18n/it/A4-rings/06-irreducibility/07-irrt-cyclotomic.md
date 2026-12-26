---
title: Polinomi ciclotomici in T1
source: content/A4-rings/06-irreducibility/07-irrt-cyclotomic.md
source_hash: "740ad009"
translator: agent
reviewed_by: ""
---

## Polinomi ciclotomici in T1 {#sec:irrt-cyclotomic-link link=T1}

Questa sezione collega il capitolo a T1, e il resto del libro non dipende da essa. T1, Capitolo 10 definisce il [[cyclotomic-polynomial|polinomio ciclotomico]] $\Phi_n$ come il prodotto di $x - \zeta$ sulle radici $n$-esime dell'unità primitive $\zeta$ (@def:cheb-cyclotomic). Mostra che $x^n - 1 = \prod_{d \mid n} \Phi_d$, e che $\Phi_n$ ha coefficienti interi. Poi usa i divisori primi dei valori $\Phi_n(a)$ per dimostrare che ci sono infiniti primi $p \equiv 1 \pmod n$ (@thm:cheb-primes-one-mod-n). T1 non chiede mai se $\Phi_n$ sia irriducibile, e non ne ha bisogno.

Questo capitolo dimostra l'irriducibilità per $n = p$, con il criterio di Eisenstein dopo la sostituzione $x \mapsto x + 1$ (@prop:irrt-cyclotomic-prime). La stessa sostituzione funziona per $n = p^k$, poiché $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ (@exr:irrt-phi9). Per $n$ generale il polinomio $\Phi_n$ è comunque irriducibile su $\mathbb{Q}$, e la dimostrazione richiede altri strumenti. Il criterio di Eisenstein non basta quando $n$ ha due fattori primi dispari distinti. Allora $\Phi_n$ non è una costante per $(x - a)^{\varphi(n)}$ modulo alcun primo, mentre dovrebbe esserlo un polinomio che diventa un polinomio di Eisenstein dopo una sostituzione (@sec:irrt-eisenstein). A5 dimostra l'irriducibilità di ogni $\Phi_n$.

La riduzione modulo un primo dà una lettura chiara del ragionamento di T1. Sia $q$ un primo che non divide $n$, e sia $e$ l'[[multiplicative-order|ordine]] di $q$ modulo $n$, il più piccolo $e \geq 1$ con $q^e \equiv 1 \pmod n$.

::: proposition prop:irrt-cyclotomic-mod-q (Polinomi ciclotomici modulo q)
Sia $q$ un primo con $q \nmid n$, e sia $e$ l'ordine di $q$ modulo $n$. Allora ogni fattore irriducibile di $\Phi_n$ modulo $q$ ha grado $e$.
:::

::: proof
Per prima cosa, $x^n - 1$ non ha fattori quadrati in $\mathbb{F}_q[x]$. La sua derivata è $n x^{n-1}$ con $n \neq 0$ in $\mathbb{F}_q$, e solo potenze di $x$ la dividono, mentre $x$ non divide $x^n - 1$. Quindi basta applicare il @lem:irrt-squarefree.

Sia $g$ un fattore irriducibile monico di $\Phi_n$ modulo $q$, di grado $d$, e sia $\alpha$ la classe di $x$ nel campo $K = \mathbb{F}_q[x]/(g)$. Allora $\alpha^n = 1$. Supponiamo che $\alpha^m = 1$ per un divisore $m < n$ di $n$. Allora $g$ divide $x^m - 1$, che è il prodotto dei $\Phi_c$ con $c \mid m$. Quindi $g$ divide $\Phi_n$ e qualche $\Phi_c$ con $c \neq n$, e $g^2$ divide $x^n - 1$, il che è impossibile. Quindi $\alpha$ ha ordine esattamente $n$ nel gruppo $K^\times$ di $q^d - 1$ elementi, e $n \mid q^d - 1$ per il teorema di Lagrange. Quindi $e \mid d$.

Viceversa, $q^e \equiv 1 \pmod n$ e $\alpha^n = 1$ danno $\alpha^{q^e} = \alpha$. Quindi $g$ divide $x^{q^e} - x$, e $d \mid e$ per la @prop:irrt-frobenius-product. Quindi $d = e$.
:::

I test del pacchetto verificano la proposizione per tutti gli $n \leq 30$ e per i primi $q < 50$, dove la ricerca è veloce. Per esempio, $\Phi_5 = x^4 + x^3 + x^2 + x + 1$ è irriducibile modulo 2, poiché 2 ha ordine 4 modulo 5. È un prodotto di due polinomi di secondo grado modulo 19, poiché $19 \equiv -1$ ha ordine 2, e di quattro fattori di primo grado modulo 11, poiché $11 \equiv 1$.

Ora la seconda metà del passo principale di T1 (@prop:cheb-cyclotomic-divisors) ha una dimostrazione breve. Se $q \mid \Phi_n(a)$ e $q \nmid n$, allora $\Phi_n$ ha la radice $a$ modulo $q$, quindi ha un fattore di grado 1, e $e = 1$. Cioè $q \equiv 1 \pmod n$. La proposizione spiega anche la @sec:irrt-x4-plus-1, poiché $x^4 + 1 = \Phi_8$. Ogni $q$ dispari ha $q^2 \equiv 1 \pmod 8$, quindi $e$ vale 1 oppure 2, e $\Phi_8$ non è mai irriducibile modulo $q$. Il caso $e = 1$ è $q \equiv 1 \pmod 8$, che corrisponde alla @prop:irrt-x4-plus-1-roots. In generale $\Phi_n$ è irriducibile modulo $q$ esattamente quando $e = \varphi(n)$, cioè quando $q$ è una radice primitiva modulo $n$. Questo può accadere solo quando il gruppo degli elementi invertibili modulo $n$ è ciclico.

T1 osserva anche che i coefficienti di $\Phi_n$ sono $0$ e $\pm 1$ per $n < 105$, e che $\Phi_{105}$ ha il coefficiente $-2$. La @fig:irrt-cyclotomic-coeffs mostra questo. I test di questo capitolo ricalcolano $\Phi_n$ con il pacchetto `zpoly`, per divisione esatta di $x^n - 1$ per i $\Phi_d$ con $d \mid n$, $d < n$, e confermano entrambi i fatti.

::: figure fig:irrt-cyclotomic-coeffs {fig=a4-irrt-cyclotomic-coeffs width=0.95}
I coefficienti dei polinomi ciclotomici. A sinistra: il valore assoluto massimo di un coefficiente di $\Phi_n$ per $n = 1, \dots, 105$. È 1 per ogni $n < 105$ e 2 per $n = 105 = 3 \cdot 5 \cdot 7$. A destra: i 49 coefficienti di $\Phi_{105}$, di grado 48, come colonne. I due coefficienti $-2$ si trovano in $x^7$ e $x^{41}$.
:::
