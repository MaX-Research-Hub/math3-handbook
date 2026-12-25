---
title: Riepilogo
source: content/F3-set-theory/08-cofinality-konig/summary.md
source_hash: "20e142d9"
translator: agent
reviewed_by: ""
---

- Un sottoinsieme di un ordinale $\alpha$ è cofinale quando nessun elemento di $\alpha$ sta sopra tutto il sottoinsieme (@def:cof-cofinal). La cofinalità $\operatorname{cf} \alpha$ è il minimo tipo d'ordine di un sottoinsieme cofinale (@def:cof-cofinality). È un cardinale, e $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$ (@prop:cof-cof-cof).
- Sotto $\varepsilon_0$, la cofinalità è $0$, $1$ oppure $\omega$, e l'@alg:cof-ordinal la calcola con una successione cofinale a partire dalla forma normale.
- Un cardinale infinito è regolare se è uguale alla propria cofinalità, singolare altrimenti (@def:cof-regular, @def:cof-singular). Con l'assioma della scelta, ogni cardinale successore è regolare (@thm:cof-successor-regular). Per un $\alpha$ limite, $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$, quindi $\aleph_\omega$ è singolare (@prop:cof-aleph-omega).
- Teorema di König: se $\kappa_i < \lambda_i$ per ogni $i$, allora $\sum_i \kappa_i < \prod_i \lambda_i$ (@thm:cof-konig). La dimostrazione è un ragionamento diagonale, e l'@alg:cof-konig-finite calcola il punto diagonale per una famiglia finita. Il teorema di Cantor è un caso particolare (@prop:cof-cantor-special).
- Per ogni $\kappa$ infinito, $\kappa < \kappa^{\operatorname{cf} \kappa}$ (@thm:cof-power-cof), e $\operatorname{cf} 2^\kappa > \kappa$ (@cor:cof-cof-power). Quindi $2^{\aleph_0} \ne \aleph_\omega$ (@cor:cof-continuum-not-aleph-omega).
- $\mathsf{CH}$ afferma che $2^{\aleph_0} = \aleph_1$, e $\mathsf{GCH}$ afferma che $2^\kappa = \kappa^+$ per ogni $\kappa$ infinito (@def:cof-ch, @def:cof-gch). ZFC non dimostra né confuta $\mathsf{CH}$, purché ZFC sia coerente. Per il teorema di Easton, per $\kappa$ regolare, $2^\kappa$ può essere qualsiasi funzione non decrescente con $\operatorname{cf} 2^\kappa > \kappa$ (@rem:cof-easton).
- Un cardinale limite forte sta sopra $2^\lambda$ per ogni $\lambda$ più piccolo (@def:cof-strong-limit). Sotto $\mathsf{GCH}$, $\kappa^\lambda$ è $\kappa$, $\kappa^+$ oppure $\lambda^+$, e a deciderlo è $\operatorname{cf} \kappa$ (@prop:cof-gch-powers). La formula di Hausdorff $\aleph_{\alpha + 1}^{\aleph_\beta} = \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}$ vale in ZFC (@thm:cof-hausdorff).
- In Mathlib, `Ordinal.cof`, `Cardinal.IsRegular`, `isRegular_succ`, `sum_lt_prod` e `lt_power_cof_ord` enunciano i risultati di questo capitolo, e $2^{\aleph_0} \ne \aleph_\omega$ richiede cinque righe.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{cf} \alpha$ | la cofinalità di $\alpha$ | @sec:cof-cofinality |
| $\mathsf{CH}$ | l'ipotesi del continuo | @sec:cof-continuum |
| $\mathsf{GCH}$ | l'ipotesi del continuo generalizzata | @sec:cof-continuum |
