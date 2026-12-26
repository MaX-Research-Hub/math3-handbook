---
title: Riepilogo
source: content/A9-lie-algebras/07-root-systems/summary.md
source_hash: "d3cce3e3"
translator: agent
reviewed_by: ""
---

- Un sistema di radici è un insieme finito $\Phi$ che genera $E$, senza $0$ e senza multipli tranne $\pm\alpha$. Le riflessioni $s_\alpha$ lo conservano, e i numeri $\langle\beta, \alpha\rangle$ sono interi (@def:rsys-root-system). Le radici di un'algebra di Lie semisemplice formano un sistema di radici (@thm:rsys-from-lie), così pure le coradici (@prop:rsys-dual).
- Per $\beta \neq \pm\alpha$ il prodotto $\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle = 4\cos^2\theta$ vale $0$, $1$, $2$ oppure $3$. Ciò dà sette angoli e, tranne per $90^\circ$, il rapporto tra le lunghezze (@prop:rsys-pairs).
- Se $\beta \neq \pm\alpha$ e $(\alpha, \beta) > 0$, allora $\alpha - \beta$ è una radice (@cor:rsys-difference). Le stringhe di radici non hanno buchi e contengono al più quattro radici (@prop:rsys-strings).
- In rango $2$ si hanno $A_1 \times A_1$, $A_2$, $B_2$ e $G_2$ (@thm:rsys-rank-two).
- Un vettore regolare determina una base, e ogni base si ottiene così (@thm:rsys-base-exists). Le radici semplici formano angoli ottusi o retti (@lem:rsys-obtuse).
- Le camere di Weyl e le basi corrispondono in modo biunivoco (@prop:rsys-chambers-bases).
- Ogni radice positiva si raggiunge da una radice semplice aggiungendo radici semplici, con una radice a ogni passo (@prop:rsys-add-simple).
- Ogni sistema di radici è unione ortogonale di sistemi irriducibili in un solo modo (@prop:rsys-decomposition), e una base stabilisce se $\Phi$ è irriducibile (@prop:rsys-irreducible-base).
- Un'algebra di Lie semisemplice è semplice esattamente quando il suo sistema di radici è irriducibile (@thm:rsys-simple-irreducible).
- $A_n$, $B_n$, $C_n$ e $D_n$ hanno $n(n + 1)$, $2n^2$, $2n^2$ e $2n(n - 1)$ radici (@prop:rsys-classical).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\langle v, \alpha \rangle$ | il numero $2(v, \alpha)/(\alpha, \alpha)$, lineare in $v$ | @sec:rsys-axioms |
| $s_\alpha$ | la riflessione nell'iperpiano ortogonale ad $\alpha$ | @sec:rsys-axioms |
| $\Phi$ | un sistema di radici nello spazio euclideo $E$ | @sec:rsys-axioms |
| $\alpha^\vee$ | la coradice $2 \alpha/(\alpha, \alpha)$ di una radice $\alpha$ | @sec:rsys-axioms |
| $\Phi^\vee$ | il sistema di radici duale, l'insieme delle coradici | @sec:rsys-axioms |
| $\Delta$ | una base di un sistema di radici | @sec:rsys-bases |
| $\Phi^+$ | l'insieme delle radici positive rispetto a una base | @sec:rsys-bases |
| $\Phi^-$ | l'insieme delle radici negative rispetto a una base | @sec:rsys-bases |
| $P_\alpha$ | l'iperpiano ortogonale a una radice $\alpha$ | @sec:rsys-chambers |
| $C(\Delta)$ | la camera fondamentale di una base | @sec:rsys-chambers |
| $\operatorname{ht}(\beta)$ | l'altezza di una radice $\beta$, la somma dei suoi coefficienti | @sec:rsys-heights |
| $Q$ | il reticolo delle radici | @sec:rsys-heights |
| $G_2$ | il sistema di radici di rango 2 con 12 radici | @sec:rsys-rank-two |
| $A_n$, $B_n$, $C_n$, $D_n$ | i sistemi di radici classici di rango $n$ | @sec:rsys-classical |
