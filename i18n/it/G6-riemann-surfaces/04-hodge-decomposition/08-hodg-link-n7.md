---
title: "Collegamento: spazi di Hilbert"
source: content/G6-riemann-surfaces/04-hodge-decomposition/08-hodg-link-n7.md
source_hash: "f62af453"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge N7. Il resto del volume non la usa.

## Lo spazio delle forme a quadrato integrabile come spazio di Hilbert {#sec:hodg-link-n7-hilbert link=N7}

Uno spazio con prodotto scalare completo è detto spazio di Hilbert. Quindi lo spazio $L^2(X)$ della @def:hodg-square-integrable è uno spazio di Hilbert, e il @thm:hodg-projection è la decomposizione ortogonale del @thm:hilb-decomposition. N7 scrive prodotti scalari lineari nel secondo argomento. Il cambio di convenzione coniuga tutti i prodotti scalari e non modifica nessun enunciato sull'ortogonalità.

Con la teoria della misura lo spazio ammette una seconda descrizione. I suoi elementi sono le $1$-forme $P \, dx + Q \, dy$ con coefficienti misurabili e con $\int (|P|^2 + |Q|^2) \, dx \, dy$ finito sulla superficie, a meno di uguaglianza quasi ovunque. Il completamento di questo capitolo evita le funzioni misurabili, e il lemma di Weyl mostra che non si perde nulla per le forme armoniche.

*Soluzioni deboli.* Una funzione $u$ è una soluzione debole di un'equazione differenziale se la soddisfa dopo integrazione contro tutte le funzioni di prova (@def:hilb-weak-solution). Le condizioni @eq:hodg-weak sono la forma debole di $d \xi = 0$ e $d \star \xi = 0$. Il lemma di Weyl afferma che una soluzione debole è una vera soluzione. Risultati di questo tipo sono detti teoremi di regolarità.

*Rappresentazione di funzionali.* C'è una seconda strada verso il teorema di esistenza, usato da Donaldson. Sia $X$ compatta e sia $\rho$ una $2$-forma reale liscia su $X$ con $\int_X \rho = 0$. Si vuole $f$ tale che $d \star df = \rho$. Su $E$ l'applicazione $dg \mapsto - \int_X g \rho$ è ben definita, poiché $\int_X \rho = 0$. Se è limitata nella norma $\| dg \|$, il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet) dà un elemento di $E$ che la rappresenta, e il lemma di Weyl rende questo elemento un $df$ liscio. La limitatezza è una disuguaglianza come l'@eq:hodg-poincare per tutta la superficie.
