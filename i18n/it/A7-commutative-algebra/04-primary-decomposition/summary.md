---
title: Riepilogo
source: content/A7-commutative-algebra/04-primary-decomposition/summary.md
source_hash: "d5c3514d"
translator: agent
reviewed_by: ""
---

- Un ideale il cui radicale è massimale è primario (@prop:pdec-maximal-radical). Una potenza di un primo può non essere primaria: sul cono $xy = z^2$, $\mathfrak{p} = (x, z)$ ha $\mathfrak{p}^2 = (x) \cap \mathfrak{m}^2$ (@prop:pdec-power-not-primary).
- La potenza simbolica $\mathfrak{p}^{(n)}$ è il più piccolo ideale $\mathfrak{p}$-primario che contiene $\mathfrak{p}^n$ (@prop:pdec-symbolic).
- Una decomposizione primaria minimale ha radicali distinti e nessuna componente ridondante. Su un anello noetheriano ogni ideale $I \neq A$ ne ammette una (@prop:pdec-minimal-exists).
- Primo teorema di unicità: i radicali di una decomposizione minimale di $I$ sono i primi tra gli $\operatorname{rad}(I : x)$, quindi dipendono solo da $I$ (@thm:pdec-first-uniqueness).
- Su un anello noetheriano, $\operatorname{Ass} M$ non è vuoto per $M \neq 0$, è finito per $M$ finitamente generato, e la sua unione è l'insieme dei divisori dello zero su $M$ (@prop:pdec-ass-nonempty, @prop:pdec-ass-finite, @thm:pdec-zero-divisors).
- I primi associati si comportano bene con le successioni esatte e le localizzazioni (@prop:pdec-ass-exact). Gli elementi minimali di $\operatorname{Ass} M$ e di $\operatorname{Supp} M$ coincidono (@thm:pdec-ass-supp).
- I radicali di una decomposizione minimale di $I$ formano $\operatorname{Ass}(A/I)$ (@prop:pdec-ass-decomposition). Quelli isolati sono i primi minimali di $I$ (@prop:pdec-isolated-minimal).
- Secondo teorema di unicità: la componente relativa a un primo isolato $\mathfrak{p}$ è la contrazione di $I A_{\mathfrak{p}}$ (@thm:pdec-second-uniqueness). Le componenti relative ai primi immersi possono variare, come per $(x^2, xy)$.
- Ogni sottomodulo proprio di un modulo noetheriano è intersezione di sottomoduli irriducibili, che sono primari (@prop:pdec-irreducible-primary). Quindi i sottomoduli ammettono decomposizioni primarie, con $\operatorname{Ass}(M/N)$ come radicali (@cor:pdec-modules).
- Un ideale monomiale si spezza come $(I, uv) = (I, u) \cap (I, v)$ per monomi $u$, $v$ senza una variabile comune (@prop:pdec-monomial), e l'@alg:pdec-monomial ne ricava una decomposizione minimale.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $(I : x)$ | l'ideale quoziente, gli $a$ tali che $ax \in I$ | @sec:pdec-primary |
| $\mathfrak{p}^{(n)}$ | la $n$-esima potenza simbolica di un primo $\mathfrak{p}$ | @sec:pdec-primary |
| $\operatorname{Ass} M$ | l'insieme dei primi associati di un modulo $M$ | @sec:pdec-associated |
