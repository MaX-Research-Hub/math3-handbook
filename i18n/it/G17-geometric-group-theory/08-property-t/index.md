---
title: "La proprietà (T) di Kazhdan"
source: content/G17-geometric-group-theory/08-property-t/index.md
source_hash: "a46ec000"
translator: agent
reviewed_by: ""
---

Un gruppo può agire su uno spazio di Hilbert in modo che alcuni vettori si muovano poco e nessun vettore $\neq 0$ resti fisso. Per $\mathbb{Z}$ è facile farlo (@fig:kazh-opening). Per un gruppo con la proprietà (T) è impossibile: se un insieme finito di suoi elementi sposta poco un vettore, allora tutto il gruppo fissa un vettore vicino. Questa è una condizione su tutte le azioni del gruppo sugli spazi di Hilbert, eppure un calcolo finito può dimostrarla. Un gruppo così fissa un punto in ogni azione su un albero. I suoi quozienti finiti danno grafi con pochi lati che è difficile dividere in due parti grandi.

::: figure fig:kazh-opening {fig=g17-kazh-opening width=0.9}
La funzione $f_{25}$ su $\mathbb{Z}$ con valore $\frac15$ in $0, 1, \dots, 24$ (punti pieni) ha lunghezza $1$. La funzione traslata $\pi(2)f_{25}$ (punti vuoti) è diversa in quattro punti, due a sinistra e due a destra. Quindi $\| \pi(2)f_{25} - f_{25} \|^2 = \frac{4}{25}$.
:::

## Obiettivi

Dopo questo capitolo potrai:

- verificare una coppia $(S, \varepsilon)$ sulle rappresentazioni di un gruppo;
- escludere la proprietà (T) con un quoziente, un albero o un sottogruppo amenabile di indice finito;
- passare da vettori quasi invarianti ad azioni con punto fisso e viceversa;
- dimostrare la proprietà (T) con gli autovalori di un grafo finito;
- spiegare perché $SL(3, \mathbb{Z})$ ha la proprietà (T) e perché i suoi quozienti finiti formano una famiglia di espansori;
- verificare una somma di quadrati in un anello di gruppo con frazioni esatte.

## Prerequisiti

Ti servono i grafi di Cayley (@def:wmet-word-metric), la proprietà FA (@def:bsth-fa) e l'operatore di media e i gruppi amenabili del Capitolo 7 (@def:amen-group, @thm:amen-kesten). Dall'analisi ti servono gli spazi di Hilbert (@thm:hilb-decomposition), gli operatori autoaggiunti (@thm:sptr-self-adjoint), le C*-algebre commutative (@thm:gelf-naimark) e la rappresentazione di funzionali con misure (@thm:rmk-riesz).

I lati di un grafo di Cayley vanno da $x$ a $xs$. Tutti i prodotti scalari sono lineari nella prima variabile. Un insieme *simmetrico* contiene l'inverso di ogni suo elemento.
