---
title: "Collegamento: Spazi di Sobolev"
source: content/N9-partial-differential-equations/08-energy-methods/10-pne-link-n11.md
source_hash: "2f4d223c"
translator: agent
reviewed_by: ""
---

Questa sezione mostra dove porta lo spazio dell'energia.

## Lo spazio dietro l'energia {#sec:pne-n11-link}

N11 costruisce un'intera famiglia di spazi di funzioni con derivate deboli in $L^2(U)$, gli spazi di Sobolev. Lo spazio dell'energia $V(U)$ è uno di essi, e lì si chiama $H_0^1(U)$. Il @thm:pne-weak poi prosegue in tre direzioni.

*Altre equazioni.* Supponi che la conducibilità termica dipenda dal punto e dalla direzione, come una matrice $A(x)$ con elementi misurabili limitati e $\xi \cdot A(x) \xi \ge a_0 |\xi|^2$ per un $a_0 > 0$. L'equazione è $-\operatorname{div}(A \nabla u) = f$. La sua forma debole è $B(u, v) = \int_U f v \, dx$ con $B(u, v) = \int_U A \nabla u \cdot \nabla v \, dx$. Se $A$ non è simmetrica, allora $B$ non è un prodotto scalare. Tuttavia il teorema di Lax-Milgram (@thm:hilb-lax-milgram) dà una e una sola soluzione $u \in V(U)$.

*Valori al bordo.* Una funzione in $H^1(U)$ ha valori su un bordo regolare, in un senso preciso. La funzione $g$ di Hadamard non è tra questi.

*Regolarità.* Se $f$ e $\partial U$ sono regolari, allora la soluzione debole è regolare fino al bordo. Quindi l'esistenza nello spazio dell'energia, insieme a questo teorema, dà soluzioni classiche.

::: check chk:pne-n11-link
1. Sia $U = (0, 1)$ e sia $u \in C^1[0, 1]$ con $u(0) = u(1) = 0$. È vero che $\max |u| \le D(u)^{1/2}$?
2. Che cosa garantisce la condizione $a_0 > 0$, e che cosa può accadere se $a_0 = 0$?
:::
