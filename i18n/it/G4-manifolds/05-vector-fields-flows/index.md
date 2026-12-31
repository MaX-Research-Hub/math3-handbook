---
title: Campi vettoriali e flussi
source: content/G4-manifolds/05-vector-fields-flows/index.md
source_hash: "95c09794"
translator: agent
reviewed_by: ""
---

Fai girare un mappamondo attorno al suo asse a velocità costante. Ogni punto della sfera si muove lungo la propria circonferenza di latitudine e a ogni istante ha una velocità, un vettore tangente nel punto. Queste velocità formano un campo vettoriale su $S^2$: un vettore tangente in ogni punto, che varia in modo liscio, come nel riquadro (a) della @fig:vff-opening. Viceversa, il campo dice a ogni punto dove andare. Seguire le frecce per il tempo $t$ sposta tutta la sfera mediante un'applicazione $\theta_t$, qui la rotazione di angolo $t$.

::: figure fig:vff-opening {fig=g4-vff-opening width=1.0}
(a) Il campo $(-y, x, 0)$ su $S^2$, le cui frecce fanno ruotare la sfera attorno al suo asse. Sono lunghe all'equatore e si annullano ai poli. (b) Un campo sul toro che è costante negli angoli, $\partial/\partial u + \frac{1}{2} \partial/\partial v$. Non ha zeri. (c) Il toro tagliato e aperto in un quadrato, con il campo di pendenza $\sqrt{2}$ e una sua curva integrale, che non si chiude mai.
:::

Questo capitolo fa la stessa cosa su ogni varietà liscia. Un campo vettoriale è una scelta liscia di un vettore tangente in ogni punto, una sezione del fibrato tangente del Capitolo 2. Le sue curve integrali risolvono un sistema di equazioni differenziali in ogni carta, quindi esistono e sono uniche per i teoremi di N1 e N3. Insieme formano il flusso del campo, una famiglia di diffeomorfismi $\theta_t$ con $\theta_s \circ \theta_t = \theta_{s + t}$. Su una varietà compatta il flusso è definito per tutti i tempi. Sul toro il flusso di un campo costante può avvolgersi in modo denso, e sulla retta il campo $x^2 \, \partial/\partial x$ porta i suoi punti all'infinito in tempo finito.

Due campi vettoriali $X$ e $Y$ hanno una parentesi di Lie $[X, Y]$, un terzo campo. Misura di quanto i flussi di $X$ e $Y$ non commutano. Segui $X$, poi $Y$, poi torna indietro lungo $X$ e indietro lungo $Y$, ogni volta per il tempo $t$: mancherai il punto di partenza di circa $t^2 [X, Y]$. Su $S^2$ le rotazioni attorno ai tre assi danno campi i cui parentesi seguono il prodotto vettoriale di $\mathbb{R}^3$. Il capitolo si conclude con il teorema della scatola di flusso: vicino a un punto dove un campo non è nullo, una carta lo trasforma nel campo costante $\partial/\partial x^1$.

## Obiettivi

Dopo questo capitolo potrai:

- definire i campi vettoriali lisci su una varietà e trovare campi senza zeri su $S^1$, $T^2$ e ogni sfera di dimensione dispari;
- trattare un campo vettoriale come una derivazione di $C^\infty(M)$;
- trovare le curve integrali e il flusso di un campo, e dimostrarne esistenza, unicità e liscezza a partire dai teoremi sulle equazioni differenziali;
- stabilire se un campo è completo, e dimostrare che ogni campo su una varietà compatta è completo;
- calcolare il pushforward di un campo con un diffeomorfismo e usare i campi correlati per trasferire flussi tra varietà;
- calcolare parentesi di Lie in coordinate e usarle per verificare se due flussi commutano;
- raddrizzare un campo vicino a un punto regolare con il teorema della scatola di flusso;
- integrare un flusso con il metodo di Runge-Kutta e misurare lo scarto di quattro flussi con un programma.

## Prerequisiti

Dal Capitolo 2 servono le applicazioni lisce e i diffeomorfismi (@def:tgt-smooth-map, @def:tgt-diffeomorphism), le derivazioni e gli spazi tangenti (@def:tgt-derivation, @def:tgt-tangent-space), il differenziale e la regola della catena (@def:tgt-differential, @thm:tgt-chain-rule), le velocità delle curve (@def:tgt-velocity) e il fibrato tangente (@def:tgt-tangent-bundle). Serve inoltre il teorema della funzione inversa (@thm:tgt-inverse-function). Dal Capitolo 3 servono le sottovarietà regolari (@def:sie-embedded-submanifold) e la retta densa sul toro (@prop:sie-dense-line). Da N1 serve il [[initial-value-problem|problema ai valori iniziali]] (@def:solution-ivp). Da N3 servono l'esistenza di soluzioni locali (@thm:cmap-picard-local), il teorema globale per le [[lipschitz-map|applicazioni di Lipschitz]] (@thm:cmap-picard-lindelof) e la dipendenza dai valori iniziali (@thm:cmap-dependence). Da N2 servono i [[vector-field|campi vettoriali]] in $\mathbb{R}^n$ e le loro [[flow-line|linee di flusso]] (@def:vector-field, @def:flow-line). Da A1 serve il [[cross-product|prodotto vettoriale]] (@def:cross-product).
