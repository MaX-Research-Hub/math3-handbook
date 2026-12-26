---
title: Riepilogo
source: content/A9-lie-algebras/02-sl2-representations/summary.md
source_hash: "922c1aa9"
translator: agent
reviewed_by: ""
---

- In un modulo di $\mathfrak{sl}_2$, $e$ aumenta l'autovalore di $h$ di $2$ e $f$ lo diminuisce di $2$ (@prop:sltw-raise-lower). La regola per $[e, f^k]$ è il @lem:sltw-commutation.
- Ogni modulo non nullo di dimensione finita su $\mathbb{C}$ ha un vettore primitivo (@prop:sltw-primitive-exists). Genera una scala con l'azione dell'@eq:sltw-action.
- I moduli irriducibili di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$ sono i moduli $V(m)$ per $m \ge 0$, con $\dim V(m) = m + 1$ (@thm:sltw-classification).
- I pesi sono interi, e le loro molteplicità sono simmetriche e unimodali per ogni parità (@prop:sltw-symmetric). $V(m)$ compare $\dim V_m - \dim V_{m+2}$ volte, e ci sono $\dim V_0 + \dim V_1$ addendi (@cor:sltw-count).
- Una terna sl2 è una copia di $\mathfrak{sl}_2$ in $L$ (@def:sltw-triple). Due terne in $\mathfrak{sl}_3$ scompongono il suo modulo aggiunto in due modi (@prop:sltw-sl3-restrictions).
- $V(m) \otimes V(n)$ ha un addendo $V(k)$ per ogni $k$ da $\lvert m - n \rvert$ a $m + n$ a passi di $2$ (@thm:sltw-clebsch-gordan). $S^kV(1) \cong V(k)$ (@prop:sltw-symmetric-powers).
- L'operatore $c = ef + fe + \tfrac12 h^2$ commuta con $\mathfrak{sl}_2$ e vale $m(m + 2)/2$ su $V(m)$ (@prop:sltw-c-central, @prop:sltw-c-scalar). Ogni modulo di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$ è semisemplice (@prop:sltw-complete-reducibility).
- La semisemplicità non vale in caratteristica $3$ e in dimensione infinita (@prop:sltw-infinite), e $\mathfrak{so}_3(\mathbb{R})$ non contiene una terna sl2.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_{\lambda}$ | l'autospazio di $h$ per l'autovalore $\lambda$ in un modulo $V$ di $\mathfrak{sl}_2$, lo spazio di peso $\lambda$ | @sec:sltw-weights |
| $V(m)$ | il modulo irriducibile di $\mathfrak{sl}_2$ di dimensione $m + 1$ | @sec:sltw-irreducible |
| $c$ | l'operatore $ef + fe + h^2/2$ su un modulo di $\mathfrak{sl}_2$, che commuta con $e$, $h$ e $f$ | @sec:sltw-casimir |
