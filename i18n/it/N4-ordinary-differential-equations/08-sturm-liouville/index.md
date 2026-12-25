---
title: "Teoria di Sturm-Liouville e oscillazioni"
source: content/N4-ordinary-differential-equations/08-sturm-liouville/index.md
source_hash: "ba05b5a0"
translator: agent
reviewed_by: ""
---

Una corda con estremi fissi è più pesante a un estremo che all'altro. I suoi modi di vibrazione non sono più le curve sinusoidali del Capitolo 7 e in generale non hanno una formula. Eppure, come mostra la @fig:strm-opening, assomigliano alle curve sinusoidali: il primo modo non ha zeri all'interno dell'intervallo, il secondo ne ha uno, il terzo due e il quarto tre. Gli zeri si spostano verso l'estremo pesante, ma il loro numero non cambia. Questo capitolo dimostra che questo conteggio vale per ogni equazione della forma $-(p y')' + q y = \lambda w y$ con condizioni separate, e determina gli autovalori senza risolvere l'equazione.

::: figure fig:strm-opening {fig=n4-strm-opening width=1.0}
I primi quattro modi di una corda su $[0, 1]$ con estremi fissi e densità $w(t) = 1/(1 + t)^2$, autofunzioni di $-y'' = \lambda w y$ con $y(0) = y(1) = 0$, ciascuna normalizzata al valore massimo $1$. Il modo $k$-esimo è $\sqrt{1 + t} \, \sin\big( k\pi \ln(1 + t) / \ln 2 \big)$ e ha $k - 1$ zeri all'interno dell'intervallo, nei punti $2^{j/k} - 1$ (punti). L'estremo sinistro più pesante sposta gli zeri verso sinistra.
:::

Il Capitolo 7 ha trattato $-y'' = \lambda y$, dove le autofunzioni sono $\sin n\pi t$ e ogni domanda ha una risposta esplicita. Qui i coefficienti $p$, $q$ e il peso $w$ sono funzioni. Gli strumenti sono quelli di Charles Sturm e Joseph Liouville del 1836. L'identità di Lagrange rende il problema simmetrico rispetto a un prodotto interno con il peso $w$, quindi gli autovalori sono reali e le autofunzioni sono ortogonali. I teoremi di Sturm confrontano gli zeri delle soluzioni di due equazioni senza risolvere nessuna delle due. L'angolo di Prüfer scrive una soluzione in forma polare e trasforma il conteggio degli zeri nella crescita di un angolo, che cresce con $\lambda$. Dall'angolo si ottengono tutti gli autovalori in una volta: una successione crescente $\lambda_1 < \lambda_2 < \cdots$ che tende all'infinito, con $k - 1$ zeri per l'autofunzione $k$-esima. La funzione di Green del Capitolo 7 dà allora un operatore simmetrico compatto, e le sue autofunzioni sono complete: ogni funzione continua ha uno sviluppo in esse. Il più piccolo autovalore è il minimo di un quoziente di Rayleigh, come per una matrice simmetrica in A1.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un'equazione lineare del secondo ordine in forma di Sturm-Liouville e stabilire quando il problema è regolare;
- dimostrare l'identità di Lagrange e dedurre che gli autovalori sono reali e semplici e che le autofunzioni sono ortogonali rispetto al peso $w$;
- dimostrare i teoremi di separazione e confronto di Sturm e usarli per stimare la distanza tra gli zeri;
- ricavare l'equazione dell'angolo di Prüfer, dimostrare che l'angolo cresce con $\lambda$ e dimostrare con esso il teorema di oscillazione;
- calcolare gli autovalori con il metodo di tiro sull'angolo di Prüfer e stimarli con la legge di Weyl;
- sviluppare una funzione in autofunzioni, con convergenza quadratica media e, per funzioni lisce, convergenza uniforme;
- stimare il primo autovalore dall'alto e dal basso con il quoziente di Rayleigh.

## Prerequisiti

Dal Capitolo 7 ti servono la funzione di Green (@thm:bvp-green), la sua simmetria (@prop:bvp-green-symmetric) e gli autovalori di $-y'' = \lambda y$ (@prop:bvp-dirichlet-eigen). Dal Capitolo 5 ti servono il wronskiano (@def:lvar-wronskian) e la formula di Abel (@thm:lvar-abel), e dal Capitolo 4 la derivata di una soluzione rispetto a un parametro (@thm:dep-differentiable). Da N3 ti serve che gli operatori integrali sono compatti (@thm:asc-integral-operator). Da A1 ti servono il teorema spettrale per matrici simmetriche (@thm:spectral-real) e il quoziente di Rayleigh (@thm:rayleigh).
