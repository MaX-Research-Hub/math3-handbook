---
title: Riepilogo
source: content/G3-curves-and-surfaces/08-geodesics/summary.md
source_hash: "c9d7e04b"
translator: agent
reviewed_by: ""
---

- La derivata covariante $D\mathbf{w}/dt$ di un campo tangente lungo una curva è la parte tangente di $\mathbf{w}'$ (@def:geo-covariant-derivative). In una carta usa solo i simboli di Christoffel, quindi è intrinseca (@thm:geo-covariant-intrinsic). Un campo con $D\mathbf{w}/dt = \mathbf{0}$ è parallelo, e il trasporto parallelo lungo una curva è un'isometria lineare tra piani tangenti (@def:geo-parallel-transport, @thm:geo-transport-isometry). Lungo un parallelo della sfera ruota ogni vettore di $-2\pi\sin v_0$ (@ex:geo-transport-latitude).
- Il vettore curvatura di una curva di velocità unitaria su una superficie si scompone come $\kappa\mathbf{n} = k_n\mathbf{N} + \kappa_g\,\mathbf{N} \times \mathbf{T}$ (@thm:geo-curvature-split). La curvatura geodetica $\kappa_g$ è intrinseca (@def:geo-geodesic-curvature), e in una carta ortogonale si calcola con la formula di Liouville (@thm:geo-liouville).
- Una geodetica è una curva con $D\boldsymbol{\gamma}'/dt = \mathbf{0}$ (@def:geo-geodesic). Ha velocità costante e $\kappa_g = 0$ (@prop:geo-constant-speed). In una carta soddisfa le equazioni delle geodetiche (@eq:geo-equations, @prop:geo-equations). Per ogni punto e velocità esiste un'unica geodetica massimale, che dipende in modo liscio dai suoi dati (@thm:geo-existence). Le geodetiche della sfera sono le circonferenze massime, e quelle del cilindro sono le eliche, le circonferenze e le rette (@prop:geo-sphere, @prop:geo-cylinder).
- Su una superficie di rotazione, $r\cos\theta$ è costante lungo ogni geodetica di velocità unitaria (@thm:geo-clairaut). Quindi la geodetica resta nella regione $r \ge \lvert c \rvert$, e per risolvere le sue equazioni basta un integrale. Sul toro distingue le geodetiche che avvolgono attraverso il foro da quelle che oscillano nella parte esterna.
- L'applicazione esponenziale $\exp_{\mathbf{p}}(\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(1)$ è un diffeomorfismo da un piccolo disco di $T_{\mathbf{p}}S$ su un intorno normale (@def:geo-exponential-map, @thm:geo-exp-diffeo). Le coordinate polari geodetiche hanno $E = 1$ e $F = 0$, per il lemma di Gauss (@def:geo-polar-coordinates, @thm:geo-gauss-lemma).
- In un intorno normale le geodetiche radiali sono le uniche curve più brevi (@thm:geo-locally-shortest). La prima variazione della lunghezza mostra che ogni curva più breve a velocità costante è una geodetica (@thm:geo-first-variation, @prop:geo-shortest-is-geodesic).
- In coordinate polari $g = \sqrt{G}$ soddisfa l'equazione di Jacobi $g_{\rho\rho} + Kg = 0$ con $g(0) = 0$ e $g_\rho(0) = 1$ (@thm:geo-jacobi-polar). Quindi la circonferenza geodetica di raggio $r$ ha lunghezza $2\pi r - \frac{\pi}{3}K(\mathbf{p})r^3 + O(r^4)$ (@thm:geo-circumference), e una superficie con $K = 0$ è localmente isometrica al piano (@cor:geo-flat).
- Il metodo di Runge-Kutta calcola geodetiche e trasporto parallelo, e il metodo di Newton sulla velocità iniziale trova una geodetica tra due punti (@alg:geo-integrate, @alg:geo-shooting, @alg:geo-transport).
