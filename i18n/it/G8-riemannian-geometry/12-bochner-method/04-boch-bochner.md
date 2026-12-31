---
title: "Il teorema di annullamento di Bochner"
source: content/G8-riemannian-geometry/12-bochner-method/04-boch-bochner.md
source_hash: "95079f17"
translator: agent
reviewed_by: ""
---

## Il teorema

::: theorem thm:boch-bochner (Bochner)
Sia $M$ una varietà riemanniana compatta e connessa di dimensione $n$ con $\operatorname{Ric} \ge 0$, cioè $\operatorname{Ric}(v, v) \ge 0$ per ogni $v$.

1. Ogni $1$-forma armonica è parallela. Quindi $\dim \mathcal{H}^1(M) \le n$ e $b_1(M) \le n$.
2. Se $\operatorname{Ric}(v, v) > 0$ per ogni $v \ne 0$ in un punto di $M$, allora $\mathcal{H}^1(M) = 0$ e $b_1(M) = 0$.
3. $b_1(M) = n$ se e solo se $M$ è isometrica a un toro piatto.
:::

La parte 2 è il **teorema di annullamento di Bochner**. Gli enunciati su $\mathcal{H}^1$ sono dimostrati completamente. Quelli su $b_1$ usano $b_1 = \dim \mathcal{H}^1$, e quindi la parte enunciata del @thm:boch-hodge.

::: proof
1. Sia $\omega$ armonica. Integra l'@eq:boch-formula. Il primo membro dà $0$, quindi
$$ \int_M |\nabla\omega|^2 \, dV_g + \int_M \operatorname{Ric}(\omega^\sharp, \omega^\sharp) \, dV_g = 0 . $$ {#eq:boch-integral}
Tutte e due le funzioni integrande sono $\ge 0$, quindi tutte e due sono $0$ e $\nabla\omega = 0$. Una forma parallela su una varietà $M$ connessa è determinata dal suo valore in un punto. Quindi l'applicazione $\omega \mapsto \omega_p$ è iniettiva su $\mathcal{H}^1(M)$, e $\dim \mathcal{H}^1(M) \le \dim T_p^*M = n$.

2. Sia $p$ il punto. La seconda funzione integranda è $0$ in $p$, quindi $\omega^\sharp_p = 0$. Una forma parallela ha lunghezza costante. Quindi $\omega = 0$.

3. Su un toro piatto $b_1 = n$ (@ex:boch-torus). Viceversa, supponi $b_1(M) = n$. Allora ci sono $n$ $1$-forme parallele indipendenti. Sono indipendenti in ogni punto. Dopo un cambio di base costante sono ortonormali in un punto, quindi in ogni punto. Quindi le forme $\omega_i$ e i campi $\omega_i^\sharp$ sono riferimenti ortonormali paralleli, e $R = 0$. Per $n = 1$ la varietà è una circonferenza. Per $n \ge 2$ è una forma spaziale con $k = 0$, e per il @thm:scc-killing-hopf esiste un rivestimento $F \colon \mathbb{R}^n \to M$ che è un'isometria locale, con $M$ isometrica a $\mathbb{R}^n/\Gamma$. Le forme $F^*\omega_i$ sono parallele su $\mathbb{R}^n$, quindi hanno coefficienti costanti. Per $\gamma \in \Gamma$, $\gamma(x) = Ax + b$, vale $F \circ \gamma = F$ e quindi
$$ F^*\omega_i = \gamma^*F^*\omega_i = (F^*\omega_i) \circ A . $$ {#eq:boch-deck}
Poiché le $n$ forme $F^*\omega_i$ formano una base, $A = 1$. Quindi $\Gamma$ è formato da traslazioni. Per il @thm:scc-bieberbach è un reticolo, e $M$ è un toro piatto.
:::

Confronta con la Sezione 7.6. Se $\operatorname{Ric} > 0$ ovunque, il @cor:svar-finite-group dà di più: $\pi_1(M)$ è finito, e $b_1 = 0$ segue senza il teorema di Hodge. I casi nuovi sono $\operatorname{Ric} \ge 0$ e $\operatorname{Ric} > 0$ in un solo punto. Lì non esiste un limite uniforme $k > 0$. La @fig:boch-bochner mostra otto casi.

::: figure fig:boch-bochner {fig=g8-boch-bochner width=1.0}
Il primo numero di Betti di otto varietà compatte e il segno di $\operatorname{Ric}$ in una metrica ben nota. Le barre mostrano il limite $n$ del @thm:boch-bochner, dove vale. $K$ è la bottiglia di Klein, $HW$ la varietà di Hantzsche-Wendt, $\Sigma_2$ la superficie di genere $2$ e $N$ la nilvarietà dell'@ex:boch-nil. Con $dx$, $dy$ e $\theta$ ortonormali, $\operatorname{Ric}$ su $N$ ha autovalori $-\frac12$, $-\frac12$ e $\frac12$.
:::

::: example ex:boch-list (Otto varietà)
- $S^3$ e $\mathbb{R}P^2$ hanno $\operatorname{Ric} > 0$ e $b_1 = 0$.
- $S^1 \times S^2$ ha $\operatorname{Ric} \ge 0$ e $b_1 = 1$. La forma $d\theta$ della circonferenza è parallela. $\operatorname{Ric}$ è $0$ nella sua direzione in ogni punto, come richiede la parte 2.
- Le varietà compatte piatte hanno $0 \le b_1 \le n$: $T^2$ ha $2$, la bottiglia di Klein $1$ (@exr:drc-klein) e la varietà di Hantzsche-Wendt $0$ (@prop:scc-hantzsche-wendt). Quindi $b_1 = 0$ non implica che $\operatorname{Ric} > 0$ da qualche parte.
- $\Sigma_2$ con $K = -1$ ha $b_1 = 4 > 2$ (@ex:drc-genus). Per il @thm:boch-bochner non ha nessuna metrica con $\operatorname{Ric} \ge 0$.
:::

## Una varietà che richiede forme parallele

A volte $b_1 \le n$ è vero e tuttavia non esiste nessuna metrica con $\operatorname{Ric} \ge 0$.

::: example ex:boch-nil (Una nilvarietà)
Sia $N = \Gamma \backslash \mathbb{R}^3$, dove $\mathbb{R}^3$ ha il prodotto del gruppo di Heisenberg $(x, y, z)(x', y', z') = (x + x', y + y', z + z' + xy')$ e $\Gamma = \mathbb{Z}^3$. Il cubo $[0, 1]^3$ incontra ogni orbita, quindi $N$ è compatta. Le forme invarianti a sinistra $dx$, $dy$ e $\theta = dz - x \, dy$ vivono su $N$, e $dx \wedge dy \wedge \theta$ non si annulla mai. Quindi $N$ è orientabile.

*$b_1(N) = 2$.* Il gruppo $\pi_1(N) = \Gamma$ è generato dai tre versori $a, b, c$, con $ab = bac$ e $c$ nel centro. Un omomorfismo $\Gamma \to \mathbb{R}$ è $0$ sul commutatore $c$, e i suoi valori su $a$ e $b$ sono liberi. Per la @prop:coh-h1-hom e il @thm:drc-de-rham si ha $b_1(N) = 2$.

*Nessuna metrica con $\operatorname{Ric} \ge 0$.* Supponi che $N$ ne ammetta una. Per il @thm:boch-hodge ci sono due $1$-forme armoniche indipendenti $\alpha$ e $\beta$. Per il @thm:boch-bochner esse sono parallele, quindi sono indipendenti in ogni punto. La stella di Hodge di una varietà orientabile commuta con $\nabla$, perché la forma di volume è parallela. Quindi $\star(\alpha \wedge \beta)$ è una $1$-forma parallela, ed è armonica. Non è $0$, ed è ortogonale ad $\alpha$ e $\beta$. Quindi $b_1(N) \ge 3$, e questa è una contraddizione.
:::

Lo stesso ragionamento funziona per ogni varietà $M$ compatta, connessa e orientabile di dimensione $3$: con $\operatorname{Ric} \ge 0$ il numero $b_1$ vale $0$, $1$ o $3$. Qui è essenziale che le forme siano parallele.

::: check chk:boch-bochner
1. $T^3$ ha una metrica con $\operatorname{Ric} \ge 0$ che non sia piatta?
2. La somma connessa di due copie di $S^1 \times S^2$, che ha $b_1 = 2$ ed è orientabile, ha una metrica con $\operatorname{Ric} \ge 0$?
3. Dove non vale la parte 1 per $M = \mathbb{R}^2$?
:::
