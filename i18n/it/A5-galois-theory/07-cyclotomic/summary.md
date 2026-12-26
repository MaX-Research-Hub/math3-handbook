---
title: Riepilogo
source: content/A5-galois-theory/07-cyclotomic/summary.md
source_hash: "8238e35f"
translator: agent
reviewed_by: ""
---

- Le radici $n$-esime dell'unità in un campo formano un gruppo ciclico. Ce ne sono $n$ in un campo di spezzamento di $x^n - 1$ quando la caratteristica non divide $n$ (@prop:cycl-roots-cyclic). Il campo ciclotomico $\mathbb{Q}(\zeta_n)$ è il campo di spezzamento di $x^n - 1$ su $\mathbb{Q}$ (@sec:cycl-roots).
- Il polinomio ciclotomico $\Phi_n$ è il prodotto di $x - \zeta$ sulle radici primitive $n$-esime $\zeta$ (@def:cycl-cyclotomic-polynomial). Soddisfa $x^n - 1 = \prod_{d \mid n}\Phi_d$ (@prop:cycl-product) ed è monico a coefficienti interi (@thm:cycl-integer-coeffs).
- I coefficienti di $\Phi_n$ sono $0$ e $\pm 1$ per $n < 105$, ma $\Phi_{105}$ ha $-2$ in $x^7$ e $x^{41}$ (@prop:cycl-phi105).
- $\Phi_n$ è irriducibile su $\mathbb{Q}$, quindi $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$ (@thm:cycl-irreducible). La dimostrazione riduce modulo ogni primo $p \nmid n$ e usa l'applicazione di Frobenius per mostrare che $\zeta^p$ è un coniugato di $\zeta$.
- $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n\mathbb{Z})^\times$, con $\sigma_a(\zeta) = \zeta^a$ (@thm:cycl-galois-group). Il composto di $\mathbb{Q}(\zeta_m)$ e $\mathbb{Q}(\zeta_n)$ è $\mathbb{Q}(\zeta_{\operatorname{lcm}(m,n)})$, e la loro intersezione è $\mathbb{Q}(\zeta_{\gcd(m,n)})$ (@prop:cycl-compositum).
- Un periodo di Gauss è una somma di $\zeta_p^a$ su una classe laterale di un sottogruppo $H$ di $(\mathbb{Z}/p\mathbb{Z})^\times$ (@def:cycl-gauss-period). Genera il campo fisso di $H$, e i suoi coniugati sono gli altri periodi (@prop:cycl-periods-fixed).
- Per $p = 17$ i periodi di lunghezza 8, 4 e 2 si trovano con quattro equazioni di secondo grado (@prop:cycl-periods-17), che danno la formula di Gauss per $16\cos(2\pi/17)$ (@ex:cycl-gauss-formula). Il poligono regolare di $n$ lati è costruibile esattamente quando $\varphi(n)$ è una potenza di 2 (@thm:cycl-gauss-wantzel).
- Per un primo dispari $p$, la differenza tra il periodo dei quadrati e quello dei non quadrati ha per quadrato $p^* = (-1)^{(p-1)/2}p$, quindi il sottocampo quadratico di $\mathbb{Q}(\zeta_p)$ è $\mathbb{Q}(\sqrt{p^*})$ (@prop:cycl-quadratic-subfield). Ogni campo quadratico è contenuto in un campo ciclotomico (@cor:cycl-quadratic-cyclotomic).
- Un'estensione abeliana è un'estensione di Galois con gruppo abeliano (@def:cycl-abelian-extension). Ogni sottocampo di un campo ciclotomico è abeliano su $\mathbb{Q}$, e il teorema di Kronecker-Weber, enunciato senza dimostrazione, dà il viceversa (@thm:cycl-kronecker-weber).
- Modulo un primo $q \nmid n$, $\Phi_n$ è un prodotto di $\varphi(n)/e$ polinomi irriducibili distinti di grado $e$, dove $e$ è l'ordine di $q$ modulo $n$ (@thm:cycl-mod-q). Un primo $q \nmid n$ che divide $\Phi_n(a)$ è $\equiv 1 \pmod n$, e ce ne sono infiniti (@prop:cycl-primes-1-mod-n).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Phi_n(x)$ | il polinomio ciclotomico $n$-esimo, il prodotto di $x - \zeta$ sulle radici primitive $n$-esime dell'unità $\zeta$ | @sec:cycl-polynomials |
| $\varphi(n)$ | funzione di Eulero: il numero di $k$ con $1 \le k \le n$ coprimi con $n$ | @sec:cycl-roots |
| $(\mathbb{Z}/n\mathbb{Z})^{\times}$ | gli elementi invertibili modulo $n$, le classi che hanno un inverso | @sec:cycl-galois |
