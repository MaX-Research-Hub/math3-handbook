---
title: "Collegamento: il sistema lineare"
source: content/N9-partial-differential-equations/03-laplace-equation/10-plp-link-c1.md
source_hash: "b2f44d42"
translator: agent
reviewed_by: ""
---

Questa sezione confronta il rilassamento della sezione precedente con i metodi iterativi di C1, *Analisi numerica*.

## Le equazioni a cinque punti in C1 {#sec:plp-c1-link link=C1}

C1 tratta le stesse equazioni, con valori al bordo $0$, come un sistema lineare (@eq:itm-five-point). Moltiplica per $h^2$ e scrivilo come $Ax = b$. Allora $A$ ha $4$ sulla diagonale e $-1$ per ogni coppia di vicini, e $b$ contiene i numeri $h^2 f(P)$ e i valori al bordo accanto a $P$. Il rilassamento con $\omega = 1$ è il metodo di Gauss-Seidel (@def:itm-gauss-seidel), e con un fattore generale è il sovrarilassamento (@def:itm-sor). La @prop:plp-relax è un caso del @thm:itm-ostrowski-reich, che vale per ogni matrice simmetrica definita positiva. La nostra energia $J$ è allora $\frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ più una costante che dipende solo da $g$.

C1 calcola anche la velocità di convergenza. Ogni passata moltiplica l'errore per circa il raggio spettrale $\rho$ di una matrice. Per la @prop:itm-model-rates, $\rho = \cos^2(\pi/N)$ con $\omega = 1$. Per la @prop:itm-optimal-omega, un risultato di Young [@young1954], il fattore ottimale e il suo raggio spettrale sono
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sin(\pi/N)} , \qquad \rho = \omega_{\mathrm{opt}} - 1 . $$
Per $N = 32$ questo dà $\rho = 0.9904$ con $\omega = 1$. Il fattore ottimale è $1.8215$, con $\rho = 0.8215$. Per dividere l'errore per $10$ servono circa $239$ passate con $\omega = 1$ e circa $12$ con il fattore ottimale. Il divario cresce con $N$: il numero di passate cresce come $N^2$ e come $N$.

::: check chk:plp-c1-link
1. Calcola $\omega_{\mathrm{opt}}$ per $N = 100$. Quante passate servono per dividere l'errore per $10$?
2. Il principio del massimo dà $|E| \le \frac{\tau}{8}$. Quale enunciato sulla matrice $A$ esprime questo fatto?
:::
