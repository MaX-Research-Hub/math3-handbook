---
title: Riepilogo
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/summary.md
source_hash: "189b9aaf"
translator: agent
reviewed_by: ""
---

- Lo spazio tangente $T_pX$ è l'insieme dei vettori che tutte le parti lineari delle equazioni di $I(X)$ annullano in $p$ (@def:tspc-tangent). Non bastano polinomi che hanno solo $X$ come insieme degli zeri (@pit:tspc-generators).
- $T_pX$ è lo spazio duale di $\mathfrak{m}_p/\mathfrak{m}_p^2$ e lo spazio delle derivazioni in $p$, quindi non dipende da un embedding (@thm:tspc-cotangent). Vale sempre $\dim T_pX \ge \dim_p X$.
- Un morfismo ha un differenziale $d_p\varphi$, dato dalla matrice jacobiana, con la regola della catena (@prop:tspc-chain). Lo spazio tangente di una fibra sta nel suo nucleo e può essere più piccolo (@prop:tspc-fibre).
- Un punto è liscio se $\dim T_pX = \dim_p X$. Allora appartiene a una sola componente (@prop:tspc-one-component). I punti lisci formano un insieme aperto e denso, in ogni caratteristica (@thm:tspc-smooth-dense).
- In un punto liscio $r$ parametri locali danno una serie di Taylor per ogni funzione (@prop:tspc-power-series). Un'intersezione trasversale è liscia e ha la dimensione attesa (@prop:tspc-transversal).
- In $\mathbb{P}^n$ le derivate delle forme definiscono lo spazio tangente proiettivo (@def:tspc-projective). Se la caratteristica divide il grado, uno zero comune delle derivate può non appartenere all'ipersuperficie (@pit:tspc-euler).
- Una sezione iperpiana generale di una varietà proiettiva liscia è liscia (@thm:tspc-bertini). Le forme singolari di grado $d \ge 2$ formano un'ipersuperficie nello spazio di tutte le forme (@prop:tspc-general-hypersurface).
- La duale della conica di matrice $A$ ha matrice $A^{-1}$, se la caratteristica non è $2$ (@prop:tspc-dual-conic). In caratteristica $2$ tutte le tangenti a una conica liscia passano per un punto.
- In caratteristica $0$ la fibra generale di un morfismo dominante da una varietà liscia è liscia (@thm:tspc-generic-smooth). In caratteristica $p$ questo non vale (@ex:tspc-cusp-family).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T_pX$ | lo spazio tangente a $X$ in $p$ | @sec:tspc-tangent |
| $\dim_p X$ | la dimensione massima di una componente di $X$ per $p$ | @sec:tspc-tangent |
| $d_p\varphi$ | il differenziale del morfismo $\varphi$ in $p$ | @sec:tspc-differential |
| $\operatorname{Sing} X$ | l'insieme dei punti singolari di $X$ | @sec:tspc-smooth |
| $T(f)$ | la serie di Taylor della funzione $f$ in parametri locali | @sec:tspc-parameters |
| $\mathbb{T}_pX$ | lo spazio tangente proiettivo a $X \subseteq \mathbb{P}^n$ in $p$ | @sec:tspc-bertini |
| $\check{\mathbb{P}}^n$ | lo spazio proiettivo duale, lo spazio degli iperpiani di $\mathbb{P}^n$ | @sec:tspc-bertini |
| $X^*$ | la varietà duale di $X$ | @sec:tspc-dual
