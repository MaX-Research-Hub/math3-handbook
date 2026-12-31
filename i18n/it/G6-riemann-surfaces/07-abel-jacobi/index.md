---
title: Il teorema di Abel-Jacobi
source: content/G6-riemann-surfaces/07-abel-jacobi/index.md
source_hash: "8b684da4"
translator: agent
reviewed_by: ""
---

Su un toro $\mathbb{C}/\Lambda$ il differenziale $dz$ non ha zeri, e il suo integrale da un punto base fino a $p$ ridà il punto $p$ stesso, a meno di un periodo. Lo mostra la @fig:ajac-opening. Una superficie di genere $g$ ha $g$ differenziali olomorfi indipendenti. Insieme, i loro integrali danno un vettore in $\mathbb{C}^g$, definito a meno di un reticolo di periodi, e quindi un'applicazione dalla superficie a un toro di dimensione complessa $g$, la jacobiana. Questa applicazione ci dice quali divisori di grado $0$ sono divisori di funzioni. Il Capitolo 5 ha lasciato aperta questa questione per $g \geq 2$.

::: figure fig:ajac-opening {fig=g6-ajac-opening width=1}
L'integrale di $dz$ sul toro $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$. (a) Due cammini da $p_0$ a $p$ sul toro. Il cammino con la linea piena è breve. Il cammino tratteggiato fa un giro completo attorno al toro prima di raggiungere $p$. (b) I sollevamenti dei cammini al piano terminano in due punti che differiscono del periodo $1$. Quindi $\int_{p_0}^p dz$ è definito a meno di un periodo, e modulo $\Lambda$ vale $p - p_0$.
:::

Le Sezioni da 7.1 a 7.3 trattano il toro, una scelta standard di $2g$ cicli e le relazioni tra i periodi. La Sezione 7.4 definisce la jacobiana e l'applicazione di Abel-Jacobi. La Sezione 7.5 dimostra il teorema di Abel, e la Sezione 7.6 il teorema di inversione e il fatto che ogni superficie compatta di genere $1$ è un toro. La Sezione 7.7 costruisce la funzione theta di una matrice dei periodi, e la Sezione 7.8 è un collegamento con le curve ellittiche.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i numeri di intersezione di cicli e una base canonica di omologia di $y^2 = h(x)$;
- dedurre le relazioni bilineari e dimostrare che la matrice dei periodi è simmetrica con parte immaginaria definita positiva;
- calcolare a mano le matrici dei periodi per un toro e per $y^2 = x^5 - 1$, e con il pacchetto Go `periodmatrix`;
- definire il reticolo dei periodi, la jacobiana e l'applicazione di Abel-Jacobi;
- dimostrare tutte e due le implicazioni del teorema di Abel e decidere con gli integrali se un divisore è principale;
- descrivere la potenza simmetrica con carte, dimostrare il teorema di inversione di Jacobi e dimostrare che una superficie compatta di genere $1$ è un toro;
- dimostrare le proprietà fondamentali della funzione theta di Riemann e determinarne gli zeri in genere $1$.

## Prerequisiti

Dal volume G5 servono l'omologia delle superfici (@cor:shom-h1-examples), le parole di un poligono (@def:cw-polygon-word), il prodotto cup su una superficie (@prop:cup-surfaces) e la dualità di Poincaré (@thm:pdual-closed). Dal volume G4 servono il teorema di de Rham (@thm:drc-de-rham) e la dualità di Poincaré per le forme (@prop:drc-poincare-duality). Da questo volume servono il genere (@def:rsurf-genus), i periodi (@def:sdf-period, @thm:sdf-period-map), il teorema di Stokes (@eq:sdf-stokes), i differenziali su $y^2 = h(x)$ (@prop:sdf-hyperelliptic-differentials), il @thm:hodg-dimension, il @cor:hodg-dbar, il gruppo delle classi (@eq:divl-class-group) e il teorema di Riemann-Roch (@thm:rroc-riemann-roch). Dal volume N5 servono le funzioni ellittiche e il principio dell'argomento.
