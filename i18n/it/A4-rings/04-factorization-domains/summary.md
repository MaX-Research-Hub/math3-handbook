---
title: Riepilogo
source: content/A4-rings/04-factorization-domains/summary.md
source_hash: "70993055"
translator: agent
reviewed_by: ""
---

- In un dominio, $b \mid a$ esattamente quando $(a) \subseteq (b)$, e $a \sim b$, cioè $a = ub$ per un elemento invertibile $u$, esattamente quando $(a) = (b)$ (@prop:ufd-associates-ideal). Un MCD può non esistere: $6$ e $2 + 2\sqrt{-5}$ non ne hanno in $\mathbb{Z}[\sqrt{-5}]$.
- Un elemento irriducibile ammette solo scomposizioni banali, e un elemento primo soddisfa il lemma di Euclide (@def:ufd-irreducible, @def:ufd-prime). Ogni elemento primo è irriducibile. In $\mathbb{Z}[\sqrt{-5}]$ l'elemento $2$ è irriducibile ma non primo, e $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$.
- Un dominio euclideo ammette una divisione con resto (@def:ufd-euclidean). Gli anelli $\mathbb{Z}$, $F[x]$ e $\mathbb{Z}[i]$ sono euclidei. In $\mathbb{Z}[i]$ arrotondiamo $a/b$ al punto del reticolo più vicino, e allora $N(r) \leq N(b)/2$ (@alg:ufd-gaussian-divmod). L'algoritmo di Euclide fornisce gli MCD e i coefficienti di Bézout.
- Ogni dominio euclideo è un dominio a ideali principali (@thm:ufd-euclidean-pid). In un dominio a ideali principali gli MCD esistono e soddisfano la relazione di Bézout, gli elementi irriducibili sono primi e generano ideali massimali. L'anello $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ è un dominio a ideali principali ma non euclideo.
- Un dominio a fattorizzazione unica è un dominio in cui le scomposizioni in irriducibili esistono e sono uniche a meno dell'ordine e degli elementi associati (@def:ufd-ufd). In un dominio a fattorizzazione unica gli irriducibili sono primi e gli MCD esistono. Ogni dominio a ideali principali è un dominio a fattorizzazione unica (@thm:ufd-pid-ufd), poiché le catene ascendenti di ideali in un dominio a ideali principali si stabilizzano. Quindi campi $\subset$ domini euclidei $\subset$ domini a ideali principali $\subset$ domini a fattorizzazione unica $\subset$ domini, e ogni inclusione è propria.
- I primi gaussiani sono $1 + i$, i primi $q \equiv 3 \pmod 4$, e i fattori $a \pm bi$ dei primi $p = a^2 + b^2 \equiv 1 \pmod 4$, a meno di elementi invertibili (@thm:ufd-gaussian-primes). Quindi un primo dispari è somma di due quadrati esattamente quando $p \equiv 1 \pmod 4$ (@thm:ufd-two-squares).
- La fattorizzazione unica non vale in $\mathbb{Z}[\sqrt{-5}]$, $\mathbb{Z}[\sqrt{-3}]$ e $\mathbb{Z}[x^2, x^3]$. In $\mathbb{Z}[\sqrt{-5}]$ gli ideali la ripristinano: $(6) = P^2 Q Q'$ in un modo. I numeri ideali di Kummer e gli ideali di Dedekind hanno avviato la teoria degli ideali.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $a \sim b$ | $a$ e $b$ sono associati, $a = ub$ per un elemento invertibile $u$ | @sec:ufd-divisibility |
| $\gcd(a, b)$ | il massimo comune divisore di $a$ e $b$ | @sec:ufd-divisibility |
