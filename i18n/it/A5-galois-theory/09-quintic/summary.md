---
title: Riepilogo
source: content/A5-galois-theory/09-quintic/summary.md
source_hash: "e097e8d7"
translator: agent
reviewed_by: ""
---

- Il polinomio generale $\prod_i (x - t_i)$ ha coefficienti $\pm e_i$ in $E = K(e_1, \dots, e_n)$. Il suo campo di spezzamento è $F = K(t_1, \dots, t_n)$, e $\operatorname{Gal}(F/E) = S_n$ per il teorema di Artin (@thm:quin-general-group). Gli $e_i$ si comportano come lettere indipendenti, quindi il polinomio con lettere come coefficienti ha lo stesso gruppo (@def:quin-general-polynomial).
- Per $n \ge 5$ il gruppo $S_n$ non è risolubile, quindi il polinomio generale di grado $n$ non è risolubile per radicali: il teorema di Abel-Ruffini (@thm:quin-abel-ruffini). Non dice nulla su un singolo polinomio con coefficienti numerici, e molti polinomi di quinto grado sono risolubili (@pit:quin-one-polynomial).
- Il polinomio $x^5 - 4x + 2$ soddisfa il criterio di Eisenstein con $p = 2$ e ha tre radici reali (@prop:quin-real-roots). Il coniugio complesso dà una trasposizione (@prop:quin-conjugation), e 5 divide l'ordine del gruppo. Un $p$-ciclo e una trasposizione generano $S_p$ (@prop:quin-cycle-transposition). Quindi il gruppo è $S_5$ (@thm:quin-example). Le successioni di Sturm contano esattamente le radici reali (@alg:quin-sturm).
- Un polinomio irriducibile di grado primo $p$ con esattamente due radici non reali ha gruppo $S_p$ (@thm:quin-prime-two-nonreal). I polinomi $N g - 2$ con $g = (x^2 + 2)\,x \prod (x^2 - (2n)^2)$ ne forniscono uno per ogni grado primo (@prop:quin-build-prime).
- I sottogruppi transitivi di $S_5$ a meno di coniugio sono $C_5$, $D_5$, $F_{20}$, $A_5$ e $S_5$ (@thm:quin-transitive-s5). Un polinomio irriducibile di quinto grado è risolubile per radicali esattamente quando il suo gruppo è contenuto in $F_{20}$ (@prop:quin-f20-solvable), e in tal caso ogni radice è una funzione razionale di altre due qualsiasi (@thm:quin-galois-prime). I polinomi $x^5 - 2$, $x^5 - 5x + 12$ e il polinomio minimo di $2\cos(2\pi/11)$ hanno rispettivamente i gruppi $F_{20}$, $D_5$ e $C_5$.
- Una sostituzione $y = g(x)$ conserva il campo di spezzamento (@prop:quin-bring) e riduce ogni equazione di quinto grado alla forma di Bring $x^5 + x + a$ con radici quadrate, cubiche e quarte (@def:quin-bring-form). Hermite risolse quella forma con funzioni modulari, e Klein spiegò la soluzione mediante l'icosaedro, il cui gruppo di rotazioni è $A_5$.
