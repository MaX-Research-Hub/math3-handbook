---
title: Crescita e decadimento
source: content/N1-calculus/17-differential-equations/02-ode-exponential.md
source_hash: "1c8c06d1"
translator: agent
reviewed_by: ""
---

L'equazione $y' = ky$, con $k$ costante reale, dice che una quantità varia a un tasso proporzionale alla sua grandezza. Il Capitolo 16 ha mostrato che $\exp$ la risolve per $k = 1$. Qui troviamo tutte le soluzioni.

::: theorem thm:exp-ode-unique (Le soluzioni di y' = ky)
Sia $k$ reale e sia $I$ un intervallo. Le soluzioni di $y' = ky$ su $I$ sono esattamente le funzioni $y(x) = Ce^{kx}$ con $C$ costante reale. Per $x_0 \in I$ e $y_0$ reale, il problema di Cauchy $y' = ky$, $y(x_0) = y_0$ ha esattamente una soluzione su $I$,
$$ y(x) = y_0\, e^{k(x - x_0)} . $$ {#eq:ode-exp-solution}
:::

::: proof
Per la regola della catena e il @thm:exp-derivative, $(Ce^{kx})' = kCe^{kx}$, quindi ogni $Ce^{kx}$ è una soluzione. Ora sia $y$ una qualsiasi soluzione su $I$ e sia $g(x) = y(x) e^{-kx}$. Per la regola del prodotto,
$$ g'(x) = y'(x) e^{-kx} - k y(x) e^{-kx} = \big(y'(x) - k y(x)\big) e^{-kx} = 0 . $$
Per la @prop:zero-derivative-constant, $g$ ha valore costante $C$ su $I$, quindi $y(x) = Ce^{kx}$. La condizione iniziale $Ce^{kx_0} = y_0$ determina $C = y_0 e^{-kx_0}$, e questo dà l'@eq:ode-exp-solution.
:::

::: lean thm:exp-ode-unique
:::

Per $k = 1$ e $y(0) = 1$ il teorema dice che $\exp$ è l'unica funzione con $\exp' = \exp$ e $\exp 0 = 1$. Era l'@exr:elem-exp-unique. Il trucco della dimostrazione, moltiplicare per $e^{-kx}$ e mostrare che il prodotto è costante, ritornerà come fattore integrante nella @sec:ode-linear. La @fig:ode-exponential-family mostra le soluzioni per $k = \tfrac12$.

::: figure fig:ode-exponential-family {fig=n1-exponential-family width=0.8}
Le soluzioni $y = Ce^{x/2}$ di $y' = \tfrac12 y$ per $C = -2, -1, -\tfrac12, 0, \tfrac12, 1, 2$. Due qualsiasi di queste curve non si incontrano mai, e $y = 0$ è l'unica che non tende a $\pm\infty$. Sulla soluzione con $C = 1$ i punti segnati sono $(0, 1)$, $(T, 2)$ e $(2T, 4)$, con tempo di raddoppio $T = 2 \ln 2 = 1.386$.
:::

Per ogni punto del piano passa esattamente una di queste soluzioni, quindi esse riempiono il piano senza intersecarsi.

## Crescita e decadimento

Nei modelli la variabile è spesso il tempo $t$. Sia $y(t)$ una popolazione con tassi di natalità e di mortalità costanti per individuo. Oppure sia una somma di denaro con gli interessi accreditati a ogni istante, o il numero di atomi di una sostanza radioattiva che non sono ancora decaduti. In ogni caso $y'(t) = ky(t)$, e per il @thm:exp-ode-unique $y(t) = y(0) e^{kt}$.

Per $k > 0$ la quantità cresce. In ogni intervallo di tempo $T = (\ln 2)/k$ raddoppia, poiché $y(t + T) = y(t) e^{kT} = 2y(t)$. Per $k < 0$ decresce, e in ogni intervallo di tempo $T_{1/2} = (\ln 2)/|k|$ si riduce alla metà. Questo tempo è il **tempo di dimezzamento**. Non dipende da quanta sostanza c'è all'inizio: un grammo di una sostanza e un chilogrammo perdono metà dei loro atomi nello stesso tempo.

::: example ex:ode-carbon (Datazione al radiocarbonio)
Il tempo di dimezzamento del carbonio-14 è di circa 5730 anni, quindi $k = -(\ln 2)/5730 = -1.2097 \times 10^{-4}$ all'anno. Un albero vivo assorbe carbonio-14 dall'aria e, dopo che muore, il suo carbonio-14 decade. Un pezzo di legno antico contiene il 30% del carbonio-14 del legno nuovo. Allora $e^{kt} = 0.3$, da cui
$$ t = \frac{\ln 0.3}{k} = 5730\, \frac{\ln(1/0.3)}{\ln 2} = 9953 \text{ anni} . $$
Il modello nasconde delle ipotesi, per esempio che nell'aria ci sia sempre stata la stessa quantità di carbonio-14. Esse limitano l'accuratezza, non la matematica.
:::

::: example ex:ode-interest (Interessi)
Una banca paga il 5% di interessi all'anno. Se li accredita una volta l'anno, 1 euro in 10 anni diventa $1.05^{10} = 1.62889$. Se li accredita $0.05/12$ ogni mese, il risultato è $(1 + 0.05/12)^{120} = 1.64701$. Se li accredita a ogni istante, la somma soddisfa $y' = 0.05\,y$, e cresce fino a $e^{0.5} = 1.64872$. I tre numeri si avvicinano perché $(1 + x/n)^n \to e^x$ (@prop:elem-exp-limit). Nella @sec:ode-euler vedremo che la somma mensile è esattamente ciò che dà il metodo di Eulero per $y' = 0.05\,y$ con passo di un mese.
:::

::: check chk:ode-exponential
1. Una sostanza decade con $k = -0.1$ al giorno. Trova il suo tempo di dimezzamento.
2. Risolvi $y' = -3y$, $y(1) = 2$.
3. Una popolazione raddoppia ogni 20 anni. Quanto tempo ci vuole perché cresca di un fattore 10?
:::
