---
title: Invarianti adiabatici
source: content/C8-classical-mechanics/11-perturbation-kam/03-kam-adiabatic.md
source_hash: "c3028666"
translator: agent
reviewed_by: ""
---

Appendi una lampada a una corda e tirala lentamente mentre la lampada oscilla. L'energia cambia, perché compi lavoro. Cambiano anche l'ampiezza e la frequenza. Ma una quantità resta quasi costante, ed è l'azione.

## Un parametro che cambia lentamente

Sia $H(q, p, \tau)$ una funzione hamiltoniana con un grado di libertà che dipende da un parametro $\tau$. Il parametro si muova lentamente, con $\tau = \varepsilon t$. Fino al tempo $1/\varepsilon$ il parametro passa da $0$ a $1$, quindi ha una variazione finita. In generale lo stesso vale per l'energia.

::: definition def:kam-adiabatic-invariant (Invariante adiabatico)
Una funzione $A(q, p, \tau)$ è un **invariante adiabatico** di $H(q, p, \varepsilon t)$ se per ogni $\kappa > 0$ esiste un $\varepsilon_0 > 0$ tale che per $0 < \varepsilon < \varepsilon_0$ le soluzioni considerate soddisfano
$$ \bigl\lvert A\bigl( q(t), p(t), \varepsilon t \bigr) - A\bigl( q(0), p(0), 0 \bigr) \bigr\rvert < \kappa \qquad \text{per } 0 \le t \le \frac1\varepsilon . $$ {#eq:kam-adiabatic-def}
:::

::: proposition prop:kam-adiabatic (L'azione è un invariante adiabatico)
Supponi che per ogni $\tau$ fisso in un intervallo aperto che contiene $[0, 1]$ il sistema $H(q, p, \tau)$ abbia variabili azione-angolo $(\varphi, I)$ su una regione con $a < I < b$. Qui $I$ è l'area racchiusa dall'orbita chiusa divisa per $2\pi$. Supponi che le variabili dipendano in modo liscio da $\tau$ e che la frequenza sia $\nu(I, \tau) > 0$. Sia $a < a' < b' < b$. Allora esistono $C$ e $\varepsilon_0 > 0$ tali che per $0 < \varepsilon < \varepsilon_0$ ogni soluzione con $a' \le I(0) \le b'$ soddisfa
$$ \lvert I(t) - I(0)\rvert \le C\varepsilon \qquad \text{per } 0 \le t \le \frac1\varepsilon . $$ {#eq:kam-adiabatic-bound}
:::

Lo dimostri nell'@exr:kam-adiabatic. Due fatti sostengono la dimostrazione. Primo, lungo una soluzione $I' = \varepsilon g(\varphi, I, \tau)$, poiché $I$ è costante per $\tau$ congelato. Secondo, la media di $g$ rispetto a $\varphi$ è $0$. Il motivo è un'area. L'applicazione $(\varphi, I) \mapsto (q, p)$ conserva le aree per ogni $\tau$. Quindi la curva $I = \text{const}$ racchiude la stessa area $2\pi I$ per ogni $\tau$, e i suoi punti si spostano verso l'esterno tanto quanto verso l'interno. Il principio della media dà allora $J' = 0$, e con un angolo e $\nu > 0$ è corretto a meno di un errore dell'ordine di $\varepsilon$.

L'ipotesi $\nu > 0$ è necessaria. Vicino a una separatrice la frequenza tende a $0$, e lì la variazione dell'azione non è $O(\varepsilon)$.

## Il pendolo su una corda

::: example ex:kam-pendulum-rope (Un pendolo con lunghezza che cresce lentamente)
Un pendolo ha massa $1$ e lunghezza $\ell(\tau)$ con $\tau = \varepsilon t$. La funzione hamiltoniana è
$$ H(q, p, \tau) = \frac{p^2}{2\ell(\tau)^2} - g\ell(\tau)\cos q , $$ {#eq:kam-rope}
a meno di un termine che dipende solo dal tempo. Per piccole oscillazioni attorno a $q = 0$ con energia $E$ sopra il punto più basso, il sistema è un oscillatore con $\nu = \sqrt{g/\ell}$. La sua azione è $I \approx E/\nu$. Quindi un'azione costante significa
$$ E \propto \ell^{-1/2} , \qquad \text{ampiezza} \propto \ell^{-3/4} . $$ {#eq:kam-rope-laws}
La seconda legge viene da $E \approx \frac12g\ell\,q_{\max}^2$. Se la lunghezza raddoppia lentamente, l'energia sopra il punto più basso cala di un fattore $0.71$, e l'angolo dell'oscillazione di un fattore $0.59$.
:::

Per un'oscillazione grande l'azione non ha una formula elementare, ma la @prop:larn-pendulum la esprime con integrali ellittici. Il pacchetto `examples/C8/kam` calcola l'azione dalla media aritmetico-geometrica e segue il pendolo con il metodo dell'@alg:foe-rk4. Poni $g = 1$, $\ell = 1 + \varepsilon t$ e fai partire il pendolo da fermo con $q(0) = 1$.

| $\varepsilon$ | 0.01 | 0.005 | 0.0025 |
| --- | --- | --- | --- |
| massima variazione relativa di $I$ | 0.0083 | 0.0041 | 0.0021 |

Per $\varepsilon = 0.01$ l'energia sopra il punto più basso cala da $0.4597$ a $0.3329$, e questa è una perdita del $28$ per cento. L'azione cambia meno dell'$1$ per cento, e la variazione è proporzionale a $\varepsilon$.

Nella @fig:kam-adiabatic l'orbita cambia forma e mantiene la sua area.

::: figure fig:kam-adiabatic {fig=c8-kam-adiabatic width=0.95}
Il pendolo con $\ell = 1 + \varepsilon t$ e $\varepsilon = 0.01$. (a) L'orbita nel piano di $q$ e $p$ durante la prima oscillazione (linea tratteggiata) e l'ultima (in colore). La curva diventa stretta e alta, e la sua area resta la stessa. (b) L'energia sopra il punto più basso (in chiaro) e l'azione (in colore), ognuna divisa per il suo valore iniziale, in funzione di $\varepsilon t$.
:::

Guarda le due curve della @fig:kam-adiabatic(a) come un'immagine della dimostrazione. Una famiglia di punti sulla prima curva si trasforma in una famiglia vicina all'ultima. Il flusso conserva le aree per il @thm:hmec-liouville, e la lenta variazione tratta tutti i punti della curva quasi allo stesso modo.

::: check chk:kam-adiabatic
1. Una pallina di massa $1$ rimbalza tra due pareti alla distanza $L$ con velocità $v$. Trova la sua azione. Che cosa succede alla sua energia se $L$ diventa lentamente la metà?
2. Un bambino su un'altalena raddoppia l'ampiezza in poche oscillazioni muovendo il corpo. Perché questo non contraddice la @prop:kam-adiabatic?
:::
