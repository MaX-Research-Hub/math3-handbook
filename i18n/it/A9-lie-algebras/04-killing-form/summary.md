---
title: Riepilogo
source: content/A9-lie-algebras/04-killing-form/summary.md
source_hash: "ff55f330"
translator: agent
reviewed_by: ""
---

- Un modulo $V$ di $L$ dà la forma di traccia $\beta_V(x, y) = \operatorname{tr}(x_Vy_V)$, e il modulo aggiunto dà la forma di Killing $\kappa$ (@def:kill-trace-form, @def:kill-killing-form). Le forme di traccia sono simmetriche e invarianti (@prop:kill-invariant). Quindi lo spazio ortogonale di un ideale è un ideale (@prop:kill-perp-ideal), e $\kappa_I$ è la restrizione di $\kappa_L$ a un ideale $I$ (@prop:kill-ideal-restriction).
- $\kappa$ è $2n\operatorname{tr}(xy)$ su $\mathfrak{sl}_n$, $(n - 2)\operatorname{tr}(xy)$ su $\mathfrak{so}_n$ e $(2n + 2)\operatorname{tr}(xy)$ su $\mathfrak{sp}_{2n}$ (@prop:kill-sl-n, @prop:kill-classical).
- In caratteristica $0$, $L$ è risolubile esattamente quando $\kappa([L, L], L) = 0$ (@cor:kill-solvable-killing, @prop:kill-solvable-converse). La dimostrazione usa il lemma sulla traccia (@lem:kill-trace-lemma) e il teorema di Engel.
- In caratteristica $0$, $L \neq 0$ è semisemplice esattamente quando $\kappa$ è non degenere (@thm:kill-cartan-semisimple).
- Un'algebra semisemplice è la somma diretta dei suoi ideali semplici (@thm:kill-simple-ideals). I suoi ideali sono le somme di questi, e $L = [L, L]$ (@cor:kill-ideals).
- Ogni derivazione di un'algebra semisemplice è interna (@thm:kill-derivations-inner).
- Su $\mathbb{R}$ la segnatura di $\kappa$ è un invariante (@prop:kill-iso). Distingue $\mathfrak{sl}_2(\mathbb{R})$ da $\mathfrak{so}_3$ (@cor:kill-real-forms).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\beta_V$ | la forma di traccia di un modulo $V$ di un'algebra di Lie, $\operatorname{tr}(x_V y_V)$ | @sec:kill-trace-forms |
| $\kappa$ | la forma di Killing di un'algebra di Lie, $\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ | @sec:kill-trace-forms |
| $U^{\perp}$ | lo spazio ortogonale di un sottospazio $U$ di un'algebra di Lie rispetto a una forma simmetrica invariante | @sec:kill-trace-forms |
| $\operatorname{rad} \kappa$ | il radicale della forma di Killing, gli elementi ortogonali a tutta l'algebra di Lie | @sec:kill-trace-forms |
