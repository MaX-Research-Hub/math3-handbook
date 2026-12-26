---
title: Riepilogo
source: content/A8-representations-of-finite-groups/11-modular-representations/summary.md
source_hash: "566977a4"
translator: agent
reviewed_by: ""
---

- In caratteristica $p$ che divide $|G|$, $k[C_p] \cong k[x]/((x - 1)^p)$ ha i $p$ moduli indecomponibili $J_1, \dots, J_p$, e solo $J_1$ è semplice (@prop:modr-cyclic-p).
- Il radicale di $k[G]$ non è $0$. Per un $p$-gruppo il modulo banale è l'unico modulo semplice, e un $p$-sottogruppo normale agisce come identità su ogni modulo semplice (@prop:modr-p-group).
- Su un $k$ algebricamente chiuso, il numero dei $k[G]$-moduli semplici è il numero di classi $p$-regolari (@def:modr-p-regular, @thm:modr-number-simples).
- Il carattere di Brauer di un modulo solleva i suoi autovalori sugli elementi $p$-regolari a $\mathbb{C}$. Una riduzione modulo $p$ ha come carattere di Brauer il carattere ordinario (@def:modr-brauer-character, @def:modr-reduction, @prop:modr-reduction-character).
- I caratteri di Brauer irriducibili formano una base delle funzioni di classe sulle classi $p$-regolari. La matrice di decomposizione $D$ esprime ogni $\chi$ in questa base, ed è l'identità quando $p \nmid |G|$ (@thm:modr-brauer-nesbitt, @thm:modr-brauer-basis, @def:modr-decomposition, @prop:modr-small, @cor:modr-coprime).
- La matrice di Cartan conta i fattori semplici dei moduli indecomponibili principali, e $C = D^{\mathsf T}D$ (@def:modr-cartan, @thm:modr-cdc).
- I blocchi scompongono i moduli semplici e $\operatorname{Irr}(G)$. Un carattere il cui grado è divisibile per la potenza massima di $p$ che divide $|G|$ è l'unico carattere nel suo blocco, e la sua riduzione è un modulo semplice e proiettivo (@def:modr-block, @thm:modr-defect-zero).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $J_j$ | il modulo $k[x]/((x - 1)^j)$ di $C_p$, un blocco di Jordan di dimensione $j$ | @sec:modr-opening |
| $[A, A]$ | il sottospazio generato dai commutatori $ab - ba$ in un'algebra $A$ | @sec:modr-count |
| $\varphi_V$ | il carattere di Brauer di un $k[G]$-modulo $V$ | @sec:modr-brauer |
| $D$ | la matrice di decomposizione di $G$ in $p$ | @sec:modr-decomposition |
| $C$ | la matrice di Cartan di $k[G]$ | @sec:modr-cartan |
