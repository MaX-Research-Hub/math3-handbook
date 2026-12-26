---
title: Riepilogo
source: content/A2-advanced-linear-algebra/07-rational-form/summary.md
source_hash: "8739953c"
translator: agent
reviewed_by: ""
---

- Un operatore $T$ su $V$ rende $V$ un modulo $V_T$ su $F[x]$, con $p \cdot v = p(T)v$ (@def:rcf-module-of-operator). I sottomoduli sono i sottospazi invarianti, gli omomorfismi di moduli sono le applicazioni lineari che commutano con gli operatori, e un isomorfismo $V_A \cong V_B$ è una similitudine (@prop:rcf-dictionary).
- Il sottospazio ciclico $Z(v)$ ha come base $v, Tv, \dots, T^{d-1}v$ con $d = \deg m_{T,v}$, e in questa base $T$ ha la matrice compagna $C(m_{T,v})$ (@thm:rcf-cyclic-companion). Il polinomio caratteristico e il polinomio minimo di $C(p)$ sono entrambi $p$.
- Le operazioni di riga e di colonna su $F[x]$ portano ogni matrice quadrata di polinomi alla sua forma di Smith $\operatorname{diag}(d_1, \dots, d_n)$ con $d_1 \mid d_2 \mid \dots$, e $d_j = D_j / D_{j-1}$ con $D_j$ il massimo comun divisore dei minori $j \times j$ (@thm:rcf-smith-form).
- I fattori invarianti di $A$ sono gli elementi non costanti della forma di Smith di $xI - A$. Il loro prodotto è $\chi_A$ (@eq:rcf-product), e matrici simili hanno gli stessi fattori invarianti (@prop:rcf-similar-same).
- Ogni $A$ è simile a una sola matrice $C(d_1) \oplus \dots \oplus C(d_s)$ con $d_1 \mid \dots \mid d_s$, la sua forma canonica razionale, e $m_A = d_s$ (@thm:rcf-rational-form).
- Due matrici sono simili esattamente quando $xI - A \approx xI - B$ su $F[x]$, esattamente quando hanno gli stessi fattori invarianti (@thm:rcf-similarity). Un operatore è ciclico esattamente quando $m_T = \chi_T$ (@cor:rcf-cyclic-test).
- I divisori elementari sono le potenze $q^e$ di polinomi irriducibili nella fattorizzazione dei fattori invarianti. Ogni matrice è simile alla somma diretta delle loro matrici compagne (@thm:rcf-elementary-form), e quando $\chi_A$ si spezza questa somma è la forma di Jordan (@cor:rcf-jordan-again).
- I fattori invarianti non cambiano quando si ingrandisce il campo. Quindi due matrici su $F$ che sono simili su un campo più grande $K$ sono simili su $F$ (@thm:rcf-field-independent).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_T$ | il modulo su $F[x]$ di un operatore $T$ | @sec:rcf-module |
| $Z(v)$ | il sottospazio ciclico di un vettore $v$ rispetto a $T$ | @sec:rcf-cyclic |
| $C(p)$ | la matrice compagna di un polinomio monico $p$ | @sec:rcf-cyclic |
