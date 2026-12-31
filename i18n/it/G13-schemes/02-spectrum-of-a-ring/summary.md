---
title: Riepilogo
source: content/G13-schemes/02-spectrum-of-a-ring/summary.md
source_hash: "4631bd93"
translator: agent
reviewed_by: ""
---

- Un elemento $f \in A$ è una funzione su $\operatorname{Spec} A$ con valore $f(x) \in \kappa(x)$ (@def:aff-residue-field). Ha valore $0$ in tutti i punti esattamente quando è nilpotente.
- $\operatorname{Spec}\mathbb{Z}[x]$ è la famiglia delle rette affini su $\mathbb{Q}$ e su tutti gli $\mathbb{F}_p$ (@fig:aff-zx).
- Le funzioni su $D(f)$ sono le frazioni $a/f^n$. L'anello $A_f$ dipende solo dall'insieme $D(f)$ (@lem:aff-canonical).
- Le frazioni che coincidono sulle intersezioni si incollano, mediante una relazione $1 = \sum_i c_if_i^N$ (@thm:aff-exact, @alg:aff-glue).
- $\operatorname{Spec} A$ è uno spazio localmente anellato con funzioni globali $A$ e spighe $A_{\mathfrak{p}}$ (@thm:aff-structure-sheaf).
- I morfismi $X \to \operatorname{Spec} A$ sono omomorfismi di anelli $A \to \Gamma(X, \mathcal{O}_X)$ (@thm:aff-adjunction). Quindi gli schemi affini sono duali degli anelli (@cor:aff-duality).
- Un sottoschema chiuso $\operatorname{Spec} A/I$ conserva l'ideale e non solo i suoi zeri (@prop:aff-closed). L'intersezione ha ideale $I + J$, e mantiene il contatto (@ex:aff-tangent-line).
- Il piano privato dell'origine non è affine (@prop:aff-punctured).
- La fibra sopra $y$ ha anello $B \otimes_A \kappa(y)$ (@prop:aff-fibre). Se $B$ è libero di rango $n$, i punti di ogni fibra, contati con lunghezza e grado, danno $n$ (@prop:aff-fibre-degree).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\kappa(x)$, $f(x)$ | il campo residuo di $x$, e il valore di $f$ in esso | @sec:aff-points |
| $S(U)$ | gli elementi di $A$ senza zeri su $U$ | @sec:aff-structure-sheaf |
| $\mathcal{O}_{\operatorname{Spec} A}$ | il fascio strutturale, con $A_f$ su $D(f)$ | @sec:aff-structure-sheaf |
| $u_X$ | l'applicazione canonica $X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ | @sec:aff-duality |
| $R[\varepsilon]$ | i numeri duali, $\varepsilon^2 = 0$ | @sec:aff-nilpotents |
