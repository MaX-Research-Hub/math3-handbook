---
title: Misure e teoremi ergodici
source: content/N10-dynamical-systems/11-ergodic-basics/07-erg-link-n6.md
source_hash: "e4fd9a34"
translator: agent
reviewed_by: ""
---

## Misure e teoremi ergodici {#sec:erg-measures link=N6}

Il teorema di rappresentazione di Riesz (N6, Capitolo 12) trasforma ogni funzionale lineare positivo $J$ su $C(X)$ con $J(1) = 1$ in una misura di probabilità di Borel $\mu$ tale che $J(\varphi) = \int \varphi \, d\mu$. Il funzionale è un integrale invariante se e solo se $\mu(f^{-1} B) = \mu(B)$ per ogni insieme di Borel $B$, e in tal caso $f$ conserva $\mu$. Gli integrali invarianti di questo capitolo diventano la misura di Lebesgue per le rotazioni e l'applicazione di raddoppio, la misura di densità $\rho$ dell'@eq:erg-logistic-density per $L$, e le masse puntuali sui cicli. Una misura conservata $\mu$ è ergodica quando ogni insieme di Borel $B$ con $f^{-1} B = B$ ha $\mu(B) = 0$ oppure $1$. L'unica misura invariante di un'applicazione unicamente ergodica è ergodica.

Il teorema ergodico puntuale di Birkhoff permette di prendere come $\varphi$ una qualunque funzione integrabile. Se $f$ conserva $\mu$, allora $A_n \varphi(x)$ converge per $\mu$-quasi ogni $x$ a una funzione invariante $\varphi^*$ con $\int \varphi^* \, d\mu = \int \varphi \, d\mu$. Se $\mu$ è ergodica, allora $\varphi^* = \int \varphi \, d\mu$ q.o.. Il teorema ergodico in media di von Neumann dice che per $\varphi \in L^2(\mu)$ le medie convergono nella norma di $L^2(\mu)$ alla proiezione ortogonale di $\varphi$ sulle funzioni invarianti. Le misure di $L$ e dell'applicazione di raddoppio con le densità $\rho$ e $1$ sono ergodiche, e le densità sono positive. Quindi quasi ogni punto iniziale, rispetto alla lunghezza, dà le medie $\int \varphi \rho \, dx$ della @sec:erg-averages per $L$, e $\int_0^1 \varphi \, dx$ per l'applicazione di raddoppio. Se $\varphi$ è l'indicatrice di un intervallo binario, questo è il teorema di Borel: quasi ogni numero è normale in base $2$.

Anche la ricorrenza ha una versione con le misure. Il teorema di ricorrenza di Poincaré dice che, se $f$ conserva $\mu$ e $\mu(B) > 0$, allora quasi ogni punto di $B$ ritorna in $B$ infinite volte. Per $\mu$ ergodica, il lemma di Kac dà il tempo medio di ritorno in $B$, sui punti di $B$, come $1/\mu(B)$. La versione per le catene di Markov della @sec:erg-recurrence è il caso dello shift con una misura di Markov.

L'applicazione di Gauss $G(x) = 1/x - \lfloor 1/x \rfloor$ su $(0, 1)$ legge le frazioni continue, argomento di T1 e della @sec:rotn-link-t1. Se $x = [0; a_1, a_2, \ldots]$, allora $a_1 = \lfloor 1/x \rfloor$ e $G(x) = [0; a_2, a_3, \ldots]$. L'applicazione non è continua nei punti $1/k$, quindi i risultati delle sezioni precedenti non valgono. Conserva la misura di densità $1/((1 + x) \log 2)$, trovata da Gauss. Le controimmagini di $[a, b]$ sono gli intervalli $[1/(k + b), 1/(k + a)]$ e la somma delle loro masse è $\log_2 \frac{1 + b}{1 + a}$. Questa misura è ergodica. Il teorema di Birkhoff dà allora la frequenza $\log_2\bigl(1 + 1/(k(k + 2))\bigr)$ della cifra $k$ per quasi ogni $x$, che vale $\log_2 \frac43 = 0.4150$ per $k = 1$. La @fig:erg-gauss verifica la densità e questa frequenza su un'orbita di $\pi - 3$.

::: figure fig:erg-gauss {fig=n10-erg-gauss panels=2 width=1.0}
(a)~L'applicazione di Gauss $G(x) = 1/x - \lfloor 1/x \rfloor$, con i suoi rami su $(\frac1{k+1}, \frac1k]$ per $k \le 12$. (b)~L'istogramma di $10^6$ punti di un'orbita in virgola mobile di $\pi - 3$, in $40$ classi e con area totale $1$, rispetto alla densità $1/((1 + x) \log 2)$. Ogni barra differisce meno del $3$ per cento dalla densità, e la frequenza della cifra $1$ differisce meno di $0.003$ da $0.4150$.
:::

Le dimostrazioni di questi teoremi, l'entropia di una misura e il mescolamento sono in P3 e in N16.
