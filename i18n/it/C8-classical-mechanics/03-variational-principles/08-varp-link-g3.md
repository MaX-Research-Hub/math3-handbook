---
title: Le geodetiche di G3
source: content/C8-classical-mechanics/03-variational-principles/08-varp-link-g3.md
source_hash: "1ace6f61"
translator: agent
reviewed_by: ""
---

G3 definisce le geodetiche senza meccanica, come curve su una superficie senza accelerazione lungo la superficie. Questa sezione mostra che sono i moti liberi della @sec:varp-geodesics.

## Geodetiche su superfici {#sec:varp-link-g3-geodesics link=G3}

Per G3 una [[surface-geodesic|geodetica]] su una superficie $S \subseteq \mathbb{R}^3$ è una curva la cui velocità è un campo parallelo (@def:geo-geodesic). Questo significa che la sua accelerazione è normale a $S$. Un moto libero su $S$ ha la stessa proprietà: solo la forza della superficie agisce su di esso. In una carta, tutti e due soddisfano le stesse equazioni, @eq:varp-geodesic-equation e la @prop:geo-equations. La parte 1 della @prop:varp-free-motion è la @prop:geo-constant-speed, e l'@ex:varp-great-circles è la @prop:geo-sphere.

L'energia di una curva nella @def:geo-energy è la nostra azione con $U = 0$. La prima variazione della lunghezza (@thm:geo-first-variation) è il caso $L = \lvert v \rvert_g$ del @thm:varp-first-variation, scritto con la derivata covariante. G3 dimostra di più della stazionarietà. Le curve più brevi sono geodetiche (@prop:geo-shortest-is-geodesic), e un tratto breve di una geodetica è la curva più breve tra i suoi estremi (@thm:geo-locally-shortest). Questo è l'analogo della parte 1 della @prop:varp-short-minimum, dove l'oscillatore ha la minima azione per tempi brevi.

L'[[exponential-map|applicazione esponenziale]] della @def:geo-exponential-map manda una velocità $\mathbf{w}$ in $\mathbf{p}$ nella posizione del moto libero al tempo $1$. Sulla sfera unitaria tutte le geodetiche da $\mathbf{p}$ si incontrano di nuovo in $-\mathbf{p}$ dopo lunghezza $\pi$, come tutti i moti dell'oscillatore da $0$ si incontrano in $0$ dopo il tempo $\pi$. G8 li chiama punti coniugati. Dimostra che una geodetica non è più la curva più breve dopo il suo primo punto coniugato, su varietà riemanniane di qualsiasi dimensione.
