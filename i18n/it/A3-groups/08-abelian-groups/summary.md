---
title: Riepilogo
source: content/A3-groups/08-abelian-groups/summary.md
source_hash: "ea6be87e"
translator: agent
reviewed_by: ""
---

- Un gruppo abeliano è finitamente generato quando è $\langle g_1, \dots, g_n \rangle$, l'insieme delle combinazioni a coefficienti interi di un numero finito di elementi (@def:fab-finitely-generated). Un gruppo di questo tipo è un quoziente $\mathbb{Z}^n / K$, dove $K$ è il sottogruppo delle relazioni (@prop:fab-quotient-of-zn).
- Il sottogruppo di torsione $T(G)$ è l'insieme degli elementi di ordine finito (@def:fab-torsion), e $G / T(G)$ è privo di torsione.
- Un gruppo abeliano libero ha una base ed è isomorfo a $\mathbb{Z}^n$ (@def:fab-free-abelian). Le righe di una matrice quadrata a coefficienti interi formano una base di $\mathbb{Z}^n$ esattamente quando il suo determinante è $\pm 1$ (@prop:fab-unimodular). Il numero degli elementi di una base, il rango, è ben definito (@thm:fab-rank-invariant), e ogni sottogruppo di $\mathbb{Z}^n$ è libero di rango al più $n$ (@thm:fab-subgroup-free).
- Le operazioni elementari per righe e per colonne riducono ogni matrice a coefficienti interi alla sua forma di Smith $PAQ = \operatorname{diag}(d_1, \dots, d_r)$ con $d_1 \mid d_2 \mid \dots$ (@thm:fab-smith, @alg:fab-smith). I prodotti $d_1 \cdots d_k$ sono i massimi comuni divisori dei minori $k \times k$, quindi la forma è unica (@prop:fab-smith-minors).
- Ogni gruppo abeliano finitamente generato è $\mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ con $d_1 \mid \dots \mid d_t$, e il rango $s$ e i fattori invarianti $d_i$ sono determinati dal gruppo (@thm:fab-structure). Si leggono dalla forma di Smith di una matrice delle relazioni (@alg:fab-structure). L'indice del sottoreticolo generato dalle righe di $A$ è $|\det A|$ (@prop:fab-index-det).
- Il teorema cinese dei resti scompone ogni fattore invariante in potenze di primi, i divisori elementari (@def:fab-elementary-divisors). Sono determinati dai numeri $|G[p^j]|$ degli elementi annullati da $p^j$ (@thm:fab-uniqueness). Esistono $p(n)$ gruppi abeliani di ordine $p^n$, uno per ogni partizione di $n$ (@prop:fab-count-p-power).
- L'esponente di un gruppo abeliano finito è il suo fattore invariante massimo, e qualche elemento ha quell'ordine (@prop:fab-exponent-element). Un sottogruppo finito del gruppo moltiplicativo di un campo è ciclico (@prop:fab-field-cyclic). Il gruppo $U(p^k)$ è ciclico per $p$ dispari, e $U(2^k) \cong \mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$ per $k \geq 3$ (@prop:fab-units-structure).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T(G)$ | il sottogruppo di torsione di un gruppo abeliano $G$ | @sec:fab-additive |
