---
title: Riepilogo
source: content/G12-lie-groups/06-representations-su2/summary.md
source_hash: "173f5098"
translator: agent
reviewed_by: ""
---

- $SU(2)$ ha, per ogni $m \ge 0$, una rappresentazione irriducibile $V_m$ di dimensione $m + 1$, sugli polinomi omogenei di grado $m$ in due variabili. $V_m$ è una rappresentazione di $SO(3)$ esattamente per $m$ pari (@thm:sutw-irreducible).
- Il carattere di $V_m$ in $d(t)$ è $\sin((m+1)t)/\sin t$, e $d(t)$ è la rotazione di angolo $2t$. Una funzione di classe ha media $\frac2\pi\int_0^\pi f(t)\sin^2 t \, dt$ (@thm:sutw-integration).
- Le $\chi_m$ sono ortonormali e complete (@thm:sutw-complete). Il carattere determina la rappresentazione.
- $V_m \otimes V_n = V_{m+n} \oplus V_{m+n-2} \oplus \dots \oplus V_{|m-n|}$, con le applicazioni esplicite $T_r$ (@thm:sutw-clebsch-gordan).
- $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{H}_{l-2} \oplus \cdots$ e $\mathcal{H}_l \cong V_{2l}$. La loro somma è ortogonale e densa in $L^2(S^2)$ (@thm:sutw-harmonics).
- L'elemento di Casimir è $-\frac14m(m+2)$ su $V_m$. Sulle funzioni sulla sfera è l'operatore di Laplace-Beltrami, con valore $-l(l+1)$ su $\mathcal{H}_l$ (@prop:sutw-casimir).
- Le matrici di Wigner hanno una formula esplicita (@thm:sutw-wigner-formula), e le loro elementi centrali sono polinomi di Legendre (@prop:sutw-middle).
- $V_m$ ha tipo reale per $m$ pari e tipo quaternionico per $m$ dispari. L'integrale di $\chi(g^2)$ è $1$, $0$ oppure $-1$ e indica il tipo (@thm:sutw-indicator).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\chi_V$, $\chi_m$ | i caratteri di $V$ e di $V_m$ | @sec:sutw-representations |
| $V_m$, $p_j$ | i polinomi di grado $m$ in $z_1, z_2$, e loro base | @sec:sutw-irreducible |
| $d(t)$ | l'elemento di $SU(2)$ corrispondente alla rotazione di angolo $2t$ attorno all'asse $z$ | @sec:sutw-irreducible |
| $r(\beta)$ | l'elemento di $SU(2)$ corrispondente alla rotazione di angolo $\beta$ attorno all'asse $y$ | @sec:sutw-irreducible |
| $\Omega$, $T_r$ | l'operatore sui polinomi in $z, w$, e le applicazioni $V_m \otimes V_n \to V_{m+n-2r}$ | @sec:sutw-clebsch-gordan |
| $L$, $L_S$ | il laplaciano su $\mathbb{R}^3$ e l'operatore di Laplace-Beltrami su $S^2$ | @sec:sutw-harmonics |
| $\mathcal{P}_l$, $\mathcal{H}_l$ | i polinomi omogenei e armonici di grado $l$ | @sec:sutw-harmonics |
| $C$ | l'elemento di Casimir $X_1^2 + X_2^2 + X_3^2$ | @sec:sutw-harmonics |
| $D^m(g)$ | la matrice di Wigner di $g$ su $V_m$ | @sec:sutw-wigner |
| $P_l$ | il polinomio di Legendre di grado $l$ | @sec:sutw-wigner |
