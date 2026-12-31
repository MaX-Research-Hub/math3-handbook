---
title: Prime conseguenze
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/04-ggb-consequences.md
source_hash: "7dade63a"
translator: agent
reviewed_by: ""
---

Due persone triangolano lo stesso toro, una con una griglia di $40$ triangoli e l'altra con $14$ triangoli e sette vertici. Devono ottenere lo stesso $V - E + F$? Le mosse di raffinamento della @sec:ggb-euler-characteristic non rispondono a questa domanda. Risponde il teorema di Gauss-Bonnet: tutti e due i conti sono uguali a $\frac{1}{2\pi}\iint K\,dA$, e il toro non sa quale triangolazione abbiamo scelto.

## La caratteristica di Eulero di una regione

::: theorem thm:ggb-chi-invariant (La caratteristica di Eulero non dipende dalla triangolazione)
Sia $R$ una regione regolare di una superficie orientata. Allora tutte le triangolazioni di $R$ hanno la stessa caratteristica di Eulero. Se $\varphi$ è un diffeomorfismo da un insieme aperto che contiene $R$ su un insieme aperto di una superficie orientata, allora $\varphi(R)$ è una regione regolare con la stessa caratteristica di Eulero.
:::

::: proof
Per il @thm:ggb-gauss-bonnet-region, $2\pi\chi(\mathcal{T})$ è uguale al primo membro dell'@eq:ggb-gauss-bonnet-region, che dipende da $R$ e dall'orientazione di $S$, ma non da $\mathcal{T}$. Quindi $\chi(\mathcal{T})$ è lo stesso numero per ogni $\mathcal{T}$.

Per la seconda parte, sia $\mathcal{T}$ una triangolazione di $R$. Un triangolo $T$ di $\mathcal{T}$ è $\mathbf{x}(D)$ per una carta positiva $\mathbf{x}$ e una regione $D$ del piano come nella @def:lgb-simple-region. Allora $\varphi \circ \mathbf{x}$ è una carta della superficie immagine, e se non è positiva diventa positiva quando si scambiano $u$ e $v$ e si riflette $D$ rispetto alla diagonale. L'immagine del bordo di $T$ è una curva chiusa con lati di classe $C^2$ con velocità non nulla, poiché $d\varphi$ è iniettiva. Quindi, riparametrizzata per lunghezza d'arco, è un poligono curvilineo. Non ha cuspidi, poiché $d\varphi$ manda due vettori opposti in vettori opposti e due vettori non opposti in vettori non opposti. Quindi $\varphi(T)$ è un triangolo. L'applicazione $\varphi$ è iniettiva, quindi conserva le condizioni della @def:ggb-triangulation, e $\varphi(\mathcal{T})$ è una triangolazione di $\varphi(R)$ con gli stessi $V$, $E$ e $F$. Nello stesso modo $\varphi$ manda le curve di bordo di $R$ in poligoni curvilinei, quindi $\varphi(R)$ è una regione regolare.
:::

Quindi possiamo scrivere $\chi(R)$, la caratteristica di Eulero della regione regolare $R$, e $\chi(S)$ per una superficie compatta. Ogni superficie ha una triangolazione (@thm:ggb-triangulations-exist), quindi $\chi(S)$ è sempre definita. Il teorema di Gauss-Bonnet globale ora si scrive
$$ \iint_S K\,dA = 2\pi\chi(S) . $$
Il numero $\chi(S)$ non cambia nemmeno con gli omeomorfismi, che sono soltanto continui. Per dimostrarlo serve l'omologia di G5, e qui non lo dimostriamo.

Una superficie diffeomorfa alla sfera, come un qualsiasi ellissoide, ha $\chi = 2$ per la seconda parte del teorema.

## Superfici del tipo della sfera e del toro

::: proposition prop:ggb-torus-total (La curvatura totale di un toro)
Sia $S$ una superficie compatta orientata. Se $S$ è diffeomorfa alla sfera unitaria, allora $\iint_S K\,dA = 4\pi$. Se $S$ è diffeomorfa al toro di rotazione, allora $\iint_S K\,dA = 0$, e $S$ ha punti dove $K > 0$ e punti dove $K < 0$.
:::

::: proof
Per il @thm:ggb-chi-invariant, $\chi(S) = 2$ nel primo caso e $\chi(S) = 0$ nel secondo, e il @thm:ggb-gauss-bonnet dà i totali $4\pi$ e $0$. Nel secondo caso $S$ ha un punto in cui $K > 0$, per il @thm:gcv-compact-elliptic. Poiché $K$ è continua, $K > 0$ in un intorno di questo punto. Se fosse $K \ge 0$ in tutti i punti, il totale sarebbe positivo, non $0$. Quindi $K < 0$ in qualche punto.
:::

Lo stesso ragionamento dimostra di più. Su una superficie compatta $K$ non può essere $\le 0$ in tutti i punti (@thm:gcv-compact-elliptic), quindi se $\chi(S) \le 0$ allora, poiché la curvatura totale $2\pi\chi(S)$ è $\le 0$, ci sono punti con $K < 0$. E se $K > 0$ in tutti i punti, allora $2\pi\chi(S) > 0$, quindi $\chi(S) \ge 1$. Nella @sec:ggb-genus vedremo che $\chi(S)$ è pari e al più $2$, quindi in questo caso $\chi(S) = 2$.

## Regioni con bordi geodetici

Il teorema per una regione dà informazioni sulle geodetiche chiuse. Una geodetica chiusa è una curva chiusa liscia $\boldsymbol{\gamma}$ con $\kappa_g = 0$, quindi non aggiunge nulla all'@eq:ggb-gauss-bonnet-region.

::: example ex:ggb-geodesic-regions (Regioni con bordo geodetico)
1. Una regione semplice con per bordo una geodetica chiusa senza vertici ha $\iint_R K\,dA = 2\pi$. Sulla sfera unitaria è un emisfero, che ha per bordo una circonferenza massima.
2. Una fascia con per bordo due geodetiche chiuse senza vertici ha $\chi = 0$, quindi $\iint_R K\,dA = 0$. Sul cilindro $x^2 + y^2 = 1$ la fascia tra due circonferenze orizzontali è una fascia di questo tipo, con $K = 0$. Su una superficie con $K < 0$ in tutti i punti non esiste una fascia di questo tipo.
3. Una regione semplice con per bordo un poligono geodetico con $k$ vertici ha $\iint_R K\,dA = 2\pi - \sum \theta_l$. Per $k = 2$ il poligono è un digono, e su una superficie con $K \le 0$ questo è impossibile, poiché $\theta_1 + \theta_2 < 2\pi$. Questa è la @prop:lgb-no-digon del capitolo precedente.
:::

::: pitfall pit:ggb-region-not-simple
Una regione regolare con una sola curva di bordo può non essere una regione semplice, e allora la parte 1 dell'@ex:ggb-geodesic-regions non vale. Sia $D$ una piccola regione semplice del toro di rotazione con bordo liscio, e sia $R$ il resto del toro insieme al bordo di $D$. Allora $R$ ha una sola curva di bordo, il bordo di $D$ percorso in verso opposto. Applichiamo l'@eq:ggb-gauss-bonnet-region a $R$ e a $D$ e sommiamo: gli integrali di $\kappa_g$ si cancellano, e la somma degli integrali di $K$ è $0$. Quindi $2\pi\chi(R) + 2\pi = 0$, e $\chi(R) = -1$. Il primo membro dell'@eq:ggb-gauss-bonnet-region per $R$ è $-2\pi$, non $2\pi$. Usa sempre la regola generale con $\chi(R)$.
:::

::: example ex:ggb-annulus-disc (Un disco e un anello nel piano)
Il piano ha $K = 0$. Un disco $x^2 + y^2 \le r^2$ ha un bordo con $\kappa_g = 1/r$ e lunghezza $2\pi r$, quindi il primo membro dell'@eq:ggb-gauss-bonnet-region è $2\pi$ e $\chi = 1$. L'anello $r_1^2 \le x^2 + y^2 \le r_2^2$ ha la circonferenza esterna percorsa in senso antiorario con $\kappa_g = 1/r_2$, e quella interna percorsa in senso orario con $\kappa_g = -1/r_1$. Il primo membro è $2\pi - 2\pi = 0$, quindi $\chi = 0$. Un disco con $k$ buchi ha $\chi = 1 - k$, con lo stesso calcolo.
:::

::: check chk:ggb-consequences
1. Una superficie compatta $S$ ha $\iint_S K\,dA = 4\pi$. Quanto vale $\chi(S)$?
2. Una regione regolare della sfera unitaria ha $\chi = 0$ e due curve di bordo senza vertici, e la somma di $\int \kappa_g\,ds$ sulle due curve è $-\pi$. Trova la sua area.
3. Perché il ragionamento per $\chi(S) \le 0$ non dimostra che $K < 0$ in qualche punto quando $\chi(S) = 2$?
:::
