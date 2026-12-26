---
title: Riepilogo
source: content/A4-rings/06-irreducibility/summary.md
source_hash: "0b8ae695"
translator: agent
reviewed_by: ""
---

- Un polinomio di grado 2 o 3 su un campo è irriducibile esattamente quando non ha radici (@thm:irrt-degree-three). Su $\mathbb{Q}$ un polinomio primitivo ha le sue radici razionali tra le frazioni $r/s$ con $r \mid a_0$ e $s \mid a_n$. Dal grado 4 in poi, l'assenza di radici non significa irriducibilità: $x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2)$.
- La riduzione modulo un primo $p$ manda $\mathbb{Z}[x]$ su $\mathbb{F}_p[x]$ (@def:irrt-reduction). Se $f$ è primitivo, $p$ non divide il suo coefficiente direttore e $\overline{f}$ è irriducibile su $\mathbb{F}_p$, allora $f$ è irriducibile su $\mathbb{Q}$ (@thm:irrt-mod-p). I gradi dei fattori modulo vari primi vincolano i gradi di un fattore su $\mathbb{Z}$, e un'intersezione vuota dimostra l'irriducibilità (@prop:irrt-mod-p-degrees).
- Criterio di Eisenstein: se $p$ divide ogni coefficiente tranne quello direttore, e $p^2$ non divide il termine noto, allora un $f$ primitivo è irriducibile (@thm:irrt-eisenstein). La dimostrazione riduce modulo $p$, dove $\overline{f} = \overline{a_n} x^n$. Quindi $x^n - p$ è irriducibile per ogni $n$, e una traslazione $x \mapsto x + a$ estende il criterio (@prop:irrt-shift). Con la traslazione, $\Phi_p(x)$ è irriducibile per ogni primo $p$ (@prop:irrt-cyclotomic-prime).
- Su $\mathbb{F}_p$ il polinomio $x^{p^n} - x$ è il prodotto dei polinomi irriducibili monici il cui grado divide $n$, ciascuno una volta (@prop:irrt-frobenius-product). Quindi $p^n = \sum_{d \mid n} d N_p(d)$, la formula di Gauss (@thm:irrt-count). Esistono polinomi irriducibili di ogni grado, e circa uno su $n$ polinomi monici di grado $n$ è irriducibile (@cor:irrt-exists).
- Il polinomio $x^4 + 1$ è irriducibile su $\mathbb{Q}$, e riducibile modulo ogni primo (@prop:irrt-x4-plus-1). Modulo un primo dispari uno tra $-1$, $2$ e $-2$ è un quadrato (@lem:irrt-squares), e ogni caso fornisce una scomposizione. Quindi la riduzione modulo un primo non può mai dimostrare che $x^4 + 1$ è irriducibile.
- Per scomporre su $\mathbb{F}_p$, elimina i fattori ripetuti con $\gcd(f, Df)$, separa per gradi con $\gcd(f, x^{p^d} - x)$ e separa i gradi uguali con il metodo di Berlekamp. Per scomporre su $\mathbb{Z}$, scomponi modulo un primo, solleva i fattori modulo $p^k$ e verifica i prodotti dei fattori sollevati. Il limite della @prop:irrt-factor-bound indica quanto deve essere grande $p^k$.
- Modulo un primo $q$ che non divide $n$, ogni fattore irriducibile di $\Phi_n(x)$ ha grado uguale all'ordine di $q$ modulo $n$ (@prop:irrt-cyclotomic-mod-q). In particolare $\Phi_n$ ha una radice modulo $q$ esattamente quando $q \equiv 1 \pmod n$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{f}$ | la riduzione modulo $p$ di $f$ in $\mathbb{Z}[x]$ | @sec:irrt-mod-p |
| $\Phi_p(x)$ | il polinomio ciclotomico $x^{p-1} + \dots + x + 1$ di un primo $p$ | @sec:irrt-eisenstein |
| $N_p(n)$ | il numero di polinomi irriducibili monici di grado $n$ su $\mathbb{F}_p$ | @sec:irrt-finite-fields |
| $\Phi_n(x)$ | il polinomio ciclotomico di $n$, da T1 | @sec:irrt-cyclotomic |
