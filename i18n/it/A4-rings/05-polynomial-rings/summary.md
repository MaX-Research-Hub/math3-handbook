---
title: Riepilogo
source: content/A4-rings/05-polynomial-rings/summary.md
source_hash: "fb145ee3"
translator: agent
reviewed_by: ""
---

- L'anello dei polinomi $R[x]$ su un anello commutativo $R$ è l'anello delle successioni finite di coefficienti, con il prodotto per convoluzione (@def:pring-polynomial-ring). Su un dominio d'integrità, $\deg fg = \deg f + \deg g$, $R[x]$ è un dominio d'integrità e i suoi elementi invertibili sono gli elementi invertibili di $R$ (@prop:pring-degree, @prop:pring-units). Un omomorfismo da $R[x]$ è determinato dai suoi valori su $R$ e su $x$ (@prop:pring-universal).
- La divisione con resto funziona su ogni anello commutativo quando il divisore è monico (@thm:pring-division). Il resto di $f$ nella divisione per $x - a$ è $f(a)$. Su un dominio d'integrità un polinomio non nullo di grado $n$ ha al più $n$ radici (@thm:pring-roots), ma $x^2 - 1$ ha quattro radici in $\mathbb{Z}/8$. Su $\mathbb{F}_p$, $x^p - x$ è il prodotto di tutti gli $x - a$.
- $R[x, y] = R[x][y]$, e $R[x_1, \dots, x_n]$ è costruito nello stesso modo. In $F[x, y]$ l'ideale $(x, y)$ non è principale, e in $\mathbb{Z}[x]$ l'ideale $(2, x)$ non è principale.
- Su un dominio a fattorizzazione unica $R$ con campo delle frazioni $K$, il contenuto di $f$ è un massimo comune divisore dei suoi coefficienti, e $f$ è primitivo quando il suo contenuto è un elemento invertibile (@def:pring-content, @def:pring-primitive). Ogni $f$ non nullo in $R[x]$ è il suo contenuto per un polinomio primitivo, e ogni $h$ non nullo in $K[x]$ è un elemento di $K$ per un polinomio primitivo, in modo unico a meno di elementi invertibili di $R$.
- Lemma di Gauss: un prodotto di polinomi primitivi è primitivo (@thm:pring-gauss-lemma). La dimostrazione riduce modulo un primo $p$, dove $(R/(p))[x]$ è un dominio d'integrità. Quindi $\operatorname{cont}(fg) \sim \operatorname{cont}(f) \operatorname{cont}(g)$, e un polinomio primitivo è irriducibile su $R$ esattamente quando è irriducibile su $K$ (@prop:pring-irreducible-over-fraction-field).
- Se $R$ è un dominio a fattorizzazione unica, allora anche $R[x]$ lo è (@thm:pring-ufd). I suoi elementi irriducibili sono le costanti irriducibili di $R$ e i polinomi primitivi irriducibili su $K$. Quindi $\mathbb{Z}[x]$, $\mathbb{Z}[x_1, \dots, x_n]$ e $F[x_1, \dots, x_n]$ sono domini a fattorizzazione unica, e $\mathbb{Z}[x]$ e $F[x, y]$ sono domini a fattorizzazione unica che non sono domini a ideali principali (@cor:pring-z-ufd).
- Una radice $a/b$ ridotta ai minimi termini di $f \in R[x]$ soddisfa $a \mid a_0$ e $b \mid a_n$, e le radici in $K$ di un $f$ monico appartengono a $R$ (@cor:pring-rational-roots). Su $\mathbb{Z}$ ciò dà una ricerca finita di tutte le radici razionali (@alg:pring-rational-roots).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R[x]$ | i polinomi in $x$ con coefficienti in un anello commutativo $R$ | @sec:pring-polynomials |
| $\deg(f)$ | il grado di un polinomio non nullo $f$ | @sec:pring-polynomials |
| $\overline{f}$ | la riduzione di $f$ modulo un primo, coefficiente per coefficiente | @sec:pring-polynomials |
| $R[x, y]$, $R[x_1, \dots, x_n]$ | i polinomi in più variabili con coefficienti in $R$ | @sec:pring-several |
| $\operatorname{cont}(f)$ | il contenuto di $f$, un massimo comune divisore dei suoi coefficienti | @sec:pring-content |
