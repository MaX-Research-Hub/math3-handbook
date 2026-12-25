---
title: Riepilogo
source: content/F1-proofs/09-primes-congruences/summary.md
source_hash: "4edb132e"
translator: agent
reviewed_by: ""
---

- Un numero primo è un numero naturale $p \geq 2$ i cui unici divisori positivi sono 1 e $p$ (@def:prime). Il crivello di Eratostene elenca i primi fino a $n$, e la divisione per tentativi fino a $\sqrt{n}$ verifica un numero (@prop:pc-trial-division).
- Lemma di Euclide: se un primo divide $ab$, allora divide $a$ oppure $b$ (@thm:euclid-lemma). Ciò segue dall'identità di Bézout.
- I primi sono infiniti (@thm:infinitely-many-primes): un fattore primo di $p_1 \cdots p_k + 1$ non compare nell'elenco. Eppure tra i primi ci sono buchi lunghi quanto si vuole (@prop:pc-prime-gaps).
- Ogni $n \geq 2$ ammette una sola scomposizione in primi (@thm:fundamental-theorem-arithmetic). I divisori, il massimo comun divisore e il minimo comune multiplo si leggono dagli esponenti (@prop:pc-divisors).
- $a \equiv b \pmod{n}$ significa che $n \mid a - b$, cioè che $a$ e $b$ hanno lo stesso resto (@def:congruence, @prop:pc-same-remainder). Le classi di resto sono le $n$ classi di questa equivalenza (@def:residue-class).
- Le congruenze si possono sommare, moltiplicare ed elevare a potenze (@prop:pc-congruence-arithmetic), ma un fattore si può cancellare solo quando è coprimo con $n$ (@cor:pc-cancel).
- L'intero $a$ ha un inverso modulo $n$ se e solo se $\gcd(a, n) = 1$, e l'algoritmo di Euclide esteso lo calcola (@prop:inverse-mod-n).
- Fermat: $a^{p-1} \equiv 1 \pmod{p}$ per un primo $p \nmid a$ (@thm:fermat-little). Eulero: $a^{\varphi(n)} \equiv 1 \pmod{n}$ quando $\gcd(a, n) = 1$ (@prop:euler-theorem). Il metodo dei quadrati ripetuti calcola rapidamente potenze grandi (@alg:modpow).
- Per $m$ e $n$ coprimi, le congruenze $x \equiv a \pmod{m}$ e $x \equiv b \pmod{n}$ hanno una soluzione, unica modulo $mn$ (@thm:chinese-remainder). Quindi $\varphi(mn) = \varphi(m) \varphi(n)$ (@prop:pc-phi-multiplicative).
- RSA pubblica $n = pq$ ed $e$, e mantiene segreto $d$ con $ed \equiv 1 \pmod{(p-1)(q-1)}$. Allora $m^{ed} \equiv m \pmod{n}$ (@prop:pc-rsa-correct), e la sua sicurezza si fonda sulla convinzione che la scomposizione sia difficile.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $a \equiv b \pmod{n}$ | $a$ è congruo a $b$ modulo $n$, cioè $n$ divide $a - b$ | @sec:congruences |
| $\mathbb{Z}_n$ | gli interi modulo $n$, l'insieme quoziente di $\mathbb{Z}$ rispetto alla congruenza modulo $n$ | @sec:congruences |
| $\varphi(n)$ | funzione phi di Eulero: il numero di $k$ con $1 \leq k \leq n$ coprimi con $n$ | @sec:fermat-euler |
