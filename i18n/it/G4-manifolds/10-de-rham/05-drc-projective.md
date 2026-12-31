---
title: Spazi proiettivi e il grado massimo
source: content/G4-manifolds/10-de-rham/05-drc-projective.md
source_hash: "d03e39ba"
translator: agent
reviewed_by: ""
---

La forma d'area $\sigma$ di $S^2$ genera $H^2(S^2)$. Il piano proiettivo $\mathbb{R}P^2$ è $S^2$ con ogni punto incollato al suo antipodale, e una forma su $\mathbb{R}P^2$ è una forma su $S^2$ che l'applicazione antipodale lascia invariata. L'applicazione antipodale $a$ manda $\sigma$ in $-\sigma$. Quindi $\sigma$ non viene da $\mathbb{R}P^2$, e vedremo che $H^2(\mathbb{R}P^2) = 0$. Il grado massimo rileva l'orientabilità.

## Forme su un quoziente per l'applicazione antipodale

Sia $\pi \colon S^n \to \mathbb{R}P^n$ l'applicazione quoziente, un diffeomorfismo locale due a uno, con $\pi \circ a = \pi$ per $a(p) = -p$. Una $k$-forma $\eta$ su $S^n$ è invariante se $a^*\eta = \eta$. Poiché $\pi \circ a = \pi$, ogni pullback $\pi^*\omega$ è invariante. Viceversa ogni forma invariante $\eta$ è $\pi^*\omega$ per una forma $\omega$ su $\mathbb{R}P^n$. Vicino a $[p]$, $\pi$ ha un'inversa locale che passa per $p$ e una che passa per $-p$, e con tutte e due $\eta$ dà la stessa forma, poiché $a^*\eta = \eta$.

::: lemma lem:drc-invariant (Classi invarianti) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
L'applicazione $\pi^* \colon H^k(\mathbb{R}P^n) \to H^k(S^n)$ è iniettiva, e la sua immagine è lo spazio delle classi $c$ con $a^*c = c$.
:::

::: proof
Sia $\pi^*\omega = d\eta$ per una forma $\eta$ su $S^n$. Allora $\pi^*\omega = a^*\pi^*\omega = d(a^*\eta)$, quindi $\pi^*\omega = d\bar{\eta}$ con $\bar{\eta} = \frac{1}{2}(\eta + a^*\eta)$. La forma $\bar{\eta}$ è invariante, quindi $\bar{\eta} = \pi^*\lambda$. Allora $\pi^*(\omega - d\lambda) = 0$, e $\omega = d\lambda$ poiché $\pi$ è un diffeomorfismo locale. Quindi $\pi^*$ è iniettiva. Ogni classe $\pi^*[\omega]$ è invariante. Se $a^*[\eta] = [\eta]$, allora $\bar{\eta} = \frac{1}{2}(\eta + a^*\eta)$ è chiusa e invariante, e $[\bar{\eta}] = [\eta]$. Quindi $[\eta] = \pi^*[\omega]$ per la forma $\omega$ con $\pi^*\omega = \bar{\eta}$.
:::

::: proposition prop:drc-projective (Spazi proiettivi) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $n \ge 1$. Allora $H^0(\mathbb{R}P^n) \cong \mathbb{R}$, e $H^k(\mathbb{R}P^n) = 0$ per $0 < k < n$. Il gruppo di grado massimo $H^n(\mathbb{R}P^n)$ è $\mathbb{R}$ per $n$ dispari e $0$ per $n$ pari.
:::

::: proof
Per il @lem:drc-invariant e il @thm:drc-spheres, solo i gradi $0$ e $n$ possono essere non nulli. In grado $0$ le costanti sono invarianti. In grado $n$, sia $\mu$ la forma di volume di $S^n$. L'applicazione antipodale conserva l'orientamento di $S^n$ per $n$ dispari e lo inverte per $n$ pari (@prop:stk-projective). Quindi $\int_{S^n} a^*\mu = (-1)^{n+1} \int_{S^n} \mu$. Poiché l'integrale è un isomorfismo su $H^n(S^n)$, $a^*[\mu] = (-1)^{n+1}[\mu]$. La classe è invariante esattamente quando $n$ è dispari.
:::

Quindi $b_0 = 1$ e $b_1 = b_2 = 0$ per $\mathbb{R}P^2$, e $\chi(\mathbb{R}P^2) = 1$, la metà di $\chi(S^2) = 2$. Il gruppo delle rotazioni $SO(3)$ è omeomorfo a $\mathbb{R}P^3$ (@prop:smf-so3-ball), quindi per il @thm:drc-de-rham i suoi numeri di Betti sono $1, 0, 0, 1$. L'@exr:drc-klein tratta la bottiglia di Klein nello stesso modo, come quoziente del toro.

## Il grado massimo

Gli spazi proiettivi mostrano uno schema. $\mathbb{R}P^n$ è orientabile esattamente quando $n$ è dispari, e questo è quando $H^n(\mathbb{R}P^n) \ne 0$. In un verso, la ragione viene dall'integrale.

::: theorem thm:drc-top-cohomology (Coomologia in grado massimo) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $M$ una varietà compatta, connessa, di dimensione $n \ge 1$ e senza bordo.
1. Se $M$ è orientata, l'integrale dà un isomorfismo $H^n(M) \to \mathbb{R}$, $[\omega] \mapsto \int_M \omega$.
2. Se $M$ non è orientabile, allora $H^n(M) = 0$.
:::

::: proof
1. L'integrale di una $n$-forma esatta è $0$ (@prop:stk-exact-zero), quindi l'applicazione è ben definita. È lineare. Una forma di volume positiva (@thm:stk-volume-form-orientable) ha integrale positivo, quindi l'applicazione è suriettiva. Che sia iniettiva, cioè che una $n$-forma con integrale $0$ sia esatta, non lo dimostriamo. La dimostrazione copre $M$ con un numero finito di carte e riduce l'integrale della forma a una singola carta, usando il lemma di Poincaré per le forme con supporto compatto in $\mathbb{R}^n$ [@lee2013, Capitolo 17].
2. Siano $\pi \colon \widetilde{M} \to M$ il rivestimento doppio degli orientamenti (@def:stk-orientation-cover), e $\tau$ l'applicazione che scambia i due punti di ogni fibra. Allora $\widetilde{M}$ è compatta e orientata, e $\tau$ inverte il suo orientamento. È connessa: una componente $C$ ha per immagine tutta $M$, poiché $\pi(C)$ è aperta e compatta. Se $C \ne \widetilde{M}$, allora $C$ incontra ogni fibra una sola volta e dà una scelta continua di un orientamento di $M$, che non esiste. Sia $\omega$ una $n$-forma su $M$. Poiché $\pi \circ \tau = \pi$, $\int_{\widetilde{M}} \pi^*\omega = \int_{\widetilde{M}} \tau^*\pi^*\omega = -\int_{\widetilde{M}} \pi^*\omega$. Quindi l'integrale è $0$, e $\pi^*\omega$ è esatta per la parte 1. Mediando rispetto a $\tau$, come nel @lem:drc-invariant, si mostra che $\omega$ è esatta.
:::

Nella parte 2 abbiamo usato la parte 1 per $\widetilde{M}$, quindi la parte 2 si fonda sul passaggio che non abbiamo dimostrato. Per $\mathbb{R}P^n$ quel passaggio non era necessario, poiché conosciamo $H^n(S^n)$. Per il toro, la @prop:drc-torus ha dimostrato la parte 1 direttamente.

## Forme su aperti del piano e dello spazio

I gruppi di un aperto contano i suoi buchi. In N2, l'@exr:df-annulus ha mostrato che una $1$-forma chiusa ha lo stesso integrale lungo due circonferenze che delimitano una corona circolare. Nel linguaggio di questo capitolo la corona circolare ha $H^1 \cong \mathbb{R}$, per l'@eq:drc-punctured, e l'integrale lungo una circonferenza è l'isomorfismo. Per il piano con $m$ punti rimossi, Mayer-Vietoris dà $H^1 \cong \mathbb{R}^m$, con un integrale attorno a ogni punto (@exr:drc-points-removed). In N2, l'@exr:df-sphere-not-exact ha mostrato che la forma di flusso $\omega = (x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)/|x|^3$ su $\mathbb{R}^3 \setminus \{0\}$ non è esatta. Ora $H^2(\mathbb{R}^3 \setminus \{0\}) \cong H^2(S^2) \cong \mathbb{R}$, e il flusso attraverso la sfera unitaria è l'isomorfismo. Una $2$-forma chiusa su $\mathbb{R}^3 \setminus \{0\}$ con flusso $0$ attraverso la sfera unitaria è esatta.

::: check chk:drc-projective
1. La forma $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ su $S^2$ è invariante per l'applicazione antipodale?
2. Trova i numeri di Betti e la caratteristica di Eulero di $\mathbb{R}P^4$ e di $\mathbb{R}P^5$.
3. Trova $H^3(S^1 \times \mathbb{R}P^2)$ con il @thm:drc-top-cohomology.
:::
