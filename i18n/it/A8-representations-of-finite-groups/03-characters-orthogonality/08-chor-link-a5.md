---
title: I caratteri di A5
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/08-chor-link-a5.md
source_hash: "598959c8"
translator: agent
reviewed_by: ""
---

## I caratteri di A5 {#sec:chor-a5-link link=A5}

Questa sezione collega il capitolo ad A5, e il resto del libro non ne dipende.

A5, Capitolo 6, chiama un omomorfismo $\lambda: G \to F^{\times}$ da un gruppo agli elementi non nulli di un campo un carattere di $G$. Per un gruppo finito e $F = \mathbb{C}$, questi sono i caratteri lineari della @def:rgal-linear-character, i caratteri di grado $1$ nel senso di questo capitolo. Sono i caratteri irriducibili dei gruppi abeliani, per il @thm:rgal-abelian-degree-one. I caratteri di grado superiore non sono omomorfismi, e Frobenius mantenne il vecchio nome per le nuove funzioni.

A5 dimostra l'indipendenza dei caratteri (Dedekind, Artin): omomorfismi distinti $\lambda_1, \dots, \lambda_k: G \to F^{\times}$ sono linearmente indipendenti come funzioni su $G$. Ecco la dimostrazione. Supponiamo che siano dipendenti. Tra le relazioni non banali scegliamo quella con il minor numero di coefficienti non nulli, e numeriamo i $\lambda_i$ in modo che sia $\sum_{i \le r} c_i\lambda_i = 0$ con tutti i $c_i \ne 0$. Allora $r \ge 2$, poiché $\lambda_1(1) = 1$. Scegliamo $h$ tale che $\lambda_1(h) \ne \lambda_2(h)$. Valutiamo la relazione in $hg$ e sottraiamo $\lambda_1(h)$ volte la relazione in $g$. Si ottiene $\sum_{2 \le i \le r}c_i(\lambda_i(h) - \lambda_1(h))\lambda_i(g) = 0$ per ogni $g$. È una relazione più corta, e il suo coefficiente in $\lambda_2$ non è $0$, il che dà una contraddizione.

Per un gruppo finito su $\mathbb{C}$, il @thm:chor-orthogonality fornisce una seconda dimostrazione: caratteri lineari distinti sono caratteri irriducibili distinti, quindi sono ortonormali. La prima dimostrazione non richiede la finitezza e funziona su ogni campo, e questo serve ad A5 per gli automorfismi di campi. La seconda dimostrazione dà di più: si estende ai caratteri di grado superiore, che non sono omomorfismi.

I caratteri nacquero da un determinante. Dedekind prese una variabile $x_g$ per ogni $g \in G$ e formò il determinante di gruppo $\det(x_{gh^{-1}})_{g, h}$. Per un gruppo abeliano esso è il prodotto delle forme lineari $\sum_g \lambda(g)x_g$ sui caratteri lineari $\lambda$. Per $S_3$ trovò fattori che non si spezzano in forme lineari, e nel 1896 passò il problema a Frobenius. L'@exr:chor-group-determinant segue la soluzione di Frobenius: ogni rappresentazione irriducibile dà un fattore, elevato alla potenza del suo grado.

Per $C_2 = \{1, s\}$ il determinante di gruppo è
$$ \det\begin{pmatrix} x_1 & x_s \\ x_s & x_1 \end{pmatrix} = x_1^2 - x_s^2 = (x_1 + x_s)(x_1 - x_s), $$
un fattore per ogni carattere lineare. Per $C_3 = \{1, r, r^2\}$ la matrice è circolante, e il determinante $x_1^3 + x_r^3 + x_{r^2}^3 - 3x_1x_rx_{r^2}$ è il prodotto delle tre forme $x_1 + \lambda(r)x_r + \lambda(r)^2x_{r^2}$ con $\lambda(r) = 1, \omega, \omega^2$. Per $S_3$ il determinante ha grado $6$. Per l'@exr:chor-group-determinant esso è il prodotto di due forme lineari, da $1$ e $\operatorname{sgn}$, e il quadrato di una forma di grado $2$, dal piano.
