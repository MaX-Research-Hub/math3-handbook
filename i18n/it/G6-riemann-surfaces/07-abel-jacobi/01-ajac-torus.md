---
title: Ancora il toro
source: content/G6-riemann-surfaces/07-abel-jacobi/01-ajac-torus.md
source_hash: "767d03b7"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha descritto i divisori principali su un toro con la legge di gruppo. Questa sezione dice la stessa cosa con gli integrali di $dz$, in una forma che ha senso su ogni superficie compatta.

## Punti come integrali

Sia $\Lambda \subset \mathbb{C}$ un reticolo e $X = \mathbb{C}/\Lambda$. Fissa un punto base $p_0 = [z_0]$. Sia $\gamma$ un cammino da $p_0$ a un punto $p$. Il suo sollevamento a $\mathbb{C}$ che parte da $z_0$ arriva a un certo $z$ con $[z] = p$, e $\int_\gamma dz = z - z_0$. Un altro cammino da $p_0$ a $p$ dà un sollevamento con un altro estremo, e gli estremi differiscono di un elemento di $\Lambda$. Quindi la classe
$$ A(p) = \int_{p_0}^p dz \bmod \Lambda $$ {#eq:ajac-torus-map}
non dipende dal cammino, e $A(p) = p - p_0$ nel gruppo $\mathbb{C}/\Lambda$. Con $p_0 = [0]$ l'applicazione $A$ è l'identità di $X$.

Ora sia $D = \sum_i n_i [a_i]$ un divisore di grado $0$ su $X$. Per la @prop:divl-torus-classes è principale esattamente quando $\sum_i n_i a_i = 0$ in $\mathbb{C}/\Lambda$. Per l'@eq:ajac-torus-map questo dice
$$ \sum_i n_i \int_{p_0}^{[a_i]} dz \in \Lambda . $$ {#eq:ajac-torus-abel}
Il punto base non conta, poiché $\sum_i n_i = 0$. L'insieme $\Lambda$ è anche un insieme di integrali: è l'insieme dei periodi di $dz$ lungo cammini chiusi (@ex:sdf-torus-periods). Quindi l'@eq:ajac-torus-abel parla solo di integrali di $dz$.

## La questione in genere $g$

Sia $X$ una superficie di Riemann compatta di genere $g$, e sia $\omega_1, \dots, \omega_g$ una base di $\Omega(X)$ (@thm:hodg-dimension). Per un cammino $\gamma$ prendiamo il vettore $\big( \int_\gamma \omega_1 , \dots , \int_\gamma \omega_g \big) \in \mathbb{C}^g$. Due cammini con gli stessi estremi danno vettori che differiscono del vettore di un cammino chiuso. Per il @thm:sdf-period-map il vettore di un cammino chiuso dipende solo dalla sua classe in $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$. Restano tre domande.

1. I vettori dei cammini chiusi dovrebbero formare un reticolo in $\mathbb{C}^g = \mathbb{R}^{2g}$. Lo dimostrano le Sezioni 7.2-7.4.
2. Un divisore di grado $0$ dovrebbe essere principale esattamente quando la somma corrispondente dei vettori sta in questo reticolo. È il teorema di Abel nella Sezione 7.5.
3. Ogni vettore in $\mathbb{C}^g$, a meno del reticolo, dovrebbe essere il vettore di un divisore di grado $0$. È il problema dell'inversione di Jacobi, e la Sezione 7.6 lo risolve.

Per $g = 0$ non esiste un differenziale olomorfo non nullo, $\mathbb{C}^0$ è un punto, e tutte le condizioni sono vere a vuoto. Su $\mathbb{P}^1$ ogni divisore di grado $0$ è principale (@prop:divl-sphere-classes), come prevede la seconda domanda.

::: example ex:ajac-half-periods (Semiperiodi su $y^2 = x^5 - 1$)
Sia $X$ la superficie $y^2 = x^5 - 1$ di genere $2$, con $\omega_1 = dx/y$ e $\omega_2 = x \, dx/y$. Sia $\zeta = e^{2 \pi i/5}$ e siano $p = (1, 0)$ e $q = (\zeta, 0)$ due punti di ramificazione. Solleva il segmento da $1$ a $\zeta$ a un cammino $\gamma$ su $X$ da $p$ a $q$. L'altro sollevamento del segmento è $\sigma \circ \gamma$ con $\sigma(x, y) = (x, -y)$. Poiché $\sigma^* \omega_j = - \omega_j$, si ha $\int_{\sigma \circ \gamma} \omega_j = - \int_\gamma \omega_j$. Quindi il cammino chiuso che segue $\gamma$ e ritorna lungo $\sigma \circ \gamma$ ha l'integrale $2 \int_\gamma \omega_j$, per tutti e due i valori di $j$ contemporaneamente. Questo è coerente con la seconda domanda, poiché $2q - 2p$ è il divisore di $(x - \zeta)/(x - 1)$. Il divisore $q - p$ non è principale, poiché una funzione con un solo polo semplice esiste solo su $\mathbb{P}^1$ (@cor:brc-simple-pole).
:::

La sezione successiva usa questi cammini chiusi sopra segmenti tra due punti di diramazione per costruire una base di $H_1(X, \mathbb{Z})$.

::: check chk:ajac-torus
1. Sia $\Lambda = \mathbb{Z} + i \mathbb{Z}$ e $D = [\frac{1}{2}] + [\frac{i}{2}] - 2 [a]$. Per quali $a$ è $D$ principale?
2. Perché la somma nell'@eq:ajac-torus-abel non dipende da $p_0$? Che cosa cambia per un divisore di grado $1$?
3. Per i punti dell'@ex:ajac-half-periods, trova una funzione con divisore $5q - 5p$, oppure dimostra che non esiste.
:::
