---
title: Riepilogo
source: content/F5-computability/05-lambda-calculus/summary.md
source_hash: "a84f4560"
translator: agent
reviewed_by: ""
---

- I λ-termini sono considerati a meno di α-equivalenza, e la sostituzione evita la cattura (@def:lcalc-term, @prop:lcalc-substitution).
- Un passo contrae un redex $(\lambda x.\, M) N$ in $M[N/x]$. Una forma normale β non contiene redex, e $\Omega$ non ha forma normale (@def:lcalc-beta, @def:lcalc-normal-form, @alg:lcalc-reduce).
- La β-riduzione è confluente (@thm:lcalc-church-rosser), quindi le forme normali sono uniche, e l'ordine normale le trova (@thm:lcalc-unique-normal-form, @thm:lcalc-standardization).
- I numerali di Church portano con sé l'aritmetica, e il predecessore itera sulle coppie (@prop:lcalc-arithmetic, @prop:lcalc-predecessor).
- La ricorsione è un punto fisso, $\mathsf{Y} F$ oppure $\Theta F$ (@thm:lcalc-fixed-point, @prop:lcalc-y-combinator).
- Le funzioni λ-definibili sono le funzioni ricorsive parziali (@thm:lcalc-equivalence).
- L'astrazione con parentesi quadre trasforma ogni λ-termine in $\mathsf{S}$ e $\mathsf{K}$ (@thm:lcalc-bracket).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $M \mathrel{=_\alpha} N$ | α-equivalenza, uguaglianza a meno dei nomi delle variabili legate | @sec:lcalc-terms |
| $M \to_\beta N$ | un passo di β-riduzione | @sec:lcalc-beta |
| $M \twoheadrightarrow_\beta N$ | β-riduzione in zero o più passi | @sec:lcalc-beta |
| $M \mathrel{=_\beta} N$ | β-conversione, la più piccola relazione di equivalenza che contiene la β-riduzione | @sec:lcalc-beta |
| $\Omega$ | il termine $(\lambda x.\, x x)(\lambda x.\, x x)$, che si riduce solo a sé stesso | @sec:lcalc-beta |
| $M \Rightarrow N$ | riduzione parallela dei λ-termini, qualsiasi insieme di redex contratto in una volta | @sec:lcalc-church-rosser |
| $c_n$ | il numerale di Church di $n$, il termine $\lambda f x.\, f^n x$ | @sec:lcalc-numerals |
| $\mathsf{Y}$ | il combinatore di punto fisso di Curry $\lambda f.\, (\lambda x.\, f (x x))(\lambda x.\, f (x x))$ | @sec:lcalc-fixed-points |
| $\Theta$ | il combinatore di punto fisso di Turing $A A$, con $A = \lambda x f.\, f (x x f)$ | @sec:lcalc-fixed-points |
| $\mathsf{S}$ | il combinatore $\lambda x y z.\, x z (y z)$ | @sec:lcalc-combinators |
| $\mathsf{K}$ | il combinatore $\lambda x y.\, x$ | @sec:lcalc-combinators |
