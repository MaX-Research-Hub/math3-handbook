---
title: Riepilogo
source: content/G9-differential-topology/06-morse-theory/summary.md
source_hash: "ce5646bf"
translator: agent
reviewed_by: ""
---

- In un punto critico le derivate seconde formano una forma bilineare simmetrica sullo spazio tangente. Il punto è non degenere se lo è questa forma, e l'indice è il numero di direzioni negative (@def:mrse-index).
- Vicino a un punto critico non degenere di indice $\lambda$ una funzione è $f(p) - x_1^2 - \dots - x_\lambda^2 + x_{\lambda+1}^2 + \dots + x_n^2$ in una carta adatta (@thm:mrse-morse-lemma). Quindi questi punti sono isolati (@cor:mrse-isolated).
- Per una sottovarietà di $\mathbb{R}^N$ e per quasi ogni $\mathbf{a}$ la funzione $f + \mathbf{a} \cdot \mathbf{x}$ è una funzione di Morse (@thm:mrse-existence). Ogni varietà senza bordo ammette una funzione di Morse propria limitata inferiormente (@cor:mrse-proper). Su una varietà compatta con $\partial X = V \sqcup V'$ esiste una funzione che vale $0$ su $V$ e $1$ su $V'$ (@cor:mrse-cobordism).
- Sia $\partial X = \emptyset$. Se $f^{-1}([a, b])$ è compatta e non contiene punti critici, allora è diffeomorfa a $f^{-1}(a) \times [a, b]$ e $X_a$ è un retratto per deformazione di $X_b$ (@thm:mrse-regular-interval).
- Un campo di tipo gradiente assegna a ogni punto critico di indice $\lambda$ un disco discendente di dimensione $\lambda$ e un disco ascendente di dimensione $n - \lambda$ (@def:mrse-discs, @prop:mrse-discs).
- Una varietà chiusa che ammette una funzione di Morse con esattamente due punti critici è omeomorfa a una sfera (@thm:mrse-reeb).
- Un punto critico di indice $\lambda$ incolla una cella di dimensione $\lambda$, a meno di omotopia (@thm:mrse-cell). Quindi una varietà chiusa è omotopicamente equivalente a un complesso CW con una cella per ogni punto critico (@thm:mrse-cw).
- I numeri $c_k$ dei punti critici e i numeri di Betti soddisfano $c_k \geq b_k$, le disuguaglianze forti, e $\sum (-1)^k c_k = \chi(M)$ (@thm:mrse-inequalities). Se due indici non differiscono mai di esattamente $1$, allora $H_k(M; \mathbb{Z})$ è libera di rango $c_k$ (@cor:mrse-lacunary).
- La funzione $\sum j|z_j|^2$ su $\mathbb{C}P^n$ ha indici $0, 2, \dots, 2n$ (@ex:mrse-cpn), e la traccia $\operatorname{tr}(DX)$ su $SO(3)$ ha indici $0, 1, 2, 3$ (@ex:mrse-so3).
- Su una varietà affine non singolare di dimensione complessa $n$ la distanza al quadrato ha solo indici fino a $n$. Quindi la varietà è omotopicamente equivalente a un complesso CW finito di dimensione al più $n$ (@prop:mrse-half-index, @thm:mrse-affine-varieties).
- Un calcolatore trova tutti i punti critici di un polinomio trigonometrico con due test sui quadrati (@alg:mrse-critical-points). Su un complesso di celle un gradiente discreto sostituisce la funzione, e le celle critiche danno l'omologia (@thm:mrse-discrete, @alg:mrse-discrete-gradient).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Hess}_p f$ | l'hessiana di $f$ in un punto critico $p$ | @sec:mrse-lemma |
| $X_a$ | i punti di $X$ dove $f$ è al più $a$ | @sec:mrse-regular |
| $D_-(p)$, $D_+(p)$ | il disco discendente e il disco ascendente di un punto critico $p$ | @sec:mrse-regular |
| $S_-(p)$, $S_+(p)$ | le sfere di bordo di questi dischi | @sec:mrse-regular |
| $c_\lambda$ | il numero di punti critici di indice $\lambda$ | @sec:mrse-cells |
| $L_p$ | la distanza al quadrato da un punto $p$ | @sec:mrse-affine |
| $[\sigma : \tau]$ | il coefficiente della cella $\tau$ nel bordo di $\sigma$ | @sec:mrse-computing |
| $n(\sigma, \tau)$ | la somma dei pesi dei cammini da $\sigma$ a $\tau$ | @sec:mrse-computing |
