---
title: Applicazioni verso la circonferenza
source: content/G5-algebraic-topology/09-cohomology/07-coh-circle-maps.md
source_hash: "0e3dd45e"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che $H^1(X; \mathbb{Z})$ è il gruppo delle classi di omotopia di applicazioni da un complesso CW $X$ a $S^1$.

## Il primo gruppo di coomologia

::: proposition prop:coh-h1-hom (Il primo gruppo di coomologia) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $X$ uno spazio connesso per archi con un punto base $x_0$, e sia $G$ un gruppo abeliano. Allora
$$ H^1(X; G) \cong \operatorname{Hom}(H_1(X), G) \cong \operatorname{Hom}(\pi_1(X, x_0), G) . $$ {#eq:coh-h1}
La classe di un cociclo $\varphi$ va all'omomorfismo che manda la classe di un laccio $\gamma$ in $x_0$ in $\varphi(\gamma)$, dove $\gamma$ è un $1$-simplesso singolare.
:::

::: proof
Il gruppo $H_0(X) \cong \mathbb{Z}$ è libero (@thm:shom-h0), quindi $\operatorname{Ext}(H_0(X), G) = 0$, e il @thm:coh-uct dà il primo isomorfismo, con la valutazione $\operatorname{ev}$. Per il @thm:shom-hurewicz, l'applicazione che manda un laccio nella sua classe come $1$-ciclo è un omomorfismo suriettivo $\pi_1(X, x_0) \to H_1(X)$, con nucleo il sottogruppo dei commutatori. Un omomorfismo da $\pi_1(X, x_0)$ al gruppo abeliano $G$ annulla ogni commutatore $a b a^{-1} b^{-1}$, quindi si fattorizza in un unico modo attraverso $H_1(X)$. Questo dà il secondo isomorfismo.
:::

Quindi $H^1(X)$ non ha torsione, poiché un omomorfismo in $\mathbb{Z}$ annulla ogni elemento di ordine finito.

## Applicazioni verso la circonferenza

La circonferenza $S^1$ è un gruppo, quello dei numeri complessi di modulo $1$. Quindi le applicazioni $X \to S^1$ formano un gruppo rispetto al prodotto puntuale, e le classi di omotopia formano un gruppo $[X, S^1]$. Per un laccio $\lambda \colon [0, 1] \to S^1$ scrivi $\deg \lambda$ per il suo grado (@def:fgrp-loop-degree). Per il @thm:fgrp-circle e il @thm:shom-hurewicz, il grado dà un isomorfismo $H_1(S^1) \cong \mathbb{Z}$. Per la @prop:coh-h1-hom esiste una classe $u \in H^1(S^1)$ tale che $\operatorname{ev}(u)([\lambda]) = \deg \lambda$ per ogni laccio $\lambda$. Un'applicazione $f \colon X \to S^1$ dà la classe $f^* u \in H^1(X)$, e $\operatorname{ev}(f^* u)$ manda la classe di un laccio $\gamma$ in $X$ in $\deg (f \circ \gamma)$.

Sia $\exp \colon \mathbb{R} \to S^1$ il rivestimento $t \mapsto e^{2 \pi i t}$. Se $\lambda = \exp \circ \tilde{\lambda}$ e $\mu = \exp \circ \tilde{\mu}$ per cammini in $\mathbb{R}$, allora il quoziente puntuale $\lambda \mu^{-1}$ è $\exp \circ (\tilde{\lambda} - \tilde{\mu})$. Quindi per la @def:fgrp-loop-degree
$$ \deg (\lambda \mu^{-1}) = \deg \lambda - \deg \mu . $$ {#eq:coh-degree-product}
Inoltre $f^* u$ dipende solo dalla classe di omotopia di $f$, per la parte 1 del @thm:coh-cohomology-axioms.

::: theorem thm:coh-circle-maps (Applicazioni verso la circonferenza) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $X$ un complesso CW connesso. L'applicazione
$$ \Theta \colon [X, S^1] \to H^1(X; \mathbb{Z}) , \qquad \Theta[f] = f^* u , $$ {#eq:coh-circle-maps}
è un isomorfismo di gruppi.
:::

::: proof
Per l'@eq:coh-degree-product, $\operatorname{ev}$ manda $\Theta[f g^{-1}]$ e $\Theta[f] - \Theta[g]$ nello stesso omomorfismo. Per la @prop:coh-h1-hom sono uguali, e $\Theta$ è un omomorfismo.

*Iniettiva.* Sia $\Theta[f] = 0$. Costruiamo un'applicazione $\tilde{f} \colon X \to \mathbb{R}$ tale che $\exp \circ \tilde{f} = f$, scheletro per scheletro. Lo $1$-scheletro $X^1$ è un grafo connesso (@lem:cw-connected), quindi è connesso per archi e localmente connesso per archi. Per ogni laccio $\gamma$ in $X^1$ con base una $0$-cella $x_0$, $\deg (f \circ \gamma) = 0$. Quindi $f \circ \gamma$ si solleva a un laccio in $\mathbb{R}$, ed è nullomotopo. Per il criterio di sollevamento (@thm:covr-lifting-criterion), $f$ ha un sollevamento $\tilde{f}$ su $X^1$. Sia $n \ge 2$, e sia $\tilde{f}$ definita su $X^{n-1}$. Sia $\Phi_\alpha \colon D^n \to X$ l'applicazione caratteristica di una $n$-cella, con applicazione di attaccamento $\phi_\alpha$. Il disco è semplicemente connesso, quindi $f \circ \Phi_\alpha$ ha un sollevamento $L$ che coincide con $\tilde{f} \circ \phi_\alpha$ in un punto di $S^{n-1}$ (@cor:covr-simply-connected-lift). Sulla sfera connessa $S^{n-1}$ tutte e due le applicazioni sollevano $f \circ \phi_\alpha$, quindi coincidono, per l'unicità dei sollevamenti. Quindi $L$ prolunga $\tilde{f}$ sulla cella. Il risultato è continuo per il @lem:cw-topology. Le applicazioni $F_s = \exp \circ ((1 - s) \tilde{f})$ per $0 \le s \le 1$ formano un'omotopia da $f$ all'applicazione costante $1$. Quindi $[f] = 0$.

*Suriettiva.* Sia $\alpha \in H^1(X)$, e sia $\psi \colon H_1(X) \to \mathbb{Z}$ l'omomorfismo $\operatorname{ev}(\alpha)$. Costruiamo $f$ per induzione sugli scheletri di $X$.

1. *Lo $1$-scheletro.* Lo $1$-scheletro $X^1$ è un grafo connesso. Scegli un albero massimale $T$ in esso (@lem:svk-maximal-tree). Per ogni lato $e$ fuori da $T$, sia $\gamma_e$ il laccio che percorre $T$ da $x_0$ all'estremità iniziale di $e$, poi lungo $e$, e torna in $T$ a $x_0$. Questi lacci formano una base del gruppo libero $\pi_1(X^1, x_0)$ (@thm:svk-graph-free), quindi le loro classi formano una base di $H_1(X^1)$. Sia $f = 1$ su $T$, e sul lato $e$ sia $f$ data da $t \mapsto e^{2 \pi i \psi(\gamma_e) t}$ nel parametro $t \in [0, 1]$ del lato. Allora $\deg (f \circ \gamma_e) = \psi(\gamma_e)$ per ogni $e$, dove $\gamma_e$ indica anche la sua classe in $H_1(X)$. Quindi $(f|_{X^1})^* u$ è l'omomorfismo $\psi \circ i_*$ su $H_1(X^1)$, con $i \colon X^1 \to X$ l'inclusione.
2. *Le $2$-celle.* Sia $\phi \colon S^1 \to X^1$ l'applicazione che attacca una $2$-cella. Si estende sul disco in $X$, quindi $i_* \phi_* = 0$ su $H_1$ (@cor:shom-contractible). Quindi $\deg (f \circ \phi) = \psi(i_* \phi_* [S^1]) = 0$, e $f \circ \phi \colon S^1 \to S^1$ è nullomotopa (@prop:fgrp-circle-classes). Per la @prop:htpy-nullhomotopic-extends, $f$ si estende sulla cella. Questo dà $f$ su $X^2$.
3. *Le celle di dimensione superiore.* Sia $\phi \colon S^{k-1} \to X^{k-1}$ l'applicazione che attacca una $k$-cella con $k \ge 3$. La sfera $S^{k-1}$ è semplicemente connessa, quindi $f \circ \phi$ si solleva a $\mathbb{R}$ (@cor:covr-simply-connected-lift), ed è nullomotopa come nella parte iniettiva. Quindi $f$ si estende sulla cella.

Un'applicazione su $X$ è continua quando è continua su ogni cella chiusa (@lem:cw-topology), quindi i passaggi danno un'applicazione $f \colon X \to S^1$. Ogni $1$-ciclo di $X$ è omologo a un ciclo in $X^1$, poiché $H_1(X^1) \to H_1(X)$ è suriettiva (@thm:cw-two-skeleton e @thm:shom-hurewicz). Su $X^1$ la classe $f^* u$ coincide con $\psi$, quindi $\operatorname{ev}(f^* u) = \psi$ e $\Theta[f] = \alpha$.
:::

Per un complesso CW connesso $X$ con gruppo fondamentale finito, come $\mathbb{R}P^n$ con $n \ge 2$ o uno spazio lenticolare, $H^1(X) = 0$, quindi ogni applicazione verso la circonferenza è nullomotopa. Per $\mathbb{R}P^2$ questo è la @prop:covr-rp2-circle. Per un grafo connesso $X$ con $V$ vertici e $E$ lati, $[X, S^1] \cong \mathbb{Z}^{E - V + 1}$, un numero di avvolgimento per ogni lato fuori da un albero massimale (@exr:coh-circle-graphs).

## Il toro

Il toro $T = \mathbb{R}^2 / \mathbb{Z}^2$ ha $H^1(T) \cong \mathbb{Z}^2$, con la base duale ai lacci $a$ e $b$ lungo i due assi (@prop:coh-free-case). Per interi $p$ e $q$ l'applicazione
$$ f_{p, q}(x, y) = e^{2 \pi i (p x + q y)} $$ {#eq:coh-torus-map}
è ben definita su $T$, poiché $p x + q y$ varia di un intero quando $(x, y)$ varia di un elemento di $\mathbb{Z}^2$. Il suo avvolgimento lungo $a$ è $p$ e lungo $b$ è $q$. Quindi $\Theta[f_{p, q}] = (p, q)$, e per il @thm:coh-circle-maps ogni applicazione $T \to S^1$ è omotopa a una $f_{p, q}$.

Il valore di $f^* u$ su un laccio conta le intersezioni con segno con un insieme di livello di $f$, come $f = -1$ nella @fig:coh-circle-map. Allo stesso modo il cociclo $\varphi$ della @fig:coh-klein corrisponde a un'applicazione dalla bottiglia di Klein alla circonferenza che si avvolge una volta lungo $a$ (@thm:coh-circle-maps).

::: figure fig:coh-circle-map {fig=g5-coh-circle-map width=0.85}
L'applicazione $f_{2, 1}$ dal toro alla circonferenza, disegnata sul quadrato con i lati opposti incollati. L'insieme di livello $f_{2, 1} = -1$ è l'insieme delle rette $2 x + y \in \frac{1}{2} + \mathbb{Z}$. Sul toro è una curva chiusa. Incontra il lato $a$ due volte e il lato $b$ una volta, quindi il cociclo dell'applicazione ha valore $2$ su $a$ e $1$ su $b$.
:::

::: check chk:coh-circle-maps
1. Perché ogni applicazione da $S^2$ a $S^1$ è nullomotopa?
2. Trova la classe $\Theta[f]$ per l'applicazione $f(x, y) = e^{2 \pi i (3 x - y)}$ sul toro.
3. Quante classi di omotopia di applicazioni ci sono da $S^1 \vee S^1$ a $S^1$, e come sono descritte?
:::
