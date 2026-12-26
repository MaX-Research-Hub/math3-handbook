---
title: Riepilogo
source: content/A9-lie-algebras/03-nilpotent-solvable/summary.md
source_hash: "43e7032c"
translator: agent
reviewed_by: ""
---

- La serie derivata $L^{(i)}$ prende le parentesi di ogni termine con sé stesso (@def:nsol-derived-series), e $L$ è risolubile quando raggiunge $0$ (@def:nsol-solvable). Le sottoalgebre, i quozienti e le estensioni di algebre risolubili sono risolubili, e anche una somma di ideali risolubili lo è (@prop:nsol-solvable-closed). Quindi $L$ ha un più grande ideale risolubile $\operatorname{Rad} L$ (@prop:nsol-radical).
- La serie centrale discendente $L^i$ prende le parentesi con $L$ a ogni passo (@def:nsol-lower-central), e $L$ è nilpotente quando raggiunge $0$ (@def:nsol-nilpotent). Le algebre nilpotenti sono risolubili (@prop:nsol-nilpotent-solvable), ma $\mathfrak{b}_2$ non è nilpotente. Un'algebra nilpotente $L \ne 0$ ha $Z(L) \ne 0$ (@prop:nsol-center).
- Se $x$ è una matrice nilpotente, allora $\operatorname{ad} x$ è nilpotente (@lem:nsol-ad-of-nilpotent). Un'algebra di Lie di applicazioni nilpotenti è contenuta in $\mathfrak{n}_n$ per una base opportuna (@thm:nsol-engel-common, @cor:nsol-strict-triangular). Teorema di Engel: $L$ è nilpotente esattamente quando ogni elemento è ad-nilpotente (@thm:nsol-engel), su ogni campo.
- Su $\mathbb{C}$, un'algebra risolubile di applicazioni ha un autovettore comune (@lem:nsol-invariance, @thm:nsol-lie). Quindi è contenuta in $\mathfrak{b}_n$ per una base opportuna (@cor:nsol-triangular), e $[L, L]$ è nilpotente (@cor:nsol-derived-nilpotent). I suoi moduli irriducibili di dimensione finita hanno dimensione $1$ (@cor:nsol-irreducible-one).
- Il teorema di Lie non vale in caratteristica $p$ (@prop:nsol-char-p) e su $\mathbb{R}$. L'algebra $\mathfrak{sl}_2$ ha una base di matrici nilpotenti e non è nilpotente.
- Su $\mathbb{C}$, la dimensione di $[L, L]$ classifica le algebre di Lie di dimensione $3$ (@prop:nsol-dim-three).
- $L$ è semisemplice quando $L \ne 0$ e $\operatorname{Rad} L = 0$ (@def:nsol-semisimple). Se $L$ non è risolubile, allora $L/\operatorname{Rad} L$ è semisemplice (@prop:nsol-quotient-semisimple). Inoltre $L$ è semisemplice esattamente quando non ha ideali abeliani non nulli (@prop:nsol-no-abelian). Il teorema di Levi separa $\operatorname{Rad} L$ mediante una sottoalgebra semisemplice.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L^{(i)}$ | l'$i$-esimo termine della serie derivata di un'algebra di Lie $L$, con $L^{(0)} = L$ e $L^{(i + 1)} = [L^{(i)}, L^{(i)}]$ | @sec:nsol-solvable |
| $L^{i}$ | l'$i$-esimo termine della serie centrale discendente di un'algebra di Lie $L$, con $L^0 = L$ e $L^{i+1} = [L, L^i]$ | @sec:nsol-nilpotent |
| $\operatorname{Rad} L$ | il radicale di un'algebra di Lie $L$ di dimensione finita, il suo più grande ideale risolubile | @sec:nsol-solvable |
