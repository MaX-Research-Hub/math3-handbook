---
title: Riepilogo
source: content/F3-set-theory/05-ordinal-arithmetic/summary.md
source_hash: "ebf9b594"
translator: agent
reviewed_by: ""
---

- La somma, il prodotto e la potenza di ordinali si definiscono per ricorsione transfinita sull'argomento destro, con un estremo superiore nei limiti (@def:oar-addition, @def:oar-multiplication, @def:oar-exponentiation).
- Come tipi d'ordine, $\alpha + \beta$ è $\alpha$ seguito da $\beta$ (@prop:oar-add-type), $\alpha \cdot \beta$ è $\beta$ copie di $\alpha$ in fila (@prop:oar-mul-type) e $\alpha^\beta$ è l'insieme delle funzioni $\beta \to \alpha$ a supporto finito (@prop:oar-finite-support).
- L'addizione e la moltiplicazione sono associative, strettamente crescenti e continue nell'argomento destro, e ammettono la cancellazione a sinistra. Non sono commutative: $1 + \omega = \omega \ne \omega + 1$ e $2 \cdot \omega = \omega \ne \omega \cdot 2$. La moltiplicazione è distributiva rispetto all'addizione a sinistra, non a destra (@prop:oar-add-laws, @prop:oar-mul-laws). Le potenze soddisfano $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$ e $(\alpha^\beta)^\gamma = \alpha^{\beta \cdot \gamma}$ (@prop:oar-exp-laws), e $2^\omega = \omega$.
- Un ordinale si può sottrarre a sinistra e dividere con un resto: $\alpha = \beta \cdot q + r$ con $r < \beta$, in un solo modo (@thm:oar-division).
- Ogni ordinale $\alpha > 0$ è della forma $\omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k$ con $\beta_1 > \dots > \beta_k$ e numeri naturali $c_i > 0$, in un solo modo (@thm:oar-cantor-normal-form). Lo stesso vale per ogni base $b \ge 2$.
- Le forme normali si confrontano termine per termine (@prop:oar-normal-compare, @alg:oar-compare). In una somma, i termini più piccoli a sinistra vengono assorbiti (@lem:oar-absorb, @alg:oar-add). Un prodotto si ottiene dal termine dominante del fattore sinistro (@lem:oar-normal-arith, @alg:oar-mul).
- Il più piccolo numero epsilon, il più piccolo $\varepsilon$ tale che $\omega^\varepsilon = \varepsilon$, è $\varepsilon_0 = \sup \{\omega, \omega^\omega, \omega^{\omega^\omega}, \dots\}$ (@def:oar-epsilon-number, @prop:oar-epsilon-zero). Gli ordinali minori di $\varepsilon_0$ sono gli alberi finiti delle forme normali.
- Ogni successione di Goodstein raggiunge $0$, perché gli ordinali dei suoi termini, letti in notazione ereditaria, decrescono sotto $\varepsilon_0$ (@thm:oar-goodstein). L'aritmetica di Peano non può dimostrarlo.
- In Mathlib, `Ordinal.one_add_omega0`, `Ordinal.mul_omega0`, `Ordinal.opow_add_one`, `Ordinal.opow_limit`, `Ordinal.div_add_mod` e `Ordinal.CNF` enunciano i fatti di questo capitolo. Il teorema di Goodstein non è in Mathlib.
