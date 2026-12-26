---
title: Riepilogo
source: content/A8-representations-of-finite-groups/10-frobenius-schur/summary.md
source_hash: "916f1c0a"
translator: agent
reviewed_by: ""
---

- Una rappresentazione irriducibile ha tipo reale se è realizzata da matrici reali, tipo complesso se il suo carattere non assume valori reali, e tipo quaternionico negli altri casi (@def:fsi-type).
- $\chi$ assume valori reali esattamente quando $V \cong V^*$, esattamente quando $V$ ammette una forma invariante non nulla. La forma è unica a meno di un fattore scalare, ed è simmetrica per il tipo reale e alternante per il tipo quaternionico (@prop:fsi-self-dual, @prop:fsi-form-type, @thm:fsi-real-realizable).
- L'indicatore $\nu(\chi) = \frac{1}{|G|}\sum_g \chi(g^2)$ vale $1$, $0$ oppure $-1$ per i tre tipi (@thm:fsi-indicator).
- Il numero delle radici quadrate di $g$ è $\sum_\chi \nu(\chi)\chi(g)$, e $S_n$ ha $\sum_\lambda f^\lambda$ elementi di quadrato $1$ (@thm:fsi-square-roots, @cor:fsi-symmetric-involutions).
- Il numero dei caratteri irriducibili a valori reali è pari al numero delle classi reali (@prop:fsi-real-count, @cor:fsi-odd-order).
- $\mathbb{R}[G]$ ha un fattore su $\mathbb{R}$, $\mathbb{H}$ o $\mathbb{C}$ per ogni carattere di tipo reale o quaternionico, o per ogni coppia di tipo complesso. L'indice di Schur $m_{\mathbb{Q}}(\psi)$ vale $2$ per $Q_8$ (@thm:fsi-real-wedderburn, @def:fsi-schur-index).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\nu(\chi)$ | l'indicatore di Frobenius-Schur di un carattere $\chi$ | @sec:fsi-indicator |
| $W_{\mathbb{C}}$ | la complessificazione di una rappresentazione reale $W$ | @sec:fsi-real-algebra |
| $m_F(\chi)$ | l'indice di Schur di $\chi$ sul campo $F$ | @sec:fsi-real-algebra |
