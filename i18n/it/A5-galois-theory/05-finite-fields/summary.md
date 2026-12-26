---
title: Riepilogo
source: content/A5-galois-theory/05-finite-fields/summary.md
source_hash: "13607df4"
translator: agent
reviewed_by: ""
---

- Un campo finito ha $p^n$ elementi, dove $p$ è la sua caratteristica e $n$ il suo grado su $\mathbb{F}_p$ (@prop:fld-finite-field-size). Se $f$ è irriducibile di grado $n$ su $\mathbb{F}_p$, allora $\mathbb{F}_p[x]/(f)$ è un campo con $p^n$ elementi, come $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ (@ex:ffld-f8) e $\mathbb{F}_9 = \mathbb{F}_3[i]$ (@ex:ffld-f9). $\mathbb{F}_4$ non è $\mathbb{Z}/4$ (@pit:ffld-not-zmod).
- Ogni elemento di un campo con $q$ elementi soddisfa $a^q = a$, e $x^q - x = \prod_a (x - a)$ (@prop:ffld-roots-xq). Per ogni potenza $q$ di un primo esiste un campo con $q$ elementi (@thm:ffld-existence), e due qualsiasi sono isomorfi (@thm:ffld-uniqueness).
- Il gruppo $\mathbb{F}_q^\times$ è ciclico, con $\varphi(q - 1)$ generatori, e $a$ è un generatore esattamente quando $a^{(q-1)/\ell} \neq 1$ per ogni primo $\ell \mid q - 1$ (@prop:ffld-generators). L'esponente $\operatorname{ind}_g(a)$ è il logaritmo discreto (@def:ffld-generator). In $\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$ la classe di $x$ è un generatore (@ex:ffld-f16).
- I sottocampi di $\mathbb{F}_{p^n}$ sono i campi $\{a : a^{p^m} = a\}$ con $p^m$ elementi, uno per ogni $m \mid n$ (@thm:ffld-subfields). Il loro reticolo è il reticolo dei divisori di $n$.
- L'applicazione di Frobenius $\operatorname{Fr}(a) = a^p$ è un automorfismo di $\mathbb{F}_{p^n}$ (@def:ffld-frobenius). Genera $\operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_p)$, che è ciclico di ordine $n$, e $\operatorname{Fr}^m$ genera gli automorfismi su $\mathbb{F}_{p^m}$ (@thm:ffld-galois-cyclic).
- I coniugati di $a$ su $\mathbb{F}_p$ sono $a, a^p, a^{p^2}, \dots$, la sua orbita sotto $\operatorname{Fr}$, e il suo polinomio minimo è il prodotto di $x - b$ sull'orbita (@prop:ffld-conjugates).
- $x^{p^n} - x$ è il prodotto dei polinomi irriducibili monici su $\mathbb{F}_p$ il cui grado divide $n$ (@thm:ffld-factor-xq). Quindi $\sum_{d \mid n} dN_p(d) = p^n$, e l'inversione di Möbius dà $N_2(10) = 99$ e $N_3(5) = 48$.
- Criterio di Rabin: $f$ di grado $n$ è irriducibile esattamente quando $f$ divide $x^{p^n} - x$ e $\gcd(f, x^{p^{n/\ell}} - x) = 1$ per ogni primo $\ell \mid n$ (@prop:ffld-rabin).
- Un registro a scorrimento con retroazione lineare moltiplica per $x$ in $\mathbb{F}_2[x]/(f)$ (@def:ffld-lfsr). Il suo periodo è l'ordine di $x$, ed è $2^n - 1$ esattamente quando $f$ è irriducibile e $x$ genera il gruppo degli elementi invertibili (@prop:ffld-lfsr-period). Degli otto registri di lunghezza 4, due raggiungono il periodo 15 (@ex:ffld-lfsr-four).
- Il cifrario AES calcola in $\mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1)$, con i byte come elementi. La moltiplicazione consiste in spostamenti e XOR (@alg:ffld-arith), e l'inverso di $\texttt{53}$ è $\texttt{CA}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{F}_q$ | il campo finito con $q$ elementi, per una potenza di un primo $q$ | @sec:ffld-order |
| $\operatorname{ind}_g(a)$ | l'indice di un elemento invertibile rispetto a una radice primitiva, cioè il suo logaritmo discreto | @sec:ffld-cyclic |
| $\operatorname{Fr}$ | l'applicazione di Frobenius $a \mapsto a^p$ di un anello di caratteristica $p$ | @sec:ffld-frobenius |
