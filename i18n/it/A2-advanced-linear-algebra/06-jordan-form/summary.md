---
title: Riepilogo
source: content/A2-advanced-linear-algebra/06-jordan-form/summary.md
source_hash: "4e0c51aa"
translator: agent
reviewed_by: ""
---

- Un autovettore generalizzato per $\lambda$ è annullato da una potenza di $T - \lambda$. I nuclei di $(T - \lambda)^k$ crescono con $k$ e si fermano a $k = n$ o prima, quindi l'autospazio generalizzato è $G_\lambda = \ker (T - \lambda)^n$ (@lem:jor-kernel-chain). È invariante per $T$, e $T$ ha solo l'autovalore $\lambda$ su di esso (@prop:jor-generalized-invariant).
- Se $\chi_T$ si spezza, allora $V$ è la somma diretta degli autospazi generalizzati, e $\dim G_\lambda$ è la molteplicità algebrica di $\lambda$ (@thm:jor-decomposition). Questa è la scomposizione primaria del Capitolo 5 con fattori di primo grado.
- Un operatore nilpotente ammette una base a catene $N^{k-1} v, \dots, Nv, v$ (@thm:jor-nilpotent-structure). Nel diagramma a punti, la riga $k$ ha $r_{k-1} - r_k$ punti, con $r_k = \operatorname{rank} N^k$ (@prop:jor-dot-rows). Quindi i ranghi delle potenze determinano le lunghezze delle catene.
- Ogni operatore il cui polinomio caratteristico si spezza ammette una base di Jordan, in cui la sua matrice è una somma di blocchi di Jordan $J_k(\lambda) = \lambda I + N_k$ (@thm:jor-existence). Il numero di blocchi per $\lambda$ è la sua molteplicità geometrica, e la dimensione del blocco più grande è l'esponente di $x - \lambda$ in $m_T$.
- La forma di Jordan è unica a meno dell'ordine dei blocchi: il numero di blocchi $J_k(\lambda)$ è $r_{k-1} - 2r_k + r_{k+1}$, con $r_k = \operatorname{rank}(T - \lambda)^k$ (@thm:jor-uniqueness). Due matrici i cui polinomi caratteristici si spezzano sono simili esattamente quando questi ranghi coincidono (@thm:jor-similarity).
- La forma di Jordan non è continua: $N_n + \varepsilon E$ ha $n$ autovalori distinti di modulo $|\varepsilon|^{1/n}$ (@prop:jor-perturbation). Perciò i programmi la calcolano in aritmetica esatta, e i calcoli numerici usano la forma di Schur.
- Le potenze e gli esponenziali di un blocco hanno forme esplicite: gli elementi di $J_k(\lambda)^m$ sono $\binom{m}{j} \lambda^{m-j}$, e quelli di $e^{t J_k(\lambda)}$ sono $t^j e^{\lambda t}/j!$ (@prop:jor-power, @thm:jor-exp-block). Il sistema $x' = Ax$ è stabile esattamente quando ogni autovalore ha parte reale negativa, per ogni $A$ (@cor:jor-stability).
- Una matrice reale ammette una forma di Jordan reale, con blocchi $J_k(\lambda)$ per i suoi autovalori reali e blocchi $C_k(a, b)$ per ogni coppia $a \pm bi$ (@thm:jor-real).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G_\lambda(T)$ | l'autospazio generalizzato di $T$ per l'autovalore $\lambda$ | @sec:jor-generalized |
| $J_k(\lambda)$ | il blocco di Jordan di dimensione $k$ con autovalore $\lambda$ | @sec:jor-existence |
| $C_k(a, b)$ | il blocco di Jordan reale con $k$ blocchi diagonali per la coppia $a \pm bi$ | @sec:jor-functions |
