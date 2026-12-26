---
title: Riepilogo
source: content/A7-commutative-algebra/02-localization/summary.md
source_hash: "c99c75b0"
translator: agent
reviewed_by: ""
---

- La localizzazione $S^{-1}A$ di un anello qualsiasi ha le frazioni $a/s$, con $a/s = b/t$ quando $u(at - bs) = 0$ per un certo $u \in S$ (@def:lclz-localization). Il nucleo dell'applicazione $A \to S^{-1}A$ è l'insieme degli elementi annullati da qualche $s \in S$, e $S^{-1}A$ è l'anello universale in cui gli elementi di $S$ diventano elementi invertibili (@thm:lclz-universal).
- I casi principali sono $A_f$, con $A_f \cong A[x]/(fx - 1)$ (@prop:lclz-away-quotient), e $A_{\mathfrak{p}}$ per un primo $\mathfrak{p}$. Per esempio $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$ (@prop:lclz-z12).
- Ogni ideale di $S^{-1}A$ è esteso, e i primi di $S^{-1}A$ corrispondono ai primi di $A$ che non incontrano $S$ (@thm:lclz-prime-correspondence). Quindi $\operatorname{Spec} A_f$ è $D(f)$, e $\operatorname{Spec} A_{\mathfrak{p}}$ è l'insieme dei primi contenuti in $\mathfrak{p}$.
- L'anello $A_{\mathfrak{p}}$ è locale con ideale massimale $\mathfrak{p}A_{\mathfrak{p}}$ (@prop:lclz-local), e $\operatorname{ht}\mathfrak{p} = \dim A_{\mathfrak{p}}$ (@prop:lclz-height).
- La localizzazione dei moduli è esatta e commuta con somme finite, intersezioni finite, quozienti e radicali (@prop:lclz-operations). Le localizzazioni di anelli noetheriani sono noetheriane (@prop:lclz-noetherian).
- L'annullamento, l'iniettività, la suriettività, l'esattezza e l'essere ridotto sono proprietà locali (@prop:lclz-exact-local, @prop:lclz-reduced-local). Essere un dominio, essere noetheriano ed essere libero non lo sono.
- Per un modulo finitamente generato, $\operatorname{Supp} M = V(\operatorname{Ann}(M))$, un insieme chiuso (@thm:lclz-support). I supporti si sommano lungo le successioni esatte (@prop:lclz-support-exact).
- Ogni primo ha il campo residuo $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$, il campo delle frazioni di $A/\mathfrak{p}$. La fibra di $\operatorname{Spec} B \to \operatorname{Spec} A$ sopra $\mathfrak{p}$ è lo spettro di $B \otimes_A k(\mathfrak{p})$ (@thm:lclz-fibre).
- Per il lemma di Nakayama, $M_{\mathfrak{p}}$ richiede $\dim_{k(\mathfrak{p})} M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}}$ generatori (@prop:lclz-generators). Ne richiede al più $j$ esattamente quando $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$ (@prop:lclz-fitting-generators).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S^{-1}A$ | la localizzazione di un anello $A$ rispetto a un insieme moltiplicativo $S$ | @sec:lclz-opening |
| $A_f$ | la localizzazione di $A$ rispetto alle potenze di $f$ | @sec:lclz-examples |
| $A_{\mathfrak{p}}$ | la localizzazione di $A$ rispetto al complementare di un primo $\mathfrak{p}$ | @sec:lclz-examples |
| $\operatorname{Supp} M$ | il supporto di un modulo $M$, i primi $\mathfrak{p}$ con $M_{\mathfrak{p}} \ne 0$ | @sec:lclz-support |
| $k(\mathfrak{p})$ | il campo residuo di un primo $\mathfrak{p}$, $A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ | @sec:lclz-fibres |
