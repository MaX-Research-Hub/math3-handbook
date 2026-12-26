---
title: Serie di potenze ed esponenziale complesso
source: content/N5-complex-analysis/02-complex-power-series/index.md
source_hash: "282aeb56"
translator: agent
reviewed_by: ""
---

La serie $1 + z + z^2/2! + \cdots$ dell'esponenziale ha senso per ogni numero complesso $z$. La @fig:cps-opening disegna l'immagine della circonferenza unitaria tramite le somme parziali di questa serie. Le somme parziali successive si avvicinano all'immagine della circonferenza tramite $e^z$.

::: figure fig:cps-opening {fig=n5-cps-opening width=0.65}
Le immagini della circonferenza unitaria $|z| = 1$ tramite le somme parziali $s_n(z) = \sum_{k=0}^{n} z^k/k!$ per $n = 1, 2, 3, 5$, e tramite $e^z$ (in nero). Sulla circonferenza, la distanza massima da $s_n(z)$ a $e^z$ è $e - s_n(1)$, che vale $0.718$, $0.218$, $0.052$ e $0.0016$ per questi quattro valori di $n$.
:::

Una serie di potenze converge su un disco, e la sua somma ha lì una derivata complessa. La formula di Eulero $e^{iy} = \cos y + i \sin y$ segue dalle serie dell'esponenziale, del seno e del coseno. L'esponenziale ha periodo $2\pi i$, quindi la sua inversa, il logaritmo, richiede una scelta. Una scelta continua esiste sul piano tagliato lungo una semiretta, ma non sul piano privato di $0$. L'ultima sezione dimostra che la somma di una serie di potenze è analitica nel suo disco. Il Capitolo 4 dimostra il viceversa: ogni funzione olomorfa è analitica.

## Obiettivi

Dopo questo capitolo potrai:

- determinare il raggio di convergenza di una serie di potenze e studiare la serie sulla sua circonferenza di convergenza;
- derivare una serie di potenze termine a termine e ricavare i suoi coefficienti dalle derivate della sua somma;
- calcolare con l'esponenziale, il seno, il coseno e le potenze complesse, e disegnare le loro immagini di rette e rettangoli;
- scegliere un ramo del logaritmo su una regione, e spiegare perché non esiste un logaritmo continuo sul piano privato di $0$;
- calcolare $e^z$ per $|z|$ grande con dimezzamenti ed elevamenti al quadrato, con una stima dell'errore;
- spostare il centro di una serie di potenze, e dimostrare che la sua somma è analitica nel suo disco di convergenza.

## Prerequisiti

Da N1 servono le serie di potenze, le funzioni elementari e il prodotto di Cauchy (@thm:cauchy-hadamard, @thm:binomial-series, @def:exp, @def:log, @thm:cauchy-product). Da N3 servono la convergenza uniforme e il criterio di Weierstrass (@thm:nsp-uniform-limit, @prop:nsp-m-test), e dal Capitolo 1 la derivata complessa, le funzioni olomorfe, le regioni e l'argomento principale (@def:hol-complex-differentiable, @def:hol-holomorphic, @def:hol-region, @def:hol-argument).
