---
title: Riepilogo
source: content/A7-commutative-algebra/10-valuations-dedekind/summary.md
source_hash: "a6752791"
translator: agent
reviewed_by: ""
---

- Un anello di valutazione $V$ di $K$ contiene $\alpha$ oppure $\alpha^{-1}$ per ogni $\alpha \in K$ non nullo. È locale e integralmente chiuso, e i suoi ideali finitamente generati sono principali (@prop:dede-valuation-local). Anelli di valutazione e valutazioni si determinano a vicenda (@prop:dede-value-group).
- Ogni sottoanello locale di un campo è dominato da un anello di valutazione del campo (@thm:dede-existence). Quindi la chiusura integrale di un anello in un campo è un'intersezione di anelli di valutazione (@cor:dede-intersection).
- Per un dominio locale noetheriano di dimensione $1$ queste condizioni sono equivalenti: è un DVR, è integralmente chiuso, il suo ideale massimale è principale, i suoi ideali non nulli sono le potenze dell'ideale massimale (@thm:dede-dvr). Un campo è un anello di valutazione ma non un DVR.
- Un dominio di Dedekind è un dominio noetheriano integralmente chiuso di dimensione al più $1$. Per un dominio noetheriano ciò significa che la localizzazione in ogni primo non nullo è un DVR (@prop:dede-local). I campi sono inclusi.
- La chiusura integrale di un dominio di Dedekind in un'estensione separabile finita è un dominio di Dedekind (@prop:dede-closure). Quindi gli anelli degli interi sono domini di Dedekind.
- Un dominio è di Dedekind esattamente quando i suoi ideali frazionari non nulli sono invertibili (@thm:dede-invertible). Allora essi formano un gruppo, e ciascuno è un prodotto di potenze di primi con esponenti $v_{\mathfrak{p}}(I)$ (@thm:dede-factorization).
- I resti e le valutazioni si possono assegnare in un numero finito di primi (@prop:dede-crt). Ogni ideale ha due generatori, e il primo può essere qualsiasi elemento non nullo (@prop:dede-two-generators).
- Il gruppo delle classi è il gruppo degli ideali frazionari non nulli modulo quelli principali. È banale esattamente per i domini a ideali principali (@prop:dede-class-trivial). Per $\mathbb{Z}[\sqrt{-5}]$ ha ordine $2$ (@prop:dede-class-z-sqrt-5).
- Un modulo $M \ne 0$ finitamente generato e privo di torsione su un dominio di Dedekind $R$ è proiettivo e isomorfo a $R^{n-1} \oplus J$. Il rango $n$ e la classe di $J$ lo determinano (@thm:dede-steinitz).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $N(\alpha)$ | la norma $a^2 - db^2$ di un elemento $\alpha = a + b\sqrt d$ di $\mathbb{Z}[\sqrt d]$ | @sec:dede-opening |
| $v(\alpha)$ | il valore di $\alpha$ rispetto a una valutazione $v$, con $v(0) = \infty$ | @sec:dede-valuation |
| $v_{\mathfrak{p}}(I)$ | l'esponente di un primo non nullo $\mathfrak{p}$ in $I$, e $v_{\mathfrak{p}}(\alpha) = v_{\mathfrak{p}}(\alpha A)$ | @sec:dede-dedekind, @sec:dede-fractional |
| $[a, b, c]$ | la forma di Hermite di un ideale di $\mathbb{Z}[\sqrt d]$, il reticolo con base $a$, $b + c\sqrt d$ | @sec:dede-fractional |
| $I^{-1}$ | l'inverso $\{\beta \in K : \beta I \subseteq A\}$ di un ideale frazionario non nullo | @sec:dede-fractional |
| $\operatorname{Cl}(A)$ | il gruppo delle classi di ideali di un dominio di Dedekind | @sec:dede-class-group |
| $[I]$ | la classe di un ideale frazionario non nullo $I$ in $\operatorname{Cl}(A)$ | @sec:dede-class-group |
| $N(I)$ | la norma di un ideale non nullo, cioè il numero di elementi di $A/I$ | @sec:dede-class-group |
| $T(M)$ | il sottomodulo di torsione di $M$ | @sec:dede-modules |
