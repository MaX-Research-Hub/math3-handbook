---
title: Riepilogo
source: content/A7-commutative-algebra/12-flatness/summary.md
source_hash: "b64e409f"
translator: agent
reviewed_by: ""
---

- Un modulo $M$ è piatto esattamente quando $I \otimes_A M \to M$ è iniettiva per ogni ideale $I$ finitamente generato (@thm:flt-ideal-criterion), ed esattamente quando ogni relazione $\sum_i a_i x_i = 0$ in $M$ è banale (@thm:flt-equational).
- Su un dominio a ideali principali o su un dominio di Dedekind, piatto significa privo di torsione (@prop:flt-pid, @prop:flt-dedekind). Su $k[x, y]$ l'ideale $(x, y)$ è privo di torsione ma non piatto.
- La piattezza è una proprietà locale (@prop:flt-local). I limiti diretti e le localizzazioni di moduli piatti sono piatti (@prop:flt-limits).
- Un modulo piatto finitamente generato su un anello locale è libero (@thm:flt-local-free). Per i moduli finitamente presentati, piatto, proiettivo e localmente libero sono la stessa cosa, e gli ideali di Fitting determinano il rango (@prop:flt-projective).
- La piattezza si conserva con il cambiamento di base e con la composizione (@prop:flt-base-change). Un'applicazione piatta è fedelmente piatta esattamente quando è suriettiva sugli spettri (@thm:flt-faithful). Gli omomorfismi locali piatti sono fedelmente piatti (@cor:flt-local-faithful).
- Le applicazioni piatte hanno la proprietà del going down (@thm:flt-going-down). Per gli anelli locali noetheriani questo dà $\dim B = \dim A + \dim B/\mathfrak{m}B$ (@prop:flt-dimension-formula).
- Il completamento $I$-adico di un anello noetheriano è piatto, e fedelmente piatto esattamente quando $I$ è contenuto nel radicale di Jacobson (@prop:flt-completion).
- La famiglia $xy = t$ è piatta sulla retta dei parametri $t$ in ogni caratteristica. La carta dello scoppiamento $y \mapsto xu$ non è piatta, anche se è priva di torsione (@ex:flt-dimension, @ex:flt-families).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu_I$ | l'applicazione $I \otimes_A M \to M$, $a \otimes m \mapsto am$, per un ideale $I$ | @sec:flt-ideal-criterion |
| $M^+$ | il modulo dei caratteri di $M$ | @sec:flt-ideal-criterion |
| $M_{\mathfrak{p}}$ | la localizzazione di $M$ in un primo $\mathfrak{p}$ | @sec:flt-local |
| $\operatorname{Fitt}_j(M)$ | l'ideale di Fitting $j$-esimo di $M$, con $\operatorname{Fitt}_{-1}(M) = 0$ | @sec:flt-local |
| $k(\mathfrak{p})$ | il campo residuo in $\mathfrak{p}$ | @sec:flt-local |
| $\hat{A}$ | il completamento $I$-adico di un anello $A$ | @sec:flt-completion |
| $P_{\mathfrak{p}}$ | il polinomio di Hilbert della fibra sopra un primo $\mathfrak{p}$ | @sec:flt-families |
