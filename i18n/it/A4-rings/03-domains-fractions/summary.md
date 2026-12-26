---
title: Riepilogo
source: content/A4-rings/03-domains-fractions/summary.md
source_hash: "05f0dfe7"
translator: agent
reviewed_by: ""
---

- Un dominio d'integrità è un anello commutativo con $1 \neq 0$ e senza divisori dello zero (@def:idom-domain). In un dominio si può cancellare un fattore non nullo (@prop:idom-cancellation), e un polinomio di grado $n$ ha al più $n$ radici (@prop:idom-roots). $\mathbb{Z}/n$ è un dominio esattamente quando $n$ è primo, e un dominio finito è un campo (@thm:idom-finite-domain-field).
- L'anello di interi quadratici $\mathbb{Z}[\sqrt d]$ ha la norma $N(a + b\sqrt d) = a^2 - db^2$, e $N(xy) = N(x)N(y)$ (@prop:idom-norm-multiplicative). Un elemento è invertibile esattamente quando la sua norma è $\pm 1$. Per $d < 0$ ci sono al più quattro elementi invertibili. Gli elementi invertibili di $\mathbb{Z}[\sqrt 2]$ sono i numeri $\pm(1 + \sqrt 2)^n$ (@prop:idom-sqrt2-units).
- La norma limita i fattori di un elemento a un numero finito di candidati per $d < 0$ (@alg:idom-factor-norm). In $\mathbb{Z}[\sqrt{-5}]$, $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ ha due scomposizioni diverse.
- La caratteristica di un dominio è $0$ oppure un primo $p$ (@thm:idom-characteristic). Un dominio finito ha $p^k$ elementi (@cor:idom-finite-domain-size).
- In un anello commutativo di caratteristica prima $p$, $(a + b)^p = a^p + b^p$. Quindi l'applicazione di Frobenius $\operatorname{Fr}(a) = a^p$ è un omomorfismo di anelli, iniettivo su un dominio e suriettivo su un campo finito (@prop:idom-frobenius-hom). Su $\mathbb{F}_p$ è l'identità, il che è il piccolo teorema di Fermat (@cor:idom-fermat).
- Per un dominio $R$, le coppie $(a, b)$ con $b \neq 0$ e la relazione $ad = bc$ danno il campo delle frazioni $\operatorname{Frac} R$ (@thm:idom-fraction-field). Dà $\mathbb{Q}$ da $\mathbb{Z}$, $F(x)$ da $F[x]$ e $\mathbb{Q}(i)$ da $\mathbb{Z}[i]$. La costruzione non funziona per anelli con divisori dello zero.
- Ogni omomorfismo iniettivo da un dominio $R$ a un campo $K$ si estende in modo unico a $\operatorname{Frac} R$ (@thm:idom-universal). Quindi $\operatorname{Frac} R$ è il più piccolo campo che contiene $R$ (@cor:idom-smallest-field).
- Per un insieme moltiplicativo $S$ con $0 \notin S$, l'anello di frazioni $S^{-1}R$ rende invertibili solo gli elementi di $S$ (@def:idom-ring-of-fractions). Esempi sono $\mathbb{Z}[\tfrac12]$ e $\mathbb{Z}_{(p)}$. L'anello $\mathbb{Z}_{(p)}$ ha esattamente un ideale massimale, $p\mathbb{Z}_{(p)}$ (@prop:idom-local).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}[\sqrt d]$ | l'anello dei numeri $a + b \sqrt{d}$ con $a$ e $b$ interi | @sec:idom-quadratic |
| $N(x)$ | la norma $a^2 - d b^2$ di $a + b\sqrt{d}$ | @sec:idom-quadratic |
| $\operatorname{char} R$ | la caratteristica di un anello $R$ | @sec:idom-characteristic |
| $\operatorname{Fr}$ | l'applicazione di Frobenius $a \mapsto a^p$ di un anello di caratteristica $p$ | @sec:idom-frobenius |
| $\operatorname{Frac} R$ | il campo delle frazioni di un dominio d'integrità $R$ | @sec:idom-fractions |
| $S^{-1}R$ | l'anello di frazioni di $R$ con denominatori in $S$ | @sec:idom-localization |
| $\mathbb{Z}_{(p)}$ | l'anello di frazioni $a/b$ con $b$ primo rispetto a $p$ | @sec:idom-localization |
